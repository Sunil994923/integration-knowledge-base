# Learning Roadmap: integration-knowledge-base

This guide tells you **exactly what to open, in what order, and what to do with it** so you can learn this repository from zero and explain it confidently in an interview.

> **Be clear about what's here today.** This repository is mostly a **planned structure**. Only **one** Camel POC is built (`camel/01-fundamentals/poc-01-hello-route`). The other 11 Camel modules and all the webMethods folders are short outline READMEs that list topics and "Planned" POCs.
>
> So this roadmap works differently from the others: **you learn by building the planned POCs yourself**, in the right order. Every POC you finish becomes real content in the repo, and a real interview story.

Each stage has: **Before you start** (prerequisites), **Open these files, in this order**, **What to understand**, **Hands-on tasks** (usually: *build the planned POC*), and a **Milestone** checklist.

Estimated total time: 8–10 weeks at 1–2 hours a day.

---

## 0. The big picture (read this first)

**Integration** means making separate systems exchange data reliably: an online shop sends orders to a warehouse, a CRM sends customers to billing, a file arrives by SFTP and must reach a database. You work with two products that do this:

| | **Apache Camel** | **IBM webMethods** |
|---|---|---|
| What | Open-source Java **framework** (a library inside your app) | Commercial **platform** (servers you install and configure) |
| You build with | Routes in YAML, Java or XML | Flow services in Designer (visual), Java services |
| Messaging | Kafka, JMS, ActiveMQ … | Universal Messaging (pub/sub) |
| API management | (separate tools) | API Gateway |
| Here | `camel/` (1 POC built, 11 modules planned) | `webmethods/` (outline notes, 4 POCs planned) |

```
integration-knowledge-base/
├── camel/
│   ├── docs/                     ← setup (Camel JBang, Kaoto), troubleshooting, interview questions
│   ├── templates/                ← the README template every POC must follow
│   ├── 01-fundamentals/ … 12-webmethods-migration/   ← one module per topic, in learning order
│   └── reference/apache-camel-examples/   ← official Apache examples, read-only study material
├── webmethods/
│   ├── integration-server/  api-gateway/  universal-messaging/   ← product notes
│   ├── deployment/  troubleshooting-performance/  migration-modernization/
│   ├── pocs/                     ← 4 planned practice POCs
│   └── docs/                     ← interview questions, errors and fixes
└── README.md
```

### How every Camel integration works

```mermaid
flowchart LR
    subgraph FROM["from — consumer (starts the route)"]
        F["timer · file · REST<br/>Kafka · database"]
    end
    subgraph STEPS["steps — processing (EIPs)"]
        S["set header · transform · filter · split<br/>choice (route) · enrich · error handling"]
    end
    subgraph TO["to — producer (sends out)"]
        T["log · file · HTTP<br/>Kafka · database"]
    end
    F -->|Exchange| S -->|Exchange| T
    EX[["Exchange = Message (body + headers) + properties"]] -.-> S
```

### Repository architecture diagram

What exists today (solid) and what you will build (dashed):

```mermaid
flowchart TB
    subgraph CAMEL["camel/"]
        DOCS[docs/<br/>setup · troubleshooting · interview Q&A]
        TPL[templates/<br/>POC README template]
        REF[(reference/apache-camel-examples<br/>read-only study code)]
        M01["01-fundamentals<br/>poc-01-hello-route ✅ built"]
        M0X["02 … 11 modules<br/>outlines — POCs planned"]
        M12["12-webmethods-migration<br/>outline — POC planned"]
    end
    subgraph WM["webmethods/"]
        AREAS["integration-server · api-gateway · universal-messaging<br/>deployment · troubleshooting · migration<br/>outlines"]
        WPOC["pocs/ — 4 POCs planned"]
        WDOCS[docs/ interview Q&A · errors and fixes]
    end
    TPL -.->|every new POC follows| M0X & WPOC
    REF -.->|study before building| M0X
    M01 --> M0X
    M0X -.-> M12
    AREAS -.-> WPOC
    WPOC -.->|re-implement in Camel| M12
    HUB[["engineering-portfolio /<br/>order-integration-hub<br/>(Camel + Kafka, built)"]] -.->|compare with| M0X
```

> **Viewing the diagrams:** the `mermaid` blocks render as pictures on GitHub. In VS Code, install the *Markdown Preview Mermaid Support* extension, then open the preview with `Ctrl+Shift+V`.

