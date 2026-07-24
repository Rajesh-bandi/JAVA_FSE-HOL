# Git HOL 4: Conflict Resolution

## Objective
Resolve merge conflicts when two branches modify the same file differently.

---

## Step 1: Verify Master is Clean

```bash
git status
# Output: nothing to commit, working tree clean
```

---

## Step 2: Create Branch and Add File

```bash
# Create and switch to new branch GitWork
git checkout -b GitWork

# Create hello.xml with branch-specific content
echo '<?xml version="1.0"?>
<greeting>
  <message>Hello from GitWork Branch!</message>
</greeting>' > hello.xml

# Stage and commit
git add hello.xml
git commit -m "Add hello.xml in GitWork branch"
```

---

## Step 3: Add Different Version in Master

```bash
# Switch back to master
git checkout master

# Create hello.xml with DIFFERENT content on master
echo '<?xml version="1.0"?>
<greeting>
  <message>Hello from Master Branch!</message>
</greeting>' > hello.xml

# Stage and commit to master
git add hello.xml
git commit -m "Add hello.xml in master branch"
```

---

## Step 4: View Diverged History

```bash
git log --oneline --graph --decorate --all
```

**Output:**
```
* a1b2c3d (HEAD -> master) Add hello.xml in master branch
| * d4e5f6g (GitWork) Add hello.xml in GitWork branch
|/
* 9h8i7j6 Initial commit
```

---

## Step 5: Attempt Merge — Conflict!

```bash
git merge GitWork
```

**Output:**
```
Auto-merging hello.xml
CONFLICT (add/add): Merge conflict in hello.xml
Automatic merge failed; fix conflicts and then commit the result.
```

```bash
git status
# Both modified: hello.xml
```

---

## Step 6: Understand Conflict Markers

Open `hello.xml` — it will look like this:

```xml
<?xml version="1.0"?>
<greeting>
<<<<<<< HEAD
  <message>Hello from Master Branch!</message>
=======
  <message>Hello from GitWork Branch!</message>
>>>>>>> GitWork
</greeting>
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Start of YOUR changes (current branch — master) |
| `=======` | Divider between the two conflicting versions |
| `>>>>>>> GitWork` | End of THEIR changes (incoming branch — GitWork) |

---

## Step 7: Resolve the Conflict

Edit `hello.xml` manually to keep the desired version (or combine both):

```xml
<?xml version="1.0"?>
<greeting>
  <message>Hello from Master and GitWork - Merged!</message>
</greeting>
```

Remove ALL conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).

---

## Step 8: Complete the Merge

```bash
# Stage the resolved file
git add hello.xml

# Complete the merge commit
git commit -m "Merge GitWork into master - resolved conflict in hello.xml"

# View final log
git log --oneline --graph --decorate
```

**Output:**
```
*   b2c3d4e (HEAD -> master) Merge GitWork into master - resolved conflict in hello.xml
|\
| * d4e5f6g (GitWork) Add hello.xml in GitWork branch
* | a1b2c3d Add hello.xml in master branch
|/
* 9h8i7j6 Initial commit
```

---

## Step 9: Cleanup

```bash
# Add .orig backup file to .gitignore
echo "*.orig" >> .gitignore
git add .gitignore
git commit -m "Add .orig backup files to .gitignore"

# Delete the merged branch
git branch -d GitWork

# List remaining branches
git branch
# * master
```

---

## 3-Way Merge Explained

Git uses 3-way merge to resolve conflicts:

```
Base (common ancestor)
        |
   ─────┴─────
   |           |
Master       GitWork
(our changes) (their changes)
   |           |
   └─────┬─────┘
       Merged
```

Git compares both branches against the **common ancestor** and:
- If only one side changed → auto-merges (no conflict)
- If **both** sides changed the same lines → **CONFLICT** (you must resolve manually)

---

## Key Takeaways
- Conflicts occur when two branches edit the **same line(s)** of the same file
- Always run `git status` after a failed merge to see which files need resolution
- After resolving: `git add <file>` then `git commit` to finalize the merge
- Use `git merge --abort` to cancel a merge in progress if needed
