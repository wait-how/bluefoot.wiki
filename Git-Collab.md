## Git Collab instructions
1. Run `git checkout main && git pull` every time you start working to get updates for the main branch.
2. Check your branch with `git branch`. It should be on 'main' from step 1. DO NOT MODIFY CODE HERE!!
- If there were updates when you pulled from main and you have an out-of-date branch that you were working on, switch to that branch and run `git merge main`. You might have to resolve conflicts if there are any.
- Never work on or commit directly to the main branch. If you don't have a branch to work on, create one with
`git checkout -b your-branch-name-here`. If you're creating a branch to solve an existing issue, name it "<issue #>-define-task". For example: "3-fix-dynamic-updating".
- Branches should generally represent a feature. If the feature is finished, create another branch. For example, a branch "implement-spotify-integration" should only be used to add spotify-related features.
- If you want to switch to an existing branch, use `git checkout branch-name-here`.
2. Once you're on a separate branch, you can safely start working. Every time you reach a milestone, git add and commit.
- Use `git log --oneline` to see your previous commits. Using `git reset commit-number-here` will revert your code to that commit. Using `git reset current~1` will take you back one commit. This is useful if you broke something in your code and don't want to spam undo.
3. When you're done, use `git push origin your-branch-name-here`, then go onto GitHub to submit the pull request. Don't approve the pull request unless you're absolutely sure it should be pushed to main:
- Main should always be deployable and have relatively clean/refactored code.
- Generally, pull requests are reviewed by the group or a dedicated group member, then approved by the dedicated group member.