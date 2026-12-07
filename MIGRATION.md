# Migration record: integration-knowledge-base

Created on 2026-12-07 by consolidating 25 GitHub repositories into 7. After review, the owner deleted the old GitHub repositories the same day; full mirror backups of all of them are in `C:\Sunil\my_github-consolidation\backup\mirrors\`. The old local folders in `C:\Sunil\my_github` were not modified.

## Where everything came from

| Old repository | New folder |
|---|---|
| `github.com/Sunil994923/camel` | [`camel/`](camel/) |
| `github.com/Sunil994923/webmethods` | [`webmethods/`](webmethods/) |

## How it was migrated

1. Full mirror backup of every source (`git clone --mirror`) in `C:\Sunil\my_github-consolidation\backup\mirrors\`.
2. Each source's default branch was rewritten with `git filter-repo --to-subdirectory-filter <folder>` (tags prefixed with the source name) and merged with `--allow-unrelated-histories`. Every commit keeps its original author, date and message.
3. Nothing inside an imported folder was edited during the import. New files were added only at the root (README, this file, CI workflows, history exports). One later commit changed links only (see *Changes after import*).

## Verification

Each source file is compared by git blob id (identical id = byte-identical content) and file mode; each source commit by author, date and subject. Files are compared as they were right after the import (commit `075a4d6^`), before the link fix.

| Source | Subfolder | Files at source | Identical in target | Missing / changed | Commits at source | Found in target |
|---|---|---|---|---|---|---|
| camel | `camel/` at `075a4d6^` | 799 | 799 | 0 | 4 | 4 |
| webmethods | `webmethods/` at `075a4d6^` | 16 | 16 | 0 | 1 | 1 |

**Result: PASS**

## Changes after import

Commit `075a4d6` (*docs: point links at the consolidated repositories*) rewrote links to the deleted repositories so they point at their new folders: URLs and CI badges, clone commands with the `cd`/`cp` lines after them, and repository paths that depend on the repository root (Jenkins Script Path, PDF generator base URLs, Action `uses:` path). No other content changed. Files touched (2):

- `camel/README.md`
- `webmethods/README.md`

## Notes

- The two identical `docs-check` workflows were merged into one root workflow covering both folders (Camel reference snapshot excluded, as before).
- docs-check skips links to this account's own repositories: they are private, so an anonymous link check gets 404. Those links were verified against the checked-out repositories instead.

## After your review

- [x] Links and CI badges point at the consolidated repositories (link-fix commit, see *Changes after import*).
- [x] Old GitHub repositories deleted (2026-12-07).
- [ ] Remove or archive the old local folders in `C:\Sunil\my_github`.
