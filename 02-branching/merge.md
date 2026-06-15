# Git Merge

Merging combines changes from one branch into another.

Example:

```text
main
 │
 └── login-feature
```

After completing development:

```bash
git switch main
git merge login-feature
```

Result:

```text
main
  ↑
contains login-feature changes
```

## Why Merge?

* Combine completed work
* Keep project history organized
* Integrate new features
