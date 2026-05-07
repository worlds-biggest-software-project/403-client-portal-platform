# Standards & API Reference

> Project: Client Portal Platform · Candidate #403 · Generated: 2026-05-06

---

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- The primary international standard for information security management. All major client portal vendors target this certification. The 2022 edition (transition deadline was October 2025) adds 11 new controls aligned with modern cloud and AI threat models. Client portal platforms handling sensitive documents and communications are expected to be 27001-compliant for enterprise sales.

**ISO/IEC 27017:2015 — Cloud Security Controls**
- URL: https://www.iso.org/standard/43757.html
- A code of practice for information security controls applicable to the provision and use of cloud services. Directly relevant to client portal SaaS deployments, covering cloud-specific risk management, shared responsibilities between provider and customer, and virtual machine hardening.

**ISO/IEC 27018:2019 — Protection of PII in Public Clouds**
- URL: https://www.iso.org/standard/76559.html
- Establishes controls for processing personally identifiable information (PII) by cloud service providers. Directly applicable to client portals that store contact details, contracts, invoices, and health records on behalf of service businesses.

**ISO/IEC 27701:2019 — Privacy Information Management**
- URL: https://www.iso.org/standard/71670.html
- An extension to ISO 27001/27002 that provides a framework for managing personal data in line with GDPR and other privacy regulations. Client portals acting as data processors need to demonstrate privacy governance aligned with this standard.

---

### W3C & IETF Standards

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundational standard for delegated authorization used by every major client portal for third-party integrations and API access. Defines the authorization code, client credentials, and implicit grant flows.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Defines the compact, URL-safe token format used to represent claims between parties. JWTs are the dominant session token format in client portal APIs, embedding user identity and role information for stateless authentication.

**RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens**
- URL: https://datatracker.ietf.org/doc/html/rfc9068
- Specifies how to use JWTs as structured access tokens in OAuth 2.0 flows, standardising claims like `iss`, `exp`, `aud`, and `scope`. Relevant for building a client portal API that issues structured tokens to third-party app integrators.

**RFC 7617 — HTTP Basic Authentication (updated)**
- URL: https://datatracker.ietf.org/doc/html/rfc7617
- Defines the "Basic" HTTP authentication scheme. While legacy, it remains relevant for backwards-compatible API key access in some client portal REST APIs (e.g., SuiteDash).

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines the `Link` header for hypermedia controls in REST APIs. Enables pagination (`next`, `prev`, `last`) and relationship discovery in file-listing and audit-log endpoints.

**OpenID Connect Core 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- An identity layer built on OAuth 2.0 that adds user profile information and an ID token. The standard basis for SSO integration in client portals — providers like Okta, Auth0, and Microsoft Entra ID use OIDC to authenticate portal users from enterprise identity providers.

**SAML 2.0 — Security Assertion Markup Language**
- URL: https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf
- The XML-based federation standard used by large enterprises for SSO. Client portals targeting enterprise customers (legal, financial, healthcare) are expected to support SAML 2.0 alongside OIDC to integrate with legacy IdPs such as Active Directory Federation Services (ADFS).

**W3C WebAuthn Level 2 / FIDO2**
- URL: https://www.w3.org/TR/webauthn-2/
- Defines a browser API for passwordless authentication using hardware keys, biometrics, and platform authenticators (Face ID, Windows Hello). Satisfies WCAG 3.3.8 accessible authentication requirements automatically. An increasingly important standard for portals serving regulated industries.

**W3C WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/TR/WCAG22/
- The accessibility standard mandated by many public sector clients and adopted voluntarily by enterprise SaaS. Level AA conformance is the typical requirement. Client portals must ensure document viewers, file pickers, and messaging UI are screen-reader accessible.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1 (OAS 3.1)**
- URL: https://spec.openapis.org/oas/v3.1.0.html
- The dominant standard for describing REST APIs. OAS 3.1 introduces full JSON Schema 2020-12 compatibility and native webhook object support — the correct choice for documenting a client portal API that publishes events on file uploads, approvals, or payment completion.

**JSON Schema 2020-12**
- URL: https://json-schema.org/draft/2020-12/schema
- The schema language used to validate request and response bodies. Fully integrated with OAS 3.1. Client portal APIs should use JSON Schema to describe file metadata objects, task structures, permission sets, and webhook payloads.

**SCIM 2.0 — System for Cross-domain Identity Management (RFC 7642–7644)**
- URL: https://datatracker.ietf.org/doc/html/rfc7644
- Standard for automating user provisioning and de-provisioning across systems. Enterprise clients expect client portals to expose a SCIM endpoint so their identity provider can automatically create and disable portal accounts when staff join or leave.

