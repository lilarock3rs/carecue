## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**

Laura María Alvarez Manrique

### **0.2. Nombre del proyecto:**

CareCue

### **0.3. Descripción breve del proyecto:**

CareCue es una extensión de Chrome con panel de administración que añade guía de HIPAA y de procesos dentro de HubSpot para organizaciones de salud. Avisa cuando alguien escribe información de salud en campos no protegidos, audita las propiedades de la cuenta para detectar riesgos de cumplimiento, lista las violaciones con su nivel y le da una calificación a la cuenta, guía al personal con notas y bloqueos según la pantalla y guarda playbooks reutilizables. Lo que se escribe en los registros de HubSpot se analiza solo en el navegador y nunca llega al servidor; la configuración que escriben los super admins (mensajes, notas, playbooks) sí se guarda, y antes de guardarla el sitio web avisa si parece contener información de salud; el aviso es orientativo y se puede guardar igualmente. La interfaz del producto está en inglés.

### **0.4. URL del proyecto:**

Pendiente: el despliegue en el VPS de Hostinger está previsto para la entrega final (`final-project-lmam`, tareas T107–T109). La extensión se instalará sin publicar (modo desarrollador).

### 0.5. URL o archivo comprimido del repositorio

https://github.com/lilarock3rs/carecue (público)


---

## 1. Descripción general del producto

### **1.1. Objetivo:**

Las organizaciones de salud que usan HubSpot tienen dos problemas: el personal registra información de salud en campos que no están protegidos (o en campos marcados por error como no sensibles), y muchas personas se pierden en HubSpot, lo que frena la adopción. CareCue es para la consultora de HubSpot que configura esas cuentas y para el personal que trabaja en ellas cada día. Aporta avisos en el momento en que se comete el error, un diagnóstico de riesgos de la cuenta sin tocar datos de pacientes e instrucciones de proceso en la pantalla donde se necesitan. CareCue orienta; no certifica el cumplimiento de HIPAA.

**Qué introduce cada usuario y qué le devuelve el sistema:**

| Usuario | Qué introduce | Qué le devuelve CareCue |
| --- | --- | --- |
| Personal de la organización (usuario invitado) | Trabaja con normalidad en los registros de HubSpot: escribe en los campos, cambia de etapa. | Iconos en los campos de riesgo; un aviso en línea, antes de guardar, si lo que escribe parece información de salud; notas de proceso según la pantalla; campos bloqueados que indican qué falta. |
| Consultora (super admin de la cuenta) | Inicia sesión con HubSpot, lanza auditorías, clasifica propiedades, escribe notas, bloqueos y playbooks, e invita al personal. | Un informe de riesgos de las propiedades (alto, medio, bajo); las violaciones de cumplimiento con una calificación de A a F y su tendencia; la lista de propiedades que faltan para replicar un playbook en otra cuenta. |

**Flujo principal del MVP:** la consultora instala la app en una cuenta → CareCue audita las propiedades (solo metadatos) → la consultora convierte los hallazgos en reglas de aviso → el personal, en HubSpot, ve los iconos y recibe el aviso al escribir información de salud en un campo no protegido → los avisos ignorados y los hallazgos se reflejan en la vista de cumplimiento y en la calificación. Este flujo cubre la extensión, el sitio web, la API y la base de datos.

Fuente: [`specs/001-carecue-mvp/spec.md`](specs/001-carecue-mvp/spec.md).

### **1.2. Características y funcionalidades principales:**

1. **Avisos sobre campos sensibles (P1, imprescindible).** En las vistas de contactos, empresas, negocios y tickets, la extensión marca con un icono los campos no protegidos o mal clasificados y avisa, antes de guardar, si el texto escrito parece información de salud (diagnósticos, medicamentos, números de historia clínica o de seguro, fechas de nacimiento con contexto clínico). El análisis ocurre solo en el navegador y el aviso no impide guardar.
2. **Auditoría de propiedades (P2, imprescindible).** La consultora lanza una auditoría de una cuenta conectada. CareCue lee solo la definición de las propiedades (nombre, etiqueta, tipo, grupo, objeto y marca de sensible), nunca valores, y genera un informe con riesgos alto, medio y bajo, su explicación y su recomendación. Cada hallazgo se convierte en regla de aviso con una acción, y se guarda el historial de auditorías.
3. **Panel de violaciones y calificación (P3, imprescindible).** Por cada cuenta, una vista lista las violaciones de cumplimiento con su nivel (alto, medio, bajo), origen, propiedad, fecha y recomendación, y muestra una calificación de A a F con puntuación de 0 a 100 y su tendencia. Las violaciones salen de los hallazgos de auditoría y de los avisos de información de salud ignorados antes de guardar, contados por propiedad y sin el texto ni el usuario. La consultora puede aceptar un riesgo con justificación; las violaciones se resuelven solas cuando una nueva auditoría ya no las detecta.
4. **Notas de proceso y bloqueo de campos (P4, deseable).** La consultora asocia notas a un objeto, pipeline o etapa, y bloquea campos hasta que otros campos tengan valor o el registro llegue a una etapa. La extensión evalúa las condiciones en el navegador y explica qué falta.
5. **Librería de playbooks (P5, deseable).** La consultora guarda la definición de workflows (objetivo, disparador, pasos, propiedades, etiquetas y notas de cumplimiento), los busca y prepara su réplica en otra cuenta: CareCue muestra la guía y las propiedades que faltan. La duplicación automática de workflows queda como funcionalidad futura.

