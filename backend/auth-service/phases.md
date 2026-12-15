# **Auth Service Implementation Plan — Spring Boot**

For our **B2B Vendor & Procurement Management Platform**, we'll build the Auth Service as the foundation of the entire backend architecture.

We'll implement it using Java 21, Spring Boot, Spring Security, Spring Data JPA and PostgreSQL.

The goal is not just to build a registration and login API. We want an authentication service that supports:

1. User registration and login.
2. Secure password storage.
3. JWT access-token generation and validation.
4. Refresh-token rotation and logout.
5. Role-based access control (RBAC).
6. Organization-level authorization (multi-tenancy).
7. Email verification and password reset.
8. Secure communication with other microservices.
9. Unit, integration and security testing.

We'll build this incrementally. We won't implement everything in one go.

Since you've already worked on a Spring Boot authentication project in MarketFlow, we can reuse the concepts you learned, but we'll design the security model around our new B2B business requirements.&#x20;

## **1. Technology stack**

| Component           | Technology                                           |
| ------------------- | ---------------------------------------------------- |
| Language            | Java 21                                              |
| Framework           | Spring Boot                                          |
| Security            | Spring Security                                      |
| Authentication      | JWT                                                  |
| Token library       | Spring Security OAuth2 Resource Server / Nimbus JOSE |
| ORM                 | Spring Data JPA                                      |
| Database            | PostgreSQL                                           |
| Password hashing    | BCrypt or Argon2id                                   |
| Validation          | Jakarta Bean Validation                              |
| Database migrations | Flyway                                               |
| Testing             | JUnit 5, Mockito                                     |
| Integration testing | Spring Boot Test, Testcontainers                     |
| Build tool          | Maven                                                |
| API documentation   | OpenAPI / Swagger                                    |

## **2. Understand the Auth Service responsibilities**

Before writing code, let's define what this service owns.

## **Auth Service**

**Authentication**

Who is the user?

- Registration
- Login
- Logout
- Access-token issuance
- Refresh-token management

**Authorization**

What is the user allowed to do?

- Roles
- Permissions
- Role assignment
- Permission validation

**Account Security**

How do we protect the account?

- Password hashing
- Email verification
- Password reset
- Account locking
- Session management

**Multi-Tenant Identity**

Which company does the user belong to?

- Organization membership
- Organization-specific roles
- Tenant context

An important architectural decision: Auth owns user identity, credentials, roles and permissions. Organization Service owns company profiles, departments and business information.

We should not duplicate the entire organization database inside Auth.

## **3. Define the database design**

Let's first understand which tables we need.

### **3.1 Users table**

Stores user identity and credentials.

| Column         | Type      | Description              |
| -------------- | --------- | ------------------------ |
| id             | UUID      | Primary key              |
| email          | VARCHAR   | Unique email             |
| password_hash  | VARCHAR   | Hashed password          |
| first_name     | VARCHAR   | First name               |
| last_name      | VARCHAR   | Last name                |
| status         | ENUM      | PENDING, ACTIVE, BLOCKED |
| email_verified | BOOLEAN   | Verification status      |
| created_at     | TIMESTAMP | Creation date            |
| updated_at     | TIMESTAMP | Update date              |

Never store plain-text passwords.

### **3.2 Roles table**

Stores application roles.

| id | name                | Description            |
| -- | ------------------- | ---------------------- |
| 1  | PLATFORM_ADMIN      | Platform administrator |
| 2  | COMPANY_ADMIN       | Company administrator  |
| 3  | PROCUREMENT_MANAGER | Procurement manager    |
| 4  | EMPLOYEE            | Regular employee       |
| 5  | FINANCE_MANAGER     | Finance manager        |
| 6  | VENDOR_ADMIN        | Vendor administrator   |

These are initial examples, not a fixed list.

### **3.3 Permissions table**

Stores granular actions.

| id | permission               |
| -- | ------------------------ |
| 1  | USER_CREATE              |
| 2  | USER_READ                |
| 3  | USER_UPDATE              |
| 4  | VENDOR_APPROVE           |
| 5  | PURCHASE_REQUEST_CREATE  |
| 6  | PURCHASE_REQUEST_APPROVE |
| 7  | PURCHASE_ORDER_CREATE    |
| 8  | INVOICE_VIEW             |
| 9  | PAYMENT_PROCESS          |

