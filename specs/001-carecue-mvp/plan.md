# Implementation Plan: CareCue MVP — guía HIPAA y de procesos dentro de HubSpot

**Branch**: `001-carecue-mvp` | **Date**: 2026-12-08 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-carecue-mvp/spec.md`

## Summary

CareCue tiene tres piezas: una extensión de Chrome que actúa dentro de HubSpot, un sitio web (panel
de administración) y una API con base de datos, desplegados en un VPS de Hostinger. Una app de HubSpot
(OAuth, varias cuentas) sirve para instalar CareCue en cada cuenta y para iniciar sesión.

- La extensión analiza en el navegador lo que se escribe (paquete `phi-detector`), marca campos de
  riesgo, muestra notas y aplica bloqueos según la configuración de la cuenta abierta.
- La API audita solo la definición de las propiedades con un cliente de HubSpot de endpoints cerrados,
  convierte hallazgos y avisos ignorados en violaciones y calcula la calificación (paquete
  `compliance-core`).
- El sitio web gestiona cuentas, clasificaciones, auditorías, violaciones, notas, bloqueos,
  invitaciones y playbooks. Antes de guardar texto libre de configuración, lo analiza en el
  navegador con el mismo `phi-detector` y avisa si parece información de salud (FR-033).

Decisiones y fuentes en [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript 5.x; Node.js 22 LTS (API); navegador Chrome MV3 (extensión).

**Primary Dependencies**: Fastify 5, Zod, Prisma 6 (API); React 19, Vite, React Router, TanStack
Query (sitio web); WXT (extensión); Nodemailer (correo); pino (logs).

**Storage**: PostgreSQL 16 (Prisma). `chrome.storage` en la extensión solo para token y
configuración.

**Testing**: Vitest (unitarias, contrato con `fastify.inject`, integración con PostgreSQL en Docker y
HubSpot simulado con MSW); Playwright (extremo a extremo con la extensión cargada).

**Target Platform**: VPS de Hostinger (Linux, Docker Compose: Caddy, API, PostgreSQL); Chrome de
escritorio para la extensión.

**Project Type**: aplicación web (API + SPA) más extensión de navegador, en monorepo.

**Performance Goals**: aviso en < 1 s tras dejar de escribir (SC-003); auditoría de hasta 2.000
propiedades en < 2 min (SC-004); vista de cumplimiento en < 1 s con hasta 500 violaciones.

**Constraints**: nada de texto escrito en registros ni valores de registros fuera del navegador
(principio I); la configuración que escriben los super admins se guarda, pero el sitio web la
revisa antes con `phi-detector` (FR-033);
interfaz en inglés; respetar límites de la API de HubSpot (reintentos con espera ante 429); una sola
instancia de API.

**Scale/Scope**: MVP de curso: hasta 25 cuentas conectadas (límite de la app sin publicar), decenas de
usuarios, 3 funcionalidades imprescindibles (US1–US3) y 2 deseables (US4–US5).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio / regla | Antes de la fase 0 | Después del diseño | Evidencia en el diseño |
|---|---|---|---|
| I. Privacidad en el navegador | PASS | PASS | Detección en `phi-detector` dentro del content script (R5); `UsageEventInput` cerrado y sin usuario (openapi, data-model); cliente de HubSpot con endpoints cerrados (R7); logs con redacción (R16). Datos que transporta cada API declarados en `openapi.yaml`. Configuración escrita por super admins (mensajes, notas, bloqueos, playbooks, justificaciones) revisada en el navegador con `phi-detector` antes de guardar (FR-033, componente `PhiGuard` del sitio web). |
| I. Auditorías solo con metadatos | PASS | PASS | `property_snapshot` sin valores; solo endpoints de propiedades, pipelines y usuarios (R7, R10). |
| II. Datos sintéticos y sin secretos | PASS | PASS | Semilla con cuentas ficticias 90000001/90000002; `.env.example` vacío; tokens cifrados en BD. |
| III. Desarrollo guiado por especificaciones | PASS | PASS | Plan trazado a FR/SC; las tareas saldrán de `/speckit-tasks`. |
| IV. Tests primero | PASS | PASS | Estrategia R15: contrato por endpoint, E2E por flujo principal de la extensión y del sitio web (Playwright con HubSpot simulado), tests de componentes por página, tests de privacidad. Cada tarea de implementación tiene su test previo en `tasks.md`. |
| V. Alcance de MVP | PASS | PASS | 3 funcionalidades imprescindibles (US1–US3) y 2 deseables (US4–US5), dentro del máximo de 5; sin colas externas ni programador (R11, R12). |
| Restricción: app de HubSpot propia, permisos mínimos | PASS | PASS | Scopes de R7; sin scopes sensibles ni de escritura. |
| Restricción: endpoints autenticados salvo los declarados | PASS | PASS | Públicos: `/health`, `/auth/hubspot/start`, `/auth/hubspot/callback` (`security: []`). |
| Restricción: VPS de Hostinger + GitHub Actions | PASS | PASS | R14. |
| Restricción: orientación, no certificación | PASS | PASS | `gradingNote` en la vista de cumplimiento (FR-032). |
| Flujo: interfaz en inglés, docs en español | PASS | PASS | Contratos y textos de interfaz en inglés; artefactos en español. |

**Riesgo abierto (no es violación)**: el inicio de sesión del personal invitado con OAuth de HubSpot
no está confirmado por HubSpot (R8). La primera tarea es un spike; el plan B está definido.

## Project Structure

### Documentation (this feature)

```text
specs/001-carecue-mvp/
├── plan.md              # Este archivo
├── research.md          # Fase 0
├── data-model.md        # Fase 1
├── quickstart.md        # Fase 1
├── contracts/
│   ├── openapi.yaml           # API REST
│   └── extension-messages.md  # Mensajes sitio ↔ extensión y content script ↔ worker
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
apps/
├── api/                         # Fastify + Prisma
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── migrations/
│   │   └── seed.ts              # datos sintéticos
│   ├── src/
│   │   ├── server.ts
│   │   ├── config/              # variables de entorno (Zod)
│   │   ├── auth/                # OAuth de HubSpot, sesiones, roles, guards
│   │   ├── hubspot/             # cliente con lista cerrada de endpoints, cifrado de tokens
│   │   ├── accounts/            # /me, clasificaciones, pipelines
│   │   ├── audits/              # cola, trabajador, hallazgos, exportación CSV
│   │   ├── compliance/          # violaciones, reconciliación 30 días, calificaciones
│   │   ├── guidance/            # notas y bloqueos
│   │   ├── invitations/         # invitaciones y correo
│   │   ├── playbooks/           # librería y comprobación de réplica
│   │   └── extension/           # /extension/config y /extension/events
│   └── tests/
│       ├── contract/
│       ├── integration/
│       └── privacy/
├── web/                         # React + Vite (interfaz en inglés); usa phi-detector (FR-033)
│   ├── src/
│   │   ├── routes/              # login, accounts, audits, compliance, guidance, invitations, playbooks
│   │   ├── components/
│   │   └── api/                 # cliente tipado desde packages/shared
│   └── tests/                   # componentes (Vitest) y e2e (Playwright)
└── extension/                   # WXT, Manifest V3
    ├── entrypoints/
    │   ├── background.ts        # token, configuración, lotes de eventos
    │   └── hubspot.content.ts   # detección de cuenta, iconos, avisos, notas, bloqueos
    ├── src/
    │   ├── hubspot-dom/         # selectores y lectura de la URL (único punto frágil)
    │   └── ui/                  # iconos, tooltips, panel de notas
    └── tests/                   # unitarias + e2e con páginas sintéticas de HubSpot

