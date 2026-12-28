# Resume Builder Backend API

This repository contains the backend API service for a Resume Builder application. It handles user authentication, resume data management (CRUD), AI-powered prompt analysis for resume generation, and resume template management.

## Features

*   **TypeScript:** Written in TypeScript for type safety and better maintainability.
*   **Node.js & Express:** Built on the Node.js runtime using the Express framework.
*   **MongoDB & Mongoose:** Uses MongoDB as the database with Mongoose ODM for data modeling.
*   **JWT Authentication:** Secure user authentication using JSON Web Tokens.
*   **Resume Management:** Full CRUD operations for user resumes.
*   **AI Prompt Analysis:** Endpoint to analyze a user prompt (via placeholder Llama AI integration) and update resume content.
*   **Template Management:** CRUD operations for user-specific resume templates.
*   **Testing:** Includes integration tests using Jest and Supertest.

## Project Structure

```
.
├── dist/                 # Compiled TypeScript output (after build)
├── node_modules/         # Project dependencies
├── src/                  # Source code directory
│   ├── config/           # Configuration files (db connection, jwt secret)
│   ├── controllers/      # Request handlers (business logic)
│   ├── middleware/       # Custom middleware (e.g., auth)
│   ├── models/           # Mongoose data models/schemas
│   ├── routes/           # API route definitions
│   ├── services/         # Business logic services (e.g., AI interaction)
│   ├── tests/            # Integration tests (Jest/Supertest)
│   │   └── setup.ts      # Test environment setup (DB connection, etc.)
│   ├── types/            # Custom type definitions (e.g., Express Request augmentation)
│   └── app.ts            # Express application setup and entry point
├── .env.example          # Example environment variables file
├── .gitignore            # Git ignore file
├── jest.config.ts        # Jest configuration
├── package.json          # Project metadata and dependencies
├── README.md             # This file
└── tsconfig.json         # TypeScript compiler configuration
```

## Prerequisites

