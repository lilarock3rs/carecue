# Modelo de datos: CareCue MVP

**Feature**: `001-carecue-mvp` | **Fecha**: 2026-12-08 | **Base de datos**: PostgreSQL 16

Regla general (constitución, principio I): ninguna tabla guarda texto escrito en registros de HubSpot ni sus
valores. Solo configuración, metadatos de propiedades, resultados de auditoría,
eventos anónimos y datos de acceso. Todas las claves primarias son `uuid` salvo `hubspot_account`,
que usa el ID de la cuenta de HubSpot. Todas las fechas son `timestamptz` en UTC.

## Diagrama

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

## Entidades

### hubspot_account (Cuenta conectada)

Una cuenta de HubSpot con la app de CareCue instalada (FR-005).

| Campo | Tipo | Reglas |
|---|---|---|
| `portal_id` | bigint | PK. ID de la cuenta en HubSpot. |
| `name` | text | Nombre de la cuenta; not null. |
| `status` | text | `installed` o `uninstalled`; not null. |
| `access_token_enc`, `refresh_token_enc` | bytea | Tokens de la app cifrados con AES-256-GCM (clave en variable de entorno). Nunca salen del servidor. |
| `token_expires_at` | timestamptz | Para renovar el token antes de usarlo. |
| `scopes` | text[] | Permisos concedidos en la instalación. |
| `installed_at`, `uninstalled_at` | timestamptz | `uninstalled_at` null mientras esté instalada. |

Transiciones: `installed` → `uninstalled` (desinstalación o token revocado) → `installed` (reinstalación;
se conserva la configuración). Al instalar se crea una `audit` con `trigger = install` (FR-013a).

### app_user (Usuario de HubSpot)

Persona que inicia sesión con su usuario de HubSpot (FR-006).

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | uuid | PK. |
| `hubspot_user_id` | bigint | Unique, not null. |
| `email` | citext | Unique, not null. Se usa para casar invitaciones. |
| `created_at`, `last_login_at` | timestamptz | |

El rol (super admin o invitado) no se guarda: se calcula por cuenta al iniciar sesión y al cambiar de
cuenta (FR-007b) y se cachea en memoria 10 minutos (ver `research.md`).

### session

Sesión del sitio web (cookie) o de la extensión (token portador).

| Campo | Tipo | Reglas |
|---|---|---|
| `kind` | text | `web` (cookie httpOnly, 12 h) o `extension` (token, 30 días). |
| `token_hash` | bytea | SHA-256 del token; unique. El token en claro nunca se guarda. |
| `expires_at`, `revoked_at` | timestamptz | Una sesión vale si no expiró ni se revocó. |

Cerrar sesión en el sitio revoca también las sesiones `extension` del mismo usuario.

### invitation (Invitación)

Acceso a la extensión para una cuenta (FR-007c).

| Campo | Tipo | Reglas |
|---|---|---|
| `portal_id` | bigint | FK a `hubspot_account`; not null. |
| `email` | citext | Not null. Unique parcial `(portal_id, email)` donde `status <> 'revoked'`. |
| `status` | text | `pending` → `accepted` → `revoked`; `pending` → `revoked`. |
| `invited_by` | uuid | FK a `app_user`; debe ser super admin de la cuenta al crearla. |
| `accepted_user_id` | uuid | FK a `app_user`; se fija al aceptar. |

Se acepta cuando un `app_user` con ese correo inicia sesión y HubSpot confirma que tiene acceso a la
cuenta. Si no tiene acceso, sigue `pending` y el sitio explica el motivo.

### audit (Auditoría)

| Campo | Tipo | Reglas |
|---|---|---|
| `trigger` | text | `install` o `manual`. |
| `status` | text | `queued` → `running` → `completed` o `failed`. |
| `requested_by` | uuid | Null si `trigger = install`. |
| `property_count`, `high_count`, `medium_count`, `low_count` | int | Resumen al completar. |
| `error_code` | text | Código del fallo (por ejemplo `token_revoked`), sin datos de HubSpot. |

Solo puede haber una auditoría `queued` o `running` por cuenta (índice unique parcial).

### property_snapshot (Propiedad, metadatos)

Copia de la definición de cada propiedad leída en una auditoría (FR-013). Solo los campos de la tabla;
nunca valores ni opciones de enumeración.

### finding (Hallazgo)

| Campo | Tipo | Reglas |
|---|---|---|
| `rule_code` | text | Código de la regla (`PHI_NAME_NOT_SENSITIVE`, `FREE_TEXT_PHI_PRONE`, `SENSITIVE_UNCLASSIFIED`; ver `research.md`). |
| `level` | text | `high`, `medium` o `low` (FR-014). |
| `explanation`, `recommendation` | text | En inglés (FR-003). |
| `classification_id` | uuid | Se fija al convertir el hallazgo en clasificación (FR-016). |

