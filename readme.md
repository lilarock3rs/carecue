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

CareCue es una extensión de Chrome con panel de administración que añade guía de HIPAA y de procesos dentro de HubSpot para organizaciones de salud. Avisa cuando alguien escribe información de salud en campos no protegidos, audita las propiedades de la cuenta para detectar riesgos de cumplimiento, lista las violaciones con su nivel y le da una calificación a la cuenta, guía al personal con notas y bloqueos según la pantalla y guarda playbooks reutilizables. La información de salud nunca sale del navegador. La interfaz del producto está en inglés.

### **0.4. URL del proyecto:**

> Puede ser pública o privada, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/).

### 0.5. URL o archivo comprimido del repositorio

https://github.com/lilarock3rs/carecue (público)

> Puedes tenerlo alojado en público o en privado, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/). También puedes compartir por correo un archivo zip con el contenido


---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

Las organizaciones de salud que usan HubSpot tienen dos problemas: el personal registra información de salud en campos que no están protegidos (o en campos marcados por error como no sensibles), y muchas personas se pierden en HubSpot, lo que frena la adopción. CareCue es para la consultora de HubSpot que configura esas cuentas y para el personal que trabaja en ellas cada día. Aporta avisos en el momento en que se comete el error, un diagnóstico de riesgos de la cuenta sin tocar datos de pacientes e instrucciones de proceso en la pantalla donde se necesitan. CareCue orienta; no certifica el cumplimiento de HIPAA.

Fuente: [`specs/001-carecue-mvp/spec.md`](specs/001-carecue-mvp/spec.md).

### **1.2. Características y funcionalidades principales:**

> Enumera y describe las características y funcionalidades específicas que tiene el producto para satisfacer las necesidades identificadas.

1. **Avisos sobre campos sensibles (P1).** En las vistas de contactos, empresas, negocios y tickets, la extensión marca con un icono los campos no protegidos o mal clasificados y avisa, antes de guardar, si el texto escrito parece información de salud (diagnósticos, medicamentos, números de historia clínica o de seguro, fechas de nacimiento con contexto clínico). El análisis ocurre solo en el navegador y el aviso no impide guardar.
2. **Auditoría de propiedades (P2).** La consultora lanza una auditoría de una cuenta conectada. CareCue lee solo la definición de las propiedades (nombre, etiqueta, tipo, grupo, objeto y marca de sensible), nunca valores, y genera un informe con riesgos alto, medio y bajo, su explicación y su recomendación. Cada hallazgo se convierte en regla de aviso con una acción, y se guarda el historial de auditorías.
3. **Panel de violaciones y calificación (P3).** Por cada cuenta, una vista lista las violaciones de cumplimiento con su nivel (alto, medio, bajo), origen, propiedad, fecha y recomendación, y muestra una calificación de A a F con puntuación de 0 a 100 y su tendencia. Las violaciones salen de los hallazgos de auditoría y de los avisos de información de salud ignorados antes de guardar, contados por propiedad y sin el texto ni el usuario. La consultora puede aceptar un riesgo con justificación; las violaciones se resuelven solas cuando una nueva auditoría ya no las detecta.
4. **Notas de proceso y bloqueo de campos (P4).** La consultora asocia notas a un objeto, pipeline o etapa, y bloquea campos hasta que otros campos tengan valor o el registro llegue a una etapa. La extensión evalúa las condiciones en el navegador y explica qué falta.
5. **Librería de playbooks (P5).** La consultora guarda la definición de workflows (objetivo, disparador, pasos, propiedades, etiquetas y notas de cumplimiento), los busca y prepara su réplica en otra cuenta: CareCue muestra la guía y las propiedades que faltan. La duplicación automática de workflows queda como funcionalidad futura.

**Acceso.** Se inicia sesión en el sitio web de CareCue con el usuario de HubSpot. Se ven las cuentas a las que el usuario tiene acceso y que tienen instalada la app de CareCue; si no hay ninguna, el sitio explica que hay que instalar la app y da el enlace. Los super admins de cada cuenta administran CareCue e invitan al personal a usar la extensión. La extensión es contextual: al cambiar de cuenta de HubSpot, aplica la configuración de la nueva cuenta. Al instalar la app se ejecuta una primera auditoría automática.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.


### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.


### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

**Historia de Usuario 1: avisos sobre campos sensibles (P1)**

Como usuario de HubSpot de una organización de salud, quiero ver qué campos no son seguros y recibir un aviso cuando escribo información de salud en uno de ellos, para no exponer datos de pacientes por error.

Criterios de aceptación:
- Dado un campo clasificado como no protegido, cuando abro un registro que lo muestra, entonces veo un icono de riesgo y una advertencia al pasar el cursor.
- Dado un campo no protegido, cuando escribo un texto que parece información de salud, entonces veo un aviso en línea antes de guardar, con la acción recomendada.
- Dado cualquier texto que escribo, cuando CareCue lo analiza, entonces el texto nunca sale del navegador ni se guarda.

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

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

**Ticket 1**

**Ticket 2**

**Ticket 3**

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**

