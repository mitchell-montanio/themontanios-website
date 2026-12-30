### Run these:
git config core.hooksPath .githooks
git update-index --chmod=+x .githooks/pre-commit
git add .githooks/pre-commit