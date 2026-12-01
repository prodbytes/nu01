# Release

## Versions

`X.Y.Z`, from [scripts/version.sh](../scripts/version.sh): X and Y from
`version.X.txt` and `version.Y.txt` (now `0` and `1`), Z the UTC time,
`YYYYMMDDHHMM`. A tag carrying `X.Y.Z` keeps its Z, and its X.Y must match
the files. The build writes `version.json`: version, commit and stage.

## Tags

- `bash scripts/release-rc.sh` tags `X.Y.Z-RC` and pushes it: Deploy RC
  publishes it to https://rc.nu01.com, and Release makes a prerelease
  `nu01-X.Y.Z-RC` with the built site as `nu01-<tag>-site.zip`.
- `bash scripts/release-ga.sh` tags `X.Y.Z-GA` and pushes it: Deploy
  publishes it to https://nu01.com, and Release makes the latest release.
- Both run [scripts/tag-release.sh](../scripts/tag-release.sh), which
  refuses uncommitted changes, unpushed commits and existing tags.
  `DRY_RUN=1` only prints the tag.

## GA

GA is refused unless the commit is on `main`. It needs no RC: the rule that
a GA be a commit live on https://rc.nu01.com was dropped on 2026-12-01,
after the RC stack `nu01-rc-web` was deleted (2026-11-30). The user checks
the site locally and says when to cut GA. `release-rc.sh` still works, but
its Deploy RC run recreates `nu01-rc-web`.

## Pull requests

The Release workflow builds both stages on every pull request and fails if
a page has an unresolved placeholder.
