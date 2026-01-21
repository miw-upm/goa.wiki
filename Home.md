# Tecnología Spring: Proyecto GOA - Full-stack
### Back-end con Tecnologías de Código Abierto (SPRING)
### [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
---

# Curso 2025-26. Enunciado de prácticas

## 🧾 `story: LOPD–RGPD` `2️⃣`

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