**Alcance del MVP:** las funcionalidades 1 a 3 son imprescindibles y forman el flujo principal; la 4 y la 5 son deseables y se implementan si da el tiempo.

**Acceso.** Se inicia sesión en el sitio web de CareCue con el usuario de HubSpot (para el personal invitado, este inicio de sesión depende de la prueba técnica T012; si HubSpot lo bloquea, se usa el plan B ya previsto: un enlace de acceso de un solo uso por correo, ver `research.md` R8). Se ven las cuentas a las que el usuario tiene acceso y que tienen instalada la app de CareCue; si no hay ninguna, el sitio explica que hay que instalar la app y da el enlace. Los super admins de cada cuenta administran CareCue e invitan al personal a usar la extensión. La extensión es contextual: al cambiar de cuenta de HubSpot, aplica la configuración de la nueva cuenta. Al instalar la app se ejecuta una primera auditoría automática; si se desinstala, la cuenta deja de aparecer en la primera petición del sitio o de la extensión que llegue después de vencer la comprobación de instalación (cada 10 minutos).

**Configuración escrita por los super admins.** Lo que escriben los super admins en CareCue (mensajes de aviso, notas, bloqueos, playbooks y justificaciones) sí se guarda en el servidor. Antes de guardar, el sitio web lo analiza en el navegador con el mismo detector que la extensión y avisa si parece información de salud.

### **1.3. Diseño y experiencia de usuario:**

Pendiente de implementación: las capturas y el video, siempre con datos sintéticos, se añadirán con la tarea T112. Recorrido previsto:

1. **Inicio de sesión**: el sitio web muestra "Sign in with HubSpot" y, después, las cuentas con la app instalada (o el enlace de instalación si no hay ninguna).
2. **Auditoría**: la consultora lanza una auditoría y ve los hallazgos ordenados por nivel; convierte uno en regla de aviso.
3. **Cumplimiento**: la vista muestra la calificación (letra y puntuación), su tendencia y las violaciones con filtros.
4. **Extensión en HubSpot**: en un contacto sintético, los campos de riesgo llevan icono y, al escribir un diagnóstico de prueba, aparece el aviso antes de guardar.
5. **Notas y bloqueos**: en un negocio sintético aparece la nota del paso y un campo bloqueado se desbloquea al cumplir la condición.
6. **Playbooks**: la consultora busca un playbook por etiqueta y comprueba qué propiedades faltan en otra cuenta.

El detalle de cada flujo está en [`specs/001-carecue-mvp/quickstart.md`](specs/001-carecue-mvp/quickstart.md).

### **1.4. Instrucciones de instalación:**

Instrucciones previstas a partir de [`quickstart.md`](specs/001-carecue-mvp/quickstart.md); se validarán al terminar la implementación (T111, T112).

**Requisitos**: Node.js 22 LTS, pnpm 9, Docker con Docker Compose, Google Chrome, una cuenta de desarrollador de HubSpot con dos cuentas de prueba (datos sintéticos) y HubSpot CLI (`hs`).

```bash
pnpm install
cp .env.example .env    # completar HUBSPOT_CLIENT_ID, HUBSPOT_CLIENT_SECRET, TOKEN_ENCRYPTION_KEY, SESSION_SECRET
docker compose -f infra/docker-compose.dev.yml up -d   # PostgreSQL y Mailpit
pnpm --filter api prisma migrate dev                   # migraciones
pnpm --filter api prisma db seed                       # cuentas ficticias 90000001 y 90000002
pnpm dev                                               # API :8080, web :5173, extensión en desarrollo
```

**App de HubSpot**: `cd infra/hubspot-app && hs project upload` y añadir la URL de redirección local.

**Extensión**: `chrome://extensions` → modo desarrollador → "Load unpacked" → `apps/extension/.output/chrome-mv3`.

**Pruebas**: `pnpm test` (unitarias, contrato e integración), `pnpm test:e2e` (Playwright), `pnpm lint && pnpm typecheck`.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

