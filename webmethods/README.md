# webmethods

My working knowledge of **IBM webMethods** (formerly Software AG): Integration Server, API Gateway and Universal Messaging. It's written as practical notes and small POCs that I can rebuild from scratch.

> **Scope:** general product knowledge and my own practice work only. This repository contains **no** employer or client code, internal URLs, hostnames, credentials, customer data or project documentation. See [Content rules](#content-rules).

## Areas

| Folder | Covers |
| --- | --- |
| [integration-server](integration-server/) | Flow and Java services, document types and mapping, REST and SOAP, JDBC adapter, file and SFTP, error handling, logging |
| [api-gateway](api-gateway/) | API publishing, policies, authentication and authorization, JWT and OAuth 2.0 |
| [universal-messaging](universal-messaging/) | Channels, queues, publish/subscribe, JMS, messaging patterns |
| [deployment](deployment/) | Deployer, environments, CI/CD for packages |
| [troubleshooting-performance](troubleshooting-performance/) | Logs, thread dumps, memory, slow services |
| [migration-modernization](migration-modernization/) | Upgrades, cloud options, webMethods-to-Camel mapping |
| [pocs](pocs/) | Hands-on POCs, one folder each |
| [docs](docs/) | Interview questions and frequent errors (indexes across all areas) |

## Content rules

| Allowed | Not allowed |
| --- | --- |
| Concepts explained in my own words | Employer or client source code, packages or exports |
| My own practice packages built on a local install | Internal URLs, hostnames, IP addresses, environment names |
| Generic, sanitised examples (`orders`, `customer-42`) | Credentials, keystores, license keys, certificates |
| Links to IBM's official documentation | Copies of IBM documentation, training material or installers |
| Errors I hit and how I fixed them, with company details removed | Customer data, tickets, architecture diagrams from work |

Before every commit, ask: *could someone tell which company or client this came from?* If yes, generalise it or keep it out.

## Conventions

- Notes: `kebab-case.md` inside the area folder, for example `integration-server/flow-services-error-handling.md`.
- POCs: `pocs/poc-NN-short-name/`, following [templates/poc-readme-template.md](templates/poc-readme-template.md).
- Diagrams: Mermaid in the Markdown file; screenshots under the POC's `screenshots/` folder, PNG under 500 KB, with nothing sensitive visible.

## Related repositories

- `camel`: the Camel side of the migration notes (module 12).
- [order-integration-hub](https://github.com/Sunil994923/engineering-portfolio/tree/main/projects/order-integration-hub): the same integration patterns implemented with Apache Camel and Kafka.

## License

[MIT](LICENSE) for my own notes and code. webMethods is a trademark of IBM; product documentation remains IBM's.