### **3.4 Relationship tables**

We need the following:

- `user_roles`
- `role_permissions`
- `user_organizations`
- `refresh_tokens`
- `password_reset_tokens`
- `email_verification_tokens`

For a multi-tenant platform, roles should be assignable within an organization.

For example:

**Organization A**

Employee 1

COMPANY_ADMIN

Employee 2

EMPLOYEE

Employee 3

PROCUREMENT_MANAGER

The same person could belong to another organization with a different role.

Therefore, instead of assigning all roles directly to a user globally, we should support organization-specific role assignments.

A useful relationship is:

```
User
  |
  | 1:N
  |
UserOrganization
  |
  | N:1
  |
Organization

UserOrganization
  |
  | N:M
  |
Role
  |
  | N:M
  |
Permission
```

The Organization Service remains the source of truth for company details. Auth can store the organization ID and membership/authorization information needed for access control.

## **4. JWT authentication architecture**

This is one of the most important parts of our implementation.

First, understand the difference between the two tokens.

**Access Token**

Short-lived

- Used to access protected APIs.
- Sent with API requests.
- Contains identity and selected authorization claims.
- Recommended lifetime: 5–10 minutes.

**Refresh Token**

Longer-lived

- Used to obtain a new access token.
- Stored securely.
- Recommended initial lifetime: 7–30 days, depending on session policy.
- Rotated whenever used.

### **4.1 How JWT authentication works**

Other MicroservicePostgreSQLAuth ServiceAngularOther MicroservicePostgreSQLAuth ServiceAngular#chatgpt-mermaid-\_r_11k\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_11k\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_11k\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_11k\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_11k\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_11k\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_11k\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_11k\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_11k\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_11k\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_11k\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_11k\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_11k\_ p{margin:0;}#chatgpt-mermaid-\_r_11k\_ .actor{stroke:rgb(31, 78, 148);fill:rgb(9, 23, 44);stroke-width:1;}#chatgpt-mermaid-\_r_11k\_ rect.actor.outer-path[data-look="neo"]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ rect.note[data-look="neo"]{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ text.actor>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_11k\_ .actor-line{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_11k\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r_11k\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_11k\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_11k\_ [id$="-arrowhead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_11k\_ .sequenceNumber{fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_11k\_ [id$="-sequencenumber"]{fill:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_11k\_ [id$="-crosshead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_11k\_ .messageText{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_11k\_ .labelBox{stroke:rgba(255, 255, 255, 0.15);fill:rgb(0, 0, 0);filter:none;}#chatgpt-mermaid-\_r_11k\_ .labelText,#chatgpt-mermaid-\_r_11k\_ .labelText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_11k\_ .loopText,#chatgpt-mermaid-\_r_11k\_ .loopText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_11k\_ .sectionTitle,#chatgpt-mermaid-\_r_11k\_ .sectionTitle>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_11k\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(255, 255, 255, 0.15);fill:rgba(255, 255, 255, 0.15);}#chatgpt-mermaid-\_r_11k\_ .note{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_11k\_ .noteText,#chatgpt-mermaid-\_r_11k\_ .noteText>tspan{fill:rgb(237, 237, 237);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r_11k\_ .activation0{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_11k\_ .activation1{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_11k\_ .activation2{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_11k\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r_11k\_ .actorPopupMenuPanel{position:absolute;fill:rgb(9, 23, 44);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r_11k\_ .actor-man circle,#chatgpt-mermaid-\_r_11k\_ line{fill:rgb(9, 23, 44);stroke-width:2px;}#chatgpt-mermaid-\_r_11k\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_11k\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_11k\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_11k\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}UserEnter email and passwordPOST /loginFind userUser details and password hashVerify passwordGenerate access JWTGenerate refresh tokenStore refresh token hashAccess token + refresh cookieRequest with Bearer access tokenVerify JWT signature and claimsProtected resourceUser

### **4.2 Access-token structure**

A JWT contains three parts:

```
HEADER.PAYLOAD.SIGNATURE
```

Example decoded payload:

```
{
  "sub": "user-uuid",
  "iss": "b2b-auth-service",
  "aud": "b2b-platform",
  "iat": 1797280000,
  "exp": 1797280600,
  "jti": "unique-token-id",
  "org_id": "organization-uuid",
  "roles": ["COMPANY_ADMIN"]
}
```

