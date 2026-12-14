Understood. We'll remove **NestJS** completely.

One important distinction: **Angular is a frontend framework, not a backend framework.** So our technology allocation will be:

- **Frontend:** Angular + Module Federation (Micro Frontends).
- **Backend – Java services:** Java + Spring Boot.
- **Backend – Node.js services:** Node.js + TypeScript, without NestJS. We can use Node.js directly or a lightweight framework later.

## **1. Final technology allocation**

### **Java + Spring Boot**

| # | Service                      | Responsibilities                                                                           |
| - | ---------------------------- | ------------------------------------------------------------------------------------------ |
| 1 | Identity & Access Management | Registration, login, authentication, authorization, roles, permissions, JWT, sessions, MFA |
| 2 | Organization & Tenant        | Organizations, tenants, memberships, invitations                                           |
| 3 | Payment                      | Payments, refunds, transactions                                                            |
| 4 | Subscription & Billing       | Plans, subscriptions, renewals, billing cycles                                             |
| 5 | Financial Management         | Ledger, accounting, balances, reconciliation                                               |
| 6 | Order Management             | Orders, order lifecycle, cancellations                                                     |
| 7 | Inventory Management         | Stock, reservations, availability                                                          |
| 8 | Workflow & Approval          | Business workflows, approvals, state transitions                                           |

### **Node.js + TypeScript**

| #  | Service                            | Responsibilities                            |
| -- | ---------------------------------- | ------------------------------------------- |
| 1  | API Gateway                        | Routing, rate limiting, request aggregation |
| 2  | User Management                    | Profiles, preferences, contact information  |
| 3  | Notification                       | Email, SMS, WhatsApp, push, in-app          |
| 4  | Communication                      | Chat, conversations, messaging              |
| 5  | Document Management                | Uploads, downloads, metadata, versions      |
| 6  | Integration Management             | Third-party APIs and integrations           |
| 7  | Webhook Management                 | Webhook registration, delivery, retries     |
| 8  | Background Job & Scheduler         | Jobs, queues, scheduling                    |
| 9  | Audit & Activity                   | Activity history, security audit records    |
| 10 | Search                             | Indexing, search, filtering                 |
| 11 | Analytics & Reporting              | Reports, dashboards, metrics                |
| 12 | AI & Intelligent Processing        | AI integrations, AI workflows               |
| 13 | Configuration & Feature Management | Settings, feature flags                     |
| 14 | Customer Support                   | Tickets, complaints, support                |
| 15 | Invoice Generation                 | Invoice and PDF generation                  |
| 16 | Shipping & Delivery                | Shipping and tracking                       |
| 17 | Product Catalogue                  | Products and categories                     |
| 18 | Promotion & Discount               | Coupons and discounts                       |
| 19 | Review & Rating                    | Reviews and ratings                         |

## **2. Final monorepo structure**

```

core-platform/
│
├── frontend/
│   ├── shell/
│   ├── authentication/
│   ├── admin/
│   ├── user/
│   ├── organization/
│   └── commerce/
│
├── services/
│   ├── api-gateway/
│   │
│   ├── identity-access-management/
│   ├── organization-tenant/
│   ├── user-management/
│   │
│   ├── notification/
│   ├── communication/
│   ├── document-management/
│   ├── integration-management/
│   ├── webhook-management/
│   │
│   ├── payment/
│   ├── subscription-billing/
│   ├── financial-management/
│   ├── invoice-generation/
│   │
│   ├── order-management/
│   ├── inventory-management/
│   ├── product-catalogue/
│   ├── shipping-delivery/
│   ├── promotion-discount/
│   ├── review-rating/
│   │
│   ├── workflow-approval/
│   ├── background-job-scheduler/
│   ├── audit-activity/
│   ├── search/
│   ├── analytics-reporting/
│   ├── ai-intelligent-processing/
│   └── customer-support/
│
├── shared/
│   ├── api-contracts/
│   ├── event-contracts/
│   └── standards/
│
├── infrastructure/
│   ├── databases/
│   ├── messaging/
│   ├── caching/
│   ├── storage/
│   └── monitoring/
│
├── deployment/
├── scripts/
├── tests/
├── docs/
│
├── README.md
└── CONTRIBUTING.md

```

**Final stack:**

**Frontend**

Angular

Angular + Module Federation

**Backend 1**

Java

Java + Spring Boot

**Backend 2**

Node.js

Node.js + TypeScript (no NestJS)

We'll maintain this technology separation throughout CorePlatform.