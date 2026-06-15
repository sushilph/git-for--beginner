# Git Workflow Explained

Git follows a simple workflow:

```text
Working Directory
       ↓
    git add
       ↓
 Staging Area
       ↓
  git commit
       ↓
 Git History
```

## Step 1: Modify Files

You edit your code.

Example:

```python
print("Hello World")
```

## Step 2: Stage Changes

```bash
git add .
```

This tells Git:

"Prepare these changes for the next commit."

## Step 3: Commit Changes

```bash
git commit -m "Added hello world program"
```

A commit is a save point.

## Step 4: Push Changes

```bash
git push origin main
```

Your changes are uploaded to GitHub.

## Memory Trick

Edit → Add → Commit → Push