Explanation:

| Claim  | Purpose                      |
| ------ | ---------------------------- |
| sub    | User ID                      |
| iss    | Token issuer                 |
| aud    | Intended audience            |
| iat    | Issued time                  |
| exp    | Expiration                   |
| jti    | Unique token ID              |
| org_id | Selected organization        |
| roles  | Relevant authorization roles |

JWT payloads are encoded, not encrypted. Never include passwords, secrets or sensitive personal information in them.

### **4.3 JWT signing strategy**

For our microservice architecture, I recommend **asymmetric signing using RSA or EC keys**.

Why?

Suppose we have:

- Auth Service (Spring Boot)
- Procurement Service (Spring Boot)
- Vendor Service (Node.js)
- Payment Service (Spring Boot)

If every service shares one secret key, every service that can validate a token can also potentially issue tokens.

With asymmetric signing:

**Auth Service**

Private key signs JWT tokens.

Signed JWT + public JWKS endpoint

**Procurement**

Public key

**Vendor**

Public key

**Payment**

Public key

Services validate signatures using public keys. Only Auth has access to the signing private key.

We will use Spring Security OAuth2 Resource Server support to validate JWTs rather than writing a custom JWT validation filter.

### **4.4 Refresh-token handling**

Refresh tokens need additional security.

Recommended approach:

1. Generate a cryptographically random refresh token.
2. Send it in a Secure, HttpOnly cookie.
3. Store only its SHA-256 hash in PostgreSQL.
4. When refreshed, validate the hash and expiration.
5. Revoke the old token.
6. Generate and store a new refresh token hash.
7. Detect reuse of a previously rotated token and revoke the affected token family.

Suggested database structure:

```
refresh_tokens
--------------
id
user_id
token_hash
family_id
expires_at
revoked_at
replaced_by_token_id
created_at
```

We should also implement CSRF protection for cookie-based refresh endpoints. An HttpOnly cookie cannot be read by JavaScript, which reduces token theft through XSS, but cookie authentication introduces CSRF considerations.

For access tokens, prefer keeping them in memory on the Angular side rather than persistent localStorage.

## **5. Implement Role-Based Access Control (RBAC)**

RBAC means granting access according to a user's role.

For example:

| Functionality            | Company Admin | Employee | Procurement Manager | Finance |
| ------------------------ | ------------- | -------- | ------------------- | ------- |
| Manage employees         | Yes           | No       | No                  | No      |
| Create purchase request  | Yes           | Yes      | Yes                 | No      |
| Approve purchase request | Yes           | No       | Yes                 | No      |
| Manage vendors           | Yes           | No       | Yes                 | No      |
| View invoices            | Yes           | No       | No                  | Yes     |
| Process payments         | Yes           | No       | No                  | Yes     |

### **5.1 Role versus permission**

These are different concepts.

**Role:** A collection of permissions.

**Permission:** A specific action the user can perform.

Example:

```
ROLE_COMPANY_ADMIN
    |
    |---- USER_CREATE
    |---- USER_READ
    |---- USER_UPDATE
    |---- VENDOR_APPROVE
    |---- PURCHASE_REQUEST_APPROVE
```

In Spring Security, we can use method-level authorization.

Example:

```
@PreAuthorize("hasAuthority('VENDOR_APPROVE')")
public void approveVendor(UUID vendorId) {
    // Approval logic
}
```

Another example:

```
@PreAuthorize("hasRole('COMPANY_ADMIN')")
public void manageEmployees() {
    // Employee management
}
```

Remember the distinction:

- `hasRole("COMPANY_ADMIN")` checks for `ROLE_COMPANY_ADMIN`.
- `hasAuthority("VENDOR_APPROVE")` checks for the exact authority.

### **5.2 Organization-level authorization**

RBAC alone is insufficient for a multi-tenant application.

Consider this scenario:

- User A belongs to Company A.
- User B belongs to Company B.
- Both have the `COMPANY_ADMIN` role.

User A must not be able to access Company B's employees or purchase requests.

Therefore, every business operation must validate:

1. Authenticated user ID.
2. Selected organization ID.
3. Active organization membership.
4. Required permission.
5. Resource ownership by the same organization.

