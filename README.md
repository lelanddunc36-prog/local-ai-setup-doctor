# Local AI Setup Doctor

**Free, Windows-first local diagnostics for Ollama and n8n.** Check local service reachability, confirm a configured model is installed, send one short local test prompt, check n8n readiness, and statically audit exported n8n workflow JSON in your browser.

> **Early beta (0.4.0-beta.1).** The packaged smoke tests use simulated Ollama and n8n services. The application still needs wider testing on real Windows PCs and different n8n configurations. It diagnoses reachability and visible configuration; it does not repair workflows or guarantee runtime success.

## Download

[Download the Windows beta ZIP](https://github.com/lelanddunc36-prog/local-ai-setup-doctor/raw/refs/heads/main/distribution/Local-AI-Setup-Doctor-0.4.0-beta.1.zip)

Verify the download with [SHA256SUMS.txt](distribution/SHA256SUMS.txt). Release notes: [v0.4.0-beta.1](https://github.com/lelanddunc36-prog/local-ai-setup-doctor/releases/tag/v0.4.0-beta.1).

## What it checks

- Whether local Ollama responds.
- Whether the configured Ollama model is installed.
- Whether the model can answer a short local prompt.
- Whether local n8n is reachable and reports readiness.
- Exported n8n workflow JSON for common structural issues, using a read-only browser-side audit.
- A local text diagnostic report.

## What it does not do

- It does not edit, import, activate, execute, or delete workflows.
- It does not inspect n8n credentials.
- Selected workflow JSON is parsed in your browser and is not uploaded.
- It does not send emails, publish content, or make payments.
- It does not use a cloud AI API or require an API key.
- A passing health check does not prove an individual workflow works.

## Quick start (Windows)

1. Install [Node.js 18+](https://nodejs.org/) (Node.js 22 recommended).
2. Start [Ollama for Windows](https://ollama.com/download/windows).
3. Optionally start local n8n in another PowerShell window with `npx n8n`.
4. Extract the downloaded ZIP.
5. Double-click `Start-Setup-Doctor.bat`.
6. Open `http://127.0.0.1:8788` if a browser tab does not open automatically.
7. Click **Run local diagnostics**.

## Privacy and safety

- The helper server binds to `127.0.0.1` only.
- Default requests target local Ollama and local n8n.
- Workflow JSON is parsed in your browser and is not uploaded.
- Diagnostic reports are stored locally. Review them before sharing.
- Never include passwords, tokens, cookies, raw private workflow exports, or customer data in an issue.

See [SECURITY.md](SECURITY.md), [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md), and [BETA-TERMS.txt](BETA-TERMS.txt) in the downloaded package.

## Feedback

Please report reproducible bugs with your Windows, Node.js, Ollama, and n8n versions and a redacted diagnostic summary. Use GitHub Issues. Do not post private workflow exports or credentials.

This is an independent project and is not affiliated with or endorsed by Ollama or n8n. This early beta is free for evaluation; paid features and checkout are not included.
