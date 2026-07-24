# Git HOL 5: Push to Remote Repository

## Objective
Push local committed changes to a remote GitLab/GitHub repository and verify sync.

---

## Step 1: Verify Master is in Clean State

```bash
git status
# Output: On branch master, nothing to commit, working tree clean

git log --oneline
# Shows all local commits ready to push
```

---

## Step 2: List All Available Branches

```bash
git branch -a
```

**Output:**
```
* master
  GitWork        ← local branches
```

After connecting to remote, you'll also see:
```
  remotes/origin/master
```

---

## Step 3: Connect to Remote Repository

First, create a project on **GitLab** or **GitHub** (do NOT initialize with README).

```bash
# Add the remote repository as 'origin'
git remote add origin https://gitlab.com/yourusername/GitDemo.git

# Verify the remote was added
git remote -v
```

**Output:**
```
origin  https://gitlab.com/yourusername/GitDemo.git (fetch)
origin  https://gitlab.com/yourusername/GitDemo.git (push)
```

---

## Step 4: Pull Remote (Sync Before Push)

```bash
# Pull any existing remote changes first (avoids rejection)
git pull origin master --allow-unrelated-histories
```

> If the remote is empty (new project), this step can be skipped.

---

## Step 5: Push Changes to Remote

```bash
# Push master branch to remote repository
git push -u origin master
```

**Output:**
```
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 8 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (10/10), 1.02 KiB | 1.02 MiB/s, done.
Total 10 (delta 1), reused 0 (delta 0)
To https://gitlab.com/yourusername/GitDemo.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```

> `-u` flag sets the upstream tracking — after this, you can just use `git push` without arguments.

---

## Step 6: Verify on GitLab/GitHub

Open your browser and navigate to:
```
https://gitlab.com/yourusername/GitDemo
```

You should see all committed files (`welcome.txt`, `hello.xml`, `.gitignore`) in the remote repository.

---

## Remote Commands Reference

| Command | Description |
|---|---|
| `git remote add origin <url>` | Link local repo to remote |
| `git remote -v` | List remote connections |
| `git remote remove origin` | Remove a remote connection |
| `git push origin master` | Push to remote |
| `git push -u origin master` | Push and set upstream tracking |
| `git pull origin master` | Fetch + merge from remote |
| `git fetch origin` | Download remote changes (no merge) |
| `git clone <url>` | Clone entire remote repo locally |

---

## `git fetch` vs `git pull`

| Command | What it does |
|---|---|
| `git fetch` | Downloads changes from remote but does **NOT** merge into local branch |
| `git pull` | Downloads **and automatically merges** changes into current local branch |

> **Best practice:** Use `git fetch` + review + `git merge` for more control over what gets merged.

---

## HTTPS vs SSH Authentication

### HTTPS (Simpler setup)
```bash
git remote add origin https://github.com/username/repo.git
# You'll be prompted for username/password or personal access token
```

### SSH (Recommended for regular use — no password prompts)
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your@email.com"

# Add public key to GitHub/GitLab:
# Settings → SSH Keys → Paste contents of ~/.ssh/id_ed25519.pub

# Use SSH URL
git remote add origin git@github.com:username/repo.git
```

---

## Key Takeaways
- Always `git pull` before `git push` to avoid rejection due to remote changes
- Use `-u` flag on first push to set upstream tracking for the branch
- SSH authentication is more convenient for frequent Git operations
- `git log --oneline --graph --decorate --all` shows both local and remote branch positions
