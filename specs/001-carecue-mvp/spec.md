# Feature Specification: CareCue MVP — guía HIPAA y de procesos dentro de HubSpot

**Feature Branch**: `001-carecue-mvp`

**Created**: 2026-12-08

**Status**: Draft

**Input**: User description: "Soy consultora de HubSpot y trabajo con organizaciones de salud que
tienen que cumplir HIPAA. Quiero una herramienta dentro de HubSpot que: (1) muestre con un icono y
una advertencia los campos no protegidos o mal marcados como no sensibles, y avise cuando alguien
escribe información de salud donde no debe; (2) permita dejar notas de proceso según la pantalla y
bloquear campos hasta completar ciertas acciones; (3) tenga una librería de playbooks para guardar
workflows y replicarlos en otras cuentas; (4) haga auditorías leyendo solo los nombres de las
propiedades y muestre los riesgos de cumplimiento; (5) tenga un lugar en la app que liste las
violaciones de cumplimiento con su nivel y le dé una calificación a la cuenta. Restricciones: MVP de curso, repositorio público,
datos sintéticos, la información de salud no sale del navegador ni se guarda en el servidor; la
aplicación estará en inglés."

## User Scenarios & Testing *(mandatory)*

### Actores

- **Consultora (administradora de CareCue)**: configura CareCue para una o varias cuentas de
  HubSpot de organizaciones de salud; define reglas, notas, bloqueos y playbooks; ejecuta auditorías.
- **Usuario de HubSpot de la organización de salud**: personal (recepción, ventas, atención) que
  trabaja en los registros de HubSpot con la extensión de CareCue instalada.

### User Story 1 - Avisos sobre campos sensibles mientras se trabaja (Priority: P1)

Un usuario abre un registro de HubSpot (por ejemplo, un contacto). CareCue marca con un icono los
campos que la consultora clasificó como de riesgo: campos que no están protegidos, o que están
marcados como no sensibles pero deberían serlo. Al pasar el cursor, el usuario ve una advertencia
breve en inglés. Si escribe en un campo no protegido un texto que parece información de salud
(diagnóstico, medicamento, número de historia clínica, fecha de nacimiento con contexto clínico,
etc.), CareCue le avisa en el momento, antes de guardar, y le indica dónde debería registrarla.

**Why this priority**: es el problema más grave para la organización (exposición de información de
salud en campos no protegidos) y es el núcleo del valor de CareCue.

**Independent Test**: con una cuenta de HubSpot de prueba, datos sintéticos y reglas configuradas,
abrir un contacto, comprobar los iconos y escribir un texto sintético con un diagnóstico en un campo
no protegido; el aviso aparece y ninguna petición al servidor contiene el texto escrito.

**Acceptance Scenarios**:

1. **Given** un campo clasificado como "no protegido" para la cuenta, **When** el usuario abre un
   registro que lo muestra, **Then** el campo aparece con un icono de riesgo y una advertencia
   visible al pasar el cursor.
2. **Given** un campo no protegido, **When** el usuario escribe un texto que coincide con un patrón
   de información de salud, **Then** CareCue muestra un aviso en línea antes de que el usuario guarde,
   con la acción recomendada.
3. **Given** un campo marcado como protegido, **When** el usuario escribe información de salud,
   **Then** CareCue no muestra aviso de información de salud en ese campo.
4. **Given** cualquier texto escrito por el usuario, **When** CareCue lo analiza, **Then** el texto
   nunca se envía fuera del navegador ni se guarda.
5. **Given** un aviso mostrado, **When** el usuario lo descarta, **Then** puede continuar trabajando;
   CareCue no impide guardar (el aviso es orientativo).

---

### User Story 2 - Auditoría de propiedades con riesgos de cumplimiento (Priority: P2)

La consultora conecta una cuenta de HubSpot y lanza una auditoría. CareCue lee solo la definición de
las propiedades (nombre interno, etiqueta, tipo, grupo, objeto y si está marcada como sensible), sin
leer valores de registros, y genera un informe con los riesgos de cumplimiento: por ejemplo, una
propiedad llamada "diagnosis" o "medications" marcada como no sensible, o campos de texto libre con
nombres que invitan a registrar información de salud. Cada riesgo tiene un nivel (alto, medio, bajo),
una explicación y una recomendación. Desde el informe, la consultora puede convertir un hallazgo en
una regla de aviso de la historia 1.

**Why this priority**: da un diagnóstico rápido de la cuenta sin tocar datos de pacientes y alimenta
la configuración de los avisos; es la funcionalidad más vendible para una consultora.

