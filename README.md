# study-ts-express-jwt-zod

> An end-to-end type-safe TypeScript REST API featuring Express, Mongoose ODM, asymmetric RSA JWT authentication with refresh token rotation, and Zod schema validation.

**Inception (First Commit):** `2022-06-25` • **Batch / Horizon:** `batch-2021-2022` • **Architecture Domain:** `TypeScript REST Architecture / Mongoose & Zod`

---

## 📌 Architecture & Overview

`ts-express-mongoose-jwt-zod` implements an authentication and user management API engineered entirely in strict TypeScript. It incorporates an asymmetric JSON Web Token (JWT) architecture leveraging RS256 private/public key pairs, refresh token rotation, persistent session management via MongoDB, and runtime schema parsing via Zod.

The system enforces a clean separation of concerns: input validation middleware intercept requests before reaching controllers, domain logic is isolated within dedicated service modules (`user.service.ts`, `session.service.ts`), and identity deserialization is handled via global Express middleware.

```
                                  +-----------------------------------------------+
                                  |         ts-express-mongoose-jwt-zod           |
                                  |                 (Port: 1337)                  |
                                  |                                               |
[ HTTP Client ]                   |  +--------------------+                       |
       |                          |  | Pino Logger        |                       |
       | HTTP (Bearer / x-refresh)|  +---------+----------+                       |
       v                          |            |                                  |
+-------------------------------+ |  +---------v----------+                       |
| Express JSON Parser           +-+->+ deserializeUser    |                       |
+-------------------------------+ |  | (JWT RS256 Verify) |                       |
                                  |  +---------+----------+                       |
                                  |            |                                  |
                                  |            v                                  |
                                  |  +--------------------+                       |
                                  |  | validateResource   |                       |
                                  |  | (Zod Schemas)      |                       |
                                  |  +---------+----------+                       |
                                  |            |                                  |
                                  |            v                                  |
                                  |  +--------------------+                       |
                                  |  | requireUser Auth   |                       |
                                  |  +---------+----------+                       |
                                  |            |                                  |
                                  |            v                                  |
                                  |  +--------------------+  +------------------+ |
                                  |  | Controllers & Svc  |->| Mongoose ODM     | |
                                  |  | (User & Session)   |  | (MongoDB Models) | |
                                  |  +--------------------+  +------------------+ |
                                  +-----------------------------------------------+
```

* **Context:** Architectural blueprint for production-grade TypeScript APIs, demonstrating runtime contract enforcement, secure token issuance, and password hashing.
* **Key Patterns:**
  * **Asymmetric Token Architecture:** Access tokens signed via RS256 private key and verified using the corresponding public key, allowing distributed verification.
  * **Dual Token Refresh Rotation:** Short-lived access tokens (5 minutes) complemented by long-lived refresh tokens (1 year) with automatic re-issuance via `x-access-token` response headers.
  * **Runtime Type Inversion:** Static TypeScript types inferred directly from Zod runtime validation schemas (`z.infer<typeof schema>`).
  * **Structured Observability:** High-throughput JSON logging powered by Pino with local development formatting via `pino-pretty`.

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (>= 16), TypeScript 4.7.4, Express 4.18.1
* **Database & Modeling:** MongoDB, Mongoose 6.4.0
* **Validation & Security:** Zod 3.17.3, `bcrypt` 5.0.1, `jsonwebtoken` 8.5.1
* **Configuration & Logging:** `config` 3.3.7, `dotenv` 16.0.1, `pino` 8.1.0, `pino-pretty` 8.1.0
* **Tooling:** `ts-node-dev` 2.0.0, ESLint 8.18.0

---

## ✨ Features & Endpoints

* **User Registration & Hashing:** Password hashing using bcrypt with configurable salt work factor and uniqueness enforcement.
* **Session Management:** Database-backed sessions recording user agent metadata and active validation status.
* **Token Rotation Middleware:** Automatic access token re-issuance when expired access tokens are presented alongside valid refresh tokens.
* **Zod Middleware Currying:** Generic request validation enforcing strict contracts across `req.body`, `req.query`, and `req.params`.

### Key API Routes / Interfaces

| Method | Route | Middleware | Description |
|---|---|---|---|
| `GET` | `/healthcheck` | None | Service liveness probe returning HTTP 418 I'm a teapot. |
| `POST` | `/api/users` | `validateResource(createUserSchema)` | Register a new user with hashed credentials. |
| `POST` | `/api/sessions` | `validateResource(createSessionSchema)` | Authenticate credentials and issue token pair. |
| `GET` | `/api/sessions` | `requireUser` | List active sessions belonging to the authenticated user. |
| `DELETE` | `/api/sessions` | `requireUser` | Invalidate current session and revoke tokens. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 16.0.0`
* Active MongoDB instance running on `mongodb://127.0.0.1:27017`
* Generated RSA Private & Public Key Pair (base64 encoded)

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/study-ts-express-jwt-zod.git
cd study-ts-express-jwt-zod

# Install dependencies
npm install
```

### Environment Configuration

Configure your environment variables in `.env` based on `.env.example`:

```env
PORT=1337
DB_URI="mongodb://localhost:27017/rest-ts-jwt"
PUBLIC_KEY="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----"
PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----"
```

### Running the Application

```bash
# Start development server with live reload via ts-node-dev
npm run dev

# Lint codebase
npm run lint
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
