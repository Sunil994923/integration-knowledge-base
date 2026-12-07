# 02 · File integration

Folder-based integrations: one of the most common enterprise integration styles.

## Topics

- `file` component: polling, `include`/`exclude`, `move` and `moveFailed`
- Reading CSV line by line with `split` and streaming
- Idempotent file reads (never process the same file twice)
- Writing output files with dynamic names

## POCs

| POC | What it shows | Status |
| --- | --- | --- |
| poc-01-csv-to-json | CSV file in, one JSON file per line out | Planned |
| poc-02-archive-and-error-folders | Success/error folders and idempotency | Planned |

New POCs follow [the POC template](../templates/poc-readme-template.md).
