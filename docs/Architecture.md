# **B2B Vendor & Procurement Platform — Project Architecture**

Let's design this as a **microservices-based monorepo**, where all frontend applications and backend services live in one Git repository but can be developed, tested, and deployed independently.

We'll use the technologies we have discussed:

- **Frontend:** Angular 17+ with Module Federation.
- **Authentication:** Java + Spring Boot.
- **Other backend services:** Node.js + TypeScript, without NestJS.
- **Database:** PostgreSQL and MongoDB where appropriate.
- **Supporting tools:** Redis and Docker.
- **Communication:** REST APIs initially. No Kafka.

My recommendation is to start with six core backend services rather than building too many services at once.

## **1. High-level architecture**

**Angular Micro-Frontend Application**

Host · Admin · Employee · Procurement · Vendor · Finance

HTTPS / REST

**API Gateway**

Routing · Request validation · Rate limiting

**Auth Service**

Spring Boot

Login, JWT, RBAC

**Organization Service**

Node.js

Companies, employees

**Vendor Service**

Node.js

Vendor profiles, approval

**Procurement Service**

Spring Boot

Requests, approvals, orders

**Document Service**

Node.js

Quotations, invoices, files

**Payment Service**

Spring Boot

Invoices, payment records

**Notification Service**

Node.js

Email and in-app notifications

**PostgreSQL**

Business data

**MongoDB**

Flexible data, if needed

**Redis**

Caching

Object storage holds uploaded documents and files.

The diagram shows logical components. Notification is a separate service used by the other services; it is not a step that every request must pass through.

## **2. What is the responsibility of each service?**

| Service      | Owns                     | Main functionality                               |
| ------------ | ------------------------ | ------------------------------------------------ |
| Auth         | Identity and credentials | Login, registration, JWT, roles                  |
| Organization | Company information      | Companies, departments, employees                |
| Vendor       | Vendor information       | Vendor onboarding, profiles, approval            |
| Procurement  | Purchase lifecycle       | Requests, approvals, quotations, purchase orders |
| Document     | File management          | Upload, download, versions, permissions          |
| Payment      | Financial records        | Invoice verification, payments, refunds          |
| Notification | Communication            | Emails and in-app alerts                         |

**Important:** The Procurement Service owns the purchase workflow. The Document Service owns files, not the purchase orders themselves. The Payment Service owns payment records, not purchase requests.

## **3. How services communicate**

Initially, we will use REST APIs.

For example:

1. Employee submits a purchase request.
2. Angular calls the Procurement Service through the API Gateway.
3. Procurement saves the request.
4. Procurement asks the Notification Service to notify the manager.
5. Manager opens the application and approves the request.
6. Procurement updates the request status.
7. Notification Service sends an approval notification.

For reliability, we can later add an outbox and background-worker pattern so that a temporary notification failure does not lose an important event.

## **4. Monorepo folder structure**

I recommend keeping the folders service-specific, not technology-specific. Each service owns its own source code, configuration, tests, Dockerfile and documentation.

```
b2b-procurement-platform/
│
├── frontend/
│   ├── shell/
│   │
│   ├── admin-portal/
│   ├── employee-portal/
│   ├── procurement-portal/
│   ├── vendor-portal/
│   ├── finance-portal/
│   │
│   └── shared/
│       ├── ui-components/
│       ├── auth/
│       ├── api-client/
│       └── utilities/
│
├── backend/
│   │
│   ├── auth-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── organization-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── vendor-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── procurement-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── document-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── payment-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   └── notification-service/
│       ├── src/
│       ├── tests/
│       ├── Dockerfile
│       └── README.md
│
├── infrastructure/
│   ├── docker/
│   ├── database/
│   ├── redis/
│   └── gateway/
│
├── docs/
│   ├── architecture/
│   ├── api-specifications/
│   ├── database-design/
│   └── business-workflows/
│
├── docker-compose.yml
└── README.md
```

This is the repository-level structure. Each backend service will have its own internal architecture.

For example, the Procurement Service could look like this:

```
procurement-service/
│
├── src/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── entities/
│   ├── dto/
│   ├── validators/
│   ├── middleware/
│   ├── clients/
│   ├── events/
│   ├── config/
│   └── app.ts
│
├── tests/
├── Dockerfile
└── README.md
```

The Node.js services can use this structure with TypeScript and Express. The Spring Boot services will use their normal controller, service, repository, entity and configuration packages.

## **5. Database architecture**

Each service should own its data. Other services should not directly access its tables.

**Auth Service — PostgreSQL**

- users
- credentials
- roles
- user_roles
- refresh_tokens

  **Organization Service — PostgreSQL**
- organizations
- departments
- organization_members

  **Vendor Service — PostgreSQL**
- vendors
- vendor_contacts
- vendor_categories
- vendor_approvals

  **Procurement Service — PostgreSQL**
- purchase_requests
- approval_steps
- quotations
- purchase_orders
- purchase_order_items

  **Document Service — MongoDB + Object Storage**
- document metadata
- document versions
- access references

Actual file contents live in object storage, not in MongoDB.

**Payment Service — PostgreSQL**

- invoices
- payments
- payment_transactions
- refunds

  **Notification Service — MongoDB or PostgreSQL**
- notifications
- notification_templates
- delivery_attempts

We don't need to introduce both PostgreSQL and MongoDB everywhere. PostgreSQL can handle most of the product. MongoDB is optional for document metadata or notification data if we have a genuine need for flexible schemas.

