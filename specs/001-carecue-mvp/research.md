# Investigación (fase 0): CareCue MVP

**Feature**: `001-carecue-mvp` | **Fecha**: 2026-12-08

Cada decisión sigue el formato: decisión, motivo y alternativas consideradas. Los datos de HubSpot se
verificaron en la documentación oficial y en el foro de la comunidad el 2026-12-08 (fuentes al final).

## R1. Lenguaje y organización del repositorio

- **Decisión**: TypeScript 5 en todo el proyecto, monorepo con pnpm workspaces: `apps/api`,
  `apps/web`, `apps/extension` y paquetes compartidos en `packages/`.
- **Motivo**: un solo lenguaje para extensión, sitio web y API; los paquetes puros (detector de
  información de salud, reglas de auditoría, cálculo de la calificación, esquemas) se prueban una vez y
  se reutilizan.
- **Alternativas**: Turborepo o Nx (innecesarios con 3 apps; se pueden añadir después); backend en
  Python (dos lenguajes y sin reutilizar esquemas con la extensión).

## R2. API

- **Decisión**: Node.js 22 LTS + Fastify 5, validación con Zod (esquemas en `packages/shared`),
  Prisma 6 como ORM sobre PostgreSQL 16.
- **Motivo**: Fastify es rápido, tiene buen soporte de pruebas con `inject` sin abrir puertos y de
  esquemas; Prisma da migraciones versionadas y semillas, útiles para los entregables del curso.
- **Alternativas**: Express (menos estructura de validación); NestJS (demasiada ceremonia para el
  tamaño del MVP); Drizzle (válido, pero Prisma documenta mejor migraciones y semillas).

## R3. Sitio web (panel de administración)

- **Decisión**: React 19 + Vite como SPA, React Router, TanStack Query; interfaz en inglés. Caddy la
  sirve como archivos estáticos en el mismo dominio que la API (`/api`).
- **Motivo**: mismo dominio → cookie de sesión `SameSite=Lax` sin CORS; no hace falta renderizado en
  servidor para un panel privado.
- **Alternativas**: Next.js (añade un servidor Node más sin beneficio claro aquí).

## R4. Extensión de Chrome

- **Decisión**: Manifest V3 construida con WXT (Vite). Un content script en `https://app.hubspot.com/*`
  detecta cuenta, objeto y registro por la URL
  `app.hubspot.com/contacts/{portalId}/record/{objectTypeId}/{recordId}` (0-1 contactos, 0-2 empresas,
  0-3 negocios, 0-5 tickets) y observa el DOM con `MutationObserver`. Un service worker guarda el token,
  descarga la configuración (con `ETag`) y envía eventos en lotes.
- **Motivo**: WXT simplifica MV3, recarga en desarrollo y pruebas; los IDs de objeto están documentados
  oficialmente.
- **Riesgo**: el patrón de URL solo está confirmado por la comunidad y el DOM de HubSpot puede cambiar.
  Mitigación: los selectores viven en un único módulo (`hubspot-dom`) con pruebas sobre páginas de
  prueba sintéticas; si no se encuentra un campo, no se muestra nada y no se rompe la página (caso
  límite de la spec).
- **Alternativas**: tarjetas de UI extensions de HubSpot (no pueden marcar campos nativos ni analizar
  lo que se escribe en ellos); CRXJS (mantenimiento irregular).

## R5. Detección de información de salud en el navegador (FR-010, FR-033)

- **Decisión**: paquete puro `packages/phi-detector`: expresiones regulares (números de historia
  clínica, de seguro, SSN, fechas de nacimiento con contexto clínico) más listas de términos en inglés
  (diagnósticos, condiciones, medicamentos frecuentes, términos clínicos). Se ejecuta en el content
  script con un retardo de 400 ms tras dejar de escribir y sobre como máximo 5.000 caracteres.
  El sitio web reutiliza el mismo paquete en un componente `PhiGuard` que envuelve los campos de
  texto libre de configuración y avisa antes de guardar (FR-033); el texto se analiza en el
  navegador y solo se envía al servidor si la persona decide guardar.
- **Motivo**: funciona sin enviar nada fuera del navegador (principio I) y es medible con un corpus
  sintético de textos positivos y negativos (SC-002: ≥ 90 % de aciertos, < 10 % de falsos positivos).
