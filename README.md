# n8n Email Verifier — Tomba node for n8n

> Verify email deliverability inside n8n before you send. The **Email Verifier** operation of the official [Tomba node](https://github.com/tomba-io/n8n-nodes-tomba) checks MX, SMTP, accept-all, disposable and webmail status and returns a deliverability score — so bad addresses never reach your sending tool.

[![n8n integration](https://img.shields.io/badge/n8n-integration-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/integrations/tomba/)
[![npm](https://img.shields.io/npm/v/n8n-nodes-tomba?logo=npm&label=n8n-nodes-tomba)](https://www.npmjs.com/package/n8n-nodes-tomba)
[![License: MIT](https://img.shields.io/badge/License-MIT-1853db.svg)](LICENSE)

![n8n Email Verifier — Tomba node for n8n](docs/social-preview.png)

## Why

A high bounce rate wrecks sender reputation. Put the Email Verifier operation right before your email/SMTP node and let n8n drop undeliverable, disposable and role-based addresses automatically — keeping your lists clean on autopilot.

## ✨ Features

- **Real deliverability check** — MX + SMTP probe returns `deliverable` / `risky` / `undeliverable`.
- **Deliverability score** — numeric `score` to branch on with an n8n IF node.
- **Catch-all & disposable flags** — spot accept-all domains and throwaway inboxes before they cost you a credit downstream.
- **Webmail & role detection** — flag `info@`, `support@` and free providers for your own rules.
- **Database + sources** — tells you whether the address was already seen and where.

## 🆓 Free to get started

The Tomba node is **free and open-source**, and so is getting an API key:

1. Create a free account at **[https://app.tomba.io](https://app.tomba.io/auth/register)** — **no credit card required**.
2. The free plan includes **50 email finds + 50 verifications per month**.
3. Grab your **API Key** (`ta_…`) and **Secret** (`ts_…`) from the dashboard.

## 🔌 Install the Tomba node in n8n

Three ways, easiest first:

- **From the n8n editor (community node):** open **Settings → Community Nodes → Install**, enter `n8n-nodes-tomba`, and confirm. Then add the **Tomba** node from the nodes panel.
- **From the integration page:** [https://n8n.io/integrations/tomba/](https://n8n.io/integrations/tomba/)
- **From npm:** `npm install n8n-nodes-tomba` — package: [https://www.npmjs.com/package/n8n-nodes-tomba](https://www.npmjs.com/package/n8n-nodes-tomba)

> Source code: **[https://github.com/tomba-io/n8n-nodes-tomba](https://github.com/tomba-io/n8n-nodes-tomba)**

## 🔑 Add your Tomba credential

In n8n, create a new **Tomba API** credential and paste your **API Key** and **Secret** from the dashboard. The node injects them into every request automatically.

## 🧩 Use the Email Verifier operation

1. Add a **Tomba** node and select the **Email Verifier** operation.
2. Map the **Email** field from the previous node (e.g. `{{$json.email}}`).
3. Add an **IF** node on `result` / `score` to split clean addresses from bounces.

## 📤 Output fields

| Field | Description |
|-------|-------------|
| `result` | deliverable / risky / undeliverable |
| `score` | deliverability confidence 0–100 |
| `mx_records / smtp_check` | infrastructure checks |
| `accept_all` | domain accepts any address (catch-all) |
| `disposable / webmail / regex` | risk flags |

## 📷 Screenshots

![Tomba Email Verifier validating an address in an n8n workflow](docs/screenshot.png)

*The same Email Verifier data you see in the [Tomba dashboard](https://app.tomba.io) — delivered to your n8n workflow.*

## 🔗 Links

- 🧩 n8n integration page — [https://n8n.io/integrations/tomba/](https://n8n.io/integrations/tomba/)
- 📦 Node on npm — [https://www.npmjs.com/package/n8n-nodes-tomba](https://www.npmjs.com/package/n8n-nodes-tomba)
- 💻 Node source on GitHub — [https://github.com/tomba-io/n8n-nodes-tomba](https://github.com/tomba-io/n8n-nodes-tomba)
- 📚 Tomba API docs — [https://docs.tomba.io](https://docs.tomba.io)
- 🌐 Tomba — [https://tomba.io](https://tomba.io)
- 🆓 Get a free API key — [https://app.tomba.io/auth/register](https://app.tomba.io/auth/register)

<!-- keywords: n8n email verifier, n8n email validation, verify email n8n, reduce bounce n8n, tomba n8n -->

## License

[MIT](LICENSE) © [Tomba Technology Web Service LLP](https://tomba.io)
