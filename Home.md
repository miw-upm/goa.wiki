# Tecnología Spring: Proyecto GOA - Full-stack
### Back-end con Tecnologías de Código Abierto (SPRING)
### [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
---

# Curso 2025-26. Enunciado de prácticas

## 🧾 `story & TFM: LOPD–RGPD` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio: ⚙️ `goa-user`**  

### Objetivo
Incorporar un **módulo de cumplimiento RGPD/LOPD** que permita **registrar y evidenciar el consentimiento del cliente** para el tratamiento de datos personales.

### Alcance
- Mejora de `edit-profile` mediante **`accessLink`**
- Gestión del consentimiento LOPD/RGPD
- Gestión de solicitudes **ARCO**:
  - acceso
  - rectificación
  - cancelación / supresión
  - oposición
- Registro de fecha, motivo y estado de cada solicitud
- Plantillas de cláusulas informativas y consentimientos
- Registro de la **base legal** del tratamiento por tipo de dato
- Exportación de datos del cliente (**derecho de portabilidad**)


### Modelo

```kotlin
class Lopd {
  id: UUID
  signatureDate: LocalDateTime
  offers: Boolean
  accessLink: AccessLink
}
```

## 🧾 `story: Engagement Acceptance` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio: ⚙️ goa-engagement**  

### Objetivo
Gestionar la **aceptación de la hoja de encargo** por parte del usuario mediante un **enlace seguro (`accessLink`)**, dejando evidencia de la aceptación y su fecha de firma.

### Alcance
- Acceso del usuario mediante **link con token**
- Validación del **usuario**, **token** y **hoja de encargo**
- Registro de la **fecha de aceptación**
- Asociación de la aceptación al usuario correspondiente
- Proceso sin necesidad de autenticación previa

### Endpoint de aceptación

```text
/customer/accept-engagement/{mobile}/{token}/{id}
```

### Modelo
```kotlin
class EngagementAcceptance {
  signatureDate: LocalDateTime
  user: UserDto
  accessLink: AccessLinkDto
}
```
## 🧾 `story: Income Management` `1️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio: ⚙️ `goa-billing`**  

### Objetivo
Gestionar los **ingresos asociados a una hoja de encargo**, permitiendo su registro y trazabilidad dentro del sistema de facturación.

### Alcance
- Registro de ingresos
- Asociación del ingreso a un **engagement**
- Consulta y seguimiento de ingresos por fecha y encargo

### Modelo
```kotlin
class Income {
  id: UUID
  date: LocalDateTime
  amount: BigDecimal
  engagement: EngagementDto
}
```

## 🧾 `story: Expense Management` `1️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio: ⚙️ `goa-billing`**  

### Objetivo
Gestionar los **gastos asociados a una hoja de encargo**, permitiendo su registro y control dentro del sistema de facturación.

### Alcance
- Registro de gastos
- Cálculo y desglose de **base imponible** e **IVA**
- Asociación del gasto a un **engagement**
- Consulta y seguimiento de gastos por fecha y encargo

### Modelo
```kotlin
class Expense {
  id: UUID
  date: LocalDateTime
  baseAmount: BigDecimal
  vat: BigDecimal
  description: String
  category: Category
  engagement: EngagementDto
}
```
## 🧾 `story: Invoice Management` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-billing`

### Objetivo
Gestionar las **facturas asociadas a una hoja de encargo**, permitiendo su creación, identificación y control dentro del sistema de facturación.

### Alcance
- Creación y registro de facturas
- Identificación mediante **referencia**
- Cálculo y desglose de **base imponible** e **IVA**
- Asociación de la factura a un **engagement**
- Consulta y seguimiento de facturas

### Modelo
```kotlin
class Invoice {
  id: UUID
  reference: String
  date: LocalDateTime
  baseAmount: BigDecimal
  vat: BigDecimal
  engagement: EngagementDto
}
```
## 🧾 `story: Technical Support` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-support`

### Objetivo
Permitir registrar **incidencias técnicas (bugs)** o **pequeñas mejoras** de la aplicación y **publicar automáticamente un issue en GitHub** para su seguimiento.

### Alcance
- Registro de bugs y mejoras técnicas
- Clasificación por tipo (bug / improvement)
- Inclusión de descripción y contexto técnico
- Creación automática de un **GitHub Issue**
- Vinculación entre la app y el issue creado

### Modelo
```kotlin
class TechnicalSupport {
  id: UUID
  type: SupportType
  description: String
  githubIssueUrl: String
  createdAt: LocalDateTime
}
```
## 🧾 `story: Document Management` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-documents`

### Objetivo
Gestionar **documentos asociados a un engagement**, almacenándolos en **AWS S3** y manteniendo su **metadata**, trazabilidad y acceso controlado desde la aplicación.

### Alcance
- Subida de documentos vinculados a un **engagement**
- Almacenamiento del fichero en **S3** y persistencia de **metadata** en la aplicación
- Descarga/visualización mediante **URL firmada (pre-signed URL)**
- Listado de documentos por engagement
- Eliminación lógica o física (según política) y auditoría básica (fecha/usuario)

### Modelo
```kotlin
class Document {
  id: UUID
  engagement: EngagementDto
  filename: String
  contentType: String
  size: Long
  s3Bucket: String
  s3Key: String
  uploadedAt: LocalDateTime
  uploadedBy: UserDto
}
```
## 🧾 `story: Bootstrap Microservice (Documents)` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-documents`

