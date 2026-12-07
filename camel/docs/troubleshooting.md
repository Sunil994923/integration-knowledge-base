# Troubleshooting

Problems hit while building the POCs. Add a row whenever a fix took more than a few minutes to find.

| Symptom | Cause | Fix | Seen in |
| --- | --- | --- | --- |
| Timer headers such as `CamelTimerCounter` are empty | Camel 4 timer adds its metadata headers only when `includeMetadata=true` | Set `includeMetadata: true` on the timer endpoint | [poc-01-hello-route](../01-fundamentals/poc-01-hello-route/) |
| A `.camel-jbang/` folder appears next to the route | Camel JBang work folder | Ignored by `.gitignore`; safe to delete | All |
| `camel run … --prop key=value` has no effect | The value from `application.properties` (loaded automatically from the current folder) wins | Override with an environment variable instead: `hello.target` → `$env:HELLO_TARGET` | [poc-01-hello-route](../01-fundamentals/poc-01-hello-route/) |
