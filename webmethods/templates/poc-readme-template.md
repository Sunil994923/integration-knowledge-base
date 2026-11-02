# poc-NN-short-name

> One sentence: what this POC proves.

| | |
| --- | --- |
| **Products** | Integration Server 11.x, Designer, API Gateway … (versions tested) |
| **Package** | `PocShortName` |
| **Services** | `poc.shortname.pub:serviceName` |

## Problem statement

The real-world problem in two or three sentences, described generically.

## Architecture

```mermaid
flowchart LR
    C[Client] --> IS[Integration Server<br/>flow service] --> T[Target]
```

## Prerequisites

- Products and versions, and how they were installed locally
- Any database, SFTP server or tool needed (free/local options preferred)

## Implementation steps

1. Create package `PocShortName` in Designer.
2. …

## Configuration

| Setting | Where | Value used (placeholder) |
| --- | --- | --- |
| JDBC connection | Adapters → JDBC | `jdbc:mysql://localhost:3306/poc` |

## Run and expected result

```powershell
curl.exe -s -X POST http://localhost:5555/restv2/... -H "Content-Type: application/json" -d "@test-requests/order.json"
```

Expected response:

```json
{}
```

## Troubleshooting

| Error | Cause | Fix |
| --- | --- | --- |

## Interview questions

**Q:** …
**A:** …

## What I learned

- …
