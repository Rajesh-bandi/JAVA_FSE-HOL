# Git Hands-On Lab 2 — Implementing .gitignore

## 🎯 Objective
Learn how to use a `.gitignore` file to prevent unwanted files (logs, compiled binaries, IDE metadata, build artifacts) from being tracked by Git.

---

## 📋 Prerequisites
- Completed HOL1 (Git installed, `GitDemo` repository initialized, `welcome.txt` committed)
- Git Bash open inside the `GitDemo/` project directory

---

## Step 1 — Create Unwanted Files

Simulate real-world files that should NOT be committed (log files, a logs folder):

```bash
touch app.log debug.log
mkdir logs
touch logs/server.log logs/error.log
```

Verify creation:
```bash
ls -la
```
```
-rw-r--r-- 1 User 0 Jul 24 app.log
-rw-r--r-- 1 User 0 Jul 24 debug.log
drwxr-xr-x 1 User 0 Jul 24 logs/
-rw-r--r-- 1 User 0 Jul 24 welcome.txt
```

---

## Step 2 — Check Git Status (Before .gitignore)

```bash
git status
```

**Output — all files show as untracked:**
```
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.log
        debug.log
        logs/

nothing added to commit but untracked files present
```

> **Problem:** If you run `git add .` right now, all log files get committed — polluting the repository with runtime artifacts.

---

## Step 3 — Create the .gitignore File

Create a `.gitignore` file in the root of your project:

```bash
touch .gitignore
```

Open and edit it (using Notepad++ or any editor):
```bash
notepad++ .gitignore
# or using echo to write directly:
echo "*.log" >> .gitignore
echo "logs/" >> .gitignore
```

**.gitignore contents:**
```gitignore
# Ignore all .log files anywhere in the project
*.log

# Ignore the logs directory and all its contents
logs/
```

---

## Step 4 — Check Git Status (After .gitignore)

```bash
git status
```

**Output — log files are now invisible to Git:**
```
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore

nothing added to commit but untracked files present
```

**What changed?**
- `app.log`, `debug.log`, and the `logs/` folder are **no longer listed**
- Only `.gitignore` itself is shown as untracked — because we want to track it

---

## Step 5 — Stage and Commit .gitignore

The `.gitignore` file itself MUST be committed so the rules are shared with your team:

```bash
git add .gitignore
git commit -m "Add .gitignore to exclude log files and logs directory"
```

**Expected Output:**
```
[master b4c2d3e] Add .gitignore to exclude log files and logs directory
 1 file changed, 5 insertions(+)
 create mode 100644 .gitignore
```

Verify the commit history:
```bash
git log --oneline
```
```
b4c2d3e Add .gitignore to exclude log files and logs directory
a3f1b2c Initial commit: add welcome.txt
```

---

## Step 6 — Verify Files Are Truly Ignored

Run a check to confirm ignored files:
```bash
git check-ignore -v app.log
git check-ignore -v logs/server.log
```

**Output:**
```
.gitignore:1:*.log      app.log
.gitignore:1:*.log      logs/server.log
```

This shows which rule in which line of `.gitignore` is responsible for ignoring each file.

---

## Step 7 — Force-Add an Ignored File (Override)

If you need to track a file that matches a `.gitignore` pattern, use `-f`:
```bash
git add -f app.log
```

> Use this sparingly! It bypasses `.gitignore` intentionally.

---

## 📋 Common .gitignore Patterns

### Pattern Syntax Reference

| Pattern | What It Ignores |
|---------|-----------------|
| `*.log` | All `.log` files in any directory |
| `*.class` | All Java compiled class files |
| `target/` | Maven/Gradle build output directory |
| `.idea/` | IntelliJ IDEA project metadata |
| `*.iml` | IntelliJ module files |
| `node_modules/` | Node.js dependencies |
| `.env` | Environment variable files (secrets!) |
| `*.jar` | Java archive files |
| `*.war` | Java web application archives |
| `*.ear` | Java enterprise archives |
| `.classpath` | Eclipse classpath file |
| `.project` | Eclipse project file |
| `.settings/` | Eclipse settings folder |
| `*.DS_Store` | macOS filesystem metadata |
| `Thumbs.db` | Windows image cache |
| `*.swp` | Vim swap files |
| `*.bak` | Backup files |
| `!important.log` | Exception: do NOT ignore this specific file |
| `logs/**/*.log` | All `.log` files inside `logs/` and subdirectories |
| `/config.properties` | Only `config.properties` in the root (not subdirs) |

---

## 📄 Full Example: .gitignore for a Java Maven Project

```gitignore
# ==============================================
# Java Maven Project .gitignore
# ==============================================

# Compiled class files
*.class

# Log files
*.log
logs/

# BlueJ files
*.ctxt

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files (archives)
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# Virtual machine crash logs
hs_err_pid*

# ==============================================
# Maven build output
# ==============================================
target/
pom.xml.tag
pom.xml.releaseBackup
pom.xml.versionsBackup
pom.xml.next
release.properties

# ==============================================
# IDE — IntelliJ IDEA
# ==============================================
.idea/
*.iws
*.iml
*.ipr
out/

# ==============================================
# IDE — Eclipse
# ==============================================
.classpath
.project
.settings/
bin/

# ==============================================
# IDE — VS Code
# ==============================================
.vscode/
*.code-workspace

# ==============================================
# OS-generated files
# ==============================================
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db

# ==============================================
# Environment / secrets
# ==============================================
.env
.env.local
application-local.properties
secrets.properties
```

---

## 🔑 Key Rules of .gitignore

1. **Patterns are case-sensitive** on Linux/macOS, case-insensitive on Windows
2. **`/` at the end** means "this is a directory" (`logs/`)
3. **`/` at the start** means "only the root level" (`/config.properties`)
4. **`!` at the start** negates (un-ignores) a pattern (`!important.log`)
5. **`**`** matches any number of directories (`logs/**/*.log`)
6. **Already-tracked files** are NOT ignored by `.gitignore` — you must first run:
   ```bash
   git rm --cached <filename>
   ```
   then re-commit for the ignore rule to take effect.

---

## ✅ Summary of Steps Performed

```
touch app.log debug.log
mkdir logs && touch logs/server.log
      |
      v
git status        (all shown as untracked — problem!)
      |
      v
Create .gitignore with:
  *.log
  logs/
      |
      v
git status        (log files now hidden from Git)
      |
      v
git add .gitignore
git commit -m "Add .gitignore..."
```

> **Best Practice:** Always create a `.gitignore` as the **very first commit** in any new project. GitHub and GitLab can auto-generate one based on your project type.
