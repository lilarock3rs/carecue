> Detalla en esta sección los prompts principales utilizados durante la creación del proyecto, que justifiquen el uso de asistentes de código en todas las fases del ciclo de vida del desarrollo. Esperamos un máximo de 3 por sección, principalmente los de creación inicial o  los de corrección o adición de funcionalidades que consideres más relevantes.
Puedes añadir adicionalmente la conversación completa como link o archivo adjunto si así lo consideras

## Flujo de trabajo con IA

Proyecto desarrollado con **desarrollo guiado por especificaciones** usando [Spec Kit](https://github.com/github/spec-kit) sobre Claude Code. Cada fase deja un artefacto versionado en `specs/` y el `readme.md` se completa a partir de esos artefactos.

| Fase del ciclo de vida | Comando o herramienta | Artefacto |
| --- | --- | --- |
| Análisis | `/speckit-constitution`, `/speckit-specify`, `/speckit-clarify` | `.specify/memory/constitution.md`, `specs/<feature>/spec.md` |
| Diseño | `/speckit-plan`, `/speckit-checklist` | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` |
| Planificación | `/speckit-tasks`, `/speckit-analyze` | `tasks.md` (tickets de backend, frontend y base de datos) |
| Implementación | `/speckit-implement` + skill de desarrollo guiado por tests | Código en `apps/` y `packages/` |
| Pruebas | Vitest, Playwright, skill de verificación antes de dar algo por terminado | Suites unitarias, de integración y E2E |
| Despliegue | GitHub Actions + VPS de Hostinger (Docker Compose) | Workflows de CI/CD |
| Mantenimiento | `/speckit-converge`, revisión de código con subagentes, `CLAUDE.md` | Tareas pendientes y reglas del proyecto |

**Herramientas:** Claude Code (CLI), Spec Kit, GitHub CLI.

**Modelos:** Claude Opus 5.5 para especificación, arquitectura y revisión (razonamiento); Claude Sonnet 5.5 para la implementación repetitiva.

**Contexto avanzado:** `CLAUDE.md` con las reglas del proyecto; la constitución de Spec Kit; skills de Spec Kit y de proceso (brainstorming, desarrollo guiado por tests, planificación, revisión de código); subagentes para tareas independientes en paralelo y para revisiones sin sesgo.

**Criterio humano:** se documenta en cada sección, junto al prompt que lo motivó.

---


## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1:** requerimientos iniciales (entrada de `/speckit-specify`)

```
Soy consultora de HubSpot y trabajo con organizaciones de salud que tienen que cumplir HIPAA.
Quiero construir una herramienta que funcione dentro de HubSpot para resolver estas problemáticas:

1) Las personas agregan información a campos que no están protegidos, o tienen campos que deberían
   ser protegidos marcados como non-sensitive. La herramienta debería mostrar estos campos con un
   icono y una advertencia, y avisar cuando alguien escribe información de salud donde no debe.

2) Hay personas que se pierden en HubSpot. Me gustaría poder dejarles notas sobre el proceso según
   la pantalla en la que están, y bloquear campos hasta que completen ciertas acciones en HubSpot.
   Tenemos muchos problemas de adopción, y si usaran esto tendrían instrucciones en el momento.

3) Me gustaría tener una librería de playbooks donde podamos ir guardando workflows y replicarlos
   en otras cuentas.

