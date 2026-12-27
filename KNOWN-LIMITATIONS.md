# Known limitations — 0.4.0-beta.1

- Early beta; broad Windows compatibility has not been established.
- Smoke tests use simulated Ollama and n8n services.
- Workflow auditing is static and cannot resolve every dynamic expression, hidden credential, custom node, or runtime dependency.
- A green service health check does not prove workflows execute successfully.
- The application does not repair workflows or change n8n settings.
- Docker, remote Ollama, reverse proxies, firewalls, and custom ports may require manual configuration.
- No telemetry, automatic updates, account system, license activation, payment processor, or Pro features are included.