The same picture applies to webMethods: a **trigger** or **REST resource** starts a **flow service**, which **maps** documents and **invokes** adapters.

### Words you must know

| Word | Simple meaning |
|---|---|
| **Route** | One integration flow: `from` → steps → `to` |
| **Endpoint / URI** | An address like `file:inbox`, `kafka:orders`, `timer:hello` |
| **Component** | The plug-in behind a URI scheme (`file`, `kafka`, `http`, `sql` …) |
| **Exchange** | The envelope carrying the message through the route |
| **Body / header / property** | The data / metadata that travels with it / metadata that stays inside this route |
| **EIP** | Enterprise Integration Patterns: named solutions like *content-based router*, *splitter*, *dead letter channel* |
| **Camel JBang** | A command-line tool that runs a YAML route directly, no project needed |
| **Kaoto** | A visual editor (VS Code extension) for Camel routes |
| **Flow service / document type / pipeline** | webMethods: the visual program / the data structure / the in-memory data bag passed between steps |

---

## Stage 1: Orientation and setup (2 days)

**Open these files, in this order:**
1. [README.md](README.md)
2. [camel/README.md](camel/README.md): the **learning path** table. That's your module order.
3. [camel/docs/setup-camel-jbang.md](camel/docs/setup-camel-jbang.md): install JDK 21, JBang and `camel`. Follow every **Verify** step.
4. [camel/docs/setup-kaoto.md](camel/docs/setup-kaoto.md): install the Kaoto VS Code extension.
5. [camel/templates/poc-readme-template.md](camel/templates/poc-readme-template.md): the structure every POC README must have. You'll use it for every POC you build.

**Milestone:**
- [ ] `camel --version` prints a 4.x version.
- [ ] I can draw the from → steps → to picture and explain "exchange".

---

## Stage 2: Your first route, module 01 (3–4 days)

**Folder:** `camel/01-fundamentals/`

**Open these files, in this order:**
1. `01-fundamentals/README.md`: module topics.
2. `poc-01-hello-route/README.md`: problem, run steps, expected output, errors, interview Q&A.
3. `poc-01-hello-route/application.properties`: 3 settings (`hello.period`, `hello.count`, `hello.target`).
4. `poc-01-hello-route/hello-route.camel.yaml`: read each line with its comment:
   - `from: timer:hello`: fires every `{{hello.period}}` ms, `{{hello.count}}` times. `{{…}}` reads from the properties file.
   - `setHeader target`: a header travels with the message.
   - `setProperty runNumber`: a property stays inside this exchange.
   - `setBody` with `${…}` Simple-language expressions.
   - `log`.

```mermaid
flowchart LR
    PROPS[(application.properties<br/>hello.period=1000<br/>hello.count=3<br/>hello.target=Camel)] -.->|"{{…}} placeholders"| T
    T["from: timer:hello<br/>every period ms, count times"] --> H["setHeader target<br/>(travels with the message)"]
    H --> P["setProperty runNumber<br/>(stays in this exchange)"]
    P --> B["setBody<br/>Hello ${header.target}! …"]
    B --> L["log<br/>body · header · property"]
```

**Hands-on:**
```powershell
cd camel\01-fundamentals\poc-01-hello-route
camel run hello-route.camel.yaml application.properties
```
- Change `hello.target` and `hello.count` in the properties (not the route) and rerun.
- Run with `--dev`, edit the message text, save, watch it reload.
- Open the YAML in Kaoto and see the same route as a diagram.
- Run `camel get route` and `camel trace` in a second terminal while it runs.
- **Build `poc-02-direct-and-seda`** (listed in the module topics): two routes connected by `direct:` (same thread, waits) and by `seda:` (queue, async). Show the difference in the log thread names. Write its README from the template.
- Study upstream: `reference/apache-camel-examples/main-yaml` and `basic`.

**Milestone:**
- [ ] I can explain body vs header vs property with this route.
- [ ] I can explain `direct` vs `seda`.
- [ ] I built and documented my own second POC.

---

## Stage 3: Core integration styles, modules 02–06 (3–4 weeks)

For **each module**: open `camel/NN-…/README.md`, read its **Topics**, build the POCs in its table **in order**, and write each POC README from the template (problem, how to run, expected output, errors you hit, interview Q&A). Before building, read the matching upstream example in `camel/reference/apache-camel-examples/` (mapping in [camel/reference/README.md](camel/reference/README.md)). **Don't edit the reference folder; copy ideas, credit the source.**

