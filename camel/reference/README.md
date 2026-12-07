# reference

Third-party code kept for study. **Not my original work.** My own examples are in the numbered module folders of this repository.

| Folder | Source | Snapshot | License |
| --- | --- | --- | --- |
| [apache-camel-examples](apache-camel-examples/) | [apache/camel-examples](https://github.com/apache/camel-examples) | commit `14d4a335962566475807fe6d8cb103f0f14d495b` (2026-10-16) | Apache License 2.0 ([LICENSE.txt](apache-camel-examples/LICENSE.txt), [NOTICE.txt](apache-camel-examples/NOTICE.txt)) |

## Rules for this folder

- Files are an unmodified copy of the upstream snapshot. Keep the upstream `LICENSE.txt` and `NOTICE.txt`.
- Don't edit files here. To experiment, copy an example into a module folder as a new POC and credit the source in its README.
- To refresh: replace the folder with a newer upstream snapshot and update the commit above.
- Upstream examples build with Maven (`mvn -f reference/apache-camel-examples/<example>/pom.xml …`); they may target a newer SNAPSHOT version of Camel than the one installed. See the upstream README.

## Useful examples for this repository's modules

| Module | Upstream examples |
| --- | --- |
| 01-fundamentals | `main-yaml`, `timer`, `basic`, `routes-configuration` |
| 02-file-integration | `bigxml-split`, `ftp` |
| 04-kafka | `kafka` |
| 05-database-jdbc | `jdbc`, `jooq` |
| 06-transformations | `transformer-demo`, `mapstruct` |
| 07-error-handling | `resume-api` |
| 10-testing-and-debugging | `main-health`, `flight-recorder`, `console` |
