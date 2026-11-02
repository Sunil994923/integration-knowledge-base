# Set up Camel JBang on Windows

Camel JBang runs Camel routes straight from a YAML (or Java/XML) file. You don't need a Maven project, Spring Boot or Kubernetes.

## 1. Install Java 21

| What | Why | Command |
| --- | --- | --- |
| A JDK, version 17 or later (21 recommended) | Camel 4 runs on the JVM | `winget install --id EclipseAdoptium.Temurin.21.JDK` |

**Verify:** open a **new** PowerShell window and run `java -version`. The output should start with `openjdk version "21` or `java version "21`.

## 2. Install JBang

JBang downloads and runs Java applications. Camel JBang is one of them.

```powershell
iex "& { $(iwr -useb https://ps.jbang.dev) } app setup"
```

**Verify:** in a new window, `jbang version` prints a version number (for example `0.135.1`).

## 3. Install the `camel` command

```powershell
jbang app install camel@apache/camel
```

**Verify:** `camel --version` prints the Camel version, for example `4.22.0`.

| Task | Command |
| --- | --- |
| Update to the latest Camel | `jbang app install --fresh --force camel@apache/camel` |
| Pin a specific Camel version | `jbang app install --force -Dcamel.jbang.version=4.22.0 camel@apache/camel` |

## 4. Everyday commands

| Command | What it does |
| --- | --- |
| `camel init my-route.camel.yaml` | Creates a starter YAML route |
| `camel run my-route.camel.yaml application.properties` | Runs the route with its properties file |
| `camel run *` | Runs every route and properties file in the current folder |
| `camel run my-route.camel.yaml --dev` | Reloads automatically when you save the file |
| `camel run my-route.camel.yaml --max-seconds=10` | Stops after 10 seconds (useful for repeatable tests) |
| `camel ps` | Lists running Camel integrations |
| `camel get route` | Shows routes with message counts and failures |
| `camel log` / `camel trace` | Tails logs / message traces of running integrations |
| `camel stop` | Stops running integrations |
| `camel export --runtime=spring-boot --gav=com.example:demo:1.0` | Turns a POC into a Maven project when it outgrows JBang |

## Common errors

| Error | Cause | Fix |
| --- | --- | --- |
| `'camel' is not recognized as the name of a cmdlet` | The JBang bin folder isn't on `PATH` yet | Open a new terminal. If it still fails, add `%USERPROFILE%\.jbang\bin` to the user `PATH` |
| `UnsupportedClassVersionError` | Java older than 17 | Install JDK 21 and check `java -version` again |
| First run takes a long time | Camel downloads its dependencies once into `%USERPROFILE%\.m2` | Wait; later runs are fast |
| Behind a corporate proxy, downloads fail | Maven can't reach Maven Central | Configure the proxy in `%USERPROFILE%\.m2\settings.xml` |
