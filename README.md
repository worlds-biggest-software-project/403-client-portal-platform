# Client Portal Platform

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> A secure, branded portal where service businesses share documents, track project status, communicate with clients, and collect payments -- replacing scattered email threads and shared drives with a single authenticated gateway.

Client Portal Platform gives agencies, consultancies, and professional service firms an open-source alternative to proprietary portal tools like SuiteDash, Copilot, and HoneyBook. It centralises file sharing, messaging, invoicing, and e-signatures behind a white-label interface deployable on a custom domain. The platform targets any service business that needs a controlled, permissioned space for client-facing activity without paying per-seat SaaS fees.

---

## Why Client Portal Platform?

- **Every incumbent is proprietary SaaS.** SuiteDash, Copilot, HoneyBook, Onehub, FuseBase, and Clinked are all closed-source commercial products. There is no credible open-source client portal on the market today.
- **Per-seat pricing punishes growth.** Most competitors charge per client or per user, making costs unpredictable as a firm scales. SuiteDash is a notable exception with flat pricing, but it remains proprietary.
- **Incumbent UX is inconsistent.** SuiteDash's UI density overwhelms clients unfamiliar with project management tools; Onehub's interface feels dated; HoneyBook is narrowly focused on creative industries and unsuitable for consulting, legal, or financial services.
- **Compliance is an afterthought.** Regulated industries (healthcare, legal, financial services) need SOC 2, HIPAA, and GDPR readiness built in, not bolted on. Most portals treat compliance as an enterprise upsell.
- **No AI capabilities in existing tools.** None of the incumbents offer AI-generated status updates, intelligent notification routing, or document content analysis -- capabilities that meaningfully reduce manual reporting overhead.

---

## Key Features

### Secure File Sharing & Document Management

- Encrypted document upload and download with granular folder and file-level permissions
- Version control and full download audit trail for document lifecycle management
- Two-factor authentication and session logging for all client access
- Bulk user invitation and permission assignment for large client teams

### Client Communication

- Threaded conversations per project replacing email for all project communication
- Comments attached to specific documents or tasks for contextual discussion
- Notification centre surfacing messages, file uploads, and approval requests in a unified feed

### Invoicing & Payments

- Client-facing invoice presentation with online payment acceptance via Stripe
- Payment plan builder with milestone-linked payment schedules
- Embedded payment flow within the portal rather than redirecting to third-party links

### Contracts & E-Signatures

- Proposal delivery, contract signing, and approval workflows within the portal
- Compliant e-signature implementation following eIDAS (Europe) and ESIGN Act (US) standards
- Contract templates with clause library for common service agreement patterns

### White-Label Branding & Onboarding

- Custom domain with SSL, logo, and colour scheme for a fully branded client experience
- Progressive web app (PWA) for mobile installation without app store distribution
- Automated workspace creation and onboarding checklist triggered by CRM deal close or manual client setup

### Project Visibility

- Real-time status dashboards and milestone timelines accessible to clients
- Task tracking visible to clients without exposing internal project tooling
- Self-service file upload portal for clients to submit documents directly

---

## AI-Native Advantage

The platform uses AI to reduce the manual reporting burden that plagues service businesses. AI-drafted project status updates are generated from task and milestone completion data, eliminating the weekly copy-paste summary email. Intelligent notification routing distinguishes which portal events genuinely require client attention from routine updates, reducing notification fatigue. Document content analysis surfaces key data points from uploaded contracts and reports during due diligence workflows, and client sentiment monitoring flags at-risk relationships by analysing portal messaging threads.

---

## Tech Stack & Deployment

The platform is designed for self-hosted, cloud, and hybrid deployment. File storage uses encrypted-at-rest object storage with configurable backends. Payment processing integrates via Stripe. Authentication supports two-factor authentication with session logging. The e-signature implementation follows documented legal frameworks (eIDAS, ESIGN Act) using standard cryptographic signing rather than proprietary interaction patterns. A REST API enables programmatic portal and client management from external systems, and Zapier integration supports third-party workflow automation for CRM, accounting (QuickBooks, Xero), and scheduling tools.

---

## Market Context

The Client Portal Software market is projected to grow at a CAGR of approximately 10.3% from 2026 to 2033. Incumbent pricing ranges from per-seat models (Copilot, Clinked) to flat-rate plans (SuiteDash), with enterprise-tier plans typically exceeding $100/month. Primary buyers are agencies, consultancies, freelancers, and professional service firms who need a branded client-facing gateway but lack the engineering resources to build one. SOC 2 Type II certification is the minimum trust signal expected by enterprise and regulated-industry buyers.

---

## Project Status

> This project is in the **research and specification phase**.
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