### Objetivo
Crear el **código base** del microservicio `goa-documents` con un **cuerpo mínimo productivo**, incluyendo configuración, seguridad y observabilidad, listo para integrar funcionalidades (p.ej. gestión de documentos en S3).

### Alcance
- Estructura estándar del microservicio (paquetes, configuración, perfiles)
- **OAuth2 Resource Server** (validación JWT) y autorización por roles/scopes
- Configuración de cliente HTTP (Feign/WebClient) para llamadas internas
- Persistencia mínima (entidad de ejemplo + migraciones)
- Healthchecks y endpoints de observabilidad (actuator)
- Logging trazable (correlation-id) y manejo de errores (problem details)
- CI básico (build + tests) y configuración por entorno

### Entregables
- Repositorio inicial con `README` y guía de ejecución local
- `Dockerfile` + configuración para despliegue
- Configuración de variables/secrets (placeholders)

### Modelo (placeholder)
```kotlin
class ServiceInfo {
  name: String
  version: String
  status: String
}
```
## 🧾 `story: Engagement Timeline` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-engagement`

### Objetivo
Permitir que el cliente visualice la **evolución del engagement** mediante una **timeline** con una presentación “chula” en **Angular**, accesible también **sin login** mediante un **`accessLink`**.

### Alcance
- Registro y consulta de eventos del engagement (hitos/cambios de estado/comentarios)
- Generación de **`accessLink`** (token) para acceso público controlado
- Visualización en Angular con componente timeline (ordenado por fecha, estados y detalles)
- Acceso mediante link sin autenticación, con validación de token y caducidad
- Listado/filtrado básico de eventos (por tipo/estado)

### Endpoint (visualización pública)
```text
/customer/engagement-timeline/{mobile}/{token}/{engagementId}
```
```kotlin
class EngagementTimeline {
  engagement: EngagementDto
  accessLink: AccessLinkDto
  events: List<TimelineEventDto>
}

class TimelineEventDto {
  id: UUID
  date: LocalDateTime
  type: String
  title: String
  description: String
  status: String
}
```

## 🧾 `story: Procedural Deadline Alerts` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-engagement`

### Objetivo
Permitir configurar **alertas de plazos procesales** asociadas a un engagement, notificando automáticamente en momentos relativos al vencimiento (por defecto: **3 días antes**, **1 día antes** y **2 horas antes**), con posibilidad de personalización.

### Alcance
- Alta/edición/borrado de plazos (deadline) por engagement
- Configuración de avisos relativos (p.ej. -3d, -1d, -2h), editable por el usuario
- Programación de notificaciones y control de reintentos/duplicados
- Notificación por canal configurable (email / push / sms) según disponibilidad del sistema
- Estado de alertas (pendiente, enviada, cancelada) y auditoría básica

### Modelo
```kotlin
class ProceduralDeadline {
  id: UUID
  engagement: EngagementDto
  title: String
  dueAt: LocalDateTime
  reminders: List<ReminderOffset>
}

class ReminderOffset {
  id: UUID
  offset: Duration   // e.g. PT72H, PT24H, PT2H
  channel: String    // email | sms | push
}
```
## 🧾 `story: Email & SMS Delivery Management` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-notifications`

### Objetivo
Gestionar el **envío de emails y SMS** desde la plataforma, centralizando plantillas, colas, reintentos y trazabilidad para soportar comunicaciones (p.ej. accessLinks, alertas de plazos, avisos de billing).

### Alcance
- Envío de **email** y **SMS** mediante proveedores configurables
- Plantillas parametrizables (idioma, variables, asunto, cuerpo)
- Cola de envío y **reintentos** con backoff
- Registro de estado (pendiente, enviado, fallido) y motivo de error
- Soporte de adjuntos (email) y enlaces (SMS)
- Integración con eventos del dominio (alertas, timeline, engagement acceptance, etc.)

### Modelo
```kotlin
class Notification {
  id: UUID
  channel: String        // email | sms
  to: String
  templateKey: String
  variables: Map<String, String>
  status: String         // pending | sent | failed
  providerMessageId: String?
  error: String?
  createdAt: LocalDateTime
  sentAt: LocalDateTime?
}
```
## 🎓🧠 `story & TFM: AI Chatbot Assistant` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`  
> **Microservicio:** ⚙️ `goa-ai`

### Objetivo
Desarrollar un **chatbot** apoyado en una **IA instalada (on-prem / self-hosted)** capaz de **responder mensajes de forma automática**, integrándose con la aplicación para asistir al cliente y/o al equipo interno.

### Alcance
- Recepción y envío de mensajes (canal web y/o integración con el sistema existente)
- Orquestación de conversaciones (contexto, historial, estado)
- Integración con IA self-hosted (API interna) y configuración de modelos/prompts
- Moderación básica y políticas de seguridad (PII, contenidos sensibles)
- Modo humano / escalado a agente (handoff)
- Registro de métricas (latencia, tasa de resolución, feedback)

### Modelo
```kotlin
class ChatbotMessage {
  id: UUID
  conversationId: UUID
  from: String          // customer | agent | bot
  content: String
  createdAt: LocalDateTime
}

class ChatbotConversation {
  id: UUID
  engagement: EngagementDto?
  status: String        // open | handed_off | closed
}
```