```mermaid
flowchart LR
    subgraph Browser["Navegador (Chrome)"]
        HS["HubSpot<br/>app.hubspot.com"]
        EXT["Extensión CareCue<br/>(MV3: content script + service worker)<br/>phi-detector"]
        WEB["Sitio web CareCue<br/>(React SPA)"]
        HS <--> EXT
        WEB -- "token de extensión<br/>(externally_connectable)" --> EXT
    end
    subgraph VPS["VPS de Hostinger (Docker Compose)"]
        CADDY["Caddy<br/>TLS + estáticos + proxy"]
        API["API CareCue<br/>(Fastify + compliance-core)"]
        DB[("PostgreSQL 16")]
        CADDY --> API --> DB
    end
    HSAPI["API de HubSpot<br/>(OAuth, propiedades, pipelines, usuarios)"]
    WEB -- "HTTPS + cookie de sesión" --> CADDY
    EXT -- "HTTPS + Bearer<br/>config y eventos anónimos" --> CADDY
    API -- "solo metadatos" --> HSAPI
    SMTP["SMTP<br/>(invitaciones)"]
    API --> SMTP
```

**Patrón**: cliente-servidor con un monolito modular en la API (módulos por dominio: auth, audits, compliance, guidance, invitations, playbooks, extension) y lógica de negocio pura en paquetes compartidos. El análisis de lo que se escribe en los registros de HubSpot ocurre en el navegador (privacidad por diseño): de esos registros, el servidor solo recibe metadatos (tipo de objeto, nombre de la propiedad, tipo de evento). Además recibe la configuración que escriben los super admins y los datos de acceso.

**Por qué**: es la arquitectura más simple que cumple la constitución: un solo lenguaje (TypeScript), una sola instancia de API en el VPS, sin colas externas (la tabla `audit` hace de cola). **Beneficios**: privacidad verificable con tests, despliegue sencillo y reutilización de esquemas entre extensión, web y API. **Sacrificios**: una única instancia no escala horizontalmente sin cambios; la extensión depende del DOM de HubSpot, que puede cambiar (se aísla en un módulo con tests); el inicio de sesión del personal no administrador depende de un comportamiento de HubSpot no documentado (spike inicial y plan B, ver `research.md` R8).


### **2.2. Descripción de componentes principales:**

Diseño previsto en `plan.md`; la implementación empieza en la entrega 2.

**Stack tecnológico:**

| Capa | Tecnología | Motivo principal |
| --- | --- | --- |
| Lenguaje | TypeScript 5 en todo el monorepo (pnpm workspaces) | Un solo lenguaje y esquemas compartidos entre extensión, sitio web y API. |
| Extensión | Chrome Manifest V3 con WXT | Actúa dentro de HubSpot y analiza el texto en el navegador. |
| Sitio web | React 19, Vite, React Router, TanStack Query | SPA simple para el panel de administración. |
| API | Node.js 22, Fastify 5, Zod, pino, Nodemailer | API ligera con validación por esquemas y logs con redacción. |
| Base de datos | PostgreSQL 16 con Prisma 6 | Relacional, con migraciones; la tabla `audit` hace de cola. |
| Integración | App de HubSpot propia (OAuth, scopes de solo lectura) | Instalación por cuenta e inicio de sesión con HubSpot. |
| Pruebas | Vitest, Testing Library, MSW, Playwright | Unitarias, contrato, integración y E2E con la extensión cargada. |
| Infraestructura | Docker Compose (Caddy, API, PostgreSQL) en un VPS de Hostinger; GitHub Actions | Despliegue sencillo y CI en cada push. |

- **Extensión de Chrome** (`apps/extension`, WXT, Manifest V3): detecta la cuenta y el registro por la URL de HubSpot, marca campos de riesgo, avisa de información de salud con `phi-detector`, muestra notas y aplica bloqueos. Envía solo eventos anónimos.
- **Sitio web / panel de administración** (`apps/web`, React 19 + Vite, TanStack Query): inicio de sesión con HubSpot, cuentas, clasificaciones, auditorías, vista de cumplimiento con calificación, notas, bloqueos, invitaciones y playbooks. Interfaz en inglés.
- **API** (`apps/api`, Node.js 22 + Fastify 5 + Zod + Prisma 6): OAuth de HubSpot, sesiones, roles, cola de auditorías, reconciliación de violaciones y calificaciones, correo de invitaciones (Nodemailer).
- **Base de datos** (PostgreSQL 16): configuración, metadatos de propiedades, auditorías, violaciones, calificaciones y eventos anónimos.
- **Paquetes compartidos**: `phi-detector` (reglas de detección), `compliance-core` (reglas de auditoría y calificación), `shared` (esquemas y tipos de la API).
- **App de HubSpot** (`infra/hubspot-app`, plataforma de proyectos, OAuth): instalación en varias cuentas y permisos mínimos de lectura de esquemas.

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

