# git filter-repo is the correct way to remove files from history

`git filter-branch` is deprecated and slow. `git filter-repo` is the modern replacement — faster, safer, and the officially recommended tool.

## Use case

A file containing secrets was committed to a private repo. Even though the repo was private, best practice is to scrub it from history before making the repo public.

## The command

```bash
# Remove a specific file from all commits in history
git filter-repo --path backend/.env --invert-paths --force

# Then re-add your remote (filter-repo removes it for safety)
git remote add origin git@github.com:username/repo.git

# Force push — this rewrites history
git push origin --force --all
git push origin --force --tags
```

## Install

```bash
pip install git-filter-repo
```

## Important notes

- `--force` is required if you've already pushed to the remote
- Force pushing rewrites history — coordinate with any collaborators first
- After scrubbing, rotate any credentials that were exposed regardless
- `git filter-repo` removes your remote intentionally — re-add it manually