**iCalendar (RFC 5545) / CalDAV (RFC 4791)**
- URL: https://datatracker.ietf.org/doc/html/rfc5545
- Standards for exchanging calendar and scheduling data. Relevant if the client portal includes scheduling or meeting booking features (as in HoneyBook and Moxo), allowing calendar events to sync with Google Calendar or Outlook.

---

### Security & Authentication Standards

**OWASP Top 10:2025**
- URL: https://owasp.org/Top10/2025/
- The authoritative reference for web application security risks. The 2025 edition covers 589 CWEs. For client portals: A01 (Broken Access Control) is the highest risk given complex per-client permission models; A07 (Identification and Authentication Failures) covers session management; A02 (Cryptographic Failures) governs at-rest encryption of documents.

**NIST SP 800-63B — Digital Identity Guidelines: Authentication**
- URL: https://pages.nist.gov/800-63-3/sp800-63b.html
- Defines authentication assurance levels (AAL1–AAL3) and requirements for MFA, password policies, and phishing-resistant authentication. Client portals handling financial or health data should target AAL2 (MFA required) for standard users and AAL3 (hardware token or biometric) for administrators.

**SOC 2 Type II (AICPA TSC)**
- URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-excellence/system-and-organization-controls-soc-suite-of-services
- The de-facto compliance report demanded by B2B SaaS buyers. Based on five Trust Services Criteria: Security, Availability, Processing Integrity, Confidentiality, and Privacy. A Type II report covers a 6–12 month audit period. According to A-lign's 2025 Compliance Survey, SOC 2 is now viewed as a baseline, not a differentiator, for enterprise client portal sales.

**HIPAA Security Rule (45 CFR Part 164)**
- URL: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- US federal law governing the protection of Protected Health Information (PHI). Client portals serving healthcare businesses (therapy practices, dental, medical billing) must sign Business Associate Agreements (BAAs) with customers and implement administrative, physical, and technical safeguards. OCR proposed significant Security Rule updates in January 2025 targeting a final rule in May 2026.

**GDPR (EU) 2016/679**
- URL: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679
- The EU's primary data protection regulation. Client portals processing data of EU residents must establish a lawful basis for processing, implement data subject rights (access, erasure, portability), sign Data Processing Agreements with customers, and report breaches within 72 hours. The EU Data Act (effective September 2025) adds switching-rights and open API interoperability obligations.

**CCPA / CPRA (California)**
- URL: https://oag.ca.gov/privacy/ccpa
- California's consumer privacy law applying to businesses above certain revenue/data-volume thresholds. Requires opt-out of data sale/sharing, data subject request handling, and 24-month records retention. Three new CPRA enforcement mechanisms took effect January 1, 2026 (risk assessments, cybersecurity audits, ADMT rules).

**TLS 1.3 (RFC 8446)**
- URL: https://datatracker.ietf.org/doc/html/rfc8446
- The current standard for transport-layer encryption. Client portals must enforce TLS 1.3 minimum (TLS 1.2 with strong cipher suites as fallback) for all data in transit. Paired with AES-256 for data at rest, this meets the encryption baseline required by ISO 27001, SOC 2, and HIPAA.

---

### MCP Server Specifications

The Model Context Protocol (MCP) is relevant if the client portal exposes an AI-native interface for agents to query document contents, list pending tasks, or trigger file-sharing workflows.

**MCP Specification (Anthropic, 2024–2025)**
- URL: https://modelcontextprotocol.io/docs/specification
- Defines a standard interface for LLM tools, resources, and prompts. A client portal MCP server could expose resources such as `portal://files/{clientId}`, `portal://tasks/{projectId}`, and `portal://messages/{threadId}`, allowing AI agents to act on behalf of service providers — e.g., drafting a client update, summarising document changes, or chasing overdue approvals.

---

## Similar Products — Developer Documentation & APIs

### Copilot (copilot.com)

- **Description:** Modern white-label client portal targeting agencies and consultancies. Offers a public REST API and a Custom Apps SDK for embedding private iframe applications into the portal.
- **API Documentation:** https://docs.copilot.com/reference/introduction
- **SDKs/Libraries:** Node.js / TypeScript SDK (generated from OpenAPI spec); https://docs.copilot.com/docs/custom-apps-setting-up-the-sdk
- **Developer Guide:** https://docs.copilot.com/docs/introduction-to-copilots-api
- **Standards:** REST/JSON; OpenAPI-generated SDK; iFrame embedding via Custom Apps
- **Authentication:** API Key (created in Settings > API); OAuth 2.0 for client SSO; rate-limited to 20 requests/second, 2,000 requests/day

---

### ShareFile (Progress/Citrix)

