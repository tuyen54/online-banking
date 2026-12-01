# Online Banking Simulation System

> **Enterprise-Grade Online Banking Architecture** featuring **Java 21 / Spring Boot 3.2.5**, **Angular 17 SPA**, **Keycloak 24 IAM (OIDC + PKCE + Mandatory MFA/TOTP)**, **MySQL 8.0 (Flyway V1–V5)**, and a **Double-Entry Financial Ledger Engine**.
>
> The system supports customer self-registration, mandatory OTP enrollment, secure account number disclosure, bank account management, and fund transfers.

---

## 1. System Overview & Architecture

```mermaid
flowchart TD
    Client["Browser / Angular 17 SPA\n(Keycloak JS + PKCE S256)"]
    Nginx["Nginx 1.25 Alpine\nReverse Proxy (:80)"]
    Keycloak["Keycloak 24 IAM (:9090)\nRealm: online_banking\nMFA / TOTP Enforced"]
    Backend["Spring Boot 3.2.5 Backend (:8080)\nSpring Security 6 (OAuth2 Resource Server)"]
    MySQL[("MySQL 8.0 Database (:3306)\nInnoDB ACID Engine")]

    Client -- "1. Registration / Login / OIDC PKCE / TOTP" --> Keycloak
    Keycloak -- "2. JWT Bearer Token" --> Client
    Client -- "3. HTTPS / SPA Routes" --> Nginx
    Nginx -- "4. /api/ Reverse Proxy + Idempotency-Key" --> Backend
    Backend -- "5. Verify JWT Signature (JWK Set)" --> Keycloak
    Backend -- "6. Double-Entry Ledger / ABAC / Flyway" --> MySQL
```

### Monorepo Structure

```
online-banking-main/
├── .env.example                     # Environment configuration template
├── docker-compose.yml               # Multi-container orchestration (MySQL, Keycloak, Backend, Frontend)
├── README.md                        # Master project documentation & deployment guide
├── backend/                         # Java 21 / Spring Boot 3.2.5 Resource Server
│   ├── Dockerfile                   # Multi-stage production container (Maven 3.9 + Temurin 21 JRE)
│   ├── .dockerignore                # Build context optimizations
│   ├── pom.xml                      # Maven project configuration (Spring Security 6, Flyway, Actuator)
│   └── src/
│       ├── main/
│       │   ├── java/com/onlinebanking/
│       │   │   ├── controllers/     # Spring MVC REST controllers (/api/**)
│       │   │   ├── dto/             # Request & Response DTOs with Bean Validation
│       │   │   ├── entities/        # JPA entities and their enums
│       │   │   ├── exceptions/      # Idempotency and domain exceptions
│       │   │   ├── repositories/    # Spring Data JPA repositories
│       │   │   ├── security/        # SecurityConfig, JWT role conversion and audit handlers
│       │   │   └── services/        # Account, branch, authorization and transfer services
│       │   └── resources/
│       │       ├── application.yml
│       │       └── db/migration/    # Flyway SQL migrations V1 through V5
│       └── test/
│           ├── java/com/onlinebanking/
│           │   ├── security/        # Security, ABAC and transfer tests
│           │   └── services/        # Account, branch and user-profile tests
│           └── resources/
│               └── application.yml
├── frontend/                        # Angular 17.3.17 Single Page Application
│   ├── Dockerfile                   # Multi-stage production container (Node 20 Alpine + Nginx 1.25)
│   ├── .dockerignore                # Build context optimizations
│   ├── nginx.conf                   # Reverse proxy configuration with SPA fallback & security headers
│   ├── angular.json
│   ├── package.json                 # Node dependencies (Keycloak JS, Angular 17)
│   ├── package-lock.json
│   └── src/
│       ├── app/
│       │   ├── core/
│       │   │   ├── auth/            # Keycloak initialization and authentication service
│       │   │   ├── guards/          # AuthGuard and RoleGuard
│       │   │   ├── interceptors/    # Authentication HTTP interceptor
│       │   │   ├── models/          # Account, audit, transfer and user models
│       │   │   └── services/        # Account, admin, audit, branch and transfer services
│       │   ├── features/            # Admin, Auditor, Customer, Staff, Home and Profile components
│       │   └── shared/              # Shared layouts and pipes
│       ├── environments/            # Angular environment configuration
│       ├── assets/
│       ├── main.ts
│       └── styles.css
└── keycloak/                        # Keycloak realm configuration
```

