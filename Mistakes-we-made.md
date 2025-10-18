# Project Workflow Mistakes & Remediations

**Purpose:** document mistakes the team made during development, explain *why* they happened, and list the concrete actions taken (and owners) to make sure they don't happen again. Put this page in the wiki so everyone can refer to the new team norms.

## 1) Not using forks (sometimes used branches directly)

### Why this happened
- Some contributors are more comfortable pushing branches directly to the upstream repo (faster) and assumed they had permissions.
- Lack of a documented team convention about forks vs. branches.
- Time pressure during check-ins encouraged quick pushes instead of following the fork-and-PR flow and not reading the requirements carefully.

### Actions taken (already implemented)
- **Decision:** canonical workflow is **fork → branch on fork → PR to upstream/main**.
- **Documentation:** added Fork Workflow section to `CONTRIBUTING.md` (see "Fork workflow" below). Joshua updated the `CONTRIBUTING.md` and pushed changes.

### Preventative measures (policy + automation)
- **Policy:** Contributors must fork the repo and submit PRs from their fork. 
- **Automation:** Enable branch protection rules on `main` / `develop`:
  - Require PR review before merge.
  - Disable direct pushes to protected branches.
- **Training:** Short demo in a meeting showing fork workflow and `gh` / web UI PR creation (owner: Joshua, due 2025-08-17).

---

## 2) Not squashing commits before merge

### Why this happened
- Team members committed incrementally (WIP, quick fixes) and then merged without squashing.
- Lack of commit message convention and no enforced merge strategy.
- Some members were unfamiliar with squash workflows and that it was required.

### Actions taken 
- **Documentation:** Added a "Commit & Merge Guidelines" section to `CONTRIBUTING.md` with examples on how to squash locally.

### Preventative measures (policy + automation)
- **Policy:** PR authors should tidy up commits before requesting review; reviewers should request squashing if history is noisy.
- **Automation:** Configure repository merge settings to show "Squash and merge".
- **Guides & Cheatsheet:** Add a short command set for squashing:
  - To squash interactively before pushing:
    ```bash
    # Start interactive rebase against main
    git fetch upstream
    git rebase -i upstream/main
    # In editor, mark commits to squash (s), update commit message, then
    git push --force-with-lease origin your-branch
    ```
  - If you forgot to squash and want a clean single commit locally:
    ```bash
    git reset --soft upstream/main
    git add -A
    git commit -m "feat(widget): add todo widget (maps Canvas assignments)"
    git push --force-with-lease origin your-branch
    ```
- **Training:** One hands-on session on `git rebase -i` and `--force-with-lease` (owner: Kevin, due 2025-08-20).

---

## 3) Pull Requests not linked with issues

### Why this happened
- People created PRs for quick fixes or demos without first creating or linking to a corresponding GitHub Issue.
- The team did not enforce that every PR must map to an issue (some small changes slipped through).

### Actions taken (already implemented)
- **Decision:** Every PR must reference at least one related issue, or include an explanation in the PR body why none exists (e.g., documentation-only change).
- **Documentation:** Joshua updated PR template.
- **Communication:** Made an announcment to the team so we all know that we need to follow this convention.

## 4) Multiple issues merged in a single PR

### Why this happened

- Contributors bundled related fixes/features into one PR to save time and avoid multiple reviews.
- Some issues seemed “small enough” to combine, and there was no explicit rule against it.
- Reviewers focused on functionality rather than scope boundaries.

### Actions taken
- Discussion: Team agreed that combining multiple unrelated issues in one PR makes review and rollback difficult.

### Policy:
- Each PR must address exactly one issue (or clearly state combined context if truly dependent).
- Reviewers should reject PRs covering unrelated issues.
- Automation (optional): Future GitHub Action to warn when a PR references multiple issue numbers.

## 5) Unsquashed merge commit repeated

### Why this happened
- Even after defining squash merge conventions, a contributor accidentally merged with a full commit history due to using the “Create a merge commit” option in the GitHub UI.
- No repository-level restriction was in place to enforce “Squash and merge” only.
- Merge was done under time pressure before a deadline, and reviewers missed the detail during approval.

### Actions taken
- Follow-up discussion in stand-up to reaffirm the importance of consistent history.

### Preventative measures
- Policy: Reviewers must check the merge strategy before approving.
---
