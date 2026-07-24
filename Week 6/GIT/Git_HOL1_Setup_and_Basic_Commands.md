# Git Hands-On Lab 1 — Setup and Basic Commands

## 🎯 Objective
Install and configure Git, integrate Notepad++ as the default editor, and perform the core Git workflow: initialize a repository, create a file, stage it, commit it, and view the log.

---

## 📋 Prerequisites
- Windows OS
- Git Bash installer downloaded from [https://git-scm.com/downloads](https://git-scm.com/downloads)
- Notepad++ installed (optional but recommended)

---

## Step 1 — Install Git and Verify Installation

Download and install Git for Windows from the official site. Accept the defaults during installation. After installation, open **Git Bash** and verify:

```bash
git --version
```

**Expected Output:**
```
git version 2.43.0.windows.1
```

> **Note:** The exact version number will vary. Any version `2.x` is fine.

---

## Step 2 — Configure Git User Identity

Git records your name and email in every commit. Set them globally so they apply to all repositories on your machine.

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

**Example:**
```bash
git config --global user.name "John Doe"
git config --global user.email "john.doe@cognizant.com"
```

> **Important:** Use the same email you use for GitHub/GitLab. This links commits to your account.

---

## Step 3 — Verify Configuration

List all Git configuration settings to confirm your details were saved correctly:

```bash
git config --list
```

**Expected Output:**
```
user.name=John Doe
user.email=john.doe@cognizant.com
core.autocrlf=true
...
```

To check a specific key:
```bash
git config user.name
git config user.email
```

Configuration is stored in `C:\Users\<YourName>\.gitconfig` on Windows.

---

## Step 4 — Configure Notepad++ as Default Editor

First, ensure Notepad++ is installed. Then add it to Git's global configuration:

```bash
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

**Flags explained:**

| Flag | Description |
|------|-------------|
| `-multiInst` | Opens a new Notepad++ instance (does not reuse an existing window) |
| `-notabbar` | Hides the tab bar for a cleaner editing experience |
| `-nosession` | Does not restore the previous session |
| `-noPlugin` | Loads Notepad++ without plugins (faster startup) |

Verify it was set:
```bash
git config --global core.editor
```

**Test it** (opens the global config file in Notepad++):
```bash
git config --global --edit
```

---

## Step 5 — Create a Project and Initialize a Repository

### Create a project directory and initialize Git

```bash
mkdir GitDemo
cd GitDemo
git init
```

**Expected Output:**
```
Initialized empty Git repository in C:/Users/YourName/GitDemo/.git/
```

What `git init` does:
- Creates a hidden `.git/` folder inside `GitDemo/`
- This folder contains all version history, configuration, and objects
- **Never manually delete or edit files inside `.git/`**

Verify the `.git` folder was created:
```bash
ls -la
```
```
drwxr-xr-x 1 User 0 Jul 24 10:00 .git/
```

---

## Step 6 — Create a File

```bash
echo 'Hello World' > welcome.txt
```

Verify the file was created:
```bash
cat welcome.txt
```
```
Hello World
```

---

## Step 7 — Check Repository Status

```bash
git status
```

**Expected Output:**
```
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        welcome.txt

nothing added to commit but untracked files present (use "git add" to track)
```

**Understanding the output:**
- `Untracked files` means Git sees the file but is not tracking it yet
- Git will not include untracked files in any commit

---

## Step 8 — Stage the File

Move the file from the **Working Directory** to the **Staging Area (Index)**:

```bash
git add welcome.txt
```

To stage all files at once:
```bash
git add .
```

Check status again:
```bash
git status
```

**Expected Output:**
```
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   welcome.txt
```

The file is now in **green** — it is staged and ready to be committed.

---

## Step 9 — Commit the File

Create a snapshot (commit) of everything in the staging area:

```bash
git commit -m "Initial commit: add welcome.txt"
```

**Expected Output:**
```
[master (root-commit) a3f1b2c] Initial commit: add welcome.txt
 1 file changed, 1 insertion(+)
 create mode 100644 welcome.txt
```

**Commit message best practices:**
- Use imperative mood: "Add feature", not "Added feature"
- Keep the first line under 72 characters
- Be descriptive: mention what and why

---

## Step 10 — View Commit History

```bash
git log
```

**Expected Output:**
```
commit a3f1b2c4d5e6f7890abcdef1234567890abcdef1
Author: John Doe <john.doe@cognizant.com>
Date:   Thu Jul 24 10:15:00 2025 +0530

    Initial commit: add welcome.txt
```

**Compact one-line log:**
```bash
git log --oneline
```
```
a3f1b2c Initial commit: add welcome.txt
```

**Detailed graph view:**
```bash
git log --oneline --graph --decorate
```

---

## 🧠 Core Concepts: The Three Areas of Git

```
+----------------------------------------------------------+
|                    YOUR LOCAL MACHINE                     |
|                                                           |
|  +--------------+   git add    +---------------------+   |
|  |   Working    | -----------> |   Staging Area      |   |
|  |  Directory   |              |   (Index / Cache)   |   |
|  |              | <----------- |                     |   |
|  | (Your files  | git restore  | Files ready to be   |   |
|  |  on disk)    |              | included in commit  |   |
|  +--------------+              +----------+----------+   |
|                                           | git commit    |
|                                           v               |
|                               +---------------------+     |
|                               |  Local Repository   |     |
|                               |  (.git folder)      |     |
|                               |                     |     |
|                               | Permanent snapshots |     |
|                               | (commits/history)   |     |
|                               +---------------------+     |
+-----------------------------------------------------------+
```

| Area | Location | Description |
|------|----------|-------------|
| **Working Directory** | Your project folder | Where you create and edit files |
| **Staging Area (Index)** | Inside `.git/index` | A preparation zone — you decide which changes go into the next commit |
| **Local Repository** | Inside `.git/objects` | Permanent history of all commits |

---

## 📌 Quick Reference — Basic Git Commands

| Command | Description |
|---------|-------------|
| `git --version` | Show installed Git version |
| `git config --global user.name "Name"` | Set global username |
| `git config --global user.email "email"` | Set global email |
| `git config --list` | Show all config settings |
| `git init` | Initialize a new Git repository |
| `git status` | Show current state of working directory and staging area |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changed files |
| `git commit -m "message"` | Commit staged changes with a message |
| `git log` | Show full commit history |
| `git log --oneline` | Show condensed commit history |
| `git log --oneline --graph --decorate` | Show branch graph |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes (before commit) |
| `git restore <file>` | Discard changes in working directory |
| `git restore --staged <file>` | Unstage a file |

---

## ✅ Summary of Steps Performed

```
mkdir GitDemo  -->  cd GitDemo  -->  git init
       |
       v
echo 'Hello World' > welcome.txt
       |
       v
git status          (untracked)
       |
       v
git add welcome.txt (staged)
       |
       v
git commit -m "..."  (committed to local repo)
       |
       v
git log              (view history)
```

> **Congratulations!** You have successfully set up Git, configured your identity, and completed your first commit cycle.
