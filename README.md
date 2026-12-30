# TrustVault

A document owner shares one file with a viewer, then revokes access. TrustVault puts that decision in the Express API and records the outcome in an audit log. The React client exposes document previews, sharing controls and an admin audit viewer.

[Hosted demo](https://trustvault-w92h.onrender.com) · [Threat model](THREATS.md) · [Database schema](prisma/schema.prisma) · [Engineering log](PROMPTS.md)

## Try a permission change

Use the [seeded local accounts](seed.ts) and a disposable test file.

1. As **Owner**, upload the file and grant read access to a viewer.
2. As **Viewer**, open the preview and try downloading the file.
3. As **Owner**, revoke the grant. Retry the request as the viewer.
4. As **Admin**, compare the access events in the [audit viewer](client/src/components/AuditViewer.tsx).

Use synthetic data for the demo. The seed accounts are shared examples.

## Where access decisions happen

```mermaid
flowchart LR
    A[React client] --> B[Authenticate request]
    B --> C[Check file permission]
    C -->|Allowed| D[Serve document]
    C -->|Denied| E[Reject request]
    D --> F[Audit log]
    E --> F
```

| Component | Starting point |
| --- | --- |
| Session checks and token revocation | [Authentication middleware](src/middleware/auth.middleware.ts) and [auth routes](src/routes/auth.routes.ts) |
| Per-document authorization | [Permission middleware](src/middleware/authorizeDocument.ts) and [document routes](src/routes/document.routes.ts) |
| Audit history and verification | [Audit service](src/services/audit.service.ts) and [admin audit routes](src/routes/audit.routes.ts) |

## Run locally

Use Node.js, npm and an empty PostgreSQL development database.

```sh
git clone https://github.com/RanjithJeelagaa/trustvault.git
cd trustvault
npm install
npm --prefix client install
```

Copy [.env.example](.env.example) to `.env`. Set `DATABASE_URL` for your development database and choose a private `JWT_SECRET`. See [server configuration](src/config/env.ts) for the remaining options.

```sh
npx prisma generate
npm run prisma:migrate -- --name init
npm run db:seed
npm run dev
```

In a second terminal at the repository root, run `npm run dev:client`. Open the URL printed by Vite. Its [development proxy](client/vite.config.ts) forwards API calls to port 3000 by default.

## API reference

Paths below use the `/api/v1` prefix.

| Operation | Method and path |
| --- | --- |
| Start or end a session | `POST /auth/login` · `POST /auth/logout` |
| Upload or list documents | `POST /documents` · `GET /documents` |
| Preview or download | `GET /documents/:id/view` · `GET /documents/:id/download` |
| List or grant permissions | `GET /documents/:id/permissions` · `POST /documents/:id/permissions` |
| Revoke one grant | `DELETE /documents/:id/permissions/:userId` |
| Review or verify audit entries | `GET /audit` · `GET /audit/verify` |

## Tests

> [!WARNING]
> [Test setup](tests/setup.ts) deletes records from the configured database. Point `DATABASE_URL` at a separate disposable database and apply the schema there before running `npm test`.

The [test suite](tests) covers authentication, document operations, access checks and auditing.
