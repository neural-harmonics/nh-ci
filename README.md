# Neural Harmonics CI

Reusable native jobs for approved repositories. Authorize only these two
workflow files at `refs/heads/main` in the runner group. Both workflows
restrict callers to approved repository IDs. Pull requests must
target `main`, originate in the same repository and have an organization
member as the author. Forks cannot schedule native builds. The pinned build
requires a manual dispatch on `main` in the designated repository and uses
the `source-read` environment. Review changes to the
caller’s local build action as executable code. Hosted jobs handle publication.
