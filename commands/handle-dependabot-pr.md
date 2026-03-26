Handle Dependabot PR with consistent version range handling.

## Input

PR number: $ARGUMENTS

## Steps

### 1. Fetch PR details

Use `gh pr view $ARGUMENTS` to get the PR details — title, body, changed files, and CI status. Identify which dependency is being updated and what the proposed version change is.

### 2. Classify the dependency

Determine whether the dependency is a **dev** or **non-dev** dependency by checking the project's dependency configuration files (e.g., `pyproject.toml`):

- **Non-dev**: listed under `[project] dependencies` (or equivalent production deps section)
- **Dev**: listed under `[dependency-groups] dev`, `[project.optional-dependencies] dev`, or similar dev/test sections

### 3. Check CI status

Run `gh pr checks $ARGUMENTS` to see CI status.

- If all checks pass: note this and continue.
- If any checks are **failing**: investigate why. Look at the failing check logs. Determine if the failure is related to the dependency upgrade or a flaky/unrelated issue. Report your findings.

### 4. Investigate the upgrade

Check the dependency's changelog and/or release notes for breaking changes between the old and new versions.

- For **dev dependencies**: do a normal amount of investigation. Skim the changelog for obvious breaking changes.
- For **non-dev (production) dependencies**: investigate more thoroughly. The blast radius is larger. Read the changelog carefully, look for migration guides, deprecation notices, and breaking changes.

### 5. Adjust the version range

Dependabot often just widens the upper bound of an existing range. Instead, apply these rules:

**Dev dependencies — upgrade the range:**
- Drop the old lower bound and set a new tight range around the new major version.
- Example: `>=4.1.0,<7.0` becomes `>=7.0,<8.0`
- The lower bound should be set to what was the old upper bound (the new major version), and the upper bound should be the next major version above that.

**Non-dev (production) dependencies — slide the range:**
- Shift both bounds up, keeping a wider support window.
- Example: `>=4.1.0,<7.0` becomes `>=5.0,<8.0`
- The lower bound major version shifts up by one from the old lower bound, and the upper bound shifts up by one from the old upper bound.

After determining the correct new range, edit the dependency specification file (e.g., `pyproject.toml`) to use the adjusted range instead of whatever Dependabot proposed. Commit this change to the PR branch.

If the version range was changed from what Dependabot proposed, update the PR title to reflect the actual new range using `gh pr edit $ARGUMENTS --title "<new title>"`.

### 6. Commit and comment

Commit the version range fix and any other fixes (e.g., for CI failures or breaking changes) to the PR branch. Do NOT merge the PR.

Leave a short comment on the PR summarizing:
- Whether it's a dev or non-dev dependency
- Any notable changelog findings (breaking changes, deprecations)
- What version range adjustment was made and why
