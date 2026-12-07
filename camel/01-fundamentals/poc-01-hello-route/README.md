# poc-01-hello-route

> The smallest useful Camel route: a timer creates messages, and the route adds a header and an exchange property, builds a body and logs it.

| | |
| --- | --- |
| **Module** | 01-fundamentals |
| **Camel version** | 4.x (tested with 4.22.0, Java 21) |
| **Components** | `timer`, `log` |
| **Runs on** | Camel JBang, no Docker needed |

## 1. Problem statement

Before you build real integrations, you need to see how a message moves through a route and where data can live along the way: in the **body**, in **headers** or in **exchange properties**. This POC shows each of them in the log.

## 2. Architecture

```mermaid
flowchart LR
    T[timer:hello<br/>every 1 s, 3 times] --> H[setHeader target]
    H --> P[setProperty runNumber]
    P --> B[setBody]
    B --> L[log]
```

## 3. Prerequisites

- Java 17+ (tested with 21)
- Camel JBang (see [setup](../../docs/setup-camel-jbang.md))

## 4. Installation

Nothing to install beyond the prerequisites.

## 5. Project structure

```text
poc-01-hello-route/
├── README.md
├── hello-route.camel.yaml     the route
└── application.properties     values for the {{…}} placeholders
```

## 6. Source files

[hello-route.camel.yaml](hello-route.camel.yaml):

| Step | What it does |
| --- | --- |
| `from: timer:hello` | Consumer. Fires every `hello.period` ms, `hello.count` times. `includeMetadata: true` makes it add the `CamelTimerCounter` header |
| `setHeader target` | Headers travel with the message and are passed on to the next endpoint |
| `setProperty runNumber` | Exchange properties stay inside the exchange and are **not** sent to endpoints |
| `setBody` | Builds the body with the Simple language: `${header.x}`, `${exchangeProperty.y}` |
| `log` | Writes the result to the console |

## 7. Configuration

| Property | Default | Meaning |
| --- | --- | --- |
| `hello.period` | `1000` | Milliseconds between messages |
| `hello.count` | `3` | Number of messages before the timer stops |
| `hello.target` | `Camel` | Name used in the greeting |

## 8. Run it

```powershell
cd 01-fundamentals/poc-01-hello-route
camel run hello-route.camel.yaml application.properties
```

Press `Ctrl+C` to stop. For a repeatable run that stops by itself, add `--max-seconds=6`.

## 9. Sample input and expected output

There is no input file; the timer creates the messages. You should see these log lines (timestamps will differ):

```text
INFO … hello-route.camel.yaml:20 : body=[Hello Camel! (message 1 of 3)] target=[Camel] runNumber=[1]
INFO … hello-route.camel.yaml:20 : body=[Hello Camel! (message 2 of 3)] target=[Camel] runNumber=[2]
INFO … hello-route.camel.yaml:20 : body=[Hello Camel! (message 3 of 3)] target=[Camel] runNumber=[3]
```

## 10. Test it

1. Run it as above and check for exactly three log lines, numbered 1 to 3.
2. Override a property without editing the file by setting an environment variable. Camel maps `HELLO_TARGET` to `hello.target`:

   ```powershell
   $env:HELLO_TARGET = "Sunil"; camel run hello-route.camel.yaml application.properties; Remove-Item Env:HELLO_TARGET
   ```

   The greeting changes to `Hello Sunil!`. The same mechanism keeps secrets out of files (module 09).
3. Remove `includeMetadata: true` and run again: `runNumber` becomes empty (see below).

## 11. Common errors and fixes

| Error | Cause | Fix |
| --- | --- | --- |
| `runNumber=[]`: the counter is empty | The Camel 4 timer adds `CamelTimer*` headers only when `includeMetadata=true` | Keep `includeMetadata: true` on the timer |
| `Property with key [hello.period] not found` | Run from another folder without the properties file (Camel JBang loads `application.properties` only from the current folder) | `cd` into the POC folder, or pass the file path to `camel run` |
| YAML parse error at a line number | Indentation (tabs, or the wrong level) | YAML needs spaces; open the file in Kaoto to see the structure |

## 12. Interview questions

**Q: What is an Exchange in Camel?**
**A:** The container for one message as it passes through a route. It holds the message (body and headers), exchange properties, variables, and exception information if something failed.

**Q: What is the difference between a header and an exchange property?**
**A:** Headers are part of the message and are usually passed on to the next endpoint (for example as HTTP or Kafka headers). Exchange properties belong to the exchange and are never sent out, so they're the right place for internal routing data.

**Q: What does `{{hello.period}}` mean?**
**A:** It's a property placeholder. Camel fills in the value at startup from its property sources, such as `application.properties` or an environment variable like `HELLO_PERIOD`, which takes precedence. You can change the configuration without changing the route.

## What I learned

- Camel 4 changed a default: the timer's metadata headers are now opt-in (`includeMetadata`).
- Exchange properties are the right place for internal data that must not leak to endpoints.