---

## 2. Security Foundation & Access Control Matrix

### Identity & Authentication
- **Protocol**: OpenID Connect (OIDC) Authorization Code Flow with **PKCE (S256)**.
- **Client**: `bank-frontend` configured as a **Public Client** (zero client secret in SPA).
- **Mandatory MFA / TOTP**: Configured via Keycloak realm required actions (`CONFIGURE_TOTP` set as `defaultAction: true`, 6-digit SHA1, 30s period). Compatible with Google Authenticator, FreeOTP, and Aegis.
- **Brute-Force Protection**: Keycloak rate-limiting and temporary account lockout on successive failed attempts.
- **Stateless Resource Server**: Spring Security 6 resource server validating incoming Bearer JWTs against Keycloak's JWKS endpoint.
- **Customer Self-Registration**: New customers can register through the Keycloak registration page.
- **Default Customer Role**: Newly registered customers must receive the CUSTOMER role. Privileged roles such as ADMIN, STAFF, and AUDITOR must be assigned by authorized administrators.
- **Mandatory OTP Enrollment**: The Configure OTP required action is enabled as a default action for newly registered users.
- **Registration Security Flow**: Newly registered users must complete TOTP enrollment before accessing the Angular Dashboard.
- **OTP Application Support**: Compatible with Google Authenticator, Microsoft Authenticator, FreeOTP, and other TOTP-compatible applications.

### Role-Based Access Control (RBAC) & Separation of Duties (SoD)

| Role | Description | Primary Permissions | Explicit Denials |
|---|---|---|---|
| **CUSTOMER** | Retail Banking Customer | View own accounts & balances, initiate transfers, view own transactions. | Cannot access other customer accounts, staff branch data, or administrative tools. |
| **STAFF** | Branch Officer | View customer profiles and transactions within assigned branch. | **Forbidden from viewing account balances** or initiating transfers. |
| **AUDITOR** | Compliance Auditor | Read-only access to all system audit logs and historical transactions. | Cannot initiate transfers, modify accounts, or update branches. |
| **ADMIN** | Security Administrator | Lock/unlock bank accounts, assign staff to branches, view security logs. | **Strictly forbidden from initiating transfers or viewing balances**. |

### Attribute-Based Access Control (ABAC)
- **Broken Object-Level Authorization (BOLA) Prevention**: `AuthorizationPolicyService` ensures customers can only read and transact from accounts bound to their Keycloak `sub` identity.
- **Branch Isolation**: Staff members are strictly constrained to customer records whose branch code matches the staff member's assigned branch (`STAFF_BRANCH_MISMATCH` audit event logged on unauthorized access).
- **Account State Invariant**: Locked or suspended accounts cannot send or receive funds; admin lock/unlock operations mandate a recorded audit reason.
- **Account Number Disclosure Protection**: Account numbers are masked by default in customer account cards. Customers can reveal their own full account numbers through an authenticated API endpoint. Backend authorization verifies account ownership before returning the full number.
- **Sensitive Data Audit**: Account number disclosure events are recorded in the security audit log.

---

## 3. Financial Transfer Engine & Ledger Integrity

The transfer engine (`TransferService`) guarantees strict financial compliance and concurrency safety:

