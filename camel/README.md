# camel

Practical **Apache Camel 4** examples that run on a laptop with **Camel JBang** and **Kaoto**: no Kubernetes, no Maven project, no cloud account.

Every POC is a small YAML route you can run with a single `camel run` command, with sample input, the exact expected output and the errors I hit along the way.

## Quick start

```powershell
camel --version                          # Camel JBang installed? (see docs/setup-camel-jbang.md)
cd 01-fundamentals/poc-01-hello-route
camel run hello-route.camel.yaml application.properties
```

## Learning path

| Module | Topics | Status |
| --- | --- | --- |
| [01-fundamentals](01-fundamentals/) | Routes, YAML DSL, Exchange: body, headers, properties, variables · `direct` and `seda` | 1 POC |
| [02-file-integration](02-file-integration/) | File polling, moving/archiving, CSV, idempotent reads | Planned |
| [03-rest-and-http](03-rest-and-http/) | REST DSL, OpenAPI, calling HTTP APIs | Planned |
| [04-kafka](04-kafka/) | Producer/consumer, keys, partitions, manual commit | Planned |
| [05-database-jdbc](05-database-jdbc/) | MySQL with `sql` and `jdbc` components, batch inserts | Planned |
| [06-transformations](06-transformations/) | JSON ⇄ XML, Jackson, JSONPath/XPath, Velocity templates | Planned |
| [07-error-handling](07-error-handling/) | `onException`, retries and redelivery, dead letter channel | Planned |
| [08-email](08-email/) | Sending and reading mail against a local test mail server | Planned |
| [09-security](09-security/) | Basic auth, API keys, JWT, TLS, secrets from environment variables | Planned |
| [10-testing-and-debugging](10-testing-and-debugging/) | Logging, tracing, `camel debug`, route tests | Planned |
| [11-real-world-scenarios](11-real-world-scenarios/) | End-to-end integrations combining several modules | Planned |
| [12-webmethods-migration](12-webmethods-migration/) | Mapping webMethods concepts to Camel | Planned |

## Repository layout

```text
camel/
├── README.md                    you are here
├── docs/                        setup, troubleshooting, interview questions (shared by all POCs)
├── templates/                   README template every POC follows
├── reference/                   third-party code for study (apache/camel-examples snapshot), not my work
├── 01-fundamentals/
│   ├── README.md                module overview + list of POCs
│   └── poc-01-hello-route/
│       ├── README.md            problem, run steps, expected output, errors, interview Q&A
│       ├── hello-route.camel.yaml
│       └── application.properties
└── 02-… to 12-…                 same pattern
```

## Reference examples

[reference/](reference/) holds an unmodified snapshot of the official [apache/camel-examples](https://github.com/apache/camel-examples) (Apache License 2.0), with a table mapping upstream examples to the modules here. It is study material, not my work, and is excluded from this repository's language statistics.

## Conventions

- One module per topic (`NN-topic`), one folder per POC (`poc-NN-short-name`).
- Routes are named `<name>.camel.yaml`; settings go in `application.properties`, never hard-coded in the route.
- Optional per POC, only when needed: `sample-data/`, `expected-output/`, `docker-compose.yml` (for Kafka/MySQL/mail), `.env.example`, `screenshots/`.
- Every POC README follows [templates/poc-readme-template.md](templates/poc-readme-template.md).
- Free, local tools first. If a POC needs a paid cloud service, the README names a local alternative.

## Related repositories

- [order-integration-hub](https://github.com/Sunil994923/engineering-portfolio/tree/main/projects/order-integration-hub): Camel inside a Spring Boot service with Kafka, idempotent consumer, wire tap and dead-letter topic.
- `webmethods`: the webMethods side of [12-webmethods-migration](12-webmethods-migration/).

## License

[MIT](LICENSE) for my own work (everything outside `reference/`). `reference/apache-camel-examples/` is © The Apache Software Foundation under the Apache License 2.0; see its `LICENSE.txt` and `NOTICE.txt`. Apache Camel is a trademark of the Apache Software Foundation.
