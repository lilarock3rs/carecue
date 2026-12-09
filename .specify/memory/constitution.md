# CareCue Constitution

## Core Principles

### I. Privacidad en el navegador (NO NEGOCIABLE)

- El texto que las personas usuarias escriben en los registros de HubSpot y los valores de esos
  registros se analizan solo en el navegador (extensión de Chrome). Nunca se envían al servidor.
- El servidor, la base de datos, los logs, la telemetría y los mensajes de error MUST NOT contener
  texto escrito en registros de HubSpot ni valores de registros. Solo se permiten metadatos no
  sensibles (por ejemplo, el nombre interno de una propiedad, un tipo de evento o un conteo).
- La configuración que las administradoras escriben en CareCue (notas de proceso, mensajes de aviso
  y de bloqueo, valores de condición, playbooks y justificaciones) sí se guarda en el servidor. MUST
  NOT contener información de salud, y el sitio web MUST analizarla en el navegador y avisar antes
  de guardar si la detecta.
- Las auditorías y cualquier lectura de la cuenta de HubSpot desde el servidor MUST limitarse a
  metadatos del esquema (nombre interno y etiqueta de la propiedad, tipo, grupo, objeto y si está
  marcada como sensible). Nunca se leen ni se guardan valores de registros.
- Toda API, tabla o evento nuevo MUST declarar en el plan qué datos transporta y demostrar que no
  incluye información de salud.

**Rationale:** CareCue existe para reducir la exposición de información de salud protegida; la
herramienta no puede convertirse en una nueva fuente de esa exposición.

### II. Repositorio público con datos sintéticos

- Todos los datos (semillas, fixtures, capturas de pantalla, video y ejemplos en la documentación)
  MUST ser sintéticos. No se usan nombres reales de clientes ni datos reales de pacientes.
- Ningún secreto se versiona: `.env` nunca se sube y `.env.example` mantiene los valores vacíos.
- Solo se usan credenciales y cuentas de HubSpot de prueba.

**Rationale:** el repositorio es público y es un entregable del curso; cualquier dato real o
secreto quedaría expuesto de forma permanente.

### III. Desarrollo guiado por especificaciones

- Cada funcionalidad sigue el flujo de Spec Kit: `spec.md` → `clarify` → `plan.md` y artefactos de
  diseño → `tasks.md` → `analyze` → implementación.
- No se escribe código que no esté trazado a una tarea de `tasks.md`. El trabajo no previsto se
  agrega primero como tarea (`/speckit-converge` o edición de `tasks.md`).
- `spec.md` describe el qué y el por qué, sin tecnología; las decisiones técnicas viven en
  `plan.md`, `research.md`, `data-model.md` y `contracts/`.

**Rationale:** la trazabilidad de especificación a código es el criterio central de evaluación del
curso y evita alcance no acordado.

### IV. Tests primero (NO NEGOCIABLE)

- Cada tarea de implementación empieza con un test que falla; luego se implementa hasta que pasa y
  después se refactoriza (rojo, verde, refactor).
- Los contratos de la API MUST tener tests de contrato; los flujos principales de la extensión y
  del panel de administración MUST tener al menos un test de extremo a extremo.
- Las reglas de privacidad del principio I MUST tener tests que verifiquen que ninguna petición al
  servidor incluye texto escrito ni valores de registros.
- Una tarea no se da por terminada sin ejecutar sus tests y ver el resultado.

**Rationale:** los tests son la evidencia verificable de que la funcionalidad y las garantías de
privacidad se cumplen.

### V. Alcance de MVP y simplicidad

- El MVP tiene entre 3 y 5 funcionalidades que juntas cubren frontend, backend y base de datos.
- Se elige la solución más simple que cumpla la especificación (YAGNI). Toda complejidad adicional
  (nuevo servicio, dependencia o capa) MUST justificarse en la sección "Complexity Tracking" del
  plan.
- Lo que queda fuera del MVP se registra explícitamente como fuera de alcance en la especificación.

**Rationale:** el proyecto tiene un plazo y un tamaño acotados; el alcance controlado permite
entregar algo completo y probado.

## Restricciones técnicas y de seguridad

- Componentes: extensión de Chrome, panel de administración, API y base de datos, organizados como
  monorepo (`apps/` y `packages/`).
- La integración con HubSpot se hace mediante una app de HubSpot propia, con el mínimo de permisos
  (scopes) necesario para cada funcionalidad. Los tokens de la app se guardan solo en el servidor.
- Plataforma de despliegue: VPS de Hostinger con Docker Compose; CI/CD con GitHub Actions.
- Autenticación obligatoria en todos los endpoints de la API salvo los que el plan declare públicos
  de forma explícita.
- La configuración y las credenciales se leen de variables de entorno, nunca del código.
- CareCue ofrece orientación sobre HIPAA y sobre procesos; no certifica el cumplimiento. La
  interfaz y la documentación MUST NOT presentarlo como garantía de cumplimiento legal.

## Flujo de trabajo y entregables

- Idiomas: documentación en español; código, comentarios, mensajes de commit y toda la interfaz
  del producto (extensión, panel de administración y mensajes de la API) en inglés.
- Cuando cambia un artefacto de especificación, se actualiza la sección correspondiente de
  `readme.md` (producto, arquitectura, modelo de datos, API, historias de usuario y tickets).
- `prompts.md` registra, por sección, los prompts clave y las correcciones humanas al resultado de
  la IA.
- Entregas por rama, sin PR: `feature/entrega-1-lmam`, `feature/entrega-2-lmam` y
  `final-project-lmam`, cada una creada desde el trabajo más reciente.
- Antes de implementar, `/speckit-analyze` no debe reportar problemas críticos sin resolver.

## Governance

- Esta constitución prevalece sobre cualquier otra práctica del proyecto. `CLAUDE.md` contiene la
  guía operativa y no puede contradecirla.
- Enmiendas: se hacen con `/speckit-constitution`, quedan registradas en un commit propio y se
  anotan en `prompts.md` cuando las motiva un prompt o una corrección humana.
- Versionado semántico: MAJOR para eliminar o redefinir un principio; MINOR para añadir un
  principio o sección, o ampliar materialmente una regla; PATCH para aclaraciones de redacción.
- Cumplimiento: la sección "Constitution Check" de cada `plan.md` verifica los cinco principios
  antes de la fase de diseño y otra vez después; `/speckit-analyze` trata cualquier conflicto con
  esta constitución como crítico. Una violación solo se acepta si queda justificada en
  "Complexity Tracking".

**Version**: 1.1.1 | **Ratified**: 2026-12-08 | **Last Amended**: 2026-12-08