1. **ACID Transactional Boundary**: Runs within `@Transactional(isolation = Isolation.READ_COMMITTED)`.
2. **Double-Entry Bookkeeping**: Every transfer produces exactly one `BankTransaction` and two immutable `LedgerEntry` records:
   - Debit entry on source account: `entry_type = DEBIT`, `amount = X`.
   - Credit entry on destination account: `entry_type = CREDIT`, `amount = X`.
   - **Financial Invariant**: $\sum \text{Debit} = \sum \text{Credit}$ enforced at both database and application level.
3. **Deadlock-Free Pessimistic Locking**:
   - Accounts are locked using `LockModeType.PESSIMISTIC_WRITE` (`SELECT ... FOR UPDATE`).
   - Locks are acquired in **deterministic lexicographical order** based on account numbers:
     $$\min(\text{acc}_A, \text{acc}_B) \longrightarrow \max(\text{acc}_A, \text{acc}_B)$$
   - Completely eliminates circular lock wait conditions during concurrent bidirectional transfers.
4. **Idempotency Guarantee**:
   - Every `POST /api/transfers` requires a unique `Idempotency-Key` header (UUIDv4).
   - Identical key + identical payload returns the cached result without duplicate ledger entries.
   - Identical key + modified payload triggers an immediate `409 Conflict`.
5. **Frontend Transfer Validation**:
   - The Frontend validates required fields, destination account number format, and positive transfer amount.
   - Insufficient balance is validated by the Backend during transaction execution.
   - The confirmation interface can be displayed before the final balance validation.
   - The Backend rejects transfers when the source account has insufficient funds.
   - A rejected transfer must not modify account balances or create successful ledger entries.

6. **Transfer Confirmation**:
   - Customers review transfer information before submitting.
   - The Backend remains responsible for authorization, account ownership, account status, and balance validation.
   - The Frontend displays the transaction result returned by the Backend.

---
## 4. Customer Account Management

### Bank Account Opening

Customers can open bank accounts through the Frontend.

Supported account types:

| Account Type | Description |
|---|---|
| CHECKING | Current / Payment Account |
| SAVINGS | Savings Account |

Newly created accounts have the following properties:

- Account status: `ACTIVE`
- Currency: `VND`
- Initial balance: `0.00`
- Account owner: Authenticated customer

### Account Number Visibility

- Full account numbers are masked by default.
- Customers can click the eye icon to reveal their full account number.
- Clicking the eye icon again hides the full number.
- Backend authorization verifies ownership before disclosing sensitive account information.
- Account number disclosure events are recorded in security audit logs.

### Account Ownership

Customers can only view and manage accounts associated with their authenticated Keycloak identity.
---

## 5. User Registration & Test Accounts

### Customer Self-Registration

- New customers can create accounts directly through the Frontend.

- Registration flow:

   1. Open the Online Banking Frontend.

   2. Select Register Account.

   3. Keycloak displays the registration form.

   4. Enter username, email, name, and password.

   5. Submit the registration form.

   6. Keycloak creates the new user account.

   7. The user is required to configure OTP before completing the first login.

   8. Scan the QR code using an authenticator application.

   9. Enter the generated six-digit OTP code.

   10. After successful OTP enrollment, the user is redirected to the Frontend.

   11. The Backend synchronizes the Keycloak identity and creates the corresponding user_profiles record.

### Default User Role

   - Newly registered customers must receive the CUSTOMER role.

   - ADMIN, STAFF, and AUDITOR roles must not be selectable during public registration.

   - Privileged roles are assigned by authorized administrators.

### Mandatory OTP Enrollment

- Keycloak enforces the Configure OTP required action for newly registered users.

- Users must complete TOTP enrollment before accessing protected banking functionality.

- Supported authenticator applications include Google Authenticator, Microsoft Authenticator, and FreeOTP.

### Test Accounts

- Use accounts created through Keycloak registration or provisioned by the administrator.

- Do not rely on the old sample credentials unless they have been verified in the current Keycloak Realm.

