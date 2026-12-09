# Contrato: mensajes de la extensión

**Feature**: `001-carecue-mvp` | Complementa a `openapi.yaml` (endpoints `/extension/*`).

## 1. Sitio web → extensión (entrega del token)

`manifest.json` declara `externally_connectable.matches` solo con el dominio de CareCue
(`https://carecue.example.com/*` y `http://localhost:5173/*` en desarrollo).

Tras iniciar sesión, el sitio web pide `POST /api/auth/extension-token` y envía:

```json
{ "type": "carecue.session", "token": "<opaque>", "expiresAt": "2026-12-08T12:00:00Z" }
```

Respuesta de la extensión: `{ "ok": true }`. Al cerrar sesión el sitio envía
`{ "type": "carecue.logout" }` y la extensión borra el token y la configuración en caché.

Si la extensión no está instalada, `chrome.runtime.sendMessage` falla y el sitio muestra el enlace de
instalación de la extensión.

## 2. Content script ↔ service worker (mensajes internos)

| Mensaje | Dirección | Contenido | Respuesta |
|---|---|---|---|
| `config.get` | content → worker | `{ portalId }` | `{ status: "ok", config }`, `{ status: "signed_out" }`, `{ status: "not_installed" }`, `{ status: "not_invited" }` o `{ status: "offline", config }` |
| `events.track` | content → worker | `{ portalId, event: UsageEventInput }` | `{ ok: true }` |
| `config.changed` | worker → content | `{ portalId }` | — |

- `config` tiene la forma `ExtensionConfig` de `openapi.yaml`. El worker la guarda en
  `chrome.storage.local` por `portalId` y la renueva con `ETag` al cambiar de cuenta o cada 5 minutos.
- `events.track` se agrupa en el worker y se envía con `POST /extension/events` cada 30 segundos o a
  los 20 eventos.

## 3. Regla de privacidad (principio I)

Ningún mensaje entre content script y worker, ni ninguna petición de la extensión, contiene texto
escrito por el usuario ni valores de registros. El texto se analiza con `phi-detector` dentro del
content script y solo sale de él el resultado: tipo de evento, objeto y nombre interno de la propiedad.
`UsageEventInput` tiene `additionalProperties: false` y la API rechaza cualquier campo extra.

## 4. Estados que ve el usuario en la extensión (textos en inglés)

| Estado | Cuándo | Mensaje |
|---|---|---|
| `signed_out` | No hay token | "Sign in to CareCue to see guidance for this account." + enlace |
| `not_installed` | La cuenta no tiene la app | "This HubSpot account is not connected to CareCue." + enlace de instalación |
| `not_invited` | Sin invitación y no es super admin | "Ask a super admin of this account for an invitation." |
| `offline` | No hay conexión con la API | "Using saved guidance. Reconnecting…" |
| `no_rules` | Configuración vacía | "No guidance configured for this account yet." |

Texto fijo del popup y de la página de bloqueos del sitio web: "CareCue acts only in the HubSpot
screen; imports, integrations and the HubSpot API are not blocked."
