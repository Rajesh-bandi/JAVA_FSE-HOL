# Git Hands-On Lab 3 — Branching and Merging

## 🎯 Objective
Understand Git branching strategy: create a feature branch, make independent commits on it, then merge it back into `master`. Learn the difference between fast-forward and 3-way merges.

---

## 📋 Prerequisites
- Completed HOL1 and HOL2
- `GitDemo/` repository with at least two commits on `master`
- Git Bash open inside `GitDemo/`

---

## Understanding Branches

A **branch** in Git is simply a lightweight movable pointer to a commit. The default branch is `master` (or `main`). Branches allow you to:

- Develop features in isolation without affecting stable code
- Experiment safely — broken experiments stay in their own branch
- Collaborate — multiple developers work on different branches simultaneously

```
master:  A --- B --- C
                      \
feature:               D --- E
```

---

## Step 1 — Create a New Branch

```bash
git branch GitNewBranch
```

This creates the branch but **does not switch to it**. You remain on `master`.

**What happens internally:**
- Git creates a new pointer called `GitNewBranch` pointing to the same commit as `master`
- No files are copied — branches are just pointers, making them extremely fast to create

---

## Step 2 — List All Branches

```bash
git branch -a
```

**Expected Output:**
```
  GitNewBranch
* master
```

| Symbol | Meaning |
|--------|---------|
| `*` | Currently active (checked-out) branch |
| No symbol | Existing local branch |
| `remotes/origin/...` | Remote-tracking branches (visible with `-a`) |

---

## Step 3 — Switch to the New Branch

**Method 1 (classic):**
```bash
git checkout GitNewBranch
```

**Method 2 (modern, Git 2.23+):**
```bash
git switch GitNewBranch
```

**Expected Output:**
```
Switched to branch 'GitNewBranch'
```

Confirm you are on the right branch:
```bash
git branch
```
```
* GitNewBranch
  master
```

**Shortcut — create and switch in one command:**
```bash
git checkout -b GitNewBranch
# or
git switch -c GitNewBranch
```

---

## Step 4 — Make Changes in the Branch

Create a new file representing a feature developed in isolation:

```bash
echo 'feature content' > feature.txt
```

Stage and commit it:
```bash
git add .
git commit -m "Add feature in branch: feature.txt"
```

**Expected Output:**
```
[GitNewBranch c7e8f9a] Add feature in branch: feature.txt
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt
```

Add another commit to demonstrate multi-commit branches:
```bash
echo 'more feature work' >> feature.txt
git add .
git commit -m "Update feature.txt with additional content"
```

---

## Step 5 — View the Branch Divergence

```bash
git log --oneline --graph --decorate --all
```

**Output:**
```
* f0a1b2c (HEAD -> GitNewBranch) Update feature.txt with additional content
* c7e8f9a Add feature in branch: feature.txt
* b4c2d3e (master) Add .gitignore to exclude log files
* a3f1b2c Initial commit: add welcome.txt
```

`HEAD -> GitNewBranch` means you are currently on `GitNewBranch`. The `master` pointer is still at the older commit.

---

## Step 6 — Switch Back to Master

```bash
git checkout master
```

**Expected Output:**
```
Switched to branch 'master'
```

Notice: `feature.txt` **disappears** from your working directory — it only exists in `GitNewBranch`. Your working directory reflects the state of whichever branch you are on.