## **6. Complete business interaction between services**

Let's follow one purchase request through our architecture.

Payment ServiceNotification ServiceDocument ServiceVendor ServiceProcurement ServiceOrganization ServiceAuth ServiceAngularPayment ServiceNotification ServiceDocument ServiceVendor ServiceProcurement ServiceOrganization ServiceAuth ServiceAngular#chatgpt-mermaid-\_r_9g3\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_9g3\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_9g3\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_9g3\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_9g3\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_9g3\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_9g3\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_9g3\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_9g3\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_9g3\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_9g3\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_9g3\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_9g3\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_9g3\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_9g3\_ p{margin:0;}#chatgpt-mermaid-\_r_9g3\_ .actor{stroke:rgb(31, 78, 148);fill:rgb(9, 23, 44);stroke-width:1;}#chatgpt-mermaid-\_r_9g3\_ rect.actor.outer-path[data-look="neo"]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ rect.note[data-look="neo"]{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ text.actor>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_9g3\_ .actor-line{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_9g3\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r_9g3\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_9g3\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_9g3\_ [id$="-arrowhead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_9g3\_ .sequenceNumber{fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_9g3\_ [id$="-sequencenumber"]{fill:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_9g3\_ [id$="-crosshead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_9g3\_ .messageText{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_9g3\_ .labelBox{stroke:rgba(255, 255, 255, 0.15);fill:rgb(0, 0, 0);filter:none;}#chatgpt-mermaid-\_r_9g3\_ .labelText,#chatgpt-mermaid-\_r_9g3\_ .labelText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_9g3\_ .loopText,#chatgpt-mermaid-\_r_9g3\_ .loopText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_9g3\_ .sectionTitle,#chatgpt-mermaid-\_r_9g3\_ .sectionTitle>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_9g3\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(255, 255, 255, 0.15);fill:rgba(255, 255, 255, 0.15);}#chatgpt-mermaid-\_r_9g3\_ .note{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_9g3\_ .noteText,#chatgpt-mermaid-\_r_9g3\_ .noteText>tspan{fill:rgb(237, 237, 237);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r_9g3\_ .activation0{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_9g3\_ .activation1{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_9g3\_ .activation2{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_9g3\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r_9g3\_ .actorPopupMenuPanel{position:absolute;fill:rgb(9, 23, 44);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r_9g3\_ .actor-man circle,#chatgpt-mermaid-\_r_9g3\_ line{fill:rgb(9, 23, 44);stroke-width:2px;}#chatgpt-mermaid-\_r_9g3\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_9g3\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_9g3\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_9g3\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_9g3\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_9g3\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_9g3\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_9g3\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Manager approves requestVendor submits quotationProcurement selects vendorVendor delivers and submits invoiceEmployeeLoginAuthenticateJWT tokenCreate purchase requestSubmit requestValidate organization membershipMembership validRequest createdNotify managerConfirmation notificationGet approved vendorsVendor listStore quotation documentStore purchase order documentVerify and record paymentNotify payment statusEmployee

This is a simplified interaction diagram. In the actual implementation, we will define API contracts, authorization checks and ownership rules for each interaction.

## **7. Important architecture decisions**

Before development, let's establish a few rules:

| Concern               | Our approach                                          |
| --------------------- | ----------------------------------------------------- |
| Authentication        | JWT access tokens and secure refresh-token handling   |
| Authorization         | Role-based permissions plus organization-level access |
| Multi-tenancy         | Every company-owned record has an organization ID     |
| Service communication | REST initially                                        |
| Notifications         | Separate service with retry handling                  |
| Documents             | Object storage with metadata and access control       |
| Payments              | Sandbox gateway integration initially                 |
| Deployment            | Independent Docker containers                         |
| API versioning        | `/api/v1/...`                                         |
| Database              | Separate ownership for each service                   |

One important multi-tenant rule: every request must be authorized against the user's organization. Simply receiving an `organizationId` from the frontend is not sufficient.

## **8. Development order**

Don't develop all the services simultaneously. Build one complete business workflow at a time.

1. **Auth Service**

   Start here

   Complete registration, login, JWT, roles, permissions and organization-aware access.
2. **Organization Service**

   Create companies, departments, employee invitations and memberships.
3. **Vendor Service**

   Register vendors, manage vendor profiles and approve vendors.
4. **Procurement Service**

   Build purchase requests, approval workflows, quotations and purchase orders.
5. **Document Service**

   Implement file uploads, secure downloads and document versioning.
6. **Notification Service**

   Send emails and in-app notifications for important business events.
7. **Payment Service**

   Manage invoices, payment records and sandbox payment integration.
8. **Micro-frontends and integration**

   Complete the role-specific Angular portals and integrate all services.

## **9. What I recommend we build first**

Our first milestone should be:

## **Milestone 1: Company registration and login**

**Business scenario**

A new company, ABC Technologies, wants to start using our platform.

1. Company admin registers an account.
2. Organization is created.
3. Admin receives login credentials or completes account verification.
4. Admin logs in.
5. Admin invites employees.
6. Employees log in with their assigned permissions.

**Services involved:**

- Auth Service
- Organization Service
- Angular frontend

This is a good starting point because it establishes the identity and company foundation needed by every other business workflow.

**One architectural decision to settle before coding:** I recommend we implement the Auth Service first using Spring Boot, just as you did in your MarketFlow project, and then connect it to the Organization Service.&#x20;

# chatgpt link https://chatgpt.com/s/t_6b2026b63cbc81918155215322bf5635