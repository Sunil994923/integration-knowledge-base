# Migration record: integration-knowledge-base

Created on 2026-12-07 by consolidating 25 GitHub repositories into 7. The original repositories and local folders were **not modified**; they stay until the owner has reviewed this repository.

## Where everything came from

| Old repository | New folder |
|---|---|
| `github.com/Sunil994923/camel` | [`camel/`](camel/) |
| `github.com/Sunil994923/webmethods` | [`webmethods/`](webmethods/) |

## How it was migrated

1. Full mirror backup of every source (`git clone --mirror`) in `C:\Sunil\my_github-consolidation\backup\mirrors\`.
2. Each source's default branch was rewritten with `git filter-repo --to-subdirectory-filter <folder>` (tags prefixed with the source name) and merged with `--allow-unrelated-histories`. Every commit keeps its original author, date and message.
3. Nothing inside an imported folder was edited. New files were added only at the root (README, this file, CI workflows, history exports).

## Verification

Each source file is compared by git blob id (identical id = byte-identical content) and file mode; each source commit by author, date and subject.

| Source | Subfolder | Files at source | Identical in target | Missing / changed | Commits at source | Found in target |
|---|---|---|---|---|---|---|
| camel | `camel/` | 799 | 799 | 0 | 4 | 4 |
| webmethods | `webmethods/` | 16 | 16 | 0 | 1 | 1 |

**Result: PASS**

## Notes

- The two identical `docs-check` workflows were merged into one root workflow covering both folders (Camel reference snapshot excluded, as before).

## After your review

- [ ] Delete (or archive) the old repositories and local folders listed above.
