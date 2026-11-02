# poc-NN-short-name

> One sentence: what this POC proves.

| | |
| --- | --- |
| **Module** | NN-topic |
| **Camel version** | 4.x (tested with 4.NN.N) |
| **Components** | `timer`, `log`, … |
| **Runs on** | Camel JBang, no Docker needed / Docker for … |

## 1. Problem statement

The real-world problem in two or three sentences. Example: "A partner drops CSV order files into a folder; each line must become a JSON message on Kafka."

## 2. Architecture

```mermaid
flowchart LR
    A[Source] --> B[Camel route] --> C[Target]
```

## 3. Prerequisites

- Camel JBang (see `docs/setup-camel-jbang.md`; when copied into a POC the link is `../../docs/setup-camel-jbang.md`)
- Anything else, with the exact version tested

## 4. Installation

Only the steps specific to this POC (for example `docker compose up -d`).

## 5. Project structure

```text
poc-NN-short-name/
├── README.md
├── <name>.camel.yaml
└── application.properties
```

## 6. Source files

Explain the important lines of each file. The full files are in this folder.

## 7. Configuration

| Property | Default | Meaning |
| --- | --- | --- |
| `key` | `value` | … |

## 8. Run it

```powershell
camel run <name>.camel.yaml application.properties
```

## 9. Sample input and expected output

Paste the real output of a run, trimmed to the relevant lines.

## 10. Test it

How to prove it works: what to send, what to look for, and how to test the failure path.

## 11. Common errors and fixes

| Error | Cause | Fix |
| --- | --- | --- |

## 12. Interview questions

**Q:** …
**A:** …

## What I learned

Two or three bullets, written after the POC works.
