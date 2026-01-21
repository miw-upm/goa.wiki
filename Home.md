# Tecnología Spring: Proyecto GOA - Full-stack
### Back-end con Tecnologías de Código Abierto (SPRING)
### [Máster en Ingeniería Web por la U.P.M.](http://miw.etsisi.upm.es)
---

# Curso 2025-26. Enunciado de prácticas

## `story: GOA`
> **Autor: Jesús Bernal**  
> **GitHub: [@miw-upm](https://github.com/miw-upm)**   
> **User on commit: `jbernal`**

- [X] Crear las arquitecturas de los proyectos & Core.

## `story: LOPD-RGPD` `2️⃣`
> **Autor: ???**  
> **GitHub: ???**   
> **User on commit: `???`**

* Mejora de `edit-profile` con el `accessLink`
* LOPD
El sistema deberá incorporar un módulo de cumplimiento RGPD/LOPD que permita registrar y evidenciar el consentimiento del cliente para el tratamiento de datos, así como gestionar solicitudes de acceso, rectificación, cancelación/supresión y oposición (ARCO), incluyendo el registro de fecha, motivo y estado de cada solicitud.
  * Plantilla de cláusulas informativas y consentimientos.
  * Registro de “base legal” del tratamiento por tipo de dato.
  * Exportación de datos del cliente (derecho de portabilidad).

```kotlin
class Lopd {
  id: UUID
  signatureDate: LocalDateTime
  offers: Boolean
  accessLink: AccessLink
}
```