```text
apps/
  api/          API Fastify + Prisma (src/<módulo>, prisma/, tests/contract|integration|privacy)
  web/          Sitio web React (routes/, components/, api/)
  extension/    Extensión WXT (entrypoints/background.ts, entrypoints/hubspot.content.ts, src/hubspot-dom/)
packages/
  shared/           Esquemas Zod y tipos de la API
  phi-detector/     Detección de información de salud (puro)
  compliance-core/  Reglas de auditoría y calificación (puro)
infra/          docker-compose (dev y prod), Caddyfile, proyecto de la app de HubSpot
specs/          Artefactos de Spec Kit (spec, plan, modelo de datos, contratos, tareas)
.github/workflows/  CI y despliegue
```

Monorepo con pnpm workspaces. Cada app corresponde a un componente de la constitución; la API sigue una organización por módulos de dominio y la lógica pura vive en `packages/` para probarla de forma aislada. Detalle en [`specs/001-carecue-mvp/plan.md`](specs/001-carecue-mvp/plan.md).

### **2.4. Infraestructura y despliegue**

Diseño previsto (tareas pendientes de implementar):

```mermaid
flowchart LR
    DEV["Push a GitHub"] --> CI["GitHub Actions: ci.yml<br/>lint, tipos, tests, build, zip de la extensión"]
    CI --> DEPLOY["deploy.yml (manual, rama de entrega)<br/>imágenes a GHCR"]
    DEPLOY -- SSH --> VPS["VPS de Hostinger<br/>docker compose pull && up -d<br/>prisma migrate deploy"]
    VPS --> C["caddy"] & A["api"] & P[("postgres + pg_dump diario")]
```

VPS de Hostinger con Docker Compose y tres servicios: `caddy` (TLS automático, sirve el sitio web y hace de proxy a `/api`), `api` y `postgres` (volumen persistente y copia diaria). GitHub Actions ejecuta la CI en cada push y el despliegue de forma manual desde la rama de entrega. La extensión se empaqueta como `.zip` y se instala sin publicar para la demo. La app de HubSpot se despliega con HubSpot CLI (`hs project upload`).

### **2.5. Seguridad**

Diseño previsto (tareas pendientes de implementar):

- **Privacidad por diseño**: el texto escrito en registros de HubSpot y los valores de registros se analizan solo en el navegador; `POST /extension/events` tiene un esquema cerrado (sin usuario, texto ni valores) y rechaza campos extra.
- **Configuración revisada antes de guardar**: el componente `PhiGuard` del sitio web analiza en el navegador el texto libre que escriben los super admins y avisa si parece información de salud.
- **Cuentas desinstaladas**: cuando llega una petición para una cuenta cuya última comprobación tiene más de 10 minutos, la API vuelve a comprobar con HubSpot que la app sigue instalada y, si no, deja de servir su configuración.
- **Cliente de HubSpot con lista cerrada de endpoints**: la API solo puede llamar a propiedades, pipelines, usuarios y tokens; un test falla si se intenta leer registros.
- **Permisos mínimos**: la app pide scopes de lectura de esquemas y `settings.users.read`; ninguno sensible ni de escritura.
- **Autenticación y autorización**: inicio de sesión con OAuth de HubSpot; cookie de sesión `httpOnly`, `Secure`, `SameSite=Lax`; token de extensión aleatorio, guardado como hash y revocable; cada petición comprueba rol (super admin o invitado) y que la cuenta tenga la app instalada.
- **Secretos**: tokens de HubSpot cifrados con AES-256-GCM en la base de datos; configuración por variables de entorno; `.env` fuera del repositorio.
- **Logs**: pino con redacción de cuerpos, cookies y cabeceras de autorización.
- **Datos sintéticos**: semillas, fixtures y capturas sin datos reales.

### **2.6. Tests**

Estrategia planificada (se completará con ejemplos reales durante la implementación):

- **Unitarias (Vitest)**: `phi-detector` con un corpus sintético (≥ 90 % de aciertos y < 10 % de falsos positivos); `compliance-core` con tabla de casos de la calificación.
- **Contrato**: cada endpoint de `contracts/openapi.yaml` se valida contra su esquema con `fastify.inject`.
- **Integración**: auditoría completa con HubSpot simulado (MSW) y PostgreSQL en Docker; ventana de 30 días con reloj simulado; roles e invitaciones.
- **Privacidad**: la extensión escribe textos sintéticos con información de salud y se revisan todas las peticiones salientes; ninguna contiene el texto.
- **Componentes (Vitest + Testing Library)**: estados de cada página del sitio web, `PhiGuard` y popup de la extensión.
- **Extremo a extremo (Playwright)**: Chromium con la extensión cargada sobre páginas sintéticas de HubSpot, y un test por flujo principal del sitio web (acceso, invitaciones, clasificaciones, auditorías, cumplimiento, notas y bloqueos, playbooks).

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