**Independent Test**: conectar una cuenta de prueba con propiedades sintéticas preparadas (algunas
de riesgo y otras no), lanzar la auditoría y comprobar que el informe clasifica cada propiedad
según lo esperado y que ninguna petición lee valores de registros.

**Acceptance Scenarios**:

1. **Given** una cuenta conectada, **When** la consultora lanza una auditoría, **Then** obtiene un
   informe con todas las propiedades analizadas de los objetos incluidos y los riesgos detectados,
   ordenados por nivel.
2. **Given** una propiedad cuyo nombre o etiqueta indica información de salud y que no está marcada
   como sensible, **When** se audita, **Then** aparece como riesgo alto con su recomendación.
3. **Given** un informe de auditoría, **When** la consultora convierte un hallazgo en regla, **Then**
   la propiedad queda clasificada para mostrar el icono y el aviso de la historia 1.
4. **Given** varias auditorías de la misma cuenta, **When** la consultora consulta el historial,
   **Then** ve la fecha y el resumen de cada una y puede comparar el número de riesgos.

---

### User Story 3 - Panel de violaciones de cumplimiento con calificación (Priority: P3)

La consultora abre en el panel de administración la vista de cumplimiento de una cuenta. Ve una
lista de las violaciones de cumplimiento abiertas, cada una con su nivel (alto, medio o bajo), su
origen, la propiedad afectada, la fecha en que se detectó y la recomendación. Arriba ve la
calificación de la cuenta (una letra de A a F y una puntuación de 0 a 100) y cómo ha cambiado desde
la auditoría anterior. Las violaciones salen de dos fuentes, siempre sin datos de pacientes: los
hallazgos de la auditoría (historia 2) y los avisos de información de salud que el personal ignoró
antes de guardar (historia 1), contados por propiedad. La consultora puede marcar una violación como
riesgo aceptado, con una justificación; las violaciones se cierran solas cuando una nueva auditoría
ya no las detecta.

**Why this priority**: convierte los hallazgos en un estado de cumplimiento fácil de entender y de
presentar al cliente, y permite seguir la mejora en el tiempo; depende de las historias 1 y 2.

**Independent Test**: con una cuenta de prueba auditada y eventos de aviso sintéticos, abrir la vista
de cumplimiento y comprobar que la lista, los niveles y la calificación coinciden con lo esperado
según las reglas de cálculo.

**Acceptance Scenarios**:

1. **Given** una cuenta auditada, **When** la consultora abre la vista de cumplimiento, **Then** ve
   las violaciones abiertas ordenadas por nivel y puede filtrarlas por nivel, origen y objeto.
2. **Given** las violaciones abiertas de una cuenta, **When** se calcula la calificación, **Then** la
   puntuación y la letra siguen las reglas definidas y se muestran con la fecha del cálculo.
3. **Given** una violación abierta, **When** la consultora la marca como riesgo aceptado con una
   justificación, **Then** deja de restar en la calificación pero sigue visible en la lista con ese
   estado.
4. **Given** una nueva auditoría que ya no detecta una violación, **When** termina, **Then** la
   violación pasa a resuelta y la calificación se recalcula.
5. **Given** un aviso de información de salud que un usuario ignoró y guardó, **When** la consultora
   revisa la lista, **Then** ve una violación para esa propiedad con el número de veces y el periodo,
   sin el texto escrito, sin el valor y sin identificar al usuario.

---

### User Story 4 - Notas de proceso según la pantalla y bloqueo de campos (Priority: P4)

La consultora define notas de proceso asociadas a una pantalla o contexto de HubSpot (por ejemplo,
la vista de un negocio en una etapa concreta del pipeline). Cuando un usuario llega a esa pantalla,
ve la nota con las instrucciones del paso. La consultora también puede bloquear un campo hasta que se
cumpla una condición (por ejemplo, que otro campo requerido tenga valor); mientras no se cumple, el
campo aparece bloqueado con un mensaje que explica qué falta.

**Why this priority**: ataca el problema de adopción, pero no evita exposición de información de
salud ni mide el cumplimiento; por eso va después de las historias 1 a 3.

**Independent Test**: configurar una nota y un bloqueo para una pantalla de una cuenta de prueba,
abrirla como usuario y comprobar que la nota aparece y que el campo se desbloquea al cumplir la
condición.

**Acceptance Scenarios**:

1. **Given** una nota asociada a un contexto, **When** el usuario abre una pantalla de ese contexto,
   **Then** ve la nota y puede contraerla.
2. **Given** un campo bloqueado con una condición no cumplida, **When** el usuario intenta editarlo,
   **Then** el campo no se puede editar desde la interfaz y ve qué acción le falta.