Do not rely only on the `org_id` supplied by the frontend or present in a token. Verify it against trusted membership and resource data.

## **6. Step-by-step implementation phases**

Here is the order I recommend following.

## **Phase 1 — Project setup**

Foundation

**Tasks**

- Create Spring Boot project.
- Configure Java 21 and Maven.
- Add Spring Web, Security, Validation and Spring Data JPA.
- Configure PostgreSQL.
- Configure Flyway migrations.
- Add Actuator health endpoint.
- Configure development and test profiles.

**Deliverable:** Running Auth Service connected to PostgreSQL.

## **Phase 2 — User management**

**Tasks**

- Create User entity.
- Create UserRepository.
- Create RegisterRequest DTO.
- Add request validation.
- Implement UserService.
- Implement registration API.
- Implement duplicate-email handling.
- Implement password hashing.

**Deliverable:** User can register securely.

## **Phase 3 — Login and authentication**

**Tasks**

- Create LoginRequest DTO.
- Configure AuthenticationManager.
- Implement UserDetailsService.
- Configure PasswordEncoder.
- Implement login endpoint.
- Handle inactive/blocked accounts.
- Return a signed access token.

**Deliverable:** User can authenticate and receive a JWT.

## **Phase 4 — JWT security\*\* Tasks**

- **Generate RSA or EC signing keys.**
- **Implement token generation.**
- **Configure token validation.**
- **Configure issuer and audience validation.**
- **Configure expiration and token IDs.**
- **Configure Spring Security request authorization.**
- **Protect&#x20;**`/api/v1/users/me`**.**

**Deliverable: Only authenticated users can access protected APIs.**

## **Phase 5 — Refresh tokens and logout**

**Tasks**

- **Create RefreshToken entity.**
- **Generate random refresh tokens.**
- **Store token hashes.**
- **Implement refresh endpoint.**
- **Implement token rotation.**
- **Detect token reuse.**
- **Implement logout and token revocation.**

**Deliverable: Secure session renewal and logout.**

## **Phase 6 — RBAC**

**Tasks**

- **Create Role entity.**
- **Create Permission entity.**
- **Implement relationships.**
- **Seed default roles and permissions.**
- **Assign roles to organization memberships.**
- **Configure&#x20;**`@EnableMethodSecurity`**.**
- **Implement permission-based authorization.**

**Deliverable: Users can access only authorized functionality.**

## **Phase 7 — Multi-tenancy**

**Tasks**

- **Implement user-organization membership.**
- **Implement organization selection.**
- **Validate organization membership.**
- **Implement organization-specific role assignments.**
- **Add cross-tenant access protection.**

**Deliverable: Company-level data access isolation.**

## **Phase 8 — Account security**

**Tasks**

- **Email verification.**
- **Forgot password.**
- **Reset password.**
- **Account lockout.**
- **Session revocation.**
- **Password change.**
- **Security audit logs.**

**Deliverable: Secure account lifecycle.**

## **Phase 9 — Microservice integration**

**Tasks**

- **Publish public JWKS endpoint.**
- **Integrate JWT validation in Procurement Service.**
- **Integrate JWT validation in Vendor Service.**
- **Configure API Gateway authentication.**
- **Configure service-to-service authentication.**
- **Document API contracts.**

**Deliverable: Other microservices trust and validate Auth-issued tokens.**

## **Phase 10 — Testing and hardening**

**Tasks**

- **Unit tests.**
- **Integration tests.**
- **JWT security tests.**
- **RBAC tests.**
- **Cross-tenant access tests.**
- **Refresh-token replay tests.**
- **Load and concurrency tests.**
- **Dependency and security checks.**

**Deliverable: Production-oriented Auth Service.**

## **7. API endpoint design**

We'll maintain API versioning from the beginning.

| Method | Endpoint                       | Purpose                     |
| ------ | ------------------------------ | --------------------------- |
| POST   | `/api/v1/auth/register`        | Register user               |
| POST   | `/api/v1/auth/login`           | Authenticate user           |
| POST   | `/api/v1/auth/refresh`         | Refresh access token        |
| POST   | `/api/v1/auth/logout`          | Revoke session              |
| POST   | `/api/v1/auth/logout-all`      | Revoke all sessions         |
| GET    | `/api/v1/users/me`             | Get current user            |
| PUT    | `/api/v1/users/me`             | Update profile              |
| POST   | `/api/v1/auth/forgot-password` | Request reset               |
| POST   | `/api/v1/auth/reset-password`  | Reset password              |
| POST   | `/api/v1/auth/verify-email`    | Verify email                |
| POST   | `/api/v1/auth/change-password` | Change password             |
| GET    | `/.well-known/jwks.json`       | Publish public signing keys |

