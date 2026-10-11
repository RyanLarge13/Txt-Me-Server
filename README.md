# Txt Me — Server

**A real-time messaging backend built with Node.js, Express, Socket.IO, and PostgreSQL.**

> **Status: Work in progress.** Txt Me Server is an evolving personal project. Core REST endpoints, real-time messaging flows, verification workflows, and web-push integration are present, but several features and security improvements remain unfinished. It is not currently presented as production-ready.

## Overview

Txt Me Server is the backend for a messaging application. It combines a conventional REST API for accounts, contacts, and conversation retrieval with Socket.IO connections for live message delivery and status updates. PostgreSQL provides the data model for users, contacts, and messages, while email and SMS integrations support verification and one-time PIN workflows.

The project is organized into routes, controllers, middleware, and utilities to keep HTTP handling, database access, authentication, and external integrations separate.

## Technology

| Area | Technology |
| --- | --- |
| Runtime and API | Node.js (ES modules), Express |
| Real-time transport | Socket.IO |
| Database | PostgreSQL, `pg` connection pool |
| Authentication | JWT middleware and one-time PIN flows |
| Email | Nodemailer and HTML templates |
| SMS | Twilio |
| Browser notifications | Web Push / VAPID |
| Development | Nodemon, dotenv |

The repository also includes dependencies for bcryptjs and Redis (`ioredis`); their presence should not be taken to mean that Redis-backed messaging or every planned authentication feature is fully implemented.

## Features and current state

- **REST API:** Routes for signup, verification, login-related actions, contacts, and message retrieval.
- **Real-time messaging:** Socket.IO handlers for incoming messages, recipient forwarding, delivery updates, read events, and recent-message queries.
- **Connection tracking:** An in-memory map associates client phone numbers with active socket IDs.
- **Account verification:** Email and phone PIN generation/verification flows using Nodemailer and Twilio.
- **Protected endpoints:** JWT verification middleware for selected account, contact, and message routes.
- **Push notifications:** VAPID-based browser push notification delivery and subscription tracking in memory.
- **Relational data model:** SQL definitions for users, contacts, and messages, including UUID primary keys and relationships.

**Important limitations:** Socket message history and push subscriptions are currently held in process memory, so they do not survive a server restart. The database message-save function is a placeholder. Some endpoints and handlers are incomplete or need correction, and the Socket.IO handshake and event payloads need stronger authentication and validation before public deployment.

## Architecture

```text
Messaging client
    |                    |
    | HTTP / REST        | Socket.IO
    v                    v
Express routers       Real-time event handlers
    |                    |
Controllers           Active clients / messages / subscriptions
    |                    |        (in-memory maps)
    v                    +--> Web Push
PostgreSQL pool
    |
Users / Contacts / Messages

External integrations: Nodemailer (email), Twilio (SMS)
```

### Repository structure

```text
Txt-Me-Server/
├── server.js                  # Express and Socket.IO entry point
├── routes/                    # REST endpoint definitions
├── controllers/               # Request handlers and database operations
├── middleware/                # JWT authentication and token signing
├── utils/                     # Database pool, validation, mailer, SMS, helpers
├── emailTemplates/            # Verification email HTML
├── notifications/             # VAPID key-generation utility
├── sql/
│   ├── createTables.sql       # PostgreSQL table definitions
│   ├── SCHEMA.md              # Earlier schema reference
│   └── migrations/initDb.js   # Database initialization script
└── tests/                     # Experimental test code
```

## API overview

These are the routes registered in the current codebase. An endpoint's presence does **not** guarantee that its implementation is complete.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/signup` | Register an account |
| `POST` | `/login/email` | Email-based login initiation (incomplete) |
| `GET` | `/login/phone` | Phone login initiation (placeholder) |
| `GET` | `/login/user` | Return authenticated user information |
| `POST` | `/verify/phone` | Verify a phone code |
| `POST` | `/verify/email` | Verify an email code |
| `POST` | `/verify/phone/newpin` | Request a new phone PIN |
| `POST` | `/verify/email/newpin` | Request a new email PIN |
| `POST` | `/verify/pin/phone` | Validate a phone login PIN |
| `POST` | `/verify/pin/email` | Validate an email login PIN |
| `GET` | `/user/contacts` | List contacts |
| `POST` | `/user/contacts/new` | Add a contact |
| `GET` | `/user/contacts/delete/:contactid` | Delete a contact (currently uses GET) |
| `GET` | `/user/messages` | Retrieve a user's messages |
| `GET` | `/user/messages/:userId` | Retrieve a conversation |
| `GET` | `/messages` | Retrieve messages |