```mermaid
erDiagram
    hubspot_account ||--o{ invitation : "tiene"
    hubspot_account ||--o{ audit : "tiene"
    hubspot_account ||--o{ property_classification : "tiene"
    hubspot_account ||--o{ violation : "tiene"
    hubspot_account ||--o{ grade_snapshot : "tiene"
    hubspot_account ||--o{ usage_event : "recibe"
    hubspot_account ||--o{ process_note : "tiene"
    hubspot_account ||--o{ field_lock : "tiene"
    app_user ||--o{ session : "abre"
    app_user ||--o{ invitation : "envía"
    app_user ||--o{ playbook : "es dueña de"
    audit ||--o{ property_snapshot : "captura"
    audit ||--o{ finding : "produce"
    finding |o--o| property_classification : "se convierte en"
    finding }o--o| violation : "se reconcilia por clave de negocio"

    hubspot_account {
        bigint portal_id PK
        text name
        text status "installed | uninstalled"
        bytea access_token_enc
        bytea refresh_token_enc
        timestamptz token_expires_at
        text[] scopes
        timestamptz installed_at
        timestamptz uninstalled_at
    }
    app_user {
        uuid id PK
        bigint hubspot_user_id UK
        citext email UK
        timestamptz created_at
        timestamptz last_login_at
    }
    session {
        uuid id PK
        uuid user_id FK
        text kind "web | extension"
        bytea token_hash UK
        timestamptz expires_at
        timestamptz revoked_at
        timestamptz created_at
    }
    invitation {
        uuid id PK
        bigint portal_id FK
        citext email
        text status "pending | accepted | revoked"
        uuid invited_by FK
        uuid accepted_user_id FK
        timestamptz created_at
        timestamptz accepted_at
        timestamptz revoked_at
    }
    audit {
        uuid id PK
        bigint portal_id FK
        text trigger "install | manual"
        text status "queued | running | completed | failed"
        uuid requested_by FK
        int property_count
        int high_count
        int medium_count
        int low_count
        text error_code
        timestamptz created_at
        timestamptz finished_at
    }
    property_snapshot {
        uuid id PK
        uuid audit_id FK
        text object_type
        text name
        text label
        text type
        text field_type
        text group_name
        text data_sensitivity
    }
    finding {
        uuid id PK
        uuid audit_id FK
        text object_type
        text property_name
        text rule_code
        text level "high | medium | low"
        text explanation
        text recommendation
        uuid classification_id FK
    }
    property_classification {
        uuid id PK
        bigint portal_id FK
        text object_type
        text property_name
        text status "protected | unprotected | misclassified"
        text warning_message
        text source "manual | finding"
        uuid updated_by FK
        timestamptz updated_at
    }
    violation {
        uuid id PK
        bigint portal_id FK
        text source "audit | ignored_warning"
        text rule_code
        text object_type
        text property_name
        text level "high | medium | low"
        text status "open | resolved | accepted"
        int occurrences_30d
        text recommendation
        text accepted_justification
        uuid status_changed_by FK
        timestamptz first_detected_at
        timestamptz last_detected_at
        timestamptz resolved_at
    }
    grade_snapshot {
        uuid id PK
        bigint portal_id FK
        int score
        text letter "A | B | C | D | F"
        int open_high
        int open_medium
        int open_low
        text reason "audit | status_change | window"
        uuid audit_id FK "solo si reason = audit"
        timestamptz computed_at
    }
    usage_event {
        uuid id PK
        bigint portal_id FK
        text event_type
        text object_type
        text property_name
        timestamptz occurred_at
    }
    process_note {
        uuid id PK
        bigint portal_id FK
        text object_type
        text pipeline_id
        text stage_id
        text title
        text body
        boolean active
        timestamptz updated_at
    }
    field_lock {
        uuid id PK
        bigint portal_id FK
        text object_type
        text property_name
        text condition_type "property_has_value | property_equals | stage_is"
        text condition_property
        text condition_value
        text pipeline_id
        text stage_id
        text message
        boolean active
        text health "valid | invalid"
        timestamptz updated_at
    }
    playbook {
        uuid id PK
        uuid owner_id FK
        text name
        text goal
        text trigger_description
        jsonb steps
        jsonb required_properties
        text[] tags
        text compliance_notes
        timestamptz created_at
        timestamptz updated_at
    }
```