For organization membership and role management, we will define separate endpoints after establishing the Organization Service contract.

## **8. Recommended internal folder structure**

We'll maintain a feature-oriented structure rather than putting every controller and service into one large package.

```
auth-service/
│
├── src/main/java/com/b2b/auth/
│
│   ├── AuthServiceApplication.java
│
│   ├── config/
│   │   ├── SecurityConfig.java
│   │   ├── JwtConfig.java
│   │   ├── PasswordConfig.java
│   │   └── CorsConfig.java
│
│   ├── user/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── repository/
│   │   ├── entity/
│   │   └── dto/
│
│   ├── authentication/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── dto/
│   │   └── jwt/
│
│   ├── authorization/
│   │   ├── entity/
│   │   ├── repository/
│   │   ├── service/
│   │   └── permission/
│
│   ├── organization/
│   │   ├── entity/
│   │   ├── repository/
│   │   └── service/
│
│   ├── session/
│   │   ├── entity/
│   │   ├── repository/
│   │   └── service/
│
│   ├── password/
│   │   ├── service/
│   │   └── dto/
│
│   ├── common/
│   │   ├── exception/
│   │   ├── response/
│   │   ├── validation/
│   │   └── audit/
│
│   └── resources/
│       ├── application.yml
│       └── db/migration/
│
└── src/test/
    ├── unit/
    └── integration/
```

We can adjust this as implementation grows. Avoid creating empty packages for every future feature at the beginning.

## **9. Secure credential storage**

This deserves special attention.

| Information              | Storage approach                        |
| ------------------------ | --------------------------------------- |
| User password            | BCrypt or Argon2id hash                 |
| Refresh token            | SHA-256 hash in PostgreSQL              |
| JWT private key          | Secret manager or protected key storage |
| JWT public key           | Public JWKS endpoint                    |
| Password reset token     | Hash in PostgreSQL                      |
| Email verification token | Hash in PostgreSQL                      |
| Database password        | Environment secret / secret manager     |

Additional security rules:

- Never log passwords or tokens.
- Use HTTPS in production.
- Rate-limit login and password-reset endpoints.
- Use generic login error messages to reduce account enumeration.
- Invalidate sessions when passwords are changed.
- Implement account lockout or progressive delays.
- Rotate signing keys with a `kid` header.
- Never commit credentials or private keys to Git.

## **10. Testing strategy**

We should write tests alongside each implementation phase rather than leaving all testing until the end.

### **Unit testing**

Use JUnit 5 and Mockito.

| Test case                 | Expected result           |
| ------------------------- | ------------------------- |
| Register new user         | User created              |
| Register duplicate email  | Conflict error            |
| Register invalid email    | Validation error          |
| Register weak password    | Validation error          |
| Login correct credentials | Authentication successful |
| Login wrong password      | Unauthorized              |
| Login blocked user        | Authentication rejected   |
| Generate JWT              | Valid signature           |
| Expired JWT               | Rejected                  |
| Refresh revoked token     | Rejected                  |
| Missing permission        | Access denied             |

### **Integration testing**

Use Spring Boot Test and Testcontainers with PostgreSQL.

Test the complete flow:

```
Register
   |
   v
Login
   |
   v
Receive JWT
   |
   v
Access protected endpoint
   |
   v
Refresh token
   |
   v
Use new access token
   |
   v
Logout
   |
   v
Try refreshing old token
   |
   v
Request rejected
```

### **Security testing**

These are particularly important for our B2B platform.

| Scenario                          | Expected result            |
| --------------------------------- | -------------------------- |
| No JWT                            | 401 Unauthorized           |
| Invalid JWT signature             | 401 Unauthorized           |
| Expired JWT                       | 401 Unauthorized           |
| Employee accesses admin API       | 403 Forbidden              |
| Company A accesses Company B data | 403 or non-disclosing 404  |
| Reuse rotated refresh token       | Session family revoked     |
| Modify JWT payload                | Signature validation fails |
| Access blocked account            | Rejected                   |