packages/
├── shared/                      # esquemas Zod y tipos de la API (fuente: contracts/openapi.yaml)
├── phi-detector/                # detección de información de salud (puro, con corpus sintético; extensión y sitio web)
└── compliance-core/             # reglas de auditoría y cálculo de la calificación (puro)

infra/
├── docker-compose.dev.yml       # postgres + mailpit
├── docker-compose.prod.yml      # caddy + api + postgres
├── Caddyfile
└── hubspot-app/                 # proyecto de HubSpot (app-hsmeta.json, scopes, redirect URLs)

.github/workflows/
├── ci.yml                       # lint, tipos, tests, build, zip de la extensión
└── deploy.yml                   # imágenes a GHCR y despliegue por SSH al VPS
```

**Structure Decision**: monorepo con pnpm workspaces. Las tres apps corresponden a los tres
componentes de la constitución (extensión, panel, API con base de datos). Los paquetes puros se
comparten entre extensión y API o aíslan la lógica que más pruebas necesita (detección, reglas y
calificación).

## Complexity Tracking

No hay violaciones de la constitución que justificar. Los tres paquetes compartidos no son
complejidad añadida: `phi-detector` y `compliance-core` concentran la lógica con más casos de prueba,
y `shared` evita duplicar esquemas entre API, sitio web y extensión.
