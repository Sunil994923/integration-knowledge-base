# 07 · Error handling

Making routes fail safely and visibly.

## Topics

- Default error handler vs. dead letter channel
- `onException` with `handled` and `continued`
- Retries and redelivery with back-off
- Telling transient errors from permanent ones

## POCs

| POC | What it shows | Status |
| --- | --- | --- |
| poc-01-redelivery | Retries with exponential back-off | Planned |
| poc-02-dead-letter-channel | Keep failed messages with the error reason | Planned |

New POCs follow [the POC template](../templates/poc-readme-template.md).