- **Description:** Enterprise document management and client portal with strong compliance pedigree. REST API follows an OData-influenced model for file and folder operations.
- **API Documentation:** https://api.sharefile.com/
- **SDKs/Libraries:** C# / .NET SDK — https://github.com/citrix/ShareFile-NET ; additional community SDKs available
- **Developer Guide:** https://developer.sharefile.com/gettingstarted/oauth2password
- **Standards:** REST/JSON; OData-influenced resource model; OpenAPI definitions available
- **Authentication:** OAuth 2.0 (authorization code grant recommended for production; password grant for development/testing); session-cookie fallback via `SFAPI_AuthID`

---

### Clinked

- **Description:** White-label client portal and collaboration platform used by 3,000+ businesses. REST API v3 covers groups, files, tasks, messages, and member management.
- **API Documentation:** https://api.clinked.com/docs/index.html
- **SDKs/Libraries:** No official SDK; Python data loader available via dltHub
- **Developer Guide:** https://www.clinked.com/developers
- **Standards:** REST/JSON; HTTPS only; all requests return JSON
- **Authentication:** OAuth 2.0 — Bearer token via `/oauth/token`; supports `password` and `client_credentials` grant types; rate limit: 2,000 requests per 5-minute window per IP

---

### SuiteDash

- **Description:** All-in-one business suite with white-label client portal covering CRM, projects, invoicing, file sharing, and contracts. Moderate API surface area relative to its feature set.
- **API Documentation:** https://help.suitedash.com/article/550-secure-api
- **SDKs/Libraries:** No official SDK; Make.com native integration available — https://apps.make.com/suitedash
- **Developer Guide:** https://help.suitedash.com/category/54-integrations ; Webhooks — https://help.suitedash.com/article/581-webhooks
- **Standards:** REST/JSON; GET/POST/PUT endpoints; interactive Swagger-style docs
- **Authentication:** Public ID + Secret Key (API key pair); rate limits vary by plan (80–20,000 calls/month)

---

### Moxo

- **Description:** AI-powered workflow orchestration and client interaction platform with embeddable SDKs for web and mobile.
- **API Documentation:** https://support.moxo.com/hc/en-us/articles/27594999829645-Overview-of-Integrations
- **SDKs/Libraries:** Android, iOS, and Web SDKs for embedding portal components; REST APIs and webhooks for CRM/ERP sync
- **Developer Guide:** https://ryanwalpole.com/developer/moxo/docs (third-party mirror of technical docs)
- **Standards:** REST/JSON; webhook events for real-time data sync
- **Authentication:** OAuth 2.0; API key for server-to-server integration

---

### Onehub

- **Description:** Secure file sharing and virtual data room platform with strong audit trails and permission controls. Minimal public API but supports webhook notifications.
- **API Documentation:** https://developer.onehub.com/ (limited public surface)
- **SDKs/Libraries:** Not publicly documented
- **Developer Guide:** Zapier integration available; direct REST API for workspace and file management
- **Standards:** REST/JSON
- **Authentication:** API Key; OAuth 2.0 for SSO integrations

---

### Zendesk (adjacent: customer support portal)

- **Description:** Broad customer service platform with a self-service portal and Help Center. Extensive REST API covering tickets, users, organisations, and content.
- **API Documentation:** https://developer.zendesk.com/api-reference/
- **SDKs/Libraries:** Ruby, Python, Node.js, Java, Go — https://developer.zendesk.com/documentation/developer-tools/sdks/
- **Developer Guide:** https://developer.zendesk.com/documentation/
- **Standards:** REST/JSON; OpenAPI 3.0 definitions published; webhooks for event-driven integrations
- **Authentication:** API Token, OAuth 2.0, Basic Auth; JWT for SSO into the customer portal

---

## Notes

**Emerging standards to monitor:**

- **EU Data Act (effective September 2025):** Mandates switching rights and open API interoperability for cloud services. Client portal vendors may need to expose standardised data export endpoints (machine-readable, portable formats) and guarantee customer data handover within two months of contract termination.

- **OpenAPI 3.2:** In active development as of 2026. Introduces refinements to webhook and async API descriptions. Client portal API documentation should be authored against OAS 3.1 now, with a clear migration path to 3.2.

- **FIDO2 / Passkeys adoption:** The W3C WebAuthn Level 3 specification is in development. Passkeys are rapidly becoming the default passwordless credential across major platforms. Client portals should plan to support passkey-based login as a first-class option, meeting both NIST AAL2 and WCAG 3.3.8 requirements in a single implementation.

- **SCIM 2.0 adoption gap:** Despite being a 2015 standard, SCIM is absent or incomplete in most mid-market client portal products (SuiteDash, Clinked, Moxo). This represents a meaningful integration gap for enterprise buyers who require automated user lifecycle management.

- **MCP as integration surface:** As enterprise customers begin deploying AI agents internally, exposing portal data via a Model Context Protocol server provides a differentiated integration path that REST webhooks cannot easily replicate.