3. **Given** el mismo campo, **When** se cumple la condición, **Then** el campo se desbloquea sin
   recargar la página.
4. **Given** la consultora edita o desactiva una nota o un bloqueo, **When** el usuario vuelve a la
   pantalla, **Then** ve la versión actualizada.

---

### User Story 5 - Librería de playbooks reutilizables (Priority: P5)

La consultora guarda en una librería playbooks: la descripción de un workflow de HubSpot (objetivo,
disparador, pasos y propiedades que usa) con etiquetas y notas de cumplimiento. Puede buscarlos,
verlos y preparar su réplica en otra cuenta conectada: el playbook es una guía documentada que la
consultora aplica a mano, y CareCue le muestra qué propiedades faltan en la cuenta destino. Crear o
duplicar el workflow automáticamente en HubSpot es una funcionalidad futura, fuera del MVP.

**Why this priority**: aporta eficiencia a la consultora pero no resuelve los riesgos de cumplimiento
ni de adopción del personal; es la primera candidata a recortar si falta tiempo.

**Independent Test**: guardar un playbook sintético, buscarlo por etiqueta y replicarlo en una segunda
cuenta de prueba: CareCue muestra la guía y las propiedades que faltan, sin crear nada en
HubSpot.

**Acceptance Scenarios**:

1. **Given** la librería, **When** la consultora guarda un playbook con nombre, objetivo, pasos y
   etiquetas, **Then** aparece en la librería y se puede buscar por nombre o etiqueta.
2. **Given** un playbook, **When** la consultora lo replica en otra cuenta conectada, **Then**
   CareCue comprueba si existen en esa cuenta las propiedades que el playbook usa y muestra las que
   faltan antes de continuar.
3. **Given** un playbook guardado, **When** se revisa su contenido, **Then** no contiene datos de
   registros ni información de salud, solo la definición del proceso.

---

### Edge Cases

- La consultora no ha configurado reglas para una cuenta: la extensión no muestra iconos y lo indica
  de forma discreta en su menú.
- HubSpot cambia la estructura de una pantalla y CareCue no encuentra un campo: el aviso o bloqueo de
  ese campo no se muestra y el resto sigue funcionando; no se rompe la página de HubSpot.
- El usuario pega un texto largo en un campo: el análisis no bloquea la escritura ni ralentiza la
  página.
- Falsos positivos (un texto que parece información de salud y no lo es): el usuario puede descartar
  el aviso; el aviso nunca impide guardar.
- La conexión con la cuenta de HubSpot caduca o se revoca: la auditoría y la replicación muestran un
  error claro y piden volver a conectar.
- La extensión no puede contactar con el servidor: sigue usando la última configuración guardada en
  el navegador y lo indica.
- Una cuenta tiene miles de propiedades: la auditoría termina y el informe se puede filtrar por
  objeto y nivel de riesgo.
- Una cuenta conectada que aún no se ha auditado: la vista de cumplimiento no muestra calificación y
  ofrece lanzar la primera auditoría.
- Todas las violaciones están resueltas o aceptadas: la calificación es 100 (A) y la vista lo indica.
- Una condición de bloqueo hace referencia a una propiedad que ya no existe: el bloqueo se desactiva
  y se señala a la consultora en el panel.

## Requirements *(mandatory)*

### Functional Requirements

**Privacidad y datos (transversal)**

- **FR-001**: El texto que escriben los usuarios y los valores de los registros de HubSpot MUST
  analizarse solo en el navegador; MUST NOT enviarse a ningún servidor ni guardarse.
- **FR-002**: Lo que CareCue guarda MUST limitarse a configuración (reglas, notas, bloqueos,
  playbooks), metadatos de propiedades y resultados de auditoría.
- **FR-003**: Toda la interfaz del producto (extensión y panel de administración) MUST estar en
  inglés.
- **FR-004**: El producto MUST indicar que ofrece orientación y no certifica el cumplimiento de
  HIPAA.

**Conexión de cuentas y acceso**

- **FR-005**: La consultora MUST poder conectar una o varias cuentas de HubSpot al panel de
  administración y desconectarlas.
- **FR-006**: El panel de administración MUST requerir inicio de sesión.
- **FR-007**: La extensión MUST obtener la configuración de la cuenta de HubSpot en la que el usuario
  está trabajando y aplicar solo esa.

**Avisos sobre campos sensibles (US1)**

- **FR-008**: La consultora MUST poder clasificar cada propiedad de una cuenta como protegida, no
  protegida o mal clasificada (marcada como no sensible pero que debería serlo).
