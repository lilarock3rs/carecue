# Quickstart y guía de validación: CareCue MVP

**Feature**: `001-carecue-mvp`. Esta guía explica cómo levantar el proyecto en local y cómo comprobar
de principio a fin que cada historia funciona. Todos los datos son sintéticos.

## Requisitos previos

- Node.js 22 LTS, pnpm 9, Docker con Docker Compose, Google Chrome.
- Una cuenta de desarrollador de HubSpot y dos cuentas de prueba (test accounts) con datos
  sintéticos; HubSpot CLI (`hs`) para la app.
- Un usuario de HubSpot super admin y otro sin permisos de administración en la cuenta de prueba 1.

## Puesta en marcha local

```bash
pnpm install
cp .env.example .env           # completar HUBSPOT_CLIENT_ID, HUBSPOT_CLIENT_SECRET, TOKEN_ENCRYPTION_KEY, SESSION_SECRET
docker compose -f infra/docker-compose.dev.yml up -d   # postgres + mailpit
pnpm --filter api prisma migrate dev
pnpm --filter api prisma db seed                 # cuentas 90000001 y 90000002 con riesgos sembrados
pnpm dev                                         # api :8080, web :5173, extensión en modo desarrollo
```

Cargar la extensión: `chrome://extensions` → modo desarrollador → "Load unpacked" →
`apps/extension/.output/chrome-mv3`.

Pruebas:

```bash
pnpm test            # unitarias, contrato e integración (Vitest)
pnpm test:e2e        # Playwright con la extensión y páginas sintéticas de HubSpot
pnpm lint && pnpm typecheck
```

## Escenarios de validación

Cada escenario indica la historia y el resultado esperado. Los detalles de datos están en
[data-model.md](data-model.md) y los de la API en [contracts/openapi.yaml](contracts/openapi.yaml).

### 0. Spike de inicio de sesión (bloqueante, ver research.md R8)

1. Instalar la app en la cuenta de prueba 1 con el usuario super admin.
2. Con el usuario no administrador, iniciar sesión en el sitio web.
3. **Esperado**: el usuario completa el flujo y `/api/me` lo identifica. Si HubSpot lo bloquea, se
   activa el plan B (enlace por correo) y se registra con `/speckit-clarify`.

### 1. Acceso, roles e invitaciones (FR-005 a FR-007e)

1. Iniciar sesión con un usuario sin cuentas conectadas → el sitio explica que la cuenta debe tener la
   app instalada y muestra el enlace de instalación.
2. Instalar la app en la cuenta 1 como super admin → la cuenta aparece con rol `super_admin` y se
   encola la primera auditoría.
3. Invitar al correo del usuario no administrador → llega a Mailpit (`http://localhost:8025`).
4. Iniciar sesión como invitado → ve la cuenta con rol `invited`, sin panel; la extensión aplica la
   configuración.
5. Abrir en el navegador la cuenta 2 (sin invitación) → la extensión muestra `not_invited` o
   `not_installed`.
6. Invitar un correo cuyo usuario de HubSpot no tiene acceso a la cuenta e iniciar sesión con él → el
   sitio muestra la invitación pendiente con el motivo.
7. Desinstalar la app de la cuenta 2 en HubSpot → en la primera petición tras vencer la comprobación
   de 10 minutos, la cuenta desaparece del sitio y la extensión muestra `not_installed` (FR-007e).
8. Escribir un mensaje de aviso con un texto sintético de diagnóstico en la página de
   clasificaciones → el sitio avisa antes de guardar; "Edit text" permite corregirlo (FR-033).

### 2. Avisos sobre campos sensibles (US1, SC-001 a SC-003)

1. Con una clasificación `unprotected` en una propiedad de contacto, abrir un contacto → icono y
   advertencia.
2. Escribir un texto sintético con un diagnóstico → aviso en menos de 1 segundo.
3. Revisar la pestaña de red (o ejecutar `pnpm test:e2e --grep privacy`) → ninguna petición contiene
   el texto.
4. Guardar ignorando el aviso → evento `warning_ignored_saved` sin texto ni usuario.

### 3. Auditoría (US2, SC-004, SC-005)

1. Lanzar una auditoría manual en la cuenta sembrada → termina en `completed`.
2. **Esperado**: todas las propiedades de riesgo sembradas aparecen con su nivel; exportar CSV.
3. Convertir un hallazgo en clasificación → el icono aparece en la extensión tras la siguiente
   actualización de configuración.

### 4. Violaciones y calificación (US3, SC-008, SC-009)

1. Abrir la vista de cumplimiento → calificación, tendencia y violaciones ordenadas por nivel.
2. Aceptar una violación con justificación → deja de restar y la calificación se recalcula.
3. Con el reloj simulado (`pnpm test --grep "30-day window"`) → 3 eventos ignorados dan nivel alto;
   sin eventos en 30 días, la violación se resuelve.

### 5. Notas y bloqueos (US4, SC-007)

1. Crear una nota para negocios en una etapa → aparece al abrir un negocio en esa etapa.
2. Bloquear un campo hasta que otro tenga valor → bloqueado con mensaje; se desbloquea al rellenar el
   otro campo, sin recargar.
3. Escribir en el cuerpo de una nota un texto sintético con un medicamento → el sitio avisa antes de
   guardar (FR-033).

### 6. Playbooks (US5)

1. Crear un playbook con propiedades requeridas y etiquetas; buscarlo por etiqueta.
2. Comprobar la réplica en la cuenta 2 → lista de propiedades presentes y faltantes; no se crea nada
   en HubSpot (el test de integración verifica que no hay llamadas de escritura).

## Despliegue

Ver `research.md` R14. Resumen: `docker compose -f infra/docker-compose.prod.yml up -d` en el VPS de
Hostinger con las variables de `.env` del servidor; el workflow `deploy.yml` de GitHub Actions lo
automatiza desde la rama de entrega.
