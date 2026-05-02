# Client Portal Platform — Feature & Functionality Survey

> Candidate #403 · Researched: 2026-05-02

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| SuiteDash | SaaS | Commercial | https://suitedash.com |
| Copilot | SaaS | Commercial | https://copilot.com |
| HoneyBook | SaaS | Commercial | https://www.honeybook.com |
| Onehub | SaaS | Commercial | https://www.onehub.com |
| FuseBase (formerly Nimbus) | SaaS | Commercial | https://thefusebase.com |
| Clinked | SaaS | Commercial | https://www.clinked.com |

## Feature Analysis by Solution

### SuiteDash

**Core features**
- All-in-one business suite with a fully white-label client portal deployable on a custom domain
- Modules: project management, tasks, CRM, invoicing, contracts, scheduling, and file sharing — all accessible from the same branded portal
- Client onboarding automation: automatically generates a client workspace and sends onboarding checklist when a new contact is created
- Two-factor authentication and encrypted file sharing with folder-level permissions
- Progressive web app (PWA) available so clients can install the portal on their mobile home screen

**Differentiating features**
- Flat monthly pricing regardless of number of clients or contacts — unusual in a market where most competitors charge per seat or per client
- Custom domain with SSL and full white-label branding including logo, colour scheme, and email domain
- Intake form builder: custom forms for collecting client information before project setup, reducing back-and-forth emails

**UX patterns**
- Client dashboard showing active projects, outstanding invoices, and recent file activity in one view
- Kanban task boards shared between the service firm and the client
- Automated email sequences triggered by project stage changes

**Integration points**
- Zapier for third-party workflow automation
- Stripe for payment processing on invoices
- Zoom for scheduling and meeting links

**Known gaps**
- UI density can feel overwhelming for clients not used to project management tools
- Less polished and modern than Copilot for contemporary service businesses
- Limited native integration with external accounting systems (QuickBooks, Xero) without Zapier

**Licence / IP notes**
- Proprietary SaaS. No open-source components.

---

### Copilot

**Core features**
- Modern SaaS portal builder with a clean, consumer-grade client-facing UX
- Embeddable app modules: each section of the portal (messaging, files, billing, contracts, forms) is a modular app that can be added or removed
- White-label configuration: custom domain, logo, and colour scheme; optional removal of Copilot branding
- Client messaging: threaded conversations per project replacing email for project communication
- Intake and onboarding: automated form delivery and portal workspace creation triggered by new client setup

**Differentiating features**
- App module architecture: firms can add only the features their clients need, reducing portal complexity
- Extensibility: custom apps can be embedded within the portal via iframe, enabling integration of third-party tools without custom development
- API-first design: REST API for programmatic portal and client management from external systems

**UX patterns**
- Card-based client home screen showing recent activity, pending actions, and outstanding items
- Notification centre surfacing messages, file uploads, and approval requests in a unified feed
- Guided client onboarding checklist reducing time-to-engagement after client sign-up

**Integration points**
- Stripe for invoice payment
- DocuSign and native e-signature for contract execution
- Zapier and native API for CRM and project management tool integration

**Known gaps**
- Less feature-complete for project management than SuiteDash — primarily a client communication and billing portal
- Storage limits apply at lower pricing tiers; large file-sharing workloads require higher plans
- Billing and invoicing functionality is basic compared with dedicated invoicing tools

**Licence / IP notes**
- Proprietary SaaS. No open-source components.

---

### HoneyBook

**Core features**
- Oriented toward freelancers and small creative service businesses (photographers, designers, event planners)
- Contract templates with legally reviewed clause library and e-signature workflow
- Invoice builder with automatic payment schedule linked to project milestones
- Scheduling: calendar integration and client-facing booking page for discovery calls and meetings
- Automations: trigger-based workflows sending follow-up emails, moving pipeline stages, and scheduling tasks when client actions occur

**Differentiating features**
- Industry-specific proposal and contract templates pre-built for creative services industries
- Smart Files: dynamic documents combining proposal, contract, and invoice in a single client-facing flow
- Payment plan builder allowing clients to pay in instalments automatically charged on schedule

**UX patterns**
- Pipeline board view showing all active client engagements by stage (inquiry, proposal, booked, in progress, complete)
- Mobile app enabling contract signing, payment, and communication while on-site
- Client-facing portal with clean, branded experience requiring no account creation for basic actions

**Integration points**
- QuickBooks for accounting export
- Zoom and Google Calendar for scheduling
- Zapier for custom automation

**Known gaps**
- Heavily creative-industry focused; not appropriate for consulting firms, law firms, or financial services
- Project management depth is limited; complex multi-phase projects require additional tools
- Less suited to B2B enterprise clients who expect a more formal portal experience