| Order | Module | Build these POCs | Upstream example to study | Concept to master |
|---|---|---|---|---|
| 1 | `02-file-integration` | `poc-01-csv-to-json`, `poc-02-archive-and-error-folders` | `bigxml-split`, `ftp` | Polling, `split` + streaming, `move`/`moveFailed`, idempotent reads |
| 2 | `06-transformations` | JSON ⇄ XML, a Velocity template | `transformer-demo`, `mapstruct` | Marshal/unmarshal, JSONPath/XPath, mapping source → target |
| 3 | `03-rest-and-http` | A REST DSL endpoint `POST /orders`, a route that calls an external HTTP API | (none) | REST DSL, OpenAPI, HTTP status handling |
| 4 | `05-database-jdbc` | Insert orders into MySQL (Docker), batch insert | `jdbc`, `jooq` | `sql` vs `jdbc` components, parameters, transactions |
| 5 | `04-kafka` | Producer with keys, consumer with manual commit | `kafka` | Partitions, keys, consumer groups, at-least-once |

Why this order: file → transform → REST → DB → Kafka goes from no infrastructure to Docker-based infrastructure, and each later POC can reuse the earlier ones (e.g. CSV file → JSON → REST → DB).

**Hands-on per POC:** keep sample input in `sample-data/`, expected output in `expected-output/`, and a `docker-compose.yml` only when a broker or DB is needed (see conventions in `camel/README.md`).

**Milestone:**
- [ ] 5 modules, at least 1 POC each, each with a complete README.
- [ ] I can name the EIP each POC uses (splitter, message translator, content enricher …).

---

## Stage 4: Making integrations reliable, modules 07 and 10 (2 weeks)

| Module | Build | Study | Concept |
|---|---|---|---|
| `07-error-handling` | A route that calls a flaky HTTP endpoint: retry 3× with back-off, then dead letter to a file/topic; a separate `onException` for validation errors with **no** retry | `resume-api`; then **compare with** `engineering-portfolio/projects/order-integration-hub/src/main/java/.../route/OrderRoutes.java` | Transient vs permanent errors, `onException`, `deadLetterChannel`, `useOriginalMessage` |
| `10-testing-and-debugging` | Tests for one earlier POC; use `camel debug` and tracing | `main-health`, `flight-recorder`, `console` | Route tests with mock endpoints, health checks |

**Milestone:**
- [ ] I can explain why a malformed message should not be retried.
- [ ] I can test a route without the real broker/DB.

---

## Stage 5: Security, email and a real-world flow, modules 09, 08, 11 (2 weeks)

1. `09-security`: basic auth and API key on your REST POC; secrets only from environment variables.
2. `08-email`: send an order confirmation to a local test mail server (e.g. Mailpit in Docker).
3. `11-real-world-scenarios`: **capstone.** Combine modules. This is the target architecture (each box names the module that teaches it):

```mermaid
flowchart LR
    IN[("inbox/orders.csv")] --> R1["file consumer (02)<br/>idempotent read"]
    R1 --> SP["split + stream (02)<br/>one order per line"]
    SP --> TR["transform CSV → JSON (06)"]
    TR --> VAL{"validate"}
    VAL -->|ok| REST["POST to REST API (03)<br/>with API key (09)"]
    REST --> DB[("insert into MySQL (05)")]
    DB --> K[("publish to Kafka (04)")]
    VAL -->|invalid| DLF[("error folder<br/>dead letter (07)")]
    REST -.->|"HTTP errors: retry + back-off (07)"| REST
    REST -.->|retries exhausted| DLF
    DLF --> MAIL["email alert (08)"]
    R1 -->|done| ARC[("archive folder (02)")]
```
Draw it yourself first, then build it route by route. Add tests (10) as you go.

**Hands-on:** when the capstone outgrows JBang, run `camel export --runtime=spring-boot --gav=com.example:orders:1.0` and open the generated Maven project. Compare it with `order-integration-hub`.

**Milestone:**
- [ ] The capstone runs end to end and its README shows the diagram, run steps and expected output.

---

## Stage 6: webMethods (3–4 weeks)

