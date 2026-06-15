
# Main vs Branch

This is where many beginners get confused.

## Main Branch

Main is the official version of your project.

```text
main
```

Characteristics:

* Stable
* Production-ready
* Shared with everyone

## Feature Branch

A branch is your workspace.

Example:

```text
main
 │
 └── login-feature
```

You can safely make changes without affecting main.

## Professional Workflow

```text
main
   ↓
create branch
   ↓
write code
   ↓
test code
   ↓
merge
   ↓
main
```

## Golden Rule

Never experiment directly on main.