**Licence / IP notes**
- Proprietary SaaS. No open-source components.

---

### Onehub

**Core features**
- Secure file sharing and virtual data room platform with strong permission controls
- Branded workspaces: custom domain, logo, and colour scheme with client-facing messaging
- Granular permissions: folder and file-level access control by user or group with view, download, and edit levels
- Two-factor authentication and session logging for all client access
- Version control and file activity audit trail for document lifecycle management

**Differentiating features**
- Virtual data room positioning for due diligence, M&A, and legal document exchange requiring strict access control
- Q&A module: structured question-and-answer workflow for due diligence processes
- Bulk user invitation and permission assignment for large deal teams

**UX patterns**
- Document library as the primary client experience rather than project management
- Activity log showing every file view, download, and permission change with actor and timestamp
- Email notification per file upload or comment for stakeholder awareness

**Integration points**
- REST API for file management automation
- Zapier for external workflow triggers
- DocuSign integration for e-signature on shared documents

**Known gaps**
- Not a full client portal; focused narrowly on secure file sharing and data room use cases
- No time tracking, invoicing, or project management features
- UX feels dated compared with Copilot or SuiteDash for ongoing client relationship management

**Licence / IP notes**
- Proprietary SaaS. No open-source components.

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Branded client portal on custom domain with white-label configuration
- Secure encrypted file sharing with granular folder and file-level permissions
- Client messaging or threaded commenting replacing email for project communication
- Invoice presentation and online payment acceptance embedded in the portal
- E-signature capability for contracts and approvals within the portal
- Audit trail of all client access and document activity

### Differentiating Features
- Automated workspace creation and onboarding checklist triggered by CRM deal close
- App module architecture allowing service firms to customise which features clients see (Copilot)
- Virtual data room features for regulated or high-stakes document exchange (Onehub)
- Payment plan builder and milestone-linked payment schedules (HoneyBook)
- Progressive web app for mobile installation without requiring app store download (SuiteDash)

### Underserved Areas / Opportunities
- Compliance-ready portals for regulated industries (healthcare, legal, financial services) with SOC 2, HIPAA, and GDPR certification built in
- AI-generated client status updates reducing manual reporting effort from service team
- Self-service change request workflow allowing clients to raise scope additions from within the portal
- Embedded client-health dashboard showing engagement, satisfaction score, and outstanding items in one view for account managers

### AI-Augmentation Candidates
- Automated project status summaries drafted by AI from task and milestone data
- Intelligent notification routing: identifying which portal events genuinely require client attention versus routine updates
- Document content analysis for due diligence: surfacing key data points from uploaded contracts or reports
- Client sentiment monitoring from portal messaging threads to flag at-risk relationships

## Legal & IP Summary

All major client portal platforms are proprietary SaaS tools. The underlying technical capabilities (encrypted file storage, permission systems, e-signature workflows) are well-established with no patent barriers for a new entrant. SOC 2 Type II certification is the minimum trust signal expected by enterprise buyers; obtaining this requires investment in security controls and audit but confers no IP advantage to incumbents. The e-signature space has established legal standards (eIDAS in Europe, ESIGN Act in the US) that govern enforceability; implementing compliant e-signature requires following documented legal frameworks, not licensing proprietary technology. DocuSign's and Adobe Sign's specific UI workflows and patent portfolio cover particular user interaction methods; a new implementation using different interaction patterns would not infringe. No significant patent risk identified for building a standard client portal platform.

## Recommended Feature Scope

**Must-have (MVP)**:
- Branded portal on custom domain with white-label logo and colour scheme
- Secure file sharing with folder-level permissions, version control, and download audit trail
- Client messaging: threaded conversations per project replacing email for project communication
- Invoice presentation with online payment acceptance via Stripe
- E-signature for contracts and approval documents within the portal
- Two-factor authentication and session logging for client access

**Should-have (v1.1)**:
- Automated workspace creation and onboarding checklist triggered by CRM deal close or manual client setup
- Project and milestone status visibility for clients without exposing internal project tooling
- Self-service file upload portal for clients to submit documents without emailing attachments
- Mobile-responsive design or PWA for client access from any device
- SOC 2 Type II certification for regulated industry buyers

**Nice-to-have (backlog)**:
- AI-drafted project status updates for clients based on task completion data
- App module architecture allowing per-client customisation of visible portal features
- Virtual data room mode with Q&A module for due diligence and M&A processes
- Client satisfaction scoring embedded in the portal via lightweight NPS survey
- Self-service change request workflow for client-initiated scope additions
