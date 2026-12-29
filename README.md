# BABYLON-FIREWALL

**Design specification for a local, user-owned web privacy proxy with a local AI copilot.**

> **Status: design-only.** This repository contains one design document and no
> implementation, tests, or build tooling. Nothing here runs yet.

## Design summary

Babylon Firewall is planned as a single-binary local proxy that sits between the
browser and the internet:

- **Proxy core (Go):** explicit/system proxy modes, local CA for HTTPS
  interception, MITM exceptions for sensitive hosts, and HTTP/2, WebSocket, and
  SSE passthrough.
- **Rule engine:** blocklists, tracking-parameter stripping, header/cookie
  filtering, and sandboxed WebAssembly plugins with most-restrictive verdicts.
- **AI layers (local only):** Ollama/vLLM/LM Studio workers for page and consent
  analysis (LLaVA/VLM) and a text copilot for plain-language explanations and
  draft messages.
- **Automation (Playwright-Go):** user-approved consent rejection, privacy-policy
  scraping, screenshots, and form drafts. Headed browser only.
- **Dashboard:** React control UI on localhost with live traffic, rules, AI
  analysis, consent history, and settings.

Full details are in [`BabylonFirewall.md`](BabylonFirewall.md): architecture,
traffic flow, module breakdown, data models, API, configuration, TLS/CA
management, security model, testing, packaging, and rollout plan.

## Intended usage (not yet available)

The design targets a user-installed local proxy on `127.0.0.1:9080` with a
dashboard on `127.0.0.1:9081`, a locally installed CA certificate, and optional
local Ollama models.

## Security, privacy, and dual-use cautions

- **Local-first:** all traffic inspection, AI inference, and storage stay on the
  user's machine. Cloud sync and remote telemetry are non-goals.
- **MITM certificate risk:** a local CA that can intercept HTTPS is powerful.
  Generate unique keys per install, protect the private key, scope MITM
  exceptions, and provide clear uninstall/removal steps.
- **User consent:** automation must stay opted-in and visible; no autonomous
  clicks or form submissions without explicit user approval.
- **Defense only:** the design excludes CAPTCHA bypass, analytics poisoning,
  fake traffic, retaliation, and resource exhaustion. Implementations should
  keep those limits and refuse features that could be used to attack third
  parties or evade security controls.
- **Sensitive data:** traffic logs, screenshots, and copilot history may contain
  personal or financial data. Keep storage local, minimize retention, make logs
  opt-in, and redact secrets before AI prompts or exports.

## Next steps

1. Build the Go proxy core with certificate handling and MITM exceptions.
2. Add the rule/classifier engine, SQLite storage, and event bus.
3. Add the dashboard and local-only AI workers behind explicit user consent.
4. Add Playwright automation only after approval flows, audit logging, and
   security tests are in place.