*   [Node.js](https://nodejs.org/) (v16 or later recommended)
*   [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
*   [MongoDB](https://www.mongodb.com/try/download/community) instance (local or cloud-based like MongoDB Atlas)

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```

## Configuration

1.  **Create a `.env` file:** Copy the example file:
    ```bash
    cp .env.example .env
    ```
2.  **Edit the `.env` file:** Fill in the required environment variables:
    *   `MONGO_URI`: Your MongoDB connection string.
    *   `JWT_SECRET`: A strong, unique secret key for signing JWTs.
    *   `LLAMA_API_URL`: The endpoint URL for your Llama AI instance (used for prompt analysis).
    *   `LLAMA_API_KEY`: The API key for your Llama AI instance (if required).

## Running the Application

*   **Development Mode (with hot-reloading):**
    ```bash
    npm run dev
    ```
    This uses `ts-node-dev` to automatically restart the server on file changes.

*   **Production Mode:**
    1.  Build the TypeScript code:
        ```bash
        npm run build
        ```
    2.  Start the server:
        ```bash
        npm run start
        ```
        This runs the compiled JavaScript code from the `dist` directory.

## Running Tests

Execute the integration tests using Jest:

```bash
npm test
```
This will connect to a separate test database (defined in `src/tests/setup.ts`), run all `*.test.ts` files, and report the results.

## API Endpoints

The base URL depends on your running environment (e.g., `http://localhost:PORT` where `PORT` is defined in your environment or defaults).

### Authentication (`/api/users`)

*   **`POST /register`**: Register a new user.
    *   Body: `{ "name": "Your Name", "email": "user@example.com", "password": "yourpassword" }`
    *   Response: `{ user: { id, name, email }, token: "JWT_TOKEN" }`
*   **`POST /login`**: Log in an existing user.
    *   Body: `{ "email": "user@example.com", "password": "yourpassword" }`
    *   Response: `{ user: { id, name, email }, token: "JWT_TOKEN" }`

### Resumes (`/api/resumes`)

*   **Authentication:** Requires JWT Bearer token in `Authorization` header for all endpoints.
*   **`POST /`**: Create a new resume.
    *   Body: `{ "personalInfo": { ... }, "summary": "..." }` (Initial fields)
    *   Response: The created resume object.
*   **`GET /my`**: Get all resumes belonging to the authenticated user.
    *   Response: Array of resume objects.
*   **`GET /:resumeId`**: Get a specific resume by its ID.
    *   Response: The requested resume object.
*   **`PATCH /:resumeId`**: Update specific fields of a resume.
    *   Body: `{ "fieldToUpdate": "newValue", "nested.field": "anotherValue" }`
    *   Response: The updated resume object.
*   **`POST /generate`**: Analyze a prompt using AI and update the user's (first found) resume summary.
    *   Body: `{ "prompt": "Generate a summary for a software engineer..." }`
    *   Response: The updated resume object.
*   **`DELETE /:resumeId`**: (Not implemented, but could be added) Delete a resume.

### Templates (`/api/templates`)

*   **Authentication:** Requires JWT Bearer token in `Authorization` header for all endpoints.
*   **`POST /`**: Create a new template.
    *   Body: `{ "name": "Template Name", "description": "...", "structure": { ... } }`
    *   Response: The created template object.
*   **`GET /my`**: Get all templates belonging to the authenticated user.
    *   Response: Array of template objects.
*   **`GET /:templateId`**: Get a specific template by its ID.
    *   Response: The requested template object.
*   **`PATCH /:templateId`**: Update a template.
    *   Body: `{ "name": "New Name", ... }`
    *   Response: The updated template object.
*   **`DELETE /:templateId`**: Delete a template.
    *   Response: Success message (e.g., 204 No Content or 200 OK with message).

## Frontend Integration Notes

*   **Authentication Flow:**
    1.  Frontend calls `POST /api/users/register` or `POST /api/users/login`.
    2.  On success, the backend returns a JWT `token`.
    3.  Frontend stores this token securely (e.g., in `localStorage`, `sessionStorage`, or memory).
    4.  For subsequent requests to protected API endpoints (Resumes, Templates), the frontend must include the token in the `Authorization` header: `Authorization: Bearer YOUR_JWT_TOKEN`.
    5.  Implement logic to handle token expiration and potentially refresh tokens if using that strategy.
*   **API Interaction:** Use standard HTTP requests (e.g., via `fetch` API or libraries like `axios`) to interact with the documented endpoints. Send request bodies as JSON and handle JSON responses.
*   **Error Handling:** Implement frontend logic to handle API errors based on the status codes returned by the backend (e.g., 401 Unauthorized, 404 Not Found, 400 Bad Request, 500 Internal Server Error).

















# ClinicalOps Kube Manager

CLI tool to manage **Dev** and **Stage** Kubernetes environments through SSH SOCKS proxy.

## Setup

### 1. Shell Alias (optional)

Type `kitty` instead of `make`:

```bash
# Already added to ~/.zshrc
alias kitty="make"
source ~/.zshrc
```

### 2. Prerequisites

- `kubectl`
- `az` (Azure CLI) — required for Stage only
- `ssh` access to jump hosts
- macOS (for `osascript` terminal features)

---

## Quick Start

```bash
# Start dev environment (proxy + all port-forwards)
make start-dev

# Check health
make doctor-dev

# List pods
make pods

# Stream logs (interactive or filtered)
make get-logs
make get-logs gateway

# Stop everything
make stop-dev
```

---

## Environments

| | DEV | STAGE |
|---|---|---|
| **Namespace** | `clinicalops` | `clinicalops` |
| **Context** | `clinicalops-dev-aks` | `clinicalops-stage-aks` |
| **Proxy Port** | `1080` | `1081` |
| **SSH Host** | `74.249.211.254` | `104.43.139.144` |

---

## All Commands

### DEV

| Command | Description |
|---|---|
| `make start-dev` | Start SOCKS proxy + all port-forwards |
| `make stop-dev` | Kill proxy + port-forwards + clean logs |
| `make doctor-dev` | Health check (proxy + cluster connectivity) |
| `make pods` | List pods |
| `make get-logs [filter]` | Stream logs (interactive or regex filter) |
| `make forward-all` | Start all port-forwards in background |
| `make start-new-dev` | Open new terminal with DEV proxy set |
| `make logs-new-dev` | Open new terminal streaming DEV logs |

### STAGE

| Command | Description |
|---|---|
| `make start-stage` | Start proxy + fetch AKS creds + port-forwards |
| `make stop-stage` | Kill proxy + port-forwards + clean logs |
| `make doctor-stage` | Health check (proxy + cluster connectivity) |
| `make pods-stage` | List pods |
| `make get-logs-stage [filter]` | Stream logs (interactive or regex filter) |
| `make forward-all-stage` | Start all port-forwards in background |
| `make start-new-stage` | Open new terminal with STAGE proxy set |
| `make logs-new-stage` | Open new terminal streaming STAGE logs |

### Individual Port Forwards

| Target | Local Port |
|---|---|
| `forward-document` / `forward-document-stage` | `8080` |
| `forward-gateway` / `forward-gateway-stage` | `8081` |
| `forward-internal-api` / `forward-internal-api-stage` | `8082` |
| `forward-auth` / `forward-auth-stage` | `8083` |
| `forward-workflow` / `forward-workflow-stage` | `8084` |
| `forward-vault` / `forward-vault-stage` | `8085` |
| `forward-external` / `forward-external-stage` | `8086` |
| `forward-ui` / `forward-ui-stage` | `3000` |
| `forward-voice-gateway` / `forward-voice-gateway-stage` | `8087` |
| `forward-scheduling-voice` / `forward-scheduling-voice-stage` | `8088` |

---

## Logs

```bash
# Interactive — shows pod list, pick by number/name/regex
make get-logs

# Filter by name or regex
make get-logs gateway
make get-logs "auth\|workflow"

# Stage
make get-logs-stage workflow
```

Logs stream in parallel for all matching pods with headers.

---

## How It Works

1. **SSH SOCKS Proxy** — `start-dev`/`start-stage` opens an SSH tunnel (`-D` flag) creating a local SOCKS5 proxy
2. **Explicit Proxy** — every `kubectl` call is prefixed with `HTTPS_PROXY=socks5://127.0.0.1:<port>` inline, never relying on global env vars
3. **Explicit Context** — every `kubectl` call uses `--context`, never relying on current kubeconfig context
4. **Isolation** — DEV (port 1080) and STAGE (port 1081) never interfere with each other
5. **Health Checks** — `doctor-*` validates proxy (`lsof`) and cluster connectivity (`kubectl get ns`) before any operation
6. **AKS Credentials** — `start-stage` fetches credentials with proxy **disabled** (Azure CLI doesn't need the tunnel)
7. **Clean Shutdown** — `stop-*` kills only processes for that environment using context-specific `pgrep` patterns

---

## Log Files

Background processes write to `/tmp/`:

| File | Purpose |
|---|---|
| `/tmp/dev-proxy.log` | DEV SSH tunnel output |
| `/tmp/stage-proxy.log` | STAGE SSH tunnel output |
| `/tmp/dev-forward-*.log` | DEV port-forward logs |
| `/tmp/stage-forward-*.log` | STAGE port-forward logs |

Cleaned up automatically by `make stop-dev` / `make stop-stage`.

## Pick up here
_Written 28 December 2026. Branch states are from that day._

- **Where it stands:** `hotfix/history-recursion-body-limit` (1 commit) stops a crash when saving resume history and allows larger requests. It is not in `main`.
- **Next:** check whether the live server already has this fix, then merge it.
- **Only on the Mac:** `.env.local` and `uploads/`.
- **Related:** `resume-builder-frontend`.
