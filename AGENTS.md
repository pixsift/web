# Pixsift contributor instructions

Read CONTRIBUTING.md before editing. Start normal work from origin/dev on a short-lived branch. Target dev explicitly. Never push directly to main or dev. Only a human maintainer opens the dev to main release PR. Do not automate release creation or merge.

Use hotfix/* from main only for an urgent released defect. Target main by PR, then carry the fix to dev using a fix/* branch and PR. Keep changes focused. Follow the repository quality checks, add regression coverage, and report actual commands, outcomes and skipped checks. Do not weaken CI to pass a change.
