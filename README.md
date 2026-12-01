#!/usr/bin/env bash
# Creates your GitHub profile repository and uploads README.md.
# Needs Git and GitHub CLI (https://cli.github.com). Run "gh auth login" first.
set -euo pipefail

README="$(cd "$(dirname "$0")" && pwd)/README.md"
[ -f "$README" ] || { echo "Put README.md in the same folder as this script."; exit 1; }

USERNAME="$(gh api user --jq .login)"
REPO="$USERNAME/$USERNAME"
gh auth setup-git

if gh repo view "$REPO" >/dev/null 2>&1; then
  echo "Repository $REPO already exists. Its README.md will be updated."
  read -r -p "Continue? (y/n) " ANSWER
  [ "$ANSWER" = "y" ] || exit 0
else
  gh repo create "$REPO" --public --add-readme --description "My GitHub profile"
  sleep 3
fi

WORKDIR="$(mktemp -d)"
gh repo clone "$REPO" "$WORKDIR"
cp "$README" "$WORKDIR/README.md"
cd "$WORKDIR"
git add README.md

if git diff --cached --quiet; then
  echo "README.md is already up to date."
else
  git commit -m "Add profile README"
  git push origin HEAD
fi

echo "Done: https://github.com/$USERNAME"
