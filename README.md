# Enterprise Helpdesk Demo

A React and TypeScript front-end prototype for internal support requests. It demonstrates role-specific screens, keyword-based priority classification, ticket status updates, dashboard summaries, and CSV export.

## Problem and scope

The interface models a helpdesk flow for HR, IT, administration, and access requests. This repository contains a browser application, not an enterprise helpdesk backend. It is not production-ready and must not be used to process real employee data.

## Implemented in this repository

- React, TypeScript, Vite, Tailwind CSS, and shadcn-style UI components.
- Login and role-based route presentation using client-side demo data.
- Request form with deterministic keyword-based priority classification.
- Ticket records stored in the browser's `localStorage`, with status filters, SLA-style views, reports, and CSV downloads.
- Browser requests to configured n8n webhook endpoints; a local canned-response fallback is used when submission fails.

## Mock or planned behavior

- Login credentials and role checks are implemented only in the browser; they are not authentication or authorization controls.
- Ticket data is local to the browser. There is no application server, shared database, durable audit log, or cross-user synchronization.
- The integrations page shows hard-coded status labels, not live connection checks.
- Dashboard AI engine status and some report SLA/compliance figures are static demo values. Responses can use canned templates; no AI model implementation is included in this repository.
- n8n workflows, email delivery, and backend automation are external dependencies and are not supplied or tested here.

## Architecture

```mermaid
flowchart LR
    U[User] --> UI[React application]
    UI --> P[Keyword priority and client-side role views]
    P --> H[Configured n8n webhook]
    H -->|response or failure| UI
    UI --> LS[(Browser localStorage)]
    LS --> D[Dashboard, ticket views and CSV export]
```

## Workflow

1. A user signs in to the demo UI and submits a request.
2. The browser classifies priority using keywords and attempts to call the configured external webhook.
3. If the request fails, a canned response is generated locally.
4. The ticket is saved in `localStorage`; dashboards and exports read from that browser-local data.
5. Status changes update local state and attempt a separate external status webhook.

## Setup

Requirements: Node.js and npm.

```bash
git clone https://github.com/omkars0044/Enterprise-ai-helpdesk.git
cd Enterprise-ai-helpdesk
npm install
npm run dev
```

Vite serves the app on port `8080` by default. The current source has no environment-variable configuration; external endpoint and demo authentication values are embedded in client-side source. Do not copy real credentials into frontend code or expose this build as a secure service.

## Project structure

```text
.
├── src/App.tsx              # Routes and role presentation
├── src/lib/auth.tsx         # Browser-only demo login data
├── src/lib/tickets.ts       # localStorage, priority logic, exports and demo helpers
├── src/pages/               # Dashboard, request, operations, reports and settings views
├── src/components/          # Layout and UI components
├── package.json             # Scripts and dependencies
└── vite.config.ts
```

## Error handling and security

- Webhook failures fall back to local demo responses or toast notifications; this does not establish backend availability or data delivery.
- **Security review required before sharing or deployment:** the public source contains hard-coded demo login values, a client-side API-key-like value, and external webhook configuration. Client-side values are visible to every user and cannot be treated as secrets. If any value is active, revoke/rotate it with its provider. Do not send real employee or confidential data through this demo.
- Route guards and local storage do not protect data from a user controlling the browser. A real deployment needs server-side identity, authorization, input validation, secure secret storage, and a database.
- Exported CSVs may contain personal data entered in the browser; handle them as sensitive.

## Testing

The repository includes a placeholder Vitest test that only asserts `true`. `npm test` exercises that placeholder, not the helpdesk flows. The package also provides `npm run lint` and `npm run build`; no end-to-end business-flow tests are present.

## Limitations and future work

- Replace client-side demo auth and `localStorage` with a server-backed service, and move integration secrets behind a trusted backend.
- Replace static integration/AI status and sample report metrics with data from real services.
- Add validation, accessibility and authorization tests, integration tests for webhook failures, and explicit data-retention controls.

## License

No license file is present. All rights are reserved unless the repository owner adds a license.