### property_classification (Clasificación de propiedad)

| Campo | Tipo | Reglas |
|---|---|---|
| `(portal_id, object_type, property_name)` | | Unique. |
| `status` | text | `protected`, `unprotected` o `misclassified` (FR-008). |
| `warning_message` | text | Texto en inglés que ve el usuario; máximo 280 caracteres. |
| `source` | text | `manual` o `finding`. |

Solo `unprotected` y `misclassified` muestran icono y activan la detección de información de salud
en la extensión (FR-009, FR-010).

### violation (Violación de cumplimiento)

| Campo | Tipo | Reglas |
|---|---|---|
| `source` | text | `audit` o `ignored_warning` (FR-026). |
| `level` | text | Para `audit`, el del hallazgo. Para `ignored_warning`, `medium` con 1–2 ocurrencias en 30 días y `high` con 3 o más (FR-028). |
| `status` | text | Ver transiciones. |
| `occurrences_30d` | int | Solo `ignored_warning`. |
| `accepted_justification` | text | Obligatoria (mínimo 10 caracteres) al pasar a `accepted` (FR-029). |

Unique parcial `(portal_id, source, rule_code, object_type, property_name)` donde `status <> 'resolved'`.

Transiciones:

```text
open ──(auditoría ya no lo detecta | 30 días sin eventos)──> resolved
open ──(super admin acepta con justificación)──────────────> accepted
accepted ──(super admin reabre)───────────────────────────> open
resolved ──(se vuelve a detectar)─────────────────────────> nueva violación open
```

Cada transición recalcula la calificación (FR-031).

### grade_snapshot (Calificación de cumplimiento)

`score = max(0, 100 − 15·open_high − 5·open_medium − 1·open_low)`; letra A ≥ 90, B ≥ 80, C ≥ 70,
D ≥ 60, F < 60 (FR-030). Solo cuentan las violaciones `open`. Se inserta una fila por cálculo; la
última es la calificación vigente y la serie es la tendencia (FR-031). Las filas con `reason = audit`
guardan `audit_id`; `previousGrade` de la vista de cumplimiento es la fila de la auditoría completada
anterior a la última.

### usage_event (Evento de uso)

| Campo | Tipo | Reglas |
|---|---|---|
| `event_type` | text | `warning_shown`, `warning_ignored_saved`, `note_shown`, `lock_shown`. |
| `object_type`, `property_name` | text | Metadatos; `property_name` null para `note_shown`. |
| `occurred_at` | timestamptz | |

Sin columna de usuario, sesión, texto ni valor (FR-012, FR-028). Se borran a los 90 días.

### process_note (Nota de proceso) y field_lock (Bloqueo de campo)

- `process_note`: contexto = `object_type` + `pipeline_id` y `stage_id` opcionales (FR-018). `body` en
  Markdown limitado (sin HTML), máximo 2.000 caracteres. Si hay varias notas aplicables, se muestra la
  más específica (etapa > pipeline > objeto).
- `field_lock`: `condition_type` define qué campos son obligatorios (FR-020):
  `property_has_value` → `condition_property`; `property_equals` → `condition_property` y
  `condition_value`; `stage_is` → `pipeline_id` y `stage_id`. `health = invalid` cuando la auditoría
  ya no encuentra la propiedad bloqueada o la de la condición; la extensión ignora los bloqueos
  inválidos y el panel los señala.

`condition_value` es configuración que escribe la administradora (por ejemplo, una etapa o un valor
de lista), no un dato de pacientes; el panel avisa de no poner información de salud en él.

Todo texto libre de configuración que escribe un super admin (`warning_message`, `title` y `body` de
las notas, `message` y `condition_value` de los bloqueos, campos de los playbooks y
`accepted_justification`) se revisa en el navegador con `phi-detector` antes de guardarse (FR-033);
el servidor no lo analiza ni guarda el resultado del análisis.

### playbook

Librería personal de la consultora, común a todas sus cuentas (US5).

| Campo | Tipo | Reglas |
|---|---|---|
| `steps` | jsonb | Lista ordenada de `{ title, description }`; 1 a 50 pasos. |
| `required_properties` | jsonb | Lista de `{ objectType, name }` para la comprobación en la cuenta destino (FR-023). |
| `tags` | text[] | Índice GIN para buscar por etiqueta. |

Replicar no crea nada en HubSpot (FR-025): compara `required_properties` con la última
`property_snapshot` (o una lectura de metadatos al momento) de la cuenta destino.

## Datos de prueba

`apps/api/prisma/seed.ts` crea dos cuentas ficticias (`portal_id` 90000001 y 90000002), propiedades
sintéticas con riesgos sembrados para SC-005, violaciones para SC-009 y playbooks de ejemplo. Ningún
dato procede de cuentas reales.
