# SWTOR-Heroics maintenance mandate

Keep this project synchronized with https://github.com/pug01-gamedev/SWTOR-Heroics.git
on every maintenance task. GitHub Pages serves the root of `main` at
https://pug01-gamedev.github.io/SWTOR-Heroics/.

## Guide and sources

- Edit `index.html` at the repository root. Keep it usable offline as
  a single file with inline styles and scripts. External references are optional.
- Read [the resource history](docs/Resources%20History%20for%20SWTOR%20Heroics%20Guide.md)
  before changing the guide. It records the requirements, mission data and sources.
  Review sections 25–27 for evidence and outstanding questions. Preserve verified
  classifications and weekly counts unless better evidence supports a correction.
  Document changes and their sources together, and label unverified claims.
- For guide changes, test offline at desktop and mobile widths. Check mission
  totals, weekly calculations, all faction filters, both shared areas, route
  toggles and the Weekly Routes link. Use sections 29–30 for the full acceptance checks.

## Before editing

1. Check `git status --short --branch` and verify both `git remote get-url origin`
   and `git remote get-url --push origin` point to the repository above.
2. Run `git fetch origin`. If it fails, report that freshness is unverified.
   Preserve local edits, staged changes and untracked files.
3. On clean `main`, if `origin/main` exists, run `git merge --ff-only origin/main`.
   If the remote is empty, keep the initial local history. On a work branch,
   compare against `origin/main` and preserve the branch. If histories diverge,
   report both sides and agree on integration before rewriting anything.

## Account and publication

- Use `pug01-gamedev` for project commits and authenticated writes. Check
  `git var GIT_AUTHOR_IDENT` and `git var GIT_COMMITTER_IDENT`. Use the account's
  GitHub noreply address. Keep Git identity and credential settings local to this checkout.
- For HTTPS, verify `git config --get-urlmatch credential.username https://github.com/pug01-gamedev/SWTOR-Heroics.git`
  returns `pug01-gamedev` and `git credential-manager github list` includes it.
  If missing, have the owner sign in with
  `git credential-manager github login --username pug01-gamedev --device`.
- GitHub CLI has a separate login. Before a CLI write, verify `gh api user --jq .login`
  returns `pug01-gamedev` and explicitly target `pug01-gamedev/SWTOR-Heroics`.
  Never switch another project's default account or store tokens in this repository.

## Finish each update

1. Check changed content and run applicable tests. For HTML changes, open the
   page and test affected interactions. Record anything that could not be tested.
2. Review the diff, stage only intended files, run `git diff --cached --check`
   and inspect `git diff --cached`. This repository is public. Exclude private
   information, credentials and unrelated files. Commit completed changes locally.
3. When publication is authorized, fetch again and check for incoming commits.
   Push the intended branch explicitly. For the first publication of `main`,
   use `git push -u origin main`. Never force-push or discard local work.
4. Verify the published branch tip with `git ls-remote origin refs/heads/main`
   or the corresponding work branch. Report the branch, commit, checks,
   publication status and any remaining local or incoming changes.