Protected REST routes expect a bearer token:

```http
Authorization: Bearer <your-jwt>
```

### Socket.IO events

| Incoming event | Intended behavior |
| --- | --- |
| `text-message` | Forward a message and update delivery state |
| `messages-read` | Relay read-status information |
| `query-latest-messages` | Check in-memory conversations for newer messages |

The server emits `text-message`, `message-update`, `delivery-error`, `messages-read`, `ping-latest-messages`, and `web-push-sub-success` as part of these flows. Some event paths still need testing and refinement.

## Local setup

### Prerequisites

- Node.js and npm
- PostgreSQL
- Credentials for the email and SMS integrations if testing verification
- A VAPID key pair if testing browser push notifications

### Install

```bash
git clone https://github.com/RyanLarge13/Txt-Me-Server.git
cd Txt-Me-Server
npm install
```

Create a `.env` file in the repository root. The application references these configuration values:

```dotenv
PORT=8080
CORS_ORIGIN=http://localhost:3000

PGHOST=localhost
PGPORT=5432
PGDB=txt_me
PGUSER=your_database_user
PGPASS=your_database_password

JWT_SECRET=replace_with_a_strong_random_secret

EMAIL_SERVICE=gmail
EMAIL=your_email@example.com
GMAIL_APPKEY=your_email_app_password

TWILIO_SID=your_twilio_account_sid
TWILIO_TOKEN=your_twilio_auth_token
TWILIO_NUMBER=your_twilio_sender_number

WEB_PUSH_VAPID_PUBLIC_KEY=your_public_vapid_key
WEB_PUSH_VAPID_PRIVATE_KEY=your_private_vapid_key
```

**Never commit real credentials or your `.env` file.** The variables above are illustrative; you must supply your own services and database. The PostgreSQL pool currently configures SSL with `rejectUnauthorized: false`, which may need adjustment for your local environment and should be reviewed for secure deployment.

### Initialize the database

Create the PostgreSQL database configured in `.env`, then run:

```bash
node sql/migrations/initDb.js
```

The script executes `sql/createTables.sql`. Review the SQL schema before running it against any existing database; this is an initialization script, not a managed migration system.

### Run the server

```bash
npm run dev
```

For a standard start:

```bash
npm start
```

The server listens on `PORT` (default `8080`). This repository is the **backend only**; a compatible client is needed to exercise the complete messaging experience.

## Development priorities

The following are outstanding or recommended improvements, not promises of completed functionality:

- [ ] Persist Socket.IO messages and delivery/read state in PostgreSQL
- [ ] Persist or otherwise manage push subscriptions beyond process memory
- [ ] Finish incomplete email/phone login handlers and repair known query/response issues
- [ ] Authenticate Socket.IO connections and authorize message recipients and event payloads
- [ ] Add rate limiting and abuse protection to authentication and verification flows
- [ ] Review CORS configuration, input validation, database SSL, and sensitive error handling
- [ ] Add automated tests for account, contact, verification, and messaging flows
- [ ] Document and stabilize request/response contracts for the client

## Project status

Txt Me Server is developed incrementally as time permits. Features may be expanded, refactored, or secured over time. The repository is useful as a look at a developing Node.js backend and its integration of HTTP, real-time communication, relational storage, and third-party services—not as a finished hosted messaging platform.

## Author

Created by [Ryan Large](https://github.com/RyanLarge13).

## License

The package metadata currently declares `ISC`. Check for a repository-level `LICENSE` file before assuming redistribution terms are documented.
