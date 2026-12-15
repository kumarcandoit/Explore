# Explore — Salesforce Engineering Portfolio

**Yash Kumar · Salesforce Solution Architect | Technical Consultant | Engineer**

A personal engineering portfolio showcasing Salesforce architecture, platform engineering, enterprise integrations, digital experiences and applied AI. Explore combines technical case studies with interactive architecture blueprints, workflow simulations and a live Agentforce knowledge assistant.

[Explore the live portfolio](https://kumarcandoit.github.io/Explore/) · [Browse all projects](https://kumarcandoit.github.io/Explore/projects) · [LinkedIn](https://www.linkedin.com/in/kumarcandoit/) · [Download CV](assets/Yash-Kumar-Salesforce-Solution-Architect.pdf)

## Engineering scope

| Area | Technologies and capabilities showcased |
| --- | --- |
| Architecture & security | Solution design, data architecture, sharing and visibility, access management |
| AI & analytics | Salesforce Agentforce, grounded knowledge retrieval, CRM Analytics, marketing orchestration |
| Integrations & data | REST APIs, ETL, Stripe, DocuSign, DBSync, QuickBooks, HubSpot, Slack, n8n, Zapier |
| Platform engineering | Apex, Lightning Web Components (LWC), OmniStudio, Salesforce Flow, Visualforce, SLDS |
| Digital experience | Education Cloud, Experience Cloud, digital admissions and portal modernization |
| Revenue & delivery | Salesforce CPQ, document generation, CI/CD and release management |

## Selected work

The portfolio contains 17 visible project case studies. Their individual pages describe implementation details, solution designs and project scope; not every case study represents a completed production deployment.

| Project | Technical scope |
| --- | --- |
| [Modernizing Salesforce CRM for higher education.](https://kumarcandoit.github.io/Explore/projects.html#migration) | Enterprise data migration, digital admissions, payment integration and document automation. |
| [Salesforce Stripe Integration with Payment Intents](https://kumarcandoit.github.io/Explore/projects.html#stripe) | Secure payment processing, transaction management and custom LWC checkout. |
| [One campus. One connected digital experience.](https://kumarcandoit.github.io/Explore/projects.html#portal) | PeopleSoft to Experience Cloud migration with multi-constituent personalization. |
| [Streamlining complex sales and revenue operations.](https://kumarcandoit.github.io/Explore/projects.html#cpq) | Salesforce CPQ for product configuration, commercial pricing, contract management and subscription lifecycle automation. |
| [Modernizing enterprise document generation.](https://kumarcandoit.github.io/Explore/projects.html#docusign) | Migration from Conga Composer to DocuSign Gen for Salesforce. |
| [Connecting expense management with accounting operations.](https://kumarcandoit.github.io/Explore/projects.html#quickbooks) | Custom Salesforce expense management powered by DBSync middleware and QuickBooks Online. |
| [Engineering intelligent, adaptive marketing journeys.](https://kumarcandoit.github.io/Explore/projects.html#marketing) | Agentforce-powered lead qualification, behavioral personalization and adaptive marketing orchestration. |
| [Modernizing legacy Salesforce experiences.](https://kumarcandoit.github.io/Explore/projects.html#lightning) | Visualforce to Lightning Web Components migration, interface modernization and Salesforce Lightning Design System adoption. |
| [Connecting marketing intelligence with sales operations.](https://kumarcandoit.github.io/Explore/projects.html#hubspot) | Bi-directional CRM synchronization, lead lifecycle management and marketing-to-sales automation. |
| [Engineering intelligent agents for enterprise operations.](https://kumarcandoit.github.io/Explore/projects.html#agentforce) | Salesforce Agentforce, grounded AI reasoning, custom agent actions and business process automation. |
| [Engineering reliable enterprise data migrations.](https://kumarcandoit.github.io/Explore/projects.html#data) | SQL-driven data transformation, ETL pipelines, Salesforce API integration and post-migration reconciliation. |
| [Transforming data into business intelligence.](https://kumarcandoit.github.io/Explore/projects.html#analytics) | Salesforce CRM Analytics, advanced data preparation, interactive dashboards and contextual business insights. |
| [Salesforce OmniStudio & Dynamic Document Generation](https://kumarcandoit.github.io/Explore/projects.html#omni) | OmniStudio-driven business processes, custom Apex services and server-side document generation. |
| [Salesforce DevOps and Automated Release Management.](https://kumarcandoit.github.io/Explore/projects.html#devops) | Source-driven development, CI/CD pipelines, automated deployment validation and controlled production releases. |
| [Connecting sales, contracts and billing through n8n.](https://kumarcandoit.github.io/Explore/projects.html#n8n) | Salesforce and Stripe synchronization, automated contract management and provisioning-driven invoicing. |
| [Recruitment intake and CRM workflow automation.](https://kumarcandoit.github.io/Explore/projects.html#zapier) | Candidate data synchronization, application processing and recruitment automation. |
| [Bringing Salesforce business operations into Slack.](https://kumarcandoit.github.io/Explore/projects.html#slack) | Event-driven notifications, contextual CRM collaboration and automated business workflows within Slack. |

## The Lab — interactive engineering experiences

### Architecture Explorer

Five solution blueprints illustrate platform boundaries, integration points and architectural decisions:

- Experience Cloud
- Enterprise Data
- AI & Agentic Systems
- Environment & Release
- Revenue Lifecycle

### Flow Builder

Five interactive workflow use cases demonstrate business automation and conditional process design:

- Enterprise Customer Onboarding
- Critical Incident Escalation
- Commercial Exception Approval
- Event-Driven Order Reconciliation
- Guided Asset Replacement

### Integration Studio

Explore Stripe payment synchronization, DocuSign document generation, DBSync and QuickBooks expense synchronization, Slack commercial approvals and an integration playground.

These interactive workflows and architecture experiences are demonstrations, not connected production business systems. They use fictional or simulated data.

## NOVA — Agentforce commerce assistant

NOVA is an independent portfolio engineering project demonstrating a live public product and policy assistant powered by Salesforce Agentforce. The browser communicates with a separately hosted Python backend; Salesforce credentials and service-side controls are not part of this public repository.

![NOVA system architecture](assets/nova-system-final.svg)

### Request lifecycle

1. The browser submits a product or policy question over HTTPS to the NOVA backend on Render.
2. The backend manages API orchestration, authentication, session isolation and usage controls.
3. Salesforce Agentforce retrieves relevant commerce knowledge and generates a grounded response.
4. The frontend renders the response, including supported product cards, structured comparisons and formatted text.

The frontend calls `POST /api/chat` and `POST /api/reset`. Conversation handles are retained in JavaScript memory and sent using the `X-Nova-Session` header. Requests omit browser credentials. The public configuration contains only the approved HTTPS backend origin.

**Public capability boundary:** Product discovery, comparisons and documented policies. Customer-specific records, identity verification, order tracking, return execution and transactional operations are not available in the hosted public agent. Architecture illustrations of private capabilities are not evidence that those capabilities are exposed publicly.

## Frontend architecture and technology stack

- HTML, CSS and vanilla JavaScript; no frontend package installation or build step required.
- GitHub Pages static hosting, with relative asset and iframe references.
- Canvas-based hero visualization, light/dark theme and motion controls.
- Hash-based project detail routing and category filtering.
- Embedded architecture, Flow Builder and integration experiences.
- Formspree contact form and downloadable resume.
- Separate HTTPS integration with the NOVA backend.

## Repository structure

```text
Explore/
├── index.html                       # Main portfolio and Lab
├── projects.html                    # Project gallery and case studies
├── hero-sphere.html                 # Interactive hero visualization
├── experiences.html                 # Business experience simulations
├── architecture-explorer.html       # Architecture blueprint navigation
├── architecture-*.html              # Individual architecture blueprints
├── flow-explorer.html               # Flow use case navigation
├── flow-*.html                      # Interactive workflow demonstrations
├── integration-studio.html          # Integration experience navigation
├── integration-studio-builder.html  # Integration playground
├── *-synchronization.html           # Payment and accounting experiences
├── docusign-document-generation.html
├── slack-commercial-approval.html
├── nova-config.js                   # Public backend origin
├── nova-lab.js                      # NOVA interface and API client
├── nova-lab.css                     # NOVA interface styling
├── assets/                         # Visuals, credentials, portrait and CV
├── .nojekyll                       # Static GitHub Pages publishing
└── README.md
```

## Local development

Requires Git and Python 3. No Node.js dependency installation or compilation is needed.

```bash
git clone https://github.com/kumarcandoit/Explore.git
cd Explore
python3 -m http.server 8000
```

Open `http://localhost:8000/`. For direct local access to the projects gallery, use `http://localhost:8000/projects.html`; Python's basic HTTP server does not resolve the extensionless `/projects` route used on GitHub Pages.

NOVA requires network connectivity and a backend that explicitly permits the development origin. The static frontend alone does not provide live Agentforce responses. Local contact form submissions may reach the configured external form service.

## Deployment

The portfolio is served as a GitHub Pages project site at `https://kumarcandoit.github.io/Explore/`. Static HTML, JavaScript, CSS and assets are published without a frontend build pipeline. The NOVA backend is deployed separately.

Before publishing, verify navigation, project images, iframe experiences, responsive layout and the resume download. Live NOVA acceptance checks are separate from static-site validation.

## Security and operating boundaries

- Keep Salesforce credentials, Redis credentials, review codes and visitor session tokens out of the public repository.
- Do not bypass the backend's origin validation, public-mode restrictions or durable usage quotas.
- Public knowledge responses are distinct from restricted or transactional capabilities.
- Do not enter sensitive customer information into the public demonstration.
- The portfolio is an engineering showcase; simulations and architecture proposals are not production service guarantees.

## Author

**Yash Kumar** — Salesforce Solution Architect, Technical Consultant and Engineer.

[Portfolio](https://kumarcandoit.github.io/Explore/) · [LinkedIn](https://www.linkedin.com/in/kumarcandoit/)