We should also test concurrent refresh requests, CSRF protection and account lockout behavior.

## **11. Our implementation milestones**

I suggest dividing this work into smaller development milestones so that we can understand every concept while building it.

## **Auth Service progress tracker**

**Implementation checklist**

# **0/32**

**1. Spring Boot setup and PostgreSQL**

0/4 completed

Create project

Configure dependencies

Connect PostgreSQL

Configure Flyway

**2. User registration**

0/5 completed

User entity and repository

Registration DTO

Password hashing

Registration API

Validation and exceptions

**3. Login and JWT**

0/5 completed

AuthenticationManager

UserDetailsService

JWT generation

JWT validation

Protected /me endpoint

**4. Refresh-token management**

0/4 completed

Refresh-token entity

Secure token storage

Refresh and rotation

Logout and revocation

**5. RBAC and multi-tenancy**

0/5 completed

Role and permission entities

Role-permission mapping

Organization membership

Method-level security

Tenant isolation

**6. Account security**

0/4 completed

Email verification

Password reset

Account lockout

Session management

**7. Testing and integration**

0/5 completed

Unit tests

Integration tests

Security tests

JWKS integration

API documentation

Reset checklist

## **12. Let's start development**

My recommendation is to implement this in the following immediate sequence:

First development task

**Step 1: Create the Auth Service Spring Boot project.**

Use these initial dependencies:

- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL Driver
- Validation
- Flyway Migration
- Spring Boot Actuator
- Lombok (optional)
- Spring Boot Test

We'll configure JWT-specific dependencies when we reach the authentication phase.

**Step 2: Configure PostgreSQL and Flyway.**

**Step 3: Create the User entity and UserRepository.**

**Step 4: Implement registration with password hashing.**

**Step 5: Implement login and JWT generation.**

We'll build and test each step before proceeding.

**One important rule:** We will not jump directly into JWT. First, we need to understand how Spring Security authenticates a user, how `UserDetailsService`, `AuthenticationManager` and `PasswordEncoder` work, and how the database participates in authentication.

That will help you understand the implementation properly and explain the architecture confidently in interviews.

Perfect. We'll implement the **B2B Vendor & Procurement Platform Auth Service** phase by phase using Java 21 and Spring Boot.

I suggest we follow a development approach where every phase has:

- Clear objectives.
- Implementation tasks.
- Expected classes and files.
- APIs to develop.
- Testing requirements.
- Completion criteria.

We will not move to the next phase until the current phase is implemented and tested.

# **Auth Service — Development Roadmap**

**Overall development plan**

10 phases

From initial project setup to microservice integration.

1. **Phase 1 — Project Setup & Configuration**

   Start here
   - Create Spring Boot project.
   - Configure Maven dependencies.
   - Configure PostgreSQL.
   - Configure Flyway.
   - Setup application profiles.
   - Configure global exception handling.

   **Output:** Running Spring Boot Auth Service.
2. **Phase 2 — User Management**
   - Design User entity.
   - Create UserRepository.
   - Implement registration DTOs.
   - Add request validation.
   - Implement UserService.
   - Implement password hashing.
   - Handle duplicate email.

   **Output:** Secure user registration API.
3. **Phase 3 — Spring Security Fundamentals & Login**
   - Understand Spring Security architecture.
   - Implement UserDetails.
   - Implement UserDetailsService.
   - Configure AuthenticationManager.
   - Configure PasswordEncoder.
   - Implement login API.
   - Handle account status.

   **Output:** Working username/password authentication.
4. **Phase 4 — JWT Access Token**
   - Understand JWT structure.
   - Configure RSA/EC signing keys.
   - Implement JWT generation.
   - Configure token validation.
   - Configure expiration.
   - Implement Spring Security Resource Server.
   - Protect private APIs.

   **Output:** JWT-based stateless authentication.
5. **Phase 5 — Refresh Token & Session Management**
   - Design refresh token entity.
   - Generate secure random tokens.
   - Store token hashes.
   - Implement refresh endpoint.
   - Implement token rotation.
   - Implement logout.
   - Implement logout from all devices.

   **Output:** Secure session lifecycle.
