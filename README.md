# Local AI Setup Doctor

**Windows-first local diagnostics for Ollama and n8n.**

> **Beta download temporarily withheld.** During final verification, the ZIP currently stored in this repository failed its integrity check. Do not download or run that archive. The local build is intact; a corrected public archive will be posted after its checksum and ZIP structure are verified.

## What the beta is designed to check

- Whether local Ollama responds.
- Whether the configured model is installed.
- Whether a short local model test succeeds.
- Whether local n8n is reachable and reports readiness.
- Exported n8n workflow JSON using a read-only browser-side audit.

## Safety and privacy

- The application binds to `127.0.0.1` only.
- It does not edit, import, activate, execute, or delete workflows.
- Selected workflow JSON is parsed in your browser and is not uploaded.
- It does not inspect n8n credentials, publish content, send messages, or make payments.
- It uses your local Ollama API, not a cloud AI API.

## Beta limitations

This is an early beta. The included smoke tests use simulated Ollama and n8n services. Broad Windows compatibility has not yet been established. A passing health check does not prove that a particular workflow will execute successfully. It is a diagnostic helper, not an automatic repair tool or security scanner.

## Feedback

Please report reproducible bugs with Windows, Node.js, Ollama, and n8n versions. Redact diagnostic details. Never attach tokens, passwords, cookies, raw private workflow exports, or customer information.

This is a free prerelease for evaluation. Paid checkout and Pro features are not included.