### **3.2. Descripción de entidades principales:**

| Entidad | Descripción | Claves y restricciones principales |
|---|---|---|
| `hubspot_account` | Cuenta de HubSpot con la app instalada; guarda los tokens cifrados. | PK `portal_id`; `status` installed/uninstalled. |
| `app_user` | Persona que inicia sesión con HubSpot. | PK `id`; `hubspot_user_id` y `email` únicos. |
| `session` | Sesión web (cookie) o de extensión (token). | `token_hash` único; FK `user_id`. |
| `invitation` | Acceso a la extensión para una cuenta. | FK `portal_id`, `invited_by`; único `(portal_id, email)` si no está revocada. |
| `audit` | Ejecución de una auditoría (también hace de cola). | FK `portal_id`; una sola `queued`/`running` por cuenta. |
| `property_snapshot` | Definición de una propiedad leída en una auditoría (sin valores). | FK `audit_id`. |
| `finding` | Riesgo detectado: regla, nivel, explicación, recomendación. | FK `audit_id`; `level` high/medium/low. |
| `property_classification` | Estado de riesgo de una propiedad y el mensaje que ve el usuario. | Único `(portal_id, object_type, property_name)`. |
| `violation` | Violación abierta, resuelta o aceptada (origen auditoría o aviso ignorado). | Única por `(portal_id, source, rule_code, object_type, property_name)` mientras `status <> 'resolved'` (abierta o aceptada); justificación obligatoria al aceptar. |
| `grade_snapshot` | Calificación: `100 − 15·altas − 5·medias − 1·bajas`, letra A–F. | FK `portal_id`; FK `audit_id` cuando `reason = audit`; la última es la vigente. |
| `usage_event` | Evento anónimo de la extensión. | Sin usuario, texto ni valores; se borra a los 90 días. |
| `process_note` / `field_lock` | Notas por contexto y bloqueos con condición. | FK `portal_id`; `field_lock.health` valid/invalid. |
| `playbook` | Definición reutilizable de un workflow de la consultora. | FK `owner_id`; `tags` con índice GIN. |

Detalle de atributos, tipos y transiciones en [`specs/001-carecue-mvp/data-model.md`](specs/001-carecue-mvp/data-model.md).

---

## 4. Especificación de la API

Contrato completo: [`specs/001-carecue-mvp/contracts/openapi.yaml`](specs/001-carecue-mvp/contracts/openapi.yaml). Los tres endpoints principales:

```yaml
paths:
  /accounts/{portalId}/audits:
    post:
      summary: Start a manual audit (metadata only)
      security: [{ webSession: [] }]   # super admin of the account
      parameters:
        - { in: path, name: portalId, required: true, schema: { type: integer, format: int64 } }
      responses:
        '202': { description: Audit queued, content: { application/json: { schema: { $ref: '#/components/schemas/Audit' } } } }
        '409': { description: An audit is already running (code audit_running) }

  /accounts/{portalId}/compliance:
    get:
      summary: Grade, trend and violations of an account
      security: [{ webSession: [] }]
      parameters:
        - { in: path, name: portalId, required: true, schema: { type: integer, format: int64 } }
        - { in: query, name: level, schema: { enum: [high, medium, low] } }
        - { in: query, name: source, schema: { enum: [audit, ignored_warning] } }
        - { in: query, name: objectType, schema: { enum: [contacts, companies, deals, tickets] } }
        - { in: query, name: status, schema: { enum: [open, resolved, accepted] } }
      responses:
        '200': { description: Compliance view, content: { application/json: { schema: { $ref: '#/components/schemas/ComplianceView' } } } }

  /extension/events:
    post:
      summary: Anonymous usage events from the extension (no user, typed text or values)
      security: [{ extensionToken: [] }]
      requestBody:
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              required: [portalId, events]   # requestBody required: true
              properties:
                portalId: { type: integer, format: int64 }
                events:
                  type: array
                  minItems: 1
                  maxItems: 100
                  items:
                    type: object
                    additionalProperties: false
                    required: [type, objectType, occurredAt]
                    properties:
                      type: { enum: [warning_shown, warning_ignored_saved, note_shown, lock_shown] }
                      objectType: { enum: [contacts, companies, deals, tickets] }
                      propertyName: { type: string, maxLength: 100, pattern: '^[a-z0-9_]+$' }
                      occurredAt: { type: string, format: date-time }
                    if: { properties: { type: { enum: [warning_shown, warning_ignored_saved, lock_shown] } } }
                    then: { required: [propertyName] }   # FR-028 groups by property
      responses:
        '202': { description: Accepted }
        '422': { description: Extra or invalid fields }
```

