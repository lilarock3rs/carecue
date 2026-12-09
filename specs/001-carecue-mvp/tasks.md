---

description: "Lista de tareas de implementación del MVP de CareCue"
---

# Tasks: CareCue MVP — guía HIPAA y de procesos dentro de HubSpot

**Input**: Design documents from `/specs/001-carecue-mvp/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml,
contracts/extension-messages.md, quickstart.md

**Tests**: obligatorios. La constitución (principio IV, NO NEGOCIABLE) exige test primero: cada
tarea de test se escribe y se ve fallar antes de la tarea de implementación que cubre.

**Numeración**: T115–T128 se añadieron tras `/speckit-analyze` (tests del sitio web y de la
extensión, `PhiGuard` para FR-033 y detección de desinstalación para FR-007e). Están en la fase donde
se ejecutan; manda el orden de la lista, no el número.

**Organization**: tareas agrupadas por historia de usuario. Todos los datos de pruebas, semillas y
fixtures son sintéticos (principio II). Ninguna tarea envía al servidor, guarda ni registra texto
escrito en registros de HubSpot ni valores de registros; la configuración que escriben los super
admins pasa por `PhiGuard` antes de guardarse (principio I, FR-033).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: se puede ejecutar en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: historia a la que pertenece (US1 a US5)
- Rutas según la estructura de `plan.md`: `apps/api`, `apps/web`, `apps/extension`, `packages/*`,
  `infra/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: inicializar el monorepo y las tres apps

- [ ] T001 Create the pnpm workspace at the repo root: `package.json` (scripts `dev`, `test`, `test:e2e`, `lint`, `typecheck`, `build`), `pnpm-workspace.yaml` (`apps/*`, `packages/*`), `tsconfig.base.json` (strict) and `.nvmrc` (`22`)
- [ ] T002 [P] Configure ESLint (flat config) and Prettier in `eslint.config.js` and `.prettierrc`
- [ ] T003 [P] Configure the Vitest workspace in `vitest.workspace.ts` covering `apps/api`, `apps/web`, `apps/extension` and `packages/*`
- [ ] T004 [P] Create `.env.example` with empty values for `DATABASE_URL`, `APP_BASE_URL`, `HUBSPOT_CLIENT_ID`, `HUBSPOT_CLIENT_SECRET`, `HUBSPOT_REDIRECT_URI`, `HUBSPOT_SCOPES`, `HUBSPOT_OPTIONAL_SCOPES`, `TOKEN_ENCRYPTION_KEY`, `SESSION_SECRET`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `EXTENSION_ID`
- [ ] T005 [P] Create `infra/docker-compose.dev.yml` with `postgres:16` (volume, port 5432) and `axllent/mailpit` (ports 1025 and 8025)
- [ ] T006 Scaffold the API package in `apps/api/package.json` and `apps/api/src/server.ts` (Fastify 5, Zod type provider, `GET /api/health` returning `{ "status": "ok" }`) (its contract is covered by T030)
- [ ] T007 [P] Scaffold the admin site in `apps/web/package.json`, `apps/web/index.html`, `apps/web/src/main.tsx` (React 19, Vite, React Router, TanStack Query; UI strings in English)
- [ ] T008 [P] Scaffold the extension in `apps/extension/package.json` and `apps/extension/wxt.config.ts` (Manifest V3, `host_permissions` `https://app.hubspot.com/*` and the CareCue API origin, `externally_connectable.matches` only the CareCue site origins, permissions `storage`)
- [ ] T009 [P] Scaffold the shared packages `packages/shared`, `packages/phi-detector`, `packages/compliance-core` (each with `package.json`, `src/index.ts`, `tsconfig.json`)
- [ ] T010 [P] Create `.github/workflows/ci.yml`: pnpm install, lint, typecheck, `pnpm test` with a Postgres service, build, and upload the zipped extension as an artifact
- [ ] T011 [P] Create the HubSpot app project in `infra/hubspot-app/` (`hsproject.json`, `src/app/app-hsmeta.json` with `auth.type: oauth`, `distribution: marketplace`, required scopes `oauth`, `crm.objects.contacts.read`, `crm.objects.companies.read`, `crm.objects.deals.read`, `tickets`, optional scope `settings.users.read`, redirect URLs for local and production) and document `hs project upload` in `infra/hubspot-app/README.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: acceso (login con HubSpot, roles, invitaciones, token de la extensión), cliente de
HubSpot seguro, base de datos y armazón de la extensión. Lo necesitan todas las historias
(FR-001 a FR-007e).

**⚠️ CRITICAL**: no empieza ninguna historia hasta terminar esta fase. T012 puede cambiar el diseño
del acceso.

### Spike de inicio de sesión (research.md R8)

- [ ] T012 Run the OAuth spike with `apps/api/scripts/spike-oauth.ts` on a HubSpot test account: install the app as a super admin, then authorize as a non-admin user with `settings.users.read` as optional scope; record the outcome, date and evidence (no real data) under a new heading "Resultado del spike (R8)" in `specs/001-carecue-mvp/research.md`. If the non-admin user is blocked, STOP and run `/speckit-clarify` to adopt plan B before T023

### Base de datos y configuración

- [ ] T013 Create the Prisma schema for the access entities in `apps/api/prisma/schema.prisma` and the first migration: `hubspot_account` (PK `portal_id` bigint; `status` `installed | uninstalled`; `access_token_enc`, `refresh_token_enc` bytea; `token_expires_at`; `scopes` text[]; `installed_at`; `uninstalled_at` null while installed), `app_user` (`hubspot_user_id` bigint unique not null; `email` citext unique not null), `session` (`kind` `web | extension`; `token_hash` bytea unique; `expires_at`; `revoked_at`), `invitation` (`status` `pending | accepted | revoked`; partial unique `(portal_id, email)` where `status <> 'revoked'`)
- [ ] T014 [P] Implement environment parsing with Zod in `apps/api/src/config/env.ts` (fail fast on missing variables from `.env.example`)
- [ ] T015 [P] Write the failing test `apps/api/tests/privacy/logger-redaction.test.ts`: request bodies, `authorization` headers and cookies never appear in log output
- [ ] T016 Implement the pino logger with redaction in `apps/api/src/plugins/logger.ts` (log only method, route, status, duration, `portalId`, error code) so T015 passes
- [ ] T017 [P] Write the failing test `apps/api/tests/unit/crypto.test.ts` for AES-256-GCM token encryption (round trip, tamper detection, wrong key)
- [ ] T018 Implement token encryption in `apps/api/src/hubspot/crypto.ts` so T017 passes
- [ ] T019 [P] Write the failing test `apps/api/tests/privacy/hubspot-client-allowlist.test.ts`: the client throws for any path outside `/oauth/v1/token`, `/oauth/v1/access-tokens/{token}`, `/crm/v3/properties/{objectType}`, `/crm/v3/pipelines/{objectType}`, `/settings/users/...`, and specifically for `/crm/v3/objects/*`
- [ ] T020 Implement the HubSpot client in `apps/api/src/hubspot/client.ts` (endpoint allowlist, token refresh before `token_expires_at`, retry with backoff on 429, `token_revoked` error mapping to `hubspot_account.status = uninstalled`) so T019 passes
- [ ] T021 [P] Implement the error handler and error schema `{ code, message }` in `apps/api/src/plugins/errors.ts` (codes `unauthorized`, `forbidden`, `not_super_admin`, `not_invited`, `not_installed`, `audit_running`, `validation_failed`)
- [ ] T022 [P] Create Zod schemas and types mirroring `contracts/openapi.yaml` in `packages/shared/src/schemas.ts` and export them from `packages/shared/src/index.ts`
- [ ] T023 [P] Create the contract-test helper in `apps/api/tests/contract/helpers.ts` (load `specs/001-carecue-mvp/contracts/openapi.yaml`, validate `fastify.inject` responses with Ajv)
- [ ] T024 [P] Create the HubSpot mock in `apps/api/tests/mocks/hubspot.ts` with MSW: synthetic portals `90000001` and `90000002`, one super admin user and one regular user (`*.example.com` emails), token info, users by email, properties and pipelines

### Acceso: login, sesiones, roles, invitaciones

- [ ] T025 Write the failing integration test `apps/api/tests/integration/auth-callback.test.ts`: callback installs a new portal (encrypted tokens stored), creates `app_user`, sets cookie `carecue_session` (`httpOnly`, `Secure`, `SameSite=Lax`, 12 h), accepts a pending invitation whose email matches and the user has access to the portal, and leaves it `pending` when the user has no access
- [ ] T026 Implement OAuth start/callback in `apps/api/src/auth/oauth.ts` and `apps/api/src/auth/routes.ts` (`GET /api/auth/hubspot/start` with `state` cookie and `returnTo` matching `^/`; `GET /api/auth/hubspot/callback`; identify the user via `GET /oauth/v1/access-tokens/{token}` fields `user`, `user_id`, `hub_id`) so T025 passes
- [ ] T027 Implement sessions in `apps/api/src/auth/sessions.ts` (32-byte random tokens stored as SHA-256 `token_hash`; `web` 12 h, `extension` 30 days; logout revokes the user's `extension` sessions)
- [ ] T028 [P] Write the failing test `apps/api/tests/integration/access.test.ts`: super admin detected via `GET /settings/users/{email}?idProperty=EMAIL` → `super_admin`; regular user with accepted invitation → `invited`; regular user without invitation → no access; uninstalled portal → `not_installed`; result cached 10 minutes and recomputed on login and whenever the user switches account (site account switcher or a different `portalId` from the extension), FR-007b
- [ ] T029 Implement the access resolver and guards `requireSession`, `requireAccountAccess`, `requireSuperAdmin` in `apps/api/src/auth/access.ts` so T028 passes
- [ ] T030 [P] Write the failing contract tests `apps/api/tests/contract/auth.test.ts` for `GET /api/health` (public, `{ "status": "ok" }`), `GET /api/auth/hubspot/start` (public, 302 to HubSpot with `state` cookie; `returnTo` not matching `^/` → 422), `GET /api/auth/hubspot/callback` (public, 302 to the site; invalid `state` → 400), `GET /api/me` (including `pendingInvitations`), `POST /api/auth/logout`, `POST /api/auth/extension-token`; every response validated against `openapi.yaml`
- [ ] T031 Implement `GET /api/me` (user, accounts with role, `installUrl`, `pendingInvitations` with account name and reason `no_hubspot_access`), `POST /api/auth/logout`, `POST /api/auth/extension-token` in `apps/api/src/accounts/me.routes.ts` so T030 passes
- [ ] T032 [P] Write the failing tests `apps/api/tests/contract/invitations.test.ts` and `apps/api/tests/integration/invitations.test.ts`: only super admins invite, list and revoke; duplicate active invitation → 409; email sent to Mailpit contains only account name and site link
- [ ] T033 Implement invitations in `apps/api/src/invitations/routes.ts` and the mailer in `apps/api/src/invitations/mailer.ts` (Nodemailer over SMTP) so T032 passes
- [ ] T034 Implement the seed in `apps/api/prisma/seed.ts`: portals `90000001` and `90000002` (synthetic names), users `admin@example.com` and `staff@example.com`, one accepted invitation

### Configuración de la extensión (base)

- [ ] T035 [P] Write the failing contract test `apps/api/tests/contract/extension-config.test.ts` for `GET /api/extension/config/{portalId}` (Bearer token; 401 without token; 403 `not_invited` / `not_installed`; `ETag` and 304); with seeded classifications, notes and locks the body contains only `unprotected`/`misclassified` classifications, active notes and active valid locks, and `version` changes when any of them changes
- [ ] T036 Implement `GET /api/extension/config/{portalId}` in `apps/api/src/extension/config.routes.ts` returning `{ portalId, version, classifications: [], notes: [], locks: [] }` with a `version` hash used as `ETag`, so the base part of T035 passes (stories fill the lists)
- [ ] T120 [P] Write the failing integration test `apps/api/tests/integration/uninstall.test.ts` (FR-007e): when the portal's installation check is older than 10 minutes, a request to `GET /api/me` or `GET /api/extension/config/{portalId}` refreshes the token via `POST /oauth/v1/token`; an `invalid_grant`/401 answer marks `hubspot_account.status = uninstalled`, removes the portal from `/api/me` and returns 403 `not_installed` to the extension; any other HubSpot call answered with 401 does the same
- [ ] T121 Implement the installation check in `apps/api/src/auth/installation.ts` (at most once every 10 minutes per portal, through the allowlisted client) and call it from the access resolver in `apps/api/src/auth/access.ts`, so T120 passes

### Sitio web y extensión: armazón

- [ ] T115 [P] Set up admin-site tests: `apps/web/vitest.config.ts` with Testing Library, `apps/web/playwright.config.ts` serving the Vite build, and the API mock `apps/web/tests/mocks/api.ts` (MSW, synthetic data from the seed) shared by component and e2e tests
- [ ] T116 [P] Write the failing Playwright test `apps/web/tests/e2e/access.spec.ts`: "Sign in with HubSpot" redirects to the start URL; accounts list and account switcher; empty state with the install link (FR-006a); admin navigation only for `super_admin`; an invited user sees only their accounts and the extension status (FR-007d); a pending invitation without access to the account shows the reason and what to ask the super admin; the guidance disclaimer is visible (FR-004); after login the site sends `carecue.session` to the extension (mocked `chrome.runtime.sendMessage`), sends `carecue.logout` on logout, and shows the extension install link when sending fails
- [ ] T117 [P] Write the failing Playwright test `apps/web/tests/e2e/invitations.spec.ts`: invite by email, duplicate shows the 409 message, pending and accepted lists, revoke
- [ ] T037 [P] Implement the typed API client in `apps/web/src/api/client.ts` using `packages/shared`
- [ ] T038 Implement the site shell in `apps/web/src/routes/login.tsx`, `apps/web/src/routes/accounts.tsx` and `apps/web/src/components/Layout.tsx`: "Sign in with HubSpot", accounts list with account switcher, empty state "Accounts need the CareCue app installed" with the install link (FR-006a), admin navigation only for `super_admin` (FR-007d), invited users see only their accounts and extension status, pending-invitation reason message, so T116 passes
- [ ] T039 [P] Implement the guidance disclaimer "CareCue provides guidance only; it does not certify HIPAA compliance." in `apps/web/src/components/Disclaimer.tsx` and show it in the layout footer and in the extension popup (FR-004)
- [ ] T040 Implement the invitations page in `apps/web/src/routes/invitations.tsx` (invite by email, list pending/accepted, revoke) so T117 passes
- [ ] T041 Implement the site → extension token bridge in `apps/web/src/lib/extension-bridge.ts` (`{ type: "carecue.session", token, expiresAt }` after login, `{ type: "carecue.logout" }` on logout, extension install link if `sendMessage` fails) so the bridge part of T116 passes
- [ ] T042 [P] Write the failing unit test `apps/extension/tests/unit/url.test.ts` for parsing `app.hubspot.com/contacts/{portalId}/record/{objectTypeId}/{recordId}` (`0-1` contacts, `0-2` companies, `0-3` deals, `0-5` tickets; anything else → null)
- [ ] T043 Implement the URL parser in `apps/extension/src/hubspot-dom/url.ts` so T042 passes
- [ ] T118 [P] Write the failing unit test `apps/extension/tests/unit/background.test.ts` (fake `chrome.*` APIs): token accepted only from CareCue origins and stored in `chrome.storage.session`; `config.get` answers `ok | signed_out | not_installed | not_invited | offline`; when the API is unreachable it serves the last cached config with state `offline`; refresh with `ETag` on account change and every 5 minutes; `config.changed` broadcast
- [ ] T119 [P] Write the failing component test `apps/extension/tests/unit/popup.test.ts`: one English message per state from `contracts/extension-messages.md` section 4 (including `no_rules` when the config is empty), the guidance disclaimer, and the UI-only notice from that section
- [ ] T044 Implement the background worker in `apps/extension/entrypoints/background.ts` and `apps/extension/src/config.ts`: receive token via `onMessageExternal` (only CareCue origins), store it in `chrome.storage.session`, answer `config.get` with `ok | signed_out | not_installed | not_invited | offline`, cache config per `portalId` in `chrome.storage.local`, refresh with `ETag` on account change and every 5 minutes, broadcast `config.changed`, so T118 passes
- [ ] T045 Implement the extension popup in `apps/extension/entrypoints/popup/` showing the states and English messages from `contracts/extension-messages.md` section 4 (including `no_rules`) and the UI-only notice, so T119 passes
- [ ] T046 [P] Create synthetic HubSpot record page fixtures in `apps/extension/tests/fixtures/` (`contact-record.html`, `deal-record.html`) served locally, and the Playwright config `apps/extension/playwright.config.ts` launching Chromium with the unpacked extension and HubSpot API calls mocked

**Checkpoint**: login, roles, invitaciones, token de la extensión y configuración vacía funcionan;
las historias pueden empezar.

---

## Phase 3: User Story 1 - Avisos sobre campos sensibles (Priority: P1) 🎯 MVP

**Goal**: la extensión marca campos no protegidos o mal clasificados y avisa, en el navegador, cuando
se escribe información de salud en ellos.

**Independent Test**: con una clasificación `unprotected`, abrir el contacto sintético, ver icono y
advertencia, escribir un diagnóstico sintético y ver el aviso en < 1 s; ninguna petición contiene el
texto (quickstart escenario 2).

### Tests for User Story 1 ⚠️

- [ ] T047 [P] [US1] Create the synthetic corpus `packages/phi-detector/tests/corpus/positive.json` and `negative.json` (at least 100 English texts each: diagnoses and conditions, medications, medical record numbers, insurance/member IDs, SSN, dates of birth with clinical context; negatives with similar words in non-clinical use)
- [ ] T048 [P] [US1] Write the failing test `packages/phi-detector/tests/detector.test.ts`: recall ≥ 90 % on positives and false positive rate < 10 % on negatives (SC-002); input truncated to 5,000 characters
- [ ] T049 [P] [US1] Write the failing contract test `apps/api/tests/contract/classifications.test.ts` for `GET/PUT/DELETE /api/accounts/{portalId}/classifications...` (super admin only; `status` `protected | unprotected | misclassified`; `warningMessage` max 280); a change is reflected in `GET /api/extension/config/{portalId}` with a new `version`
- [ ] T050 [P] [US1] Write the failing contract test `apps/api/tests/contract/extension-events.test.ts`: `POST /api/extension/events` accepts valid batches (1 to 100 events), rejects any extra field with 422 (`additionalProperties: false`), rejects `propertyName` not matching `^[a-z0-9_]+$`, rejects `warning_shown`, `warning_ignored_saved` and `lock_shown` events without `propertyName`, and stored rows have no user, session, text or value columns
- [ ] T051 [P] [US1] Write the failing Playwright test `apps/extension/tests/e2e/privacy.spec.ts`: type synthetic PHI texts into unprotected fields, record every outgoing request of the extension and page, assert none contains any typed text (SC-001)
- [ ] T052 [P] [US1] Write the failing Playwright test `apps/extension/tests/e2e/warnings.spec.ts`: icon and tooltip on `unprotected`/`misclassified` fields, inline warning within 1 s after typing stops (SC-003), no warning on `protected` fields, dismissing does not block saving (FR-011), missing field on the page does not break it
- [ ] T122 [P] [US1] Write the failing component test `apps/web/tests/unit/phi-guard.test.tsx` (FR-033): typing synthetic PHI into a guarded field and pressing Save shows the warning before any request is sent; "Edit text" keeps the form open; "Save anyway" sends it; text without PHI saves directly; the analysis makes no network call
- [ ] T124 [P] [US1] Write the failing Playwright test `apps/web/tests/e2e/classifications.spec.ts`: list, add by object type + internal property name, edit status and warning message, delete; a warning message with synthetic PHI triggers the PhiGuard warning before saving

### Implementation for User Story 1

- [ ] T053 [US1] Add `property_classification` (unique `(portal_id, object_type, property_name)`; `status` `protected | unprotected | misclassified`; `warning_message` max 280; `source` `manual | finding`) and `usage_event` (`event_type` `warning_shown | warning_ignored_saved | note_shown | lock_shown`; `object_type`; `property_name` nullable; `occurred_at`; no user column) to `apps/api/prisma/schema.prisma` with a migration
- [ ] T054 [P] [US1] Implement the detector in `packages/phi-detector/src/patterns.ts`, `packages/phi-detector/src/terms.ts` and `packages/phi-detector/src/detect.ts` (returns only `{ matched: boolean, categories: string[] }`, never the matched text) so T048 passes
- [ ] T123 [US1] Implement `PhiGuard` in `apps/web/src/components/PhiGuard.tsx` (wraps free-text inputs, runs `packages/phi-detector` on save, English warning with "Edit text" and "Save anyway") so T122 passes
- [ ] T055 [US1] Implement classification routes in `apps/api/src/accounts/classifications.routes.ts` (super admin) so T049 passes
- [ ] T056 [US1] Include classifications with status `unprotected` or `misclassified` (and their `warningMessage`) in `apps/api/src/extension/config.routes.ts`, bumping `version` on change, so the config part of T049 and T035 passes
- [ ] T057 [US1] Implement `POST /api/extension/events` in `apps/api/src/extension/events.routes.ts` (requires access to the portal; stores only `event_type`, `object_type`, `property_name`, `occurred_at`) so T050 passes
- [ ] T058 [P] [US1] Implement field location by internal property name in `apps/extension/src/hubspot-dom/fields.ts` (all selectors in this module; return null when not found)
- [ ] T059 [P] [US1] Implement the field badge and tooltip in `apps/extension/src/ui/field-badge.ts` (English copy from `warningMessage` or a default)
- [ ] T060 [P] [US1] Implement the inline PHI warning in `apps/extension/src/ui/phi-warning.ts` (400 ms debounce, max 5,000 characters, dismissible, suggested action)
- [ ] T061 [P] [US1] Implement event batching in `apps/extension/src/events.ts` (send every 30 s or at 20 events; drop on 4xx)
- [ ] T062 [US1] Wire the content script in `apps/extension/entrypoints/hubspot.content.ts`: parse URL, request config, mark fields, run the detector on input, emit `warning_shown` and `warning_ignored_saved` (save while the warning is active) with only object type and property name; re-run on `config.changed` and on account change, so T051 and T052 pass
- [ ] T063 [US1] Implement the classifications page in `apps/web/src/routes/classifications.tsx` (list, add by object type + internal property name, edit status and warning message with `PhiGuard`, delete) so T124 passes

**Checkpoint**: US1 funciona y se demuestra sola (MVP).

---

## Phase 4: User Story 2 - Auditoría de propiedades (Priority: P2)

**Goal**: auditar solo metadatos de propiedades, clasificar riesgos y convertir hallazgos en reglas;
primera auditoría automática al instalar.

**Independent Test**: lanzar la auditoría en la cuenta sintética sembrada; el informe detecta el 100 %
de los riesgos sembrados y no hay llamadas a endpoints de registros (quickstart escenario 3).

### Tests for User Story 2 ⚠️

- [ ] T064 [P] [US2] Create the fixture `apps/api/tests/fixtures/properties-seeded.json` with synthetic property definitions for the four objects, including known risks for each rule and safe properties, and the expected findings list
- [ ] T065 [P] [US2] Write the failing table test `packages/compliance-core/tests/rules.test.ts`: `PHI_NAME_NOT_SENSITIVE` (health term in name or label and `dataSensitivity = non_sensitive`) → high; `FREE_TEXT_PHI_PRONE` (`string` with `fieldType` `text`/`textarea`, `non_sensitive`, name like notes/comments/details/reason/description) → medium; `SENSITIVE_UNCLASSIFIED` (`sensitive`/`highly_sensitive` and no classification) → low; only the highest finding per property; English explanation and recommendation per code
- [ ] T066 [P] [US2] Write the failing contract test `apps/api/tests/contract/audits.test.ts` for `POST/GET /api/accounts/{portalId}/audits`, `GET .../audits/{auditId}` (filters `level`, `objectType`), `GET .../export` (CSV), `POST .../findings/{findingId}/convert`; second audit while one is `queued`/`running` → 409 `audit_running`
- [ ] T067 [P] [US2] Write the failing integration test `apps/api/tests/integration/audit-run.test.ts`: with the MSW mock, the audit requests each object three times (`dataSensitivity` = `non_sensitive`, `sensitive`, `highly_sensitive`), stores `property_snapshot` without values, finds 100 % of seeded risks (SC-005), makes zero calls to record endpoints, finishes 2,000 properties in < 2 min (SC-004), and marks `failed` with `error_code = token_revoked` on 401
- [ ] T068 [P] [US2] Write the failing integration test `apps/api/tests/integration/install-audit.test.ts`: first OAuth callback for a new portal queues an audit with `trigger = install` (FR-013a); `running` audits older than 10 minutes are requeued on startup
- [ ] T125 [P] [US2] Write the failing Playwright test `apps/web/tests/e2e/audits.spec.ts`: run audit and see its status; history with date, summary and the change in risk count against the previous audit; findings sorted by level with level and object filters; CSV export; "Create warning rule" creates the classification

### Implementation for User Story 2

- [ ] T069 [US2] Add `audit` (`trigger` `install | manual`; `status` `queued | running | completed | failed`; counts; `error_code`; partial unique one `queued`/`running` per portal), `property_snapshot` (no values or enum options) and `finding` (`rule_code`; `level` `high | medium | low`; `explanation`; `recommendation`; `classification_id` nullable) to `apps/api/prisma/schema.prisma` with a migration
- [ ] T070 [P] [US2] Implement the health-term dictionary and name normalization in `packages/compliance-core/src/health-terms.ts`
- [ ] T071 [US2] Implement the audit rules and English templates in `packages/compliance-core/src/rules.ts` so T065 passes
- [ ] T072 [US2] Implement the audit runner in `apps/api/src/audits/run-audit.ts` (fetch properties via the allowlisted client, snapshot, evaluate rules, save findings and counts)
- [ ] T073 [US2] Implement the in-process queue worker in `apps/api/src/audits/worker.ts` (`SELECT ... FOR UPDATE SKIP LOCKED`, requeue stale `running` on startup) and register it in `apps/api/src/server.ts`
- [ ] T074 [US2] Queue the install audit from the OAuth callback in `apps/api/src/auth/routes.ts` when a portal is installed for the first time or reinstalled, so T068 passes
- [ ] T075 [US2] Implement audit routes, CSV export and finding conversion (one action creates or updates the classification with `source = finding`) in `apps/api/src/audits/routes.ts` so T066 and T067 pass
- [ ] T076 [US2] Implement the audits pages in `apps/web/src/routes/audits/index.tsx` (history with the change in risk count against the previous audit, run audit, status) and `apps/web/src/routes/audits/[auditId].tsx` (findings sorted by level, filters by level and object, export, "Create warning rule" per finding) so T125 passes
- [ ] T077 [US2] Add to the classifications page in `apps/web/src/routes/classifications.tsx` a property picker fed by the findings of the latest completed audit (`GET /api/accounts/{portalId}/audits/{auditId}`), keeping manual entry

**Checkpoint**: US1 y US2 funcionan por separado.

---

## Phase 5: User Story 3 - Violaciones y calificación (Priority: P3)

**Goal**: vista de cumplimiento por cuenta con violaciones por nivel y calificación A–F con tendencia.

**Independent Test**: con una cuenta auditada y eventos sintéticos, la lista, los niveles y la
calificación coinciden con las reglas (quickstart escenario 4).

### Tests for User Story 3 ⚠️

- [ ] T078 [P] [US3] Write the failing table test `packages/compliance-core/tests/grade.test.ts`: `score = max(0, 100 − 15·high − 5·medium − 1·low)` over open violations only; letters A ≥ 90, B ≥ 80, C ≥ 70, D ≥ 60, F < 60; boundary cases 90/89/80/79/70/69/60/59/0 (SC-009)
- [ ] T079 [P] [US3] Write the failing integration test `apps/api/tests/integration/violations.test.ts`: each finding opens a violation with the same level; a later audit that no longer detects it resolves it; a re-detected resolved violation opens a new one; accept requires a justification of at least 10 characters, stops counting and stays listed; reopen counts again; every transition inserts a `grade_snapshot`
- [ ] T080 [P] [US3] Write the failing integration test `apps/api/tests/integration/ignored-window.test.ts` with a fake clock: 1–2 `warning_ignored_saved` events in 30 days on a property → medium; 3 or more → high; no events in 30 days → resolved; `usage_event` rows older than 90 days are deleted; changes insert a grade with `reason = window`
- [ ] T081 [P] [US3] Write the failing contract test `apps/api/tests/contract/compliance.test.ts` for `GET /api/accounts/{portalId}/compliance` (filters `level`, `source`, `objectType`, `status`; `grade` null before the first completed audit; `gradingNote` present), `POST .../violations/{id}/accept`, `POST .../violations/{id}/reopen`; the view answers in < 1 s with 500 seeded violations; `previousGrade` is the grade at the end of the previous completed audit (null with fewer than two), `trend` lists every snapshot oldest first, and `lastAudit` is the latest audit in any status
- [ ] T126 [P] [US3] Write the failing Playwright test `apps/web/tests/e2e/compliance.spec.ts` and component tests `apps/web/tests/unit/compliance.test.tsx`: grade card and trend, violations sorted by level with filters, accept requires a justification (PhiGuard on it), reopen, "How the grade works" panel, states no audit / running / failed with "Run audit", and "100 (A)" when nothing is open

### Implementation for User Story 3

- [ ] T082 [US3] Add `violation` (`source` `audit | ignored_warning`; `level`; `status` `open | resolved | accepted`; `occurrences_30d`; `accepted_justification` required when `accepted`; partial unique `(portal_id, source, rule_code, object_type, property_name)` where `status <> 'resolved'`) and `grade_snapshot` (`score` 0–100; `letter` `A | B | C | D | F`; open counts; `reason` `audit | status_change | window`; `audit_id` FK required when `reason = audit`) to `apps/api/prisma/schema.prisma` with a migration
- [ ] T083 [P] [US3] Implement the grade calculation in `packages/compliance-core/src/grade.ts` so T078 passes
- [ ] T084 [US3] Implement the grade service in `apps/api/src/compliance/grade.service.ts` (insert a snapshot on every audit completion, with its `audit_id`, and on every status change)
- [ ] T085 [US3] Implement audit-to-violation sync in `apps/api/src/compliance/sync-audit.ts` and call it when an audit completes in `apps/api/src/audits/run-audit.ts`, so T079 passes
- [ ] T086 [US3] Implement the 30-day reconciliation and 90-day event cleanup in `apps/api/src/compliance/reconcile-window.ts`, called after `POST /api/extension/events` and before serving the compliance view, so T080 passes
- [ ] T087 [US3] Implement compliance routes in `apps/api/src/compliance/routes.ts` (view with current and previous grade, trend, last audit, filtered violations, `gradingNote` with the formula and the guidance-only notice; accept; reopen) so T081 passes
- [ ] T088 [US3] Implement the compliance page in `apps/web/src/routes/compliance.tsx`: grade card (letter, score, change since previous audit), trend chart, violations table sorted by level with filters, accept dialog with required justification, reopen, "How the grade works" panel, states for no audit / audit running / audit failed with a "Run audit" button, and "100 (A)" state when nothing is open; `PhiGuard` on the justification; so T126 passes

**Checkpoint**: US1, US2 y US3 funcionan; la vista muestra la calificación.

---

## Phase 6: User Story 4 - Notas de proceso y bloqueos (Priority: P4)

**Goal**: notas por objeto, pipeline y etapa, y campos bloqueados hasta cumplir una condición,
evaluada en el navegador.

**Independent Test**: configurar una nota y un bloqueo, abrir el negocio sintético como invitado, ver la
nota y desbloquear el campo al cumplir la condición sin recargar (quickstart escenario 5).

### Tests for User Story 4 ⚠️

- [ ] T089 [P] [US4] Write the failing contract test `apps/api/tests/contract/guidance.test.ts` for notes and locks CRUD and `GET /api/accounts/{portalId}/pipelines/{objectType}` (`title` max 120, `body` max 2,000 limited Markdown without HTML, lock `message` max 280, `conditionValue` max 200; required fields per `conditionType` enforced by the `oneOf` variants of `FieldLockInput`: `property_has_value` → `conditionProperty`, `property_equals` → `conditionProperty` and `conditionValue`, `stage_is` → `pipelineId` and `stageId`); changes to notes and locks are reflected in `GET /api/extension/config/{portalId}` with a new `version`, and inactive or invalid ones are excluded
- [ ] T090 [P] [US4] Write the failing unit tests `apps/extension/tests/unit/guidance.test.ts`: most specific note wins (stage > pipeline > object); lock conditions evaluated from values read in the page and never sent anywhere; invalid locks ignored
- [ ] T091 [P] [US4] Write the failing integration test `apps/api/tests/integration/lock-health.test.ts`: when an audit no longer finds the locked property or the condition property, the lock becomes `health = invalid` and is excluded from the extension config
- [ ] T092 [P] [US4] Write the failing Playwright test `apps/extension/tests/e2e/notes-locks.spec.ts`: note shown and collapsible on the deal fixture; locked field not editable with the missing action shown; unlocks without reload when the condition is met; `note_shown` and `lock_shown` events carry no values
- [ ] T127 [P] [US4] Write the failing Playwright test `apps/web/tests/e2e/guidance.spec.ts`: create, edit, activate and deactivate notes and locks with pipeline/stage pickers; invalid locks flagged; PhiGuard warning on note title/body, lock message and condition value; UI-only notice shown on the locks page

### Implementation for User Story 4

- [ ] T093 [US4] Add `process_note` and `field_lock` (`condition_type` `property_has_value | property_equals | stage_is`; `health` `valid | invalid`) to `apps/api/prisma/schema.prisma` with a migration
- [ ] T094 [US4] Implement notes, locks and pipelines routes in `apps/api/src/guidance/routes.ts` (super admin; Markdown sanitized; pipelines via the allowlisted client) so T089 passes
- [ ] T095 [US4] Implement lock health checks in `apps/api/src/guidance/lock-health.ts`, called when an audit completes, so T091 passes
- [ ] T096 [US4] Include active notes and active valid locks in `apps/api/src/extension/config.routes.ts`, so the config part of T089 passes
- [ ] T097 [P] [US4] Implement note selection and lock evaluation in `apps/extension/src/guidance/notes.ts` and `apps/extension/src/guidance/locks.ts` so T090 passes
- [ ] T098 [P] [US4] Implement the note panel and lock overlay in `apps/extension/src/ui/note-panel.ts` and `apps/extension/src/ui/lock-overlay.ts` (English copy, collapsible)
- [ ] T099 [US4] Wire notes and locks into `apps/extension/entrypoints/hubspot.content.ts` (re-evaluate on field changes, emit `note_shown` and `lock_shown`) so T092 passes
- [ ] T100 [US4] Implement the notes and locks pages in `apps/web/src/routes/guidance/notes.tsx` and `apps/web/src/routes/guidance/locks.tsx` (pipeline/stage pickers, invalid locks flagged, `PhiGuard` on note title and body and on lock message and condition value, notice "Do not enter patient information in condition values", and the UI-only notice that imports, integrations and the HubSpot API are not blocked) so T127 passes

**Checkpoint**: US1 a US4 funcionan.

---

## Phase 7: User Story 5 - Librería de playbooks (Priority: P5)

**Goal**: guardar, buscar y preparar la réplica de playbooks; la comprobación muestra propiedades que
faltan y no crea nada en HubSpot.

**Independent Test**: crear un playbook sintético, buscarlo por etiqueta y comprobarlo contra la cuenta
2 (quickstart escenario 6).

### Tests for User Story 5 ⚠️

- [ ] T101 [P] [US5] Write the failing contract test `apps/api/tests/contract/playbooks.test.ts` for CRUD and search (`name` max 120, `goal` max 500, `steps` 1 to 50 with `title` max 120 and `description` max 1,000, `tags` max 40 characters each, `complianceNotes` max 2,000); a user only sees their own playbooks; `POST /api/playbooks/{playbookId}/replication-check` response validated against `openapi.yaml` (`present`, `missing`; 403 without access to the target portal)
- [ ] T102 [P] [US5] Write the failing integration test `apps/api/tests/integration/replication-check.test.ts`: returns `present` and `missing` for the target portal using metadata only, requires access to the target portal, and the HubSpot mock records zero write requests (FR-025)
- [ ] T128 [P] [US5] Write the failing Playwright test `apps/web/tests/e2e/playbooks.spec.ts`: create, edit and delete a playbook; search by name and tag; replication check dialog shows missing properties for the target account; PhiGuard warning on goal, steps and compliance notes

### Implementation for User Story 5

- [ ] T103 [US5] Add `playbook` (`steps` jsonb; `required_properties` jsonb; `tags` text[] with GIN index; `owner_id` FK) to `apps/api/prisma/schema.prisma` with a migration
- [ ] T104 [US5] Implement playbook routes and search in `apps/api/src/playbooks/routes.ts` so T101 passes
- [ ] T105 [US5] Implement the replication check in `apps/api/src/playbooks/replication-check.ts` (latest `property_snapshot`, or a live metadata read when none exists) so T102 and the replication-check part of T101 pass
- [ ] T106 [US5] Implement the playbook pages in `apps/web/src/routes/playbooks/index.tsx` (search by name or tag), `apps/web/src/routes/playbooks/[playbookId].tsx` (view, edit, guide) and the replication check dialog with a target account picker; `PhiGuard` on goal, step descriptions and compliance notes; so T128 passes

**Checkpoint**: las 5 historias funcionan.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T107 [P] Create `apps/api/Dockerfile` (multi-stage, runs `prisma migrate deploy` on start) and `infra/Caddyfile` (TLS, serve `apps/web` build, proxy `/api` to the API)
- [ ] T108 [P] Create `infra/docker-compose.prod.yml` (`caddy`, `api`, `postgres` with a persistent volume) and `infra/backup.sh` (daily `pg_dump` with 7-day rotation)
- [ ] T109 Create `.github/workflows/deploy.yml` (manual trigger from the delivery branch: build images, push to GHCR, SSH to the Hostinger VPS, `docker compose pull && up -d`); secrets only in GitHub Actions secrets
- [ ] T110 [P] Add a privacy review test `apps/api/tests/privacy/schema-review.test.ts` that fails if any Prisma model gains a column named like `value`, `text`, `content` or `user_id` on `usage_event`, as a guard for principle I
- [ ] T111 Run every scenario in `specs/001-carecue-mvp/quickstart.md` against a local build and fix gaps; record results (no real data) in `specs/001-carecue-mvp/quickstart.md`
- [ ] T112 [P] Fill `readme.md` section 1.4 (local install from quickstart), section 2.6 with real test examples, and section 1.3 with synthetic screenshots or a video link
- [ ] T113 [P] Log the key implementation prompts and human corrections in `prompts.md` (sections 2.6, 6 and 7)
- [ ] T114 Fill `readme.md` section 6 with three tickets (backend, frontend, database) taken from this file, and section 7 with the delivery branches' main changes

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: sin dependencias.
- **Foundational (Phase 2)**: depende de Setup y BLOQUEA todas las historias. T012 (spike) va primero
  y puede desviar el diseño del acceso (plan B).
- **User Stories (Phases 3–7)**: dependen de Foundational; se hacen en orden de prioridad.
- **Polish (Phase 8)**: T107–T109 pueden empezar tras Foundational; el resto, al final.

### User Story Dependencies

- **US1 (P1)**: solo Foundational. `PhiGuard` (T123) necesita el detector (T054) y lo usan las
  páginas de US1 a US5.
- **US2 (P2)**: solo Foundational. T077 mejora la página de US1 si ya existe.
- **US3 (P3)**: necesita los hallazgos de US2 (T085) y los eventos de US1 (T057); se prueba sola con
  datos sintéticos sembrados.
- **US4 (P4)**: solo Foundational; T095 se engancha a la auditoría de US2 si existe.
- **US5 (P5)**: solo Foundational; usa `property_snapshot` de US2 si existe, si no lee metadatos.

### Within Each User Story

- Tests escritos y fallando antes de implementar (principio IV).
- Migración → paquetes puros → servicios → rutas → extensión y sitio web.
- La historia termina cuando pasan sus tests y su escenario del quickstart.

### Parallel Opportunities

- Setup: T002–T005 y T007–T011 en paralelo tras T001.
- Foundational: T014, T015, T017, T019, T021–T024 en paralelo; luego acceso (T025–T034), configuración de la extensión (T035–T036) y desinstalación (T120–T121, tras T036)
  y, en paralelo con él, los tests del sitio web (T115–T117) y el armazón de la extensión (T042–T046,
  T118–T119).
- Dentro de cada historia: todas las tareas de test [P] juntas; luego las tareas [P] de paquetes y UI.

---

## Parallel Example: User Story 1

```bash
# Tests de US1 a la vez:
Task: "T047 Synthetic corpus in packages/phi-detector/tests/corpus/"
Task: "T049 Contract test classifications in apps/api/tests/contract/classifications.test.ts"
Task: "T050 Contract test extension events in apps/api/tests/contract/extension-events.test.ts"
Task: "T051 Privacy e2e in apps/extension/tests/e2e/privacy.spec.ts"
Task: "T052 Warnings e2e in apps/extension/tests/e2e/warnings.spec.ts"
Task: "T122 PhiGuard component test in apps/web/tests/unit/phi-guard.test.tsx"
Task: "T124 Classifications e2e in apps/web/tests/e2e/classifications.spec.ts"

# Implementación independiente de US1 a la vez:
Task: "T054 Detector in packages/phi-detector/src/"
Task: "T058 Field locator in apps/extension/src/hubspot-dom/fields.ts"
Task: "T059 Field badge in apps/extension/src/ui/field-badge.ts"
Task: "T060 PHI warning in apps/extension/src/ui/phi-warning.ts"
```

---

## Implementation Strategy

### Primer incremento (US1)

El MVP son las 5 historias. El primer incremento operativo es US1:

1. Fase 1 (Setup) y fase 2 (Foundational), empezando por el spike T012.
2. Fase 3 (US1).
3. **Parar y validar** con el escenario 2 del quickstart.

### Incremental Delivery (ramas de entrega del curso)

1. `feature/entrega-1-lmam`: documentación técnica, sin código (spec, plan, tareas, `readme.md` y `prompts.md`).
2. `feature/entrega-2-lmam`: Setup + Foundational + US1 operativa de extremo a extremo (mínimo del curso); US2 y US3 si da el tiempo.
3. `final-project-lmam`: US1–US3 al 100 % (imprescindibles) y Polish (tests completos y despliegue en el VPS de Hostinger); US4 y US5 (deseables) si da el tiempo.
4. Si falta tiempo, se recorta primero US5 y después US4 (spec, Clarifications).
