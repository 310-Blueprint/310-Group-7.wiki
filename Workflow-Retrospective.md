# Workflow Retrospective

This page documents deviations from the required GitHub workflow that occurred
early in the project, in line with the "Making mistakes" guidance in the
assignment brief. We record these openly so the marking team can take the
context into account.

## What happened

During the initial setup phase (repository creation, tech-stack scaffolding, and
Supabase backend setup) we did not yet follow the full required workflow:

- **No associated issues.** The setup work was completed without first creating
  and linking issues. This applies to the initial repository setup (PR #1,
  `repo-setup`) and the backend/tech-stack setup (PR #12, `supabase-setup`), as
  well as the earliest commits to `main` (`Initial commit`, `Update README.md`).
- **Branches on the main repository instead of forks.** The setup branches
  (`repo-setup`, `supabase-setup`) were created directly on the upstream
  repository rather than on individual member forks. Some of the very first
  commits were also pushed straight to `main` without going through a branch or
  pull request at all.

## Why it happened

These changes were made while the team was still standing up the project and
learning the required workflow. The priority at that point was getting a working
repository and a running tech stack in place, and the issue-linked, fork-based
process was not yet established across the team.

## What we changed

From this point forward, all work follows the required workflow:

- Every change begins with an **open, team-approved issue** with appropriate
  labels.
- Each member **forks the upstream repository** and creates feature branches on
  their **own fork**, branching from `main`.
- All changes are submitted as **pull requests from the fork to upstream `main`**,
  reference their associated issue (e.g. "closes #123"), and are **reviewed and
  approved by another team member** before merging.
- Commits are squashed and conflicts resolved prior to merge.

The setup work described above is treated as a one-off learning phase. With the
repository and backend now in place, the team continues with implementation of
the actual application features under the correct workflow.

## Additional notes

After adopting the workflow above, the team identified that some pull requests
were merged using regular merge commits instead of the required **Squash and
merge** option. This was an oversight while the team was becoming familiar with
GitHub’s merge controls. The team has clarified that future pull requests must
be squash-merged after approval so that each contribution appears as a single,
clean commit on `main`.

Although **Snyk was required from the beginning of the project**, it was not
configured during the initial repository setup and has only recently been added.
This was another setup oversight identified by the team. Snyk is now enabled to
monitor dependencies for known security vulnerabilities and may create pull
requests for recommended fixes. Any Snyk-generated pull requests will still be
reviewed, tested, and approved before merging.

While working on the application card component, the markdown file summarizing the changes made was not created before submitting the PR, as required by the team's workflow. This means the change is only documented through the commit history and PR description rather than the dedicated summary file. Going forward, a change-summary markdown file will be created for every issue before its PR is submitted, in line with the existing team workflow.