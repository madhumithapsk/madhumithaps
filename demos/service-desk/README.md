# Smart Service Desk

Independent browser-based prototype, not employer source code.

## Run
Download index.html and open it in a browser. No dependencies or API keys.

## Architecture
```mermaid
flowchart LR
 A[Request form] --> B[Client validation]
 B --> C[Ticket state]
 C --> D[Local storage]
 C --> E[Dashboard and filters]
 E --> C
```

## Features
Ticket creation, category and priority selection, status updates, filtering, counts and local persistence.

## Manual validation checklist
- Create a ticket and verify Open count increases.
- Move ticket to Resolved and verify counts and filter.
- Reload browser and verify persistence.
- Reset sample data.

## Limitations
Single-browser demo; no authentication, server, email integration or production security. Manual browser tests have not yet been executed. Use synthetic data only.