- **Alternativas**: modelos de lenguaje o servicios externos de detección (violan el principio I);
  modelo local en el navegador (peso y tiempo de carga desproporcionados para el MVP).

## R6. Integración con HubSpot: tipo de app

- **Decisión**: app de HubSpot en la plataforma de proyectos (`hs project`, `app-hsmeta.json`),
  `auth.type: oauth`, distribución `marketplace` sin publicar en el Marketplace (límite de 25
  instalaciones antes de publicarse, suficiente para el MVP). El mismo flujo OAuth sirve para instalar
  la app y para iniciar sesión.
- **Motivo**: es la vía actual para apps instalables en varias cuentas; la URL de instalación estándar
  (`https://app.hubspot.com/oauth/authorize?...`) es el enlace que pide la spec (FR-005).
- **Alternativas**: app privada de cuenta única (no sirve para varias cuentas); apps públicas antiguas
  (siguen soportadas, pero no está confirmado que se puedan crear nuevas).

## R7. Permisos (scopes) de la app

| Scope | Uso | Tipo |
|---|---|---|
| `oauth` | Flujo OAuth | requerido |
| `crm.objects.contacts.read`, `crm.objects.companies.read`, `crm.objects.deals.read`, `tickets` | Listar definiciones de propiedades y pipelines (HubSpot exige estos scopes para leer esquemas) | requerido |
| `settings.users.read` | Comprobar super admin y acceso de un usuario a la cuenta | opcional (`optional_scope`) |

- No se piden scopes sensibles: según HubSpot no son necesarios para leer la definición de
  propiedades sensibles, solo sus valores.
- Los scopes de objetos permitirían leer registros. Para cumplir el principio I, la API usa un cliente
  de HubSpot con **lista cerrada de endpoints** (propiedades, pipelines, usuarios, tokens); cualquier
  otra ruta falla en código y hay un test que lo comprueba.
- Las propiedades sensibles no salen en la lista por defecto: la auditoría pide cada objeto tres veces
  (`dataSensitivity` = `non_sensitive`, `sensitive`, `highly_sensitive`) y guarda el campo
  `dataSensitivity`.
- Las auditorías usan el token de la app guardado con la instalación de un super admin, así que no
  dependen de los permisos de quien está conectado.

## R8. Inicio de sesión, roles y acceso a cuentas (FR-006 a FR-007d)

- **Decisión**:
  1. Inicio de sesión con el flujo OAuth de HubSpot. Con el token recibido se llama a
     `GET /oauth/v1/access-tokens/{token}` para obtener `user` (correo), `user_id` y `hub_id`.
  2. Cuentas visibles = cuentas con la app instalada en CareCue donde el correo del usuario aparece
     como usuario de HubSpot (`GET /settings/users/2026-03/{email}?idProperty=EMAIL` con el token de la
     cuenta). Si el usuario es super admin (`superAdmin: true`), rol `super_admin`; si no, rol `invited`
     solo si tiene una invitación aceptada.
  3. El resultado se cachea 10 minutos por usuario y cuenta, y se recalcula al iniciar sesión y al
     cambiar de cuenta.
- **Riesgo principal (verificado como no confirmado)**: HubSpot no documenta si una persona que no es
  super admin ni tiene permiso de Marketplace puede completar el flujo OAuth de una app ya instalada;
  el soporte de HubSpot reconoce resultados inconsistentes. Afecta al personal invitado.
- **Mitigación**: la primera tarea de implementación es una prueba técnica (spike) en una cuenta de
  prueba con un usuario no administrador, con `settings.users.read` como scope opcional (es la
  solución que funcionó en el foro). Si falla, se usa el plan B sin cambiar la spec en lo esencial:
  - **Plan B**: los super admins siguen entrando con HubSpot; el personal invitado entra con un enlace
    de un solo uso enviado al correo de la invitación, y CareCue verifica con la API de usuarios de
    HubSpot que ese correo es usuario de la cuenta. Se registraría como enmienda de la spec mediante
    `/speckit-clarify`.
  - **Plan C** (descartado para el MVP): una app nueva con acceso a nivel de usuario
    (`isUserLevel`, plataforma 2026.09), que permite que cada usuario la instale; algunas páginas de
    HubSpot la marcan como beta y obligaría a rehacer la app.