- **FR-009**: La extensión MUST mostrar un icono y una advertencia en los campos clasificados como no
  protegidos o mal clasificados en las vistas de registro de contactos, empresas, negocios y tickets.
- **FR-010**: La extensión MUST detectar, mientras el usuario escribe en un campo no protegido,
  textos que coinciden con patrones de información de salud (al menos: diagnósticos y condiciones,
  medicamentos, números de historia clínica o de seguro médico, fechas de nacimiento junto a contexto
  clínico) y mostrar un aviso en línea antes de guardar.
- **FR-011**: Los avisos MUST ser orientativos: el usuario puede descartarlos y seguir trabajando.
- **FR-012**: La extensión MUST poder registrar en el servidor solo eventos anónimos de uso (por
  ejemplo, "aviso mostrado en la propiedad X"), sin texto escrito ni valores.

**Auditoría de propiedades (US2)**

- **FR-013**: La consultora MUST poder lanzar una auditoría de una cuenta conectada que lea solo la
  definición de las propiedades (nombre interno, etiqueta, tipo, grupo, objeto y marca de sensible).
- **FR-014**: La auditoría MUST clasificar cada riesgo como alto, medio o bajo, con una explicación y
  una recomendación en inglés.
- **FR-015**: La auditoría MUST detectar como mínimo: propiedades cuyo nombre o etiqueta indica
  información de salud y no están marcadas como sensibles; campos de texto libre con nombres que
  invitan a registrar información de salud; y propiedades marcadas como sensibles que la consultora
  no ha clasificado.
- **FR-016**: La consultora MUST poder convertir un hallazgo en una clasificación de la US1 con una
  sola acción.
- **FR-017**: CareCue MUST guardar el historial de auditorías por cuenta (fecha, resumen y hallazgos)
  y permitir exportar un informe.

**Violaciones y calificación (US3)**

- **FR-026**: El panel de administración MUST tener, por cada cuenta conectada, una vista de
  cumplimiento que liste las violaciones con nivel (alto, medio, bajo), origen (auditoría o aviso
  ignorado), propiedad, fecha de detección, estado y recomendación.
- **FR-027**: Cada hallazgo de auditoría MUST generar una violación abierta con el mismo nivel; si
  una auditoría posterior ya no lo detecta, la violación MUST pasar a resuelta.
- **FR-028**: La extensión MUST registrar como evento anónimo cuando un usuario guarda un campo
  después de ignorar un aviso de información de salud (solo propiedad, cuenta y fecha), y CareCue
  MUST agrupar esos eventos en una violación por propiedad con el número de veces en los últimos
  30 días.
- **FR-029**: La consultora MUST poder marcar una violación como riesgo aceptado con una
  justificación obligatoria, y reabrirla.
- **FR-030**: CareCue MUST calcular una calificación por cuenta: una puntuación de 0 a 100 que parte
  de 100 y resta por cada violación abierta (alta 15, media 5, baja 1, con mínimo 0), y una letra
  (A: 90–100, B: 80–89, C: 70–79, D: 60–69, F: menos de 60). Los riesgos aceptados y las violaciones
  resueltas no restan.
- **FR-031**: La calificación MUST recalcularse al terminar cada auditoría y cada vez que cambia el
  estado de una violación, y CareCue MUST guardar su historial para mostrar la tendencia.
- **FR-032**: La vista de cumplimiento MUST explicar cómo se calcula la calificación y recordar que
  es orientativa y no certifica el cumplimiento de HIPAA.

**Notas de proceso y bloqueos (US4)**

- **FR-018**: La consultora MUST poder crear, editar, activar y desactivar notas de proceso asociadas
  a un contexto: tipo de objeto y, opcionalmente, pipeline y etapa.
- **FR-019**: La extensión MUST mostrar la nota que corresponde al contexto de la pantalla actual.
- **FR-020**: La consultora MUST poder bloquear un campo hasta que se cumpla una condición sobre otras
  propiedades del mismo registro (tiene valor o tiene un valor concreto) o sobre la etapa del
  registro.
- **FR-021**: La extensión MUST evaluar las condiciones de bloqueo en el navegador y mostrar qué falta
  para desbloquear el campo.

**Librería de playbooks (US5)**

- **FR-022**: La consultora MUST poder crear, editar, etiquetar, buscar y eliminar playbooks.
- **FR-023**: Al replicar un playbook en otra cuenta, CareCue MUST comprobar qué propiedades del
  playbook faltan en la cuenta destino y mostrarlas.
- **FR-024**: Los playbooks MUST contener solo la definición del proceso, nunca datos de registros.
- **FR-025**: Replicar un playbook MUST NOT crear ni modificar workflows ni propiedades en HubSpot;
  el resultado es la guía del playbook y la lista de propiedades que faltan en la cuenta destino.