Restricciones: es el proyecto final de un curso (MVP de 3 a 5 funcionalidades con frontend, backend
y base de datos), el repositorio es público, todos los datos deben ser sintéticos y la información
de salud no debe salir del navegador ni guardarse en el servidor.
```

**Prompt 2:** principios del proyecto (entrada de `/speckit-constitution`, después del primer borrador)

```
Nuestra conversación será en español pero la aplicación estará en inglés. Olvidé otra
funcionalidad: me gustaría que pudiese hacerse una auditoría leyendo solo los nombres de
propiedades y mostrar riesgos de compliance. La plataforma será un VPS de Hostinger y tendremos
que crear una app en HubSpot.
```

Correcciones humanas: la IA generó la constitución v1.0.0 a partir del contexto del repositorio. Se corrigió el idioma (interfaz del producto en inglés, documentación en español), se añadió la auditoría de propiedades como cuarta funcionalidad y se fijaron la plataforma (VPS de Hostinger) y la integración (app de HubSpot propia). La IA convirtió la auditoría en una regla de privacidad: el servidor solo lee metadatos de propiedades, nunca valores (constitución v1.1.0). La IA propuso además que CareCue no certifica el cumplimiento; queda pendiente de validar.

Enmienda v1.1.1 (aclaración): la regla "el texto que escriben los usuarios nunca se guarda" impedía guardar la configuración que escriben las administradoras (notas, mensajes, playbooks). Se acotó a lo que se escribe en los registros de HubSpot y se añadió que la configuración de CareCue sí se guarda, sin información de salud, y que el sitio web la analiza en el navegador y avisa antes de guardar si la detecta. El mismo cambio se aplicó en `CLAUDE.md`.

**Prompt 3:** alcance de los playbooks (respuesta a la pregunta de `/speckit-specify`)

```
Duplicar los workflows es un feature futura.
```

Correcciones humanas: la especificación dejó abierta una sola pregunta, si "replicar un playbook en otra cuenta" significaba crear el workflow en HubSpot o usar una guía documentada. Se decidió que en el MVP el playbook es una guía con comprobación de propiedades faltantes (FR-023, FR-025) y que la duplicación automática queda fuera de alcance.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

**Prompt 1:** plan técnico (`/speckit-plan`, sin texto adicional; parte de la spec, la constitución v1.1.0 y las decisiones previas: VPS de Hostinger, app de HubSpot, interfaz en inglés)

```
/speckit-plan
```

La IA lanzó un subagente para verificar en la documentación de HubSpot cinco puntos que condicionan la arquitectura (OAuth de usuarios no administradores, metadatos del token, campo `superAdmin`, campo `dataSensitivity` de las propiedades y tipo de app). Resultado y criterio aplicado: el inicio de sesión del personal no super admin con OAuth no está confirmado por HubSpot, así que el plan lo trata como riesgo con una prueba técnica como primera tarea y un plan B (enlace por correo). También se corrigió una suposición inicial de la IA sobre los permisos: HubSpot pide scopes de objetos (`crm.objects.*.read`) para leer esquemas, por lo que se añadió un cliente de HubSpot con lista cerrada de endpoints para cumplir el principio de privacidad.

### **2.2. Descripción de componentes principales:**

**Prompt 1:** se usó el mismo prompt de `/speckit-plan` que en 2.1.

Correcciones humanas: se mantuvieron las tres apps (extensión, sitio web y API) que pide la constitución y se aceptó separar la lógica pura en `packages/phi-detector` y `packages/compliance-core`. En `/speckit-analyze` se decidió que el sitio web reutilice `phi-detector` en un componente `PhiGuard` (FR-033).

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:** se usó el mismo prompt de `/speckit-plan` que en 2.1.

Correcciones humanas: se aceptó el monorepo con pnpm workspaces propuesto por la IA (`apps/` y `packages/`), alineado con la restricción técnica de la constitución.

### **2.4. Infraestructura y despliegue**

**Prompt 1:** se usó el mismo prompt de `/speckit-plan` que en 2.1.

Correcciones humanas: la plataforma (VPS de Hostinger) la fijó la autora en la constitución; la IA propuso Docker Compose con Caddy, API y PostgreSQL, y despliegue manual desde la rama de entrega con GitHub Actions.

### **2.5. Seguridad**

**Prompt 1:** se usó el mismo prompt de `/speckit-plan` que en 2.1.

Correcciones humanas: la IA corrigió su propia suposición sobre los permisos de HubSpot (hacen falta scopes de lectura de objetos para leer esquemas) y añadió un cliente con lista cerrada de endpoints para no poder leer registros. En `/speckit-analyze` se añadió la detección de desinstalación de la app (FR-007e).

### **2.6. Tests**

**Prompt 1:** estrategia de pruebas en `/speckit-plan` (ver 2.1; decisión R15 de `research.md`).

**Prompt 2:** `/speckit-analyze` (ver sección 6).

Correcciones humanas: el análisis detectó que las páginas del sitio web, el worker y el popup de la extensión no tenían tests previos, y que cuatro endpoints no tenían test de contrato. Se añadieron tests e2e por flujo del sitio, tests de componentes y los tests de contrato que faltaban, para cumplir el principio IV (tests primero).

---

### 3. Modelo de Datos

**Prompt 1:** se usó el mismo prompt de `/speckit-plan` que en 2.1 (resultado: `data-model.md`).

Correcciones humanas: se validó que ninguna tabla guarda texto escrito en registros de HubSpot ni sus valores, y que `usage_event` no tiene columna de usuario. Tras la enmienda v1.1.1 se documentó que la configuración escrita por super admins se guarda después de pasar por `PhiGuard`.

---

### 4. Especificación de la API

**Prompt 1:** se usó el mismo prompt de `/speckit-plan` que en 2.1 (resultado: `contracts/openapi.yaml`).

Correcciones humanas: en la segunda pasada de `/speckit-analyze` se añadió `pendingInvitations` a `GET /api/me` para que el sitio pueda explicar por qué una invitación sigue pendiente, y se exigió test de contrato para todos los endpoints.

---

### 5. Historias de Usuario

**Prompt 1:** nueva historia de usuario sobre la especificación ya escrita

```
Me faltó algo: un lugar donde liste las violaciones de compliance en la app, con el nivel, y que le
dé un grade.
```

Correcciones humanas: la petición se añadió como historia 3 (P3), y las notas de proceso y los playbooks bajaron a P4 y P5; el MVP queda en 5 funcionalidades, el máximo que permite la constitución. La IA propuso los detalles que la petición no fijaba: las violaciones salen de los hallazgos de auditoría y de los avisos ignorados (sin texto ni usuario), la calificación va de 0 a 100 con letra de A a F (alta resta 15, media 5, baja 1) y la vista vive en el panel de administración. Se validaron en `/speckit-clarify`.

**Prompt 2:** acceso y roles (respuestas a `/speckit-clarify`)

```
La extensión debe tener un sitio web donde es necesario hacer login con los accesos de HubSpot y
allí podré ver a qué cuentas tengo acceso (como somos partners podrían ser varias). Lo que lo define
es que estas tengan la app conectada. Si no está conectada, la página donde hago login me debe decir
que, para poder ver las cuentas, deben tener la aplicación instalada, y darme el enlace. Como la
aplicación es contextual, si cambio a otra cuenta de HubSpot que tiene la aplicación, me mostrará lo
de esa cuenta.