- **Caducidad**: `GET /oauth/v1/access-tokens/{token}` deja de funcionar el 2027-02-16. La entrega del
  curso termina antes; queda como mantenimiento conocido (alternativa: identificar al usuario con la
  API de usuarios por `user_id`).
- **Alternativas**: código de instalación sin inicio de sesión (descartado en la clarificación);
  usuarios y contraseñas propios (fuera de alcance).

## R9. Sesiones de la extensión (FR-007, FR-007a)

- **Decisión**: el sitio web pide `POST /api/auth/extension-token` y entrega el token a la extensión
  con `chrome.runtime.sendMessage` (permitido por `externally_connectable` solo para el dominio de
  CareCue). La extensión lo guarda en `chrome.storage.session` y lo envía como `Bearer`. Token aleatorio
  de 32 bytes, guardado como hash, 30 días, revocable; al cerrar sesión en el sitio se revoca.
- **Motivo**: no depende de cookies de terceros ni de reglas `SameSite` en peticiones desde la
  extensión; el servidor controla el acceso por usuario y cuenta en cada petición.
- **Alternativas**: leer la cookie del sitio desde la extensión (frágil con las políticas de cookies);
  `chrome.identity.launchWebAuthFlow` (duplicaría el inicio de sesión).

## R10. Reglas de auditoría (FR-013 a FR-015)

- **Decisión**: paquete puro `packages/compliance-core` con un diccionario en inglés de términos de
  salud (diagnosis, condition, medication, prescription, allergy, treatment, symptom, mrn,
  medical_record, insurance_id, member_id, ssn, dob, lab, procedure, provider_notes, etc.) que se
  compara con el nombre interno y la etiqueta normalizados (minúsculas, separadores unificados).

| Código | Condición | Nivel |
|---|---|---|
| `PHI_NAME_NOT_SENSITIVE` | Nombre o etiqueta con término de salud y `dataSensitivity = non_sensitive` | alto |
| `FREE_TEXT_PHI_PRONE` | Tipo texto libre (`string` con `fieldType` `text` o `textarea`), `non_sensitive`, y nombre de notas o comentarios (notes, comments, details, reason, description) | medio |
| `SENSITIVE_UNCLASSIFIED` | `dataSensitivity` sensible o muy sensible y sin clasificación en CareCue | bajo |

  Una propiedad solo recibe el hallazgo de mayor nivel. Las explicaciones y recomendaciones son
  plantillas en inglés por código.
- **Motivo**: reglas deterministas, explicables y fáciles de probar contra la cuenta sembrada (SC-005).
- **Alternativas**: clasificación con un modelo de lenguaje (resultados no reproducibles y dependencia
  externa innecesaria para metadatos).

## R11. Ejecución de auditorías sin programador de tareas (FR-013a)

- **Decisión**: tabla `audit` como cola. Al instalar o al pedirla, se inserta en `queued`; un
  trabajador dentro del proceso de la API la toma con `SELECT ... FOR UPDATE SKIP LOCKED`, la ejecuta y
  la marca `completed` o `failed`. Si la API se reinicia, las auditorías `running` con más de 10
  minutos se reencolan al arrancar.
- **Motivo**: cumple FR-013a sin Redis ni colas externas; una sola instancia de API en el VPS.
- **Alternativas**: BullMQ con Redis (un servicio más que operar); cron (la spec descarta auditorías
  programadas en el MVP).

## R12. Violaciones por avisos ignorados y ventana de 30 días (FR-028)

- **Decisión**: la extensión emite `warning_ignored_saved` cuando el usuario guarda (botón de guardar o
  salida del campo con guardado automático) mientras el aviso sigue activo en ese campo. Al recibir
  eventos y al abrir la vista de cumplimiento, la API reconcilia: cuenta eventos de los últimos 30 días
  por propiedad, crea o actualiza la violación (medio con 1–2, alto con 3 o más) y la resuelve si llega
  a 0. Si el nivel o el estado cambia, inserta una nueva calificación con `reason = window`.
- **Motivo**: sin programador de tareas; la vista siempre muestra el estado correcto al abrirse.
- **Retención**: `usage_event` se borra a los 90 días (en la misma reconciliación); el historial de
  auditorías y calificaciones se conserva mientras la cuenta exista.

