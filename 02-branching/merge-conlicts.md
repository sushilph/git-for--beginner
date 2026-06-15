# Merge Conflicts

A merge conflict happens when two branches modify the same part of a file.

Example:

Developer A:

```python
name = "John"
```

Developer B:

```python
name = "Alice"
```

Git doesn't know which version to keep.

## How to Resolve

1. Open conflicted file
2. Review both changes
3. Keep correct code
4. Save file
5. Commit resolved version

## Prevention

Always:

```bash
git pull
```

before starting new work.