Ejemplo, `GET /api/accounts/90000001/compliance`:

```json
{
  "grade": { "score": 74, "letter": "C", "openHigh": 1, "openMedium": 2, "openLow": 1, "computedAt": "2026-12-08T15:00:00Z" },
  "previousGrade": { "score": 54, "letter": "F", "openHigh": 2, "openMedium": 3, "openLow": 1, "computedAt": "2026-12-01T15:00:00Z" },
  "lastAudit": { "id": "6f1c1c3e-2a4b-4c55-9a1e-0c3f5b0f9a11", "trigger": "manual", "status": "completed", "createdAt": "2026-12-08T14:58:00Z" },
  "trend": [
    { "score": 54, "letter": "F", "openHigh": 2, "openMedium": 3, "openLow": 1, "computedAt": "2026-12-01T15:00:00Z" },
    { "score": 74, "letter": "C", "openHigh": 1, "openMedium": 2, "openLow": 1, "computedAt": "2026-12-08T15:00:00Z" }
  ],
  "gradingNote": "Score starts at 100: -15 per open high, -5 per medium, -1 per low. Guidance only; it does not certify HIPAA compliance.",
  "violations": [
    { "id": "3f2a9c1e-0b7d-4c55-9a51-2f6e8d4b7a10", "source": "audit", "ruleCode": "PHI_NAME_NOT_SENSITIVE", "objectType": "contacts", "propertyName": "diagnosis_notes", "level": "high", "status": "open", "recommendation": "Mark this property as sensitive or move the data to a protected property.", "firstDetectedAt": "2026-12-01T15:00:00Z", "lastDetectedAt": "2026-12-08T15:00:00Z" }
  ]
}
```

---

## 5. Historias de Usuario

**Historia de Usuario 1: avisos sobre campos sensibles (P1)**

Como usuario de HubSpot de una organización de salud, quiero ver qué campos no son seguros y recibir un aviso cuando escribo información de salud en uno de ellos, para no exponer datos de pacientes por error.

Criterios de aceptación:
- Dado un campo clasificado como no protegido, cuando abro un registro que lo muestra, entonces veo un icono de riesgo y una advertencia al pasar el cursor.
- Dado un campo no protegido, cuando escribo un texto que parece información de salud, entonces veo un aviso en línea antes de guardar, con la acción recomendada.
- Dado cualquier texto que escribo en un registro de HubSpot, cuando CareCue lo analiza, entonces el texto nunca sale del navegador ni se guarda.

**Historia de Usuario 2: auditoría de propiedades (P2)**

Como consultora de HubSpot, quiero auditar las propiedades de una cuenta sin leer datos de pacientes, para detectar riesgos de cumplimiento y configurar los avisos en minutos.

Criterios de aceptación:
- Dada una cuenta conectada, cuando lanzo una auditoría, entonces obtengo un informe con los riesgos ordenados por nivel (alto, medio, bajo), con explicación y recomendación.
- Dada una propiedad cuyo nombre indica información de salud y que no está marcada como sensible, cuando se audita, entonces aparece como riesgo alto.
- Dado un hallazgo, cuando lo convierto en regla, entonces la propiedad muestra el icono y el aviso de la historia 1.

**Historia de Usuario 3: panel de violaciones y calificación (P3)**

Como consultora de HubSpot, quiero ver en un solo lugar las violaciones de cumplimiento de una cuenta con su nivel y una calificación, para priorizar qué corregir y mostrarle al cliente cómo mejora.

Criterios de aceptación:
- Dada una cuenta auditada, cuando abro la vista de cumplimiento, entonces veo las violaciones abiertas ordenadas por nivel y puedo filtrarlas por nivel, origen y objeto.
- Dadas las violaciones abiertas, cuando se calcula la calificación, entonces la puntuación parte de 100 y resta 15 por cada alta, 5 por cada media y 1 por cada baja, con la letra correspondiente (A ≥ 90, B ≥ 80, C ≥ 70, D ≥ 60, F < 60).
- Dada una violación, cuando la marco como riesgo aceptado con una justificación, entonces deja de restar pero sigue visible con ese estado.

---

## 6. Tickets de Trabajo

Fuente: [`specs/001-carecue-mvp/tasks.md`](specs/001-carecue-mvp/tasks.md) (128 tareas, test primero).

**Ticket 1 (base de datos): violaciones y calificaciones (T082)**