## R13. Correo de invitaciones

- **Decisión**: Nodemailer por SMTP (el servidor de correo de Hostinger en producción, Mailpit en
  desarrollo). El correo solo lleva el nombre de la cuenta y el enlace al sitio.
- **Alternativas**: servicios transaccionales (otra cuenta y secreto más para el MVP).

## R14. Despliegue (constitución: VPS de Hostinger)

- **Decisión**: Docker Compose en el VPS con tres servicios: `caddy` (TLS automático, sirve
  `apps/web` y hace de proxy a `/api`), `api` y `postgres` (volumen persistente, copia diaria con
  `pg_dump`). GitHub Actions: CI en cada push (lint, tipos, tests, build) y despliegue manual desde la
  rama de entrega: construye imágenes, las sube a GitHub Container Registry y actualiza el VPS por SSH
  (`docker compose pull && up -d`, migraciones con `prisma migrate deploy`). La extensión se empaqueta
  como `.zip` en CI y se instala sin publicar (modo desarrollador) para la demo.
- **Alternativas**: Kubernetes o PaaS (excesivo y fuera de la plataforma acordada).

## R15. Estrategia de pruebas (constitución, principio IV)

- **Unitarias (Vitest)**: `phi-detector` con corpus sintético (SC-002), `compliance-core` (reglas y
  calificación; SC-009 con tabla de casos), utilidades de la extensión.
- **Contrato (Vitest + `fastify.inject`)**: cada endpoint de `contracts/openapi.yaml` se valida contra
  el esquema; `POST /extension/events` rechaza campos extra.
- **Integración (Vitest + PostgreSQL en Docker)**: auditoría completa con HubSpot simulado por MSW,
  transiciones de violaciones, ventana de 30 días con reloj simulado, roles e invitaciones.
- **Privacidad**: (a) test de la extensión que escribe textos sintéticos con información de salud y
  revisa todas las peticiones salientes: ninguna contiene el texto (SC-001); (b) test del cliente de
  HubSpot que falla si se llama a un endpoint de registros; (c) test de logs: el logger redacta cuerpos
  y cabeceras de autorización.
- **Extremo a extremo (Playwright)**: Chromium con la extensión cargada sobre páginas sintéticas que
  imitan la estructura de registro de HubSpot servidas en local; un test por flujo principal del
  sitio web (acceso, invitaciones, clasificaciones, auditorías, cumplimiento, notas y bloqueos,
  playbooks) con la API simulada por MSW.
- **Componentes (Vitest + Testing Library)**: estados de cada página del sitio web, `PhiGuard`
  (FR-033) y popup de la extensión.

## R16. Observabilidad y registros

- **Decisión**: logs JSON de Fastify (pino) con redacción de `req.body`, `authorization` y cookies;
  solo se registran método, ruta, estado, duración, `portalId` y códigos de error. Sin telemetría
  externa.
- **Motivo**: principio I: los logs no pueden contener texto escrito ni valores.

## Fuentes de HubSpot (consultadas el 2026-12-08)

- OAuth y permisos de instalación:
  https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/oauth/oauth-quickstart-guide
- Foro, OAuth para usuarios no super admin:
  https://community.hubspot.com/t/oauth-flow-for-non-super-admin-user/124167
- Apps con acceso a nivel de usuario:
  https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/user-level-apps
- Metadatos del token:
  https://developers.hubspot.com/docs/api-reference/auth-oauth-v1/access-tokens/get-oauth-v1-access-tokens-token
- Usuarios y `superAdmin`:
  https://developers.hubspot.com/docs/api-reference/2026-03/account/settings/user-provisioning/users/get-user
- Propiedades y `dataSensitivity`:
  https://developers.hubspot.com/docs/api-reference/2026-03/crm/properties/get-properties
  y https://developers.hubspot.com/docs/api-reference/latest/crm/properties/sensitive-data
- Crear apps en la plataforma de proyectos:
  https://developers.hubspot.com/docs/apps/developer-platform/build-apps/create-an-app
- IDs de tipos de objeto: https://developers.hubspot.com/docs/api-reference/2026-03/crm/understanding-the-crm