---

## 6. Quick Start Guide (Docker Compose Deployment)

### Prerequisites
- Docker Engine 24+ & Docker Compose v2+
- Ports available: `80` (Frontend/Nginx), `8081` (Backend API), `9090` (Keycloak), `3307` (MySQL)

### 1-Step Full Stack Deployment
```bash
# Clone and enter workspace directory
cd do_an_an_ninh_da_phuong_tien_online_banking

# Launch full stack in background
docker compose up -d --build
```

### Service Endpoints

- **Frontend SPA (Nginx)**: `http://localhost/`
- **Backend REST API**: `http://localhost:8081/api/`
- **Backend Health Check**: `http://localhost:8081/actuator/health`
- **Keycloak Administration**: `http://localhost:9090/`
- **Keycloak Realm**: `http://localhost:9090/realms/online_banking`
- **MySQL**: `localhost:3307`

### Stopping the Services
```bash
# Graceful stop preserving database volumes
docker compose down
```

---

## 7. Local Development Environment

### Backend (Java 21 / Spring Boot)
```bash
cd backend

# Run automated test suite (100 tests, H2 in-memory mode)
mvn clean test

# Run application locally connected to local MySQL & Keycloak
mvn spring-boot:run
```

### Frontend (Angular 17)
```bash
cd frontend

# Install Node dependencies
npm ci

# Run unit test suite (Karma + ChromeHeadless, 24 specs)
npm test -- --watch=false --browsers=ChromeHeadless

# Run development server
npm start
# Open http://localhost:4200/ in browser
```

---

## 8. Automated Test Verification Summary

| Test Category | Suite / Class | Specs | Result | Key Invariants Verified |
|---|---|:---:|:---:|---|
| **Security & RBAC** | `SecurityConfigTest` | 15 | **PASSED** | Role hierarchy, 401 Unauthorized, 403 Forbidden, CORS headers |
| **Identity & Branches** | `UserProfileAndBranchServiceTest` | 13 | **PASSED** | Identity sync, Keycloak groups, branch CRUD, user-branch mapping |
| **ABAC & BOLA** | `AbacAuthorizationServiceTest` | 12 | **PASSED** | Customer account isolation, staff branch boundary enforcement |
| **Account Lifecycle** | `AccountManagementLifecycleTest` | 18 | **PASSED** | Creation, deposit, lock/unlock with mandatory audit reason |
| **Transfer Engine** | `TransferServiceTest` | 16 | **PASSED** | Balance sufficiency, self-transfer rejection, locked account rejection |
| **Double-Entry Ledger** | `DoubleEntryLedgerInvariantTest` | 10 | **PASSED** | $\sum\text{Debit} = \sum\text{Credit}$, immutable ledger entries |
| **Idempotency** | `TransferIdempotencyTest` | 8 | **PASSED** | Key reuse replay, payload mismatch 409 Conflict |
| **Concurrency & Locks** | `TransferConcurrencyAndDeadlockTest`| 3 | **PASSED** | 10 concurrent threads, bidirectional transfers, zero deadlocks |
| **Audit & History** | `TransactionHistorySecurityTest` | 5 | **PASSED** | Account number masking (`******1001`), security audit logs |
| **Frontend Karma** | `Karma / ChromeHeadless` | 24 | **PASSED** | Route guards, auth interceptor, role segregation, transfer form |
| **Total Automated** | **100 Backend + 24 Frontend** | **124** | **100% PASS** | **Zero failures, zero regressions** |

---

## 9. License & Project Metadata
- **Course**: An Ninh Da Phuong Tien (Multimedia & Application Security)
- **Frameworks**: Spring Boot 3.2.5, Angular 17.3.17, Keycloak 24.0, Nginx 1.25, MySQL 8.0
- **Architectural Standard**: OAuth 2.0 / OIDC, OWASP API Security Top 10, Double-Entry Accounting

