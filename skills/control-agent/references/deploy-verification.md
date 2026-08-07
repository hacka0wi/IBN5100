# Deploy verification

> **A green build proves a build ran. It does not prove your code is running.**

Four independent failures produce the identical symptom — "the fix didn't work" — and the pipeline reports SUCCESS for all four. In one day, all four fired.

---

## The four layers

### 1. The build ignored your branch

The job accepted `GIT_REF`, echoed it back in the parameters, and checked out `master` anyway.

```
Parameters:  GIT_REF = feature/my-fix          ← accepted
Log line 48: Checking out Revision 25196b0e (refs/remotes/origin/master)   ← ignored
```

**Check:** read `Checking out Revision` in the log. Every time. It is the only line that says what was actually built.

**Fix:** merge to the branch the job actually builds.

---

### 2. The version tag was reused

Not passing an explicit version means the job uses a default that carries over from a previous build. Your new image gets the old tag — or worse, overwrites it.

**Two distinct outcomes:**
- Deployment spec unchanged → Kubernetes sees no diff → **no restart, old code keeps serving**
- Tag overwritten, restart forced → new content under an old tag → **the tag is now a lie**

**Fix:** pass a fresh, unique version on every build.

---

### 3. Built but not deployed

The image was pushed. The deployment still points at the previous tag. Nothing rolled out.

**Check:** compare the tag in the deployment spec against the tag the build pushed. If the job triggers a downstream deploy job, check that job's parameters too — it may have received the stale version.

---

### 4. Deployed but the pod never restarted

Same tag → same spec → no rollout. Pod age predates the build.

**Check:** pod start time vs build time. **Pod older than the build = your code is not running.**

---

## The only check that answers all four

**Grep a marker inside the artifact the server is actually serving.**

```bash
# JVM
kubectl exec <pod> -c <container> -- sh -c \
  'unzip -p /path/app.jar BOOT-INF/classes/<Class>.class' > /tmp/a.class
javap -p /tmp/a.class | grep <newMethodName>

# static frontend
kubectl exec <pod> -c <container> -- sh -c \
  'grep -o "<newMethodName>" /usr/share/nginx/html/*.js | wc -l'

# compiled binary
kubectl exec <pod> -- sh -c 'grep -c "<new string literal>" /path/to/binary'
```

---

## Choosing a marker

A marker must **survive compilation**:

| Survives | Does not survive |
|---|---|
| Method names called from templates | Java/Go comments (stripped) |
| String literals, SQL in annotations | Local variable names (minified) |
| Class names | Anything the optimizer can inline away |

**Also:**
- State the counting scope. "Marker found 15 times" is meaningless without "in which file, counted how"
- If the marker string already existed, you must **count**, not check presence
- Compiled file size is a strong secondary signal — same bytes as your local build is good evidence
- **Count from `git show <commit>:<file>` or the deployed artifact — never from the working tree** if rooms share a checkout

---

## Compilation is not the last gate either

Layers that pass independently and still fail:

- **SQL parses** ≠ the Java wrapping it compiles
- **Compiles** ≠ the artifact is deployed
- **Deployed** ≠ the behaviour changed

Real sequence on one ticket, each step revealing the next: a comment breaking a derived count query → the framework mis-guessing the count query → a null-key crash → a count/content unit mismatch. Four layers, each hidden by the one before.

⇒ **After a fix lands, exercise the real path.** "The code is on the pod" is necessary and not sufficient. One fix verified byte-for-byte on the pod still returned 500 — the driver-level problem had moved, not gone.

---

## Before pushing

- Compile for real. If the module has pre-existing errors, **confirm your files are not in the error list**
- `BUILD SUCCESS` with zero tests compiled is not a passing test run — demand the `Tests run:` line
- If you cannot build locally, say so plainly and let CI be the first gate. **Do not imply you built it**
- Frontend dependency conflicts often need a legacy-peer flag before install works at all — worth checking before concluding "I can't build this"

---

## Merging when rooms share a checkout

`git checkout` moves HEAD for every room using that directory.

```bash
git worktree add -f /tmp/<yours> origin/master --detach
cd /tmp/<yours> && git merge --no-ff <commit>
git merge-base --is-ancestor origin/master HEAD && \
  git push origin HEAD:refs/heads/master
```

Verify before push: `git merge-base --is-ancestor <other room's commit> HEAD`.

**And after pushing, verify at the file level anyway.** Git's fast-forward check protects against overwrites; it does not protect against another room having moved HEAD in your shared directory mid-operation.
