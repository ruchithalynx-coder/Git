# Project Management with Git — Lab Experiments

Student: Ruchitha  
GitHub: https://github.com/ruchithalynx-coder  
Repository: https://github.com/ruchithalynx-coder/Git  
Default branch: main

This file records the Git command reference used for the 12 laboratory experiments. Commands should be executed in a local clone and actual terminal output should be captured separately for the lab record.

## Experiment 1 — Basic Git setup and first commit
```bash
git init
echo "Hello Git" > sample.txt
git status
git add sample.txt
git commit -m "My First Commit"
git log --oneline
```

## Experiment 2 — Branching and merging
```bash
git branch feature-branch
git switch feature-branch
# make and commit a change
git switch main
git merge feature-branch
```

## Experiment 3 — Stashing changes
```bash
git stash
git switch main
git switch feature-branch
git stash apply
git stash list
```

## Experiment 4 — Clone a remote repository
```bash
git clone https://github.com/ruchithalynx-coder/Git.git
cd Git
git remote -v
```

## Experiment 5 — Fetch and rebase
```bash
git fetch origin
git switch main
git rebase origin/main
```
Push only if the branch contains commits that need to be published. Avoid force-pushing shared history without checking first.

## Experiment 6 — Merge with a custom message
```bash
git switch main
git merge --no-ff feature-branch -m "Merge feature branch"
```

## Experiment 7 — Lightweight tag
```bash
git tag v1.0
git push origin v1.0
```
A Git tag is distinct from a GitHub Release.

## Experiment 8 — Cherry-pick a range
```bash
git switch main
git cherry-pick <first-commit>^..<last-commit>
```
Replace the placeholders with real commit IDs from the source branch.

## Experiment 9 — Inspect a commit
```bash
git show <commit-id>
```

## Experiment 10 — Filter commits by author and date
```bash
git log --author="JohnDoe" --since="2023-01-01" --until="2023-12-31"
```
Use the author string actually recorded in the repository.

## Experiment 11 — Display the last five commits
```bash
git log -5
git log -5 --oneline
```

## Experiment 12 — Revert a commit
```bash
git revert <commit-id>
git log --oneline -5
```
Revert adds a new commit that reverses the selected commit; it does not erase the original commit.

## Git identity configuration
```bash
git config --global user.name "Ruchitha"
git config --global user.email "ruchithalynx@gmail.com"
git config --global --list
```

## Evidence note
The GitHub repository currently demonstrates a remote branch, a merged commit, and a published tag after these steps are completed. Local-only operations (stash, log, show, and an unpushed revert/cherry-pick) must be run locally to produce genuine Git Bash evidence. Do not treat illustrative terminal transcripts as actual execution screenshots.
