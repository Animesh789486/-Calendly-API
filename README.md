# CloudEagle Integration Studio

**AI-assisted SaaS integration builder** — connect third-party apps, analyze their API docs, generate modular Python code, validate in a sandbox, and deploy with human approval.

> Independent product prototype / portfolio project. Demo data only. Not affiliated with any real product brand.

---

## Overview

CloudEagle Integration Studio helps teams build read-only integrations without writing everything from scratch.

The flow:

1. **Connect** an app (e.g. Calendly) and supply API documentation  
2. **Analyze** endpoints, scopes, and data models with AI  
3. **Configure** the business use case and selected data sets  
4. **Generate** modular Python code  
5. **Validate** in a restricted sandbox (with optional AI repair)  
6. **Approve** and deploy to production  
7. **Monitor** runs, alerts, and version history  

Additional sections: Notifications, Support, Settings, and Safeguards & AI.

---

## Features

| Area | What it demonstrates |
|------|----------------------|
| **Connect & Analyze** | App selection, auth type, API docs URL, AI analysis of endpoints and scopes |
| **Configure Data** | Use-case templates (sync, analytics, license utilization) and fine-grained data selection |
| **AI Code Studio** | Multi-file generated Python modules with tabbed review |
| **Validate & Test** | Sandbox execution log, pass/fail reporting, AI-suggested fixes |
| **Deploy & Monitor** | Human approval gate, version history, rollback, health metrics |
| **Safeguards** | Read-only by default, secret vaulting, allow-listed hosts, no auto-deploy |
| **Notifications** | Failed runs, approval requests, API change alerts |
| **Support & Settings** | FAQ, ticket flow, roles, notification preferences, theme |

---

## Tech Stack

- Single-page interactive prototype (HTML / CSS / JavaScript)
- Client-side state management (no backend)
- Demo data for apps, endpoints, code modules, history, and notifications
- Responsive layout with light / dark theme support

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/cloudeagle-integration-studio.git
cd cloudeagle-integration-studio

# Open the prototype
# Option A: open the HTML file directly in a browser
open idea_7.html   # macOS
# or double-click the file

# Option B: serve locally (recommended)
npx serve .
# then open the URL shown in the terminal
