# Tecnología Spring: Proyecto GOA - Full-stack
### Back-end con Tecnologías de Código Abierto (SPRING)
### [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
---

# Curso 2025-26. Enunciado de prácticas

## 🧾 `story: LOPD–RGPD` `2️⃣`

> **Autor:** ???  
> **GitHub:** ???  
> **User on commit:** `???`

---

### Objetivo
Incorporar un **módulo de cumplimiento RGPD/LOPD** que permita **registrar y evidenciar el consentimiento del cliente** para el tratamiento de datos personales.

---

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

---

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

---

### Objetivo
Gestionar la **aceptación de la hoja de encargo** por parte del usuario mediante un **enlace seguro (`accessLink`)**, dejando evidencia de la aceptación y su fecha de firma.

---

### Alcance
- Acceso del usuario mediante **link con token**
- Validación del **usuario**, **token** y **hoja de encargo**
- Registro de la **fecha de aceptación**
- Asociación de la aceptación al usuario correspondiente
- Proceso sin necesidad de autenticación previa

---

### Endpoint de aceptación

```text
/customer/accept-engagement/{mobile}/{token}/{id}
```

---

### Modelo

```kotlin
class EngagementAcceptance {
  signatureDate: LocalDateTime
  user: UserDto
  accessLink: AccessLinkDto
}
```