### Key Entities *(include if feature involves data)*

- **Consultora (usuario administrador)**: persona que inicia sesión en el panel; gestiona cuentas.
- **Cuenta conectada**: una cuenta de HubSpot vinculada a CareCue; tiene su configuración propia.
- **Propiedad (metadatos)**: definición de un campo de HubSpot en una cuenta: nombre interno,
  etiqueta, tipo, grupo, objeto y marca de sensible. Nunca incluye valores.
- **Clasificación de propiedad**: estado de riesgo que la consultora asigna a una propiedad
  (protegida, no protegida, mal clasificada) y el mensaje de advertencia.
- **Auditoría**: ejecución sobre una cuenta en una fecha, con su resumen.
- **Hallazgo**: riesgo detectado en una auditoría sobre una propiedad: nivel, explicación,
  recomendación y si se convirtió en clasificación.
- **Violación de cumplimiento**: riesgo abierto, resuelto o aceptado en una cuenta: nivel, origen
  (hallazgo de auditoría o avisos ignorados), propiedad, fechas, número de ocurrencias si aplica y
  justificación si se aceptó.
- **Calificación de cumplimiento**: puntuación y letra de una cuenta en un momento dado, con el
  número de violaciones abiertas por nivel.
- **Nota de proceso**: texto de instrucciones asociado a un contexto de pantalla.
- **Bloqueo de campo**: propiedad bloqueada, su condición de desbloqueo y el mensaje para el usuario.
- **Playbook**: definición reutilizable de un workflow (objetivo, disparador, pasos, propiedades que
  usa, etiquetas y notas de cumplimiento).
- **Evento de uso**: registro anónimo de que se mostró un aviso, una nota o un bloqueo, o de que se
  guardó un campo tras ignorar un aviso; sin texto escrito, sin valores y sin identificar al usuario.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El 100 % de las pruebas de privacidad confirman que ninguna comunicación con el
  servidor contiene texto escrito por usuarios ni valores de registros.
- **SC-002**: Con el conjunto de textos sintéticos de prueba, CareCue avisa en al menos el 90 % de
  los textos con información de salud y en menos del 10 % de los textos sin ella.
- **SC-003**: El aviso aparece en menos de 1 segundo desde que el usuario deja de escribir, sin
  retraso perceptible al teclear.
- **SC-004**: Una auditoría de una cuenta con hasta 2.000 propiedades termina en menos de 2 minutos.
- **SC-005**: En la cuenta de prueba preparada, la auditoría detecta el 100 % de las propiedades de
  riesgo sembradas.
- **SC-006**: Una consultora configura las reglas de una cuenta nueva (auditoría, conversión de
  hallazgos, una nota y un bloqueo) en menos de 15 minutos.
- **SC-007**: En la demo, un usuario nuevo completa un proceso guiado por notas y bloqueos sin ayuda
  externa en el primer intento.
- **SC-008**: La consultora identifica las tres violaciones más graves de una cuenta y su
  calificación en menos de 1 minuto desde que abre el panel.
- **SC-009**: Con un conjunto de violaciones sintéticas de prueba, la calificación coincide en el
  100 % de los casos con el cálculo esperado.

## Assumptions

- La consultora es la única que administra CareCue en el MVP; no hay roles adicionales en el panel.
- Los usuarios de la organización usan HubSpot en Chrome de escritorio con la extensión instalada;
  otros navegadores y la app móvil de HubSpot quedan fuera del alcance.
- La detección de información de salud se basa en patrones y listas de términos en inglés; no usa
  servicios externos de análisis de texto.
- Los bloqueos y avisos actúan sobre la interfaz de HubSpot en el navegador; no impiden cambios
  hechos por importaciones, integraciones o la API de HubSpot. Esto se comunica en la interfaz.
- Las vistas cubiertas en el MVP son las de registro de contactos, empresas, negocios y tickets.
- Todas las cuentas de HubSpot de la demo son cuentas de prueba con datos sintéticos.
- La vista de cumplimiento vive en el panel de administración de CareCue, no dentro de HubSpot.
- Las reglas de cálculo de la calificación (pesos y cortes de letra) son un punto de partida para el
  MVP y pueden ajustarse en la clarificación.
- Quedan fuera del alcance: creación o duplicación automática de workflows en HubSpot a partir de
  un playbook (funcionalidad futura), firma de acuerdos de asociado comercial (BAA), cifrado de datos dentro
  de HubSpot, informes de cumplimiento con valor legal y cuentas de usuario para el personal de la
  organización en el panel.
