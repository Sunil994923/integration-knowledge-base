# integration-knowledge-base

General, employer-neutral knowledge of the two integration platforms I work with: **Apache Camel** and **IBM webMethods**. Practical notes and small POCs I can rebuild from scratch.

> **Consolidated repository.** Both folders were separate GitHub repositories until December 2026. Full commit history was kept; see [MIGRATION.md](MIGRATION.md).

| Folder | What it is | Was repo |
|---|---|---|
| [camel](camel/) | Apache Camel 4 POCs that run locally with Camel JBang and Kaoto (YAML DSL, Kafka, REST, JDBC, error handling), 12 modules, plus an `apache/camel-examples` snapshot for study | `camel` |
| [webmethods](webmethods/) | webMethods Integration Server, API Gateway and Universal Messaging notes and POCs | `webmethods` |

## How they connect

Module [camel/12-webmethods-migration](camel/12-webmethods-migration/) maps webMethods concepts to Camel; [webmethods/migration-modernization](webmethods/migration-modernization/) is the other side of the same comparison.

## Content rule

**General product knowledge only.** No employer or client code, internal URLs, hostnames, credentials, customer data or project documents. Company- and client-specific notes belong in the separate, always-private `work-notes` repository. Before every commit: *could someone tell which company or client this came from?*

## Working in this repository

- **CI:** [.github/workflows/docs-check.yml](.github/workflows/docs-check.yml) runs Markdown lint and link checks for both folders (the Camel reference snapshot is excluded), on change and monthly.
- Licences: MIT for my own work; `camel/reference/apache-camel-examples/` is © The Apache Software Foundation (Apache-2.0).

## Related repositories

- `engineering-portfolio`: `projects/order-integration-hub` uses the same patterns inside a Spring Boot service.
