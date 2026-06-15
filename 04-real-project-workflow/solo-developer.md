
# Solo Developer Workflow

1. Pull latest code

```bash
git pull

## Create feature branch
git switch -c feature-name

## Write code And Commit
git commit -m "Implemented feature"

## Push
git push origin feature-name

## Merge into main  And Delete old branch





---

## 04-real-project-workflow/team-workflow.md

```markdown
# Team Workflow

Developer A
      ↓
Feature Branch

Developer B
      ↓
Feature Branch

Developer C
      ↓
Feature Branch

All Changes
      ↓
Pull Request
      ↓
Review
      ↓
Merge into Main

Benefits:

- Safe collaboration
- Cleaner history
- Easier debugging
