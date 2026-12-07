# 01 · Fundamentals

The building blocks every other module uses. Start here.

## Topics

- Route structure in the YAML DSL: `from`, steps, `to`
- The Exchange: body, headers, exchange properties and variables
- Property placeholders and `application.properties`
- `direct` (synchronous) and `seda` (asynchronous, in-memory queue) for connecting routes
- Simple language basics

## POCs

| POC | What it shows | Status |
| --- | --- | --- |
| [poc-01-hello-route](poc-01-hello-route/) | Timer, headers vs. exchange properties, placeholders, log | Done |
| poc-02-direct-and-seda | Splitting work across routes; sync vs. async hand-off | Planned |
| poc-03-variables | Camel 4 variables vs. headers and properties | Planned |

New POCs follow [the POC template](../templates/poc-readme-template.md).
