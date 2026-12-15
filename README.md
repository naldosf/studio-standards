# studio-standards
Shared rules for all my apps.

Each app's CLAUDE.md points to a version tag (`v5` and so on). When a change merges to `main`, a GitHub Action tags the version on the first line of `STANDARDS.md` and publishes a release, if that tag is new. Bump the version and add a changelog line to release; existing tags are never moved.
