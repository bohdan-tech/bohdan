# Workspace Git migration — 1-minute SOP

## Goal
Move full OpenClaw workspace to another laptop with minimum friction.

## Step 1 — Create empty repo (GitHub)
- New repository: `openclaw-workspace` (private)
- Do **not** initialize with README/gitignore/license

## Step 2 — Push current workspace (current laptop)
```bash
cd /Users/bohdan_lysyk/.openclaw/workspace

git init

git add .
git commit -m "Initial workspace snapshot"

git branch -M main
git remote add origin <REPO_URL>
git push -u origin main
```

## Step 3 — Pull on second laptop
```bash
mkdir -p /Users/bohdan_lysyk/.openclaw
cd /Users/bohdan_lysyk/.openclaw

git clone <REPO_URL> workspace
```

## Security note
Before pushing, rotate/remove secrets if any were ever pasted in files.

## Quick check after clone
```bash
cd /Users/bohdan_lysyk/.openclaw/workspace
ls
```
Expect: `artifacts/`, `kanban/`, `memory/`, core markdown files.

## Next decision needed
Confirm repo URL and whether to include full history vs only latest snapshot.