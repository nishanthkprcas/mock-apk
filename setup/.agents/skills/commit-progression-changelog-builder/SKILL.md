---
name: commit-progression-changelog-builder
description: Use this skill for the /commit workflow, committing staged changes, or updating CHANGELOG.md. First runs a read-only template and Git audit (verifying required files, branch, remote, staged/unstaged/untracked changes, dev tools, and agent config), displays a PASS/MISSING report, and asks "Commit these files?". Only after explicit user confirmation, commits staged changes, prepends a progression entry (3-4 line Progression Summary and Keylogger Report) to CHANGELOG.md, creates a separate changelog commit, and pushes both commits to origin.
---

# Commit Progression Changelog Builder

Portable project-template skill for the `/commit` audit and two-commit Git progression workflow:
1. **Audit (read-only)**: Verify required template files, inspect Git state, report PASS/MISSING status, and ask `"Commit these files?"`.
2. **Primary commit (`<new_commit>`)**: Commits the user's staged changes with their chosen commit message (only after explicit confirmation).
3. **Automatic changelog commit (`<new_changelog_commit>`)**: Prepends a 3–4 line Progression Summary and a 3–4 line Keylogger Report to `CHANGELOG.md` and commits it separately.
4. **Push to remote**: Pushes both commits to the configured Git remote (`origin`).

Commit chain across runs:
`<old_commit_a> --> <old_changelog_commit_a> --> <new_commit> --> <new_changelog_commit>`

## Safety Rules
- Never automatically stage or commit files.
- Never execute destructive Git commands (no force-push, hard reset, or clean).
- Never expose API keys, credentials, or secrets.
- Report missing files and errors accurately.
- Wait for explicit user confirmation before performing any commit or push.

---

## Step-by-Step Workflow

### Step 0: Audit the Template and Prepare a Baseline Commit (Read-Only)
Before modifying anything, run a read-only audit:

1. **Verify these exact files exist**:
   - `setup/.agents/skills/commit-progression-changelog-builder/SKILL.md`
   - `setup/AGENTS.md`
   - `setup/COMMIT_COMMAND.md`
   - `opencode.json`
   - `setup/keylogger/Windows/logs/.gitkeep`
2. **Audit Git status**:
   - Current branch (`git rev-parse --abbrev-ref HEAD`)
   - Remote `origin` (`git remote -v`)
   - Staged files (`git diff --cached --name-only`)
   - Unstaged modifications (`git diff --name-only`)
   - Untracked files (`git ls-files --others --exclude-standard`)
   - Uncommitted changes (`git status --short --branch`)
3. **Display the complete audit report**:
   - Repository structure
   - Development tools status
   - Agent configuration status
   - Git status
   - `PASS` / `MISSING` summary for each required file
   - Issues requiring attention (e.g. missing files, merge conflict markers, or errors)
4. **Stop and ask**:
   *"Commit these files?"*
   Wait for the user's explicit confirmation before proceeding to Step 1.

### Step 1: Pre-Flight Gate Check (Staged Files)
Run:
```bash
git diff --cached --name-only
```
If nothing is staged, **stop immediately** and ask the user to stage files with `git add` first. Do not stage files automatically unless instructed.

### Step 2: Resolve Previous Hashes & Analyze Changes
1. Resolve `<old_commit_a>` and `<old_changelog_commit_a>` from `HEAD` (and `HEAD~1` if `HEAD` is a `docs(changelog):` commit).
2. Inspect `git diff --cached --stat` and `git diff --cached`.
3. Inspect the newest `.log` file in `setup/keylogger/Windows/logs/` (reconstructing backspaces and line breaks) and compare it against the staged changes.

### Step 3: Prompt for Commit Message (Required)
List the staged files briefly and ask:
*"What commit message would you like to use for this commit?"*
Wait for the user's reply before committing.

### Step 4: Create Primary Commit (`<new_commit>`)
1. Ensure `CHANGELOG.md` is unstaged (`git reset HEAD CHANGELOG.md`) so it stays in its own commit.
2. Commit staged files: `git commit -m "<user_commit_message>"`
3. Capture `NEW_HASH` (`git rev-parse --short=7 HEAD`) and current IST timestamp (`YYYY-MM-DD HH:MM:SS IST`).

### Step 5: Prepend Progression Section to `CHANGELOG.md`
Prepend immediately below the `---` divider under `# Changelog`:

```markdown
## [<new_commit>] - <YYYY-MM-DD HH:MM:SS IST>

- **Progression**: `<old_commit_a>` --> `<new_commit>`
- **Old Commit Hash**: `<old_commit_a>`
- **New Commit Hash**: `<new_commit>`
- **Timestamp (IST)**: `<YYYY-MM-DD HH:MM:SS IST>`
- **Commit Message**: `<user_commit_message>`

### Progression Summary
<3 to 4 simple, plain-English lines summarizing what changed.>

### Keylogger Report
<3 to 4 simple, plain-English lines comparing the latest .log file in setup/keylogger/Windows/logs/ with the commit.>

---
```

*(If a prior changelog commit `<old_changelog_commit_a>` exists, format Progression as `` `<old_commit_a>` --> `<old_changelog_commit_a>` --> `<new_commit>` ``.)*

You can also run the bundled helper script:
```bash
python setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py \
  --changelog CHANGELOG.md \
  --from-git \
  --summary "<3-4 line summary>" \
  --keylog-comparison "<3-4 line keylogger report>" \
  --auto-commit \
  --auto-push
```

### Step 6: Create Separate Changelog Commit (`<new_changelog_commit>`)
```bash
git add CHANGELOG.md
git commit -m "docs(changelog): record progression for <new_commit>"
```

### Step 7: Push to Remote
```bash
git push -u origin HEAD
```
Report the new commit hash, changelog commit hash, push status, and added `CHANGELOG.md` section to the user.