6. **Phase 6 — Role-Based Access Control**
   - Create Role entity.
   - Create Permission entity.
   - Define role-permission mapping.
   - Seed initial roles.
   - Assign roles to users.
   - Configure method-level security.
   - Implement permission-based access.

   **Output:** Role and permission authorization.
7. **Phase 7 — Multi-Tenant Authorization**
   - Implement organization membership.
   - Support multiple organizations per user.
   - Implement organization selection.
   - Implement organization-specific roles.
   - Validate organization membership.
   - Prevent cross-tenant access.

   **Output:** Organization-aware authorization.
8. **Phase 8 — Account Security**
   - Email verification.
   - Forgot password.
   - Password reset.
   - Change password.
   - Account lockout.
   - Session revocation.
   - Security audit logs.

   **Output:** Complete account security lifecycle.
9. **Phase 9 — Microservice Authentication Integration**
   - Expose JWKS endpoint.
   - Integrate Procurement Service.
   - Integrate Vendor Service.
   - Validate JWT in Node.js services.
   - Configure API Gateway.
   - Implement service-to-service authentication.

   **Output:** Shared authentication across microservices.
10. **Phase 10 — Testing & Production Readiness**
    - Unit testing with JUnit 5 and Mockito.
    - Integration testing with Testcontainers.
    - Security testing.
    - JWT tampering tests.
    - RBAC tests.
    - Multi-tenant security tests.
    - Docker configuration.
    - Logging and monitoring.

    **Output:** Production-oriented Auth Service.

# **Phase 1 — Detailed implementation tasks**

Let's begin with Phase 1. We will complete the following tasks in order.

| Step | Task                           | Expected result             |
| ---- | ------------------------------ | --------------------------- |
| 1.1  | Create Spring Boot project     | Project initialized         |
| 1.2  | Configure dependencies         | Maven dependencies ready    |
| 1.3  | Configure PostgreSQL           | Database connection working |
| 1.4  | Configure application profiles | Dev and test environments   |
| 1.5  | Configure Flyway               | Database migration working  |
| 1.6  | Configure global exceptions    | Consistent error responses  |
| 1.7  | Add Actuator                   | Health endpoint working     |

### **Initial project configuration**

**Project details**

| Setting   | Value          |
| --------- | -------------- |
| Project   | Maven          |
| Language  | Java           |
| Java      | 21             |
| Group     | `com.b2b`      |
| Artifact  | `auth-service` |
| Package   | `com.b2b.auth` |
| Packaging | Jar            |
| Database  | PostgreSQL     |
| Port      | 8081           |

### **Dependencies**

- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL Driver
- Validation
- Flyway Migration
- Spring Boot Actuator
- Lombok (optional)
- Spring Boot Starter Test

We will add JWT-related dependencies in Phase 4 rather than introducing everything immediately.

### **Initial folder structure**

```
auth-service/
│
├── src/main/java/com/b2b/auth/
│   ├── AuthServiceApplication.java
│   │
│   ├── config/
│   │
│   ├── user/
│   │
│   ├── authentication/
│   │
│   ├── authorization/
│   │
│   ├── organization/
│   │
│   ├── session/
│   │
│   └── common/
│       ├── exception/
│       └── response/
│
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-test.yml
│   └── db/migration/
│
└── src/test/
```

Don't implement all these packages yet. We'll create them when needed.

# **How we'll work together**

For each implementation task, I'll provide:

1. Concept explanation — why we need it.
2. Architecture — how the components interact.
3. Code — complete implementation with proper naming.
4. Explanation — line-by-line where useful.
5. Testing — how to verify the implementation.
6. Interview perspective — important concepts and questions.

We'll also maintain clean code, constructor injection, DTO separation, proper transactions and meaningful exception handling.

**Let's start with Phase 1.**

**Step 1.1 — Create the Spring Boot project**

First, create the project using [Spring Initializr](https://start.spring.io/?utm_source=chatgpt.com) with the configuration above.

Once created, import it into your IDE and run the application.

Our first completion criteria: the application starts successfully without errors.

**Let's complete Phase 1.1 first.** Share your project structure or any setup error, and we'll proceed to PostgreSQL configuration.
# Link https://chatgpt.com/s/t_6b20ae5d06688191ad24df5e1db7ebc2