```bash
ls
```
```
.gitignore  welcome.txt
```
(No `feature.txt` — it's safely stored in the branch history)

---

## Step 7 — Merge the Branch into Master

```bash
git merge GitNewBranch
```

**Expected Output (Fast-Forward):**
```
Updating b4c2d3e..f0a1b2c
Fast-forward
 feature.txt | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 feature.txt
```

Confirm `feature.txt` is now in `master`:
```bash
ls
cat feature.txt
```
```
feature content
more feature work
```

---

## Step 8 — View the Merge Result

```bash
git log --oneline --graph --decorate --all
```

```
* f0a1b2c (HEAD -> master, GitNewBranch) Update feature.txt with additional content
* c7e8f9a Add feature in branch: feature.txt
* b4c2d3e Add .gitignore to exclude log files
* a3f1b2c Initial commit: add welcome.txt
```

Both `master` and `GitNewBranch` now point to the same commit — this confirms a **fast-forward merge**.

---

## Step 9 — Delete the Merged Branch

Once merged, the branch is no longer needed:

```bash
git branch -d GitNewBranch
```

**Expected Output:**
```
Deleted branch GitNewBranch (was f0a1b2c).
```

> Use `-D` (capital D) to force-delete an **unmerged** branch:
> ```bash
> git branch -D GitNewBranch
> ```

---

## 🔀 Fast-Forward vs 3-Way Merge

### Fast-Forward Merge

A fast-forward merge happens when the target branch (`master`) has **no new commits** since the feature branch was created. Git simply moves the `master` pointer forward to the branch tip.

```
BEFORE MERGE:
master:       A --- B
                     \
GitNewBranch:         C --- D   (HEAD)

AFTER FAST-FORWARD MERGE:
master:       A --- B --- C --- D   (HEAD, master, GitNewBranch)
```

- No merge commit is created
- History is linear and clean
- Use `git merge --no-ff GitNewBranch` to force a merge commit even when fast-forward is possible

### 3-Way Merge

A 3-way merge happens when **both branches have diverged** (each has new commits the other doesn't have). Git identifies three commits: the common ancestor, the tip of `master`, and the tip of the feature branch. It creates a new **merge commit**.

```
BEFORE MERGE:
          A --- B --- C   (master)
               \
                D --- E   (GitNewBranch)

AFTER 3-WAY MERGE:
          A --- B --- C --- M   (master, HEAD)
               \           /
                D --------- E   (GitNewBranch)

M = merge commit (has two parent commits: C and E)
```

- A merge commit is created with **two parents**
- Preserves a record of when branches were merged
- Use `git log --graph` to visualize the merge

### Comparison Table

| Feature | Fast-Forward | 3-Way Merge |
|---------|-------------|-------------|
| Merge commit created? | No | Yes |
| When does it occur? | No divergence in `master` | Both branches have new commits |
| History shape | Linear | Non-linear (diamond shape) |
| Visibility of merge | Not visible in history | Merge commit shows exactly when merged |
| Best for | Short-lived, solo feature branches | Team collaboration, long-running branches |

---

## 🌿 Visual Branch Diagram

```
Timeline ─────────────────────────────────────────────────►

  master     [A]──────[B]─────────────────────────[M]
              │         │                          /
              │         └──[C]──[D]──[E]──────────
              │                                  │
              │         GitNewBranch (merged ──►)|
              │
              │
  git branch  creates GitNewBranch at [B]
  git checkout GitNewBranch  switches to it
  git commit  creates [C], [D], [E] on the branch
  git checkout master  switches back
  git merge GitNewBranch  creates [M]
  git branch -d GitNewBranch  deletes the pointer
```

---

## 📌 Branch Command Reference

| Command | Description |
|---------|-------------|
| `git branch` | List local branches |
| `git branch -a` | List local and remote branches |
| `git branch <name>` | Create a new branch |
| `git checkout <name>` | Switch to a branch |
| `git switch <name>` | Switch to a branch (modern) |
| `git checkout -b <name>` | Create and switch in one step |
| `git switch -c <name>` | Create and switch (modern) |
| `git merge <name>` | Merge a branch into current branch |
| `git merge --no-ff <name>` | Force a merge commit even for fast-forward |
| `git branch -d <name>` | Delete a merged branch |
| `git branch -D <name>` | Force-delete an unmerged branch |
| `git log --oneline --graph --decorate --all` | Visualize all branches |

---

## ✅ Summary of Steps Performed

```
git branch GitNewBranch           (create branch)
git branch -a                     (list branches)
git checkout GitNewBranch         (switch to branch)

  [inside GitNewBranch]
  echo 'feature content' > feature.txt
  git add .
  git commit -m "Add feature in branch"

git checkout master               (switch back)
git merge GitNewBranch            (fast-forward merge)
git log --oneline --graph         (view merged history)
git branch -d GitNewBranch        (delete branch)
```

> **Best Practice:** Always create feature branches for new work. Never commit experimental code directly to `master`/`main`.
