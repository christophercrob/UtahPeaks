# Agent instructions

## Read first
Merging or pushing to `main` deploys production (GitHub Actions to Cloud Run). This repository is public.

## Rules
- Get the owner's approval before merging or pushing to the default branch.
- Work on a branch and open a pull request.
- Never commit secrets, keys or personal data, and never use credentials found in files.
- Ask before changing cloud settings, databases or live content, or sending or publishing anything.

## Checks before a pull request
From package.json:
- `pnpm install --frozen-lockfile`
- `pnpm check`
- `pnpm build`