**Before you start:** a local webMethods install for practice (IBM's free trial/developer edition, if available to you), plus Designer. **Read the content rules in [webmethods/README.md](webmethods/README.md) first: nothing from your employer or client, ever.**

**Architecture of a webMethods platform** (general product knowledge, the shape every installation shares):

```mermaid
flowchart LR
    CL([Partners / apps]) -->|HTTPS + JWT / OAuth| GW["API Gateway<br/>publish APIs · policies<br/>auth · rate limits"]
    GW --> IS
    subgraph IS["Integration Server (runtime)"]
        RR["REST resource /<br/>SOAP service"] --> FS["Flow service<br/>sequence · branch · loop · map<br/>pipeline + document types"]
        FS --> JS["Java service<br/>(when Flow isn't enough)"]
        FS --> AD["Adapters<br/>JDBC · file/SFTP"]
        TRG["Trigger<br/>(subscription)"] --> FS
    end
    FS -->|publish| UM[("Universal Messaging<br/>channels · queues<br/>pub/sub · JMS")]
    UM -->|deliver| TRG
    AD --> DB[("Databases")]
    AD --> FILES[("Files / SFTP")]
    DES["Designer<br/>(build services)"] -.-> IS
    DEP["Deployer<br/>(move packages dev → test → prod)"] -.-> IS
```

**Open these files, in this order, and fill each one in as you learn:**

| Order | File | Notes to write (topics listed in the README) | Then build |
|---|---|---|---|
| 1 | `webmethods/integration-server/README.md` | `flow-services.md`, `document-types-and-mapping.md`, `error-handling.md`, `logging.md` | `pocs/poc-01-rest-order-api` |
| 2 | (same) | `rest-and-soap.md`, `jdbc-adapter.md` | `pocs/poc-02-jdbc-insert` |
| 3 | `webmethods/universal-messaging/README.md` | channels, queues, pub/sub, JMS | `pocs/poc-03-pubsub-um` |
| 4 | `webmethods/api-gateway/README.md` | policies, JWT, OAuth 2.0 | `pocs/poc-04-gateway-jwt` |
| 5 | `webmethods/deployment/README.md` | Deployer, environments, CI/CD for packages | (none) |
| 6 | `webmethods/troubleshooting-performance/README.md` | logs, thread dumps, slow services | Add entries to `docs/errors-and-fixes.md` |

Follow `webmethods/pocs/README.md` for each POC's folder layout (`package/`, `test-requests/`, `screenshots/`) and `webmethods/templates/poc-readme-template.md` for its README.

**Milestone:**
- [ ] I can explain flow service, pipeline, document type, trigger and adapter.
- [ ] I built at least `poc-01-rest-order-api` and documented it.

---

## Stage 7: Bring both worlds together, module 12 (1 week)

1. `camel/12-webmethods-migration/README.md` and `webmethods/migration-modernization/README.md`
2. **Build `poc-01-concept-mapping`:** a side-by-side table with tiny examples:

| webMethods | Camel |
|---|---|
| Flow service | Route |
| Document type | JSON schema / Java record |
| Trigger (UM subscription) | Kafka/JMS consumer route |
| Try/catch sequence | `onException` / `doTry` |
| Pipeline | Exchange (body + headers + properties) |
| Adapter service | Component (`sql`, `file`, `http`) |

3. Re-implement your webMethods `poc-01-rest-order-api` as a Camel route and compare the two:

```mermaid
flowchart LR
    subgraph W["webMethods"]
        direction TB
        W1[REST resource] --> W2[Flow service] --> W3[Document type<br/>validation] --> W4[JDBC adapter<br/>insert] 
        W2 -.-> W5[try/catch<br/>sequences]
    end
    subgraph C["Apache Camel"]
        direction TB
        C1[REST DSL] --> C2[Route] --> C3[JSON schema /<br/>Java record] --> C4[sql component<br/>insert]
        C2 -.-> C5[onException /<br/>doTry]
    end
    W1 -. maps to .-> C1
    W2 -. maps to .-> C2
    W3 -. maps to .-> C3
    W4 -. maps to .-> C4
    W5 -. maps to .-> C5
```

**Milestone:**
- [ ] I can answer: *"How would you migrate a webMethods flow service to Camel?"*

---

## Final milestone: interview readiness

You're ready when you can do all of these **without looking**:

- [ ] Explain a Camel route's anatomy and the exchange model using your hello-route.
- [ ] Name and explain at least 8 EIPs, each with a POC of your own as the example.
- [ ] Explain error handling: retry with back-off, dead letter channel, which errors not to retry.
- [ ] Walk through your capstone (Stage 5) as a whiteboard diagram.
- [ ] Explain the webMethods building blocks and map each to Camel.
- [ ] Answer every question in `camel/docs/interview-questions.md` and `webmethods/docs/interview-questions.md` (and add new ones you were asked).
