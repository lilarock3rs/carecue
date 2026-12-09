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

**Prompt 2:**

**Prompt 3:**

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.2. Descripción de componentes principales:**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.4. Infraestructura y despliegue**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.5. Seguridad**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.6. Tests**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 3. Modelo de Datos

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 4. Especificación de la API

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 5. Historias de Usuario

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 6. Tickets de Trabajo

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 7. Pull Requests

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**