- **Historia**: US3, panel de violaciones y calificación. **Requisitos**: FR-026 a FR-031.
- **Descripción**: añadir a `apps/api/prisma/schema.prisma` las tablas `violation` y `grade_snapshot` con su migración.
- **Detalle**:
  - `violation`: `source` (`audit | ignored_warning`), `rule_code`, `object_type`, `property_name`, `level` (`high | medium | low`), `status` (`open | resolved | accepted`), `occurrences_30d`, `recommendation`, `accepted_justification` (obligatoria si `accepted`), `status_changed_by`, fechas de detección y resolución. Índice único parcial `(portal_id, source, rule_code, object_type, property_name)` donde `status <> 'resolved'`.
  - `grade_snapshot`: `score` (0–100), `letter` (`A | B | C | D | F`), conteos abiertos por nivel, `reason` (`audit | status_change | window`), `computed_at`.
  - Sin columnas de usuario en eventos ni de valores de HubSpot (principio I).
- **Criterios de aceptación**: la migración se aplica sobre una base vacía y sobre la semilla; los tests T079 y T080 pasan; el test de revisión de esquema T110 no detecta columnas prohibidas.
- **Dependencias**: T013 (esquema base), T069 (auditorías). **Estimación**: 2 h.

**Ticket 2 (backend): vista de cumplimiento (T087)**

- **Historia**: US3. **Requisitos**: FR-026, FR-029, FR-031, FR-032.
- **Descripción**: implementar en `apps/api/src/compliance/routes.ts` `GET /api/accounts/{portalId}/compliance`, `POST .../violations/{id}/accept` y `POST .../violations/{id}/reopen` según `contracts/openapi.yaml`.
- **Detalle**: solo super admins de la cuenta; antes de responder se ejecuta la reconciliación de la ventana de 30 días (T086); la respuesta incluye la calificación vigente y la anterior, la tendencia, la última auditoría, las violaciones filtrables por `level`, `source`, `objectType` y `status`, y `gradingNote` con la fórmula y el aviso de que no certifica HIPAA. Aceptar exige una justificación de 10 a 1.000 caracteres; aceptar y reabrir recalculan la calificación.
- **Criterios de aceptación**: el test de contrato T081 pasa (incluido `grade: null` antes de la primera auditoría completada); un usuario invitado recibe 403 `not_super_admin`; la respuesta tarda < 1 s con 500 violaciones.
- **Dependencias**: T082–T086. **Estimación**: 4 h.

**Ticket 3 (frontend): página de cumplimiento (T088)**

- **Historia**: US3. **Requisitos**: FR-026, FR-029, FR-032; SC-008.
- **Descripción**: crear `apps/web/src/routes/compliance.tsx` (interfaz en inglés).
- **Detalle**: tarjeta con la letra, la puntuación y el cambio desde la auditoría anterior; gráfico de tendencia; tabla de violaciones ordenada por nivel con filtros; diálogo para aceptar con justificación obligatoria; botón para reabrir; panel "How the grade works"; estados sin auditoría, auditoría en curso, auditoría fallida (con botón "Run audit") y "100 (A)" cuando no hay nada abierto.
- **Criterios de aceptación**: la consultora ve las tres violaciones más graves y la calificación en < 1 min (SC-008); pasan el test e2e y los tests de componentes de T126; la justificación pasa por `PhiGuard` (FR-033); textos accesibles (contraste y etiquetas).
- **Dependencias**: T087, T037, T123, T126. **Estimación**: 5 h.

---

## 7. Pull Requests

Este proyecto se entrega por ramas (`feature/entrega-1-lmam`, `feature/entrega-2-lmam` y `final-project-lmam`) junto con el formulario del curso, sin pull requests. En su lugar se documentan las ramas de entrega y sus cambios principales.

**Entrega 1: `feature/entrega-1-lmam`** (especificación y diseño)

- Constitución del proyecto (v1.1.1): privacidad en el navegador, datos sintéticos, desarrollo guiado por especificaciones, tests primero y alcance de MVP.
- Especificación de 5 historias de usuario con 40 requisitos funcionales y 9 criterios de éxito, aclarada con `/speckit-clarify`.
- Plan técnico, investigación, modelo de datos, contrato OpenAPI, mensajes de la extensión y quickstart.
- 128 tareas con test primero, revisadas con tres pasadas de `/speckit-analyze` hasta 0 problemas críticos.
- `readme.md` y `prompts.md` completados a partir de esos artefactos.

**Entrega 2: `feature/entrega-2-lmam`** (pendiente): Setup, Foundational y US1 (avisos) operativa de extremo a extremo, que es el mínimo que pide el curso; US2 (auditoría) y US3 (violaciones y calificación) si da el tiempo.

**Entrega final: `final-project-lmam`** (pendiente): US1–US3 al 100 % (imprescindibles), suite de tests completa (unitarios, integración y E2E), despliegue en el VPS de Hostinger, capturas y video. US4 (notas y bloqueos) y US5 (playbooks) son deseables y se añaden si da el tiempo.