La condición es ser superadmin de la cuenta, pero entonces en el sitio web debería tener la opción
de invitar personas a la extensión.
```

Correcciones humanas: la IA había propuesto un código de instalación por cuenta, sin inicio de sesión del personal. Se cambió por inicio de sesión con el usuario de HubSpot, cuentas visibles solo si tienen la app instalada, administración reservada a los super admins de cada cuenta e invitaciones al personal desde el sitio web (FR-005 a FR-007d). En la misma sesión se aceptaron las recomendaciones de la IA sobre la calificación (100 menos 15/5/1, letras A a F), el nivel de los avisos ignorados (medio con 1 o 2 en 30 días, alto con 3 o más) y la primera auditoría automática al instalar la app.

---

### 6. Tickets de Trabajo

**Prompt 1:** análisis de consistencia antes de implementar (`/speckit-analyze`) y aplicación de las correcciones

```
/speckit-analyze
HAZLO
```

Correcciones humanas: el análisis encontró dos problemas críticos. El primero: la constitución v1.1.1 exige avisar antes de guardar configuración con información de salud, pero ningún requisito ni tarea lo cubría. El segundo: las páginas del sitio web, el worker y el popup de la extensión no tenían tests previos, y el principio IV obliga a escribirlos primero. Se aprobó aplicar todas las correcciones. Se añadieron FR-033 (componente `PhiGuard` en el sitio web) y FR-007e (detección de desinstalación), se acotaron FR-001, FR-002 y SC-001 al texto escrito en registros de HubSpot, y se sumaron 14 tareas (T115–T128) con tests del sitio web y de la extensión. El recálculo del rol al cambiar de cuenta y la medición de la vista de cumplimiento con 500 violaciones quedaron dentro de tareas existentes.

**Prompt 2:** segunda pasada del análisis y correcciones

```
/speckit-analyze
Aplica las correcciones, haz commit y push
```

Correcciones humanas: al revisar también los contratos, la segunda pasada encontró un problema crítico: `/health`, el inicio de sesión con HubSpot y la comprobación de réplica no tenían test de contrato. Encontró además que `GET /api/me` no devolvía las invitaciones pendientes que el sitio debe explicar. Se aprobó corregirlo: los tests de contrato pasan a T030 y T101, el esquema `Me` incorpora `pendingInvitations`, los tests de configuración de la extensión comprueban su contenido y el quickstart incluye escenarios para FR-033 y FR-007e.

**Prompt 3:** tercera pasada del análisis

```
/speckit-analyze
```

Correcciones humanas: la tercera pasada dio 0 problemas críticos y 100 % de cobertura (40 requisitos funcionales, 9 criterios de éxito, 128 tareas). Los tres problemas menores (el texto del estado `no_rules`, el orden de T120 y T121 y el aviso de que CareCue solo actúa en la pantalla de HubSpot) se corrigieron al preparar la entrega.

---

### 7. Pull Requests

**Prompt 1:** preparación de la entrega

```
Actualiza github, actualiza el readme del proyecto. prompts y demas archivos requeridos para la entrega
recuerda pasarlo por codex
```

Correcciones humanas: la entrega del curso es una rama sin pull request, así que la sección 7 del `readme.md` documenta las ramas de entrega y sus cambios. Antes del commit, los cambios se revisaron con Codex (OpenAI) como segunda opinión, independiente de Claude. Codex detectó, entre otros, una promesa de privacidad más amplia que el requisito, dos plazos distintos para detectar la desinstalación, un ejemplo de la API que no cumplía su esquema y un conteo erróneo de requisitos (40, no 39). Todo se corrigió antes de la entrega.
