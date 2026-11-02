# 09 · Authentication and security

Securing endpoints and handling credentials the right way.

## Topics

- Secrets from environment variables, never in the route
- Basic auth and API keys on REST endpoints
- JWT validation
- TLS for HTTP and Kafka

## POCs

| POC | What it shows | Status |
| --- | --- | --- |
| poc-01-secrets-from-env | `{{env:API_KEY}}` and `.env.example` | Planned |
| poc-02-api-key-protected-rest | Reject requests without a valid key | Planned |

New POCs follow [the POC template](../templates/poc-readme-template.md).
