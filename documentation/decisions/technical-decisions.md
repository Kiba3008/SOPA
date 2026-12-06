# Decisiones técnicas de SOPA

## Registro de decisiones

### DT-001 - Distribución base

**Decisión:** Debian 13 (trixie).

**Justificación:**

Se seleccionó Debian como distribución base debido a su estructura, documentación y herramientas, que permiten comprender y modificar el sistema de manera progresiva.
Además, ofrece una base estable sobre la cual desarrollar SOPA sin necesidad de construir todos sus componentes desde cero.

**Estado:** Aprobada.

---

### DT-002 - Entorno de escritorio

**Decisión:** GNOME.

**Justificación:**

Se seleccionó GNOME por ofrecer un entorno de escritotio integrado, moderno y personalizable.
Su arquitectura de extensiones y opciones de configuración permiten adaptar la experiencia de usuario a la identidad visual de SOPA.

**Estado:** Aprobada.

---

### DT-003 - Arquitectura del sistema

**Decisión:** AMD64 (x86_64).

**Justificación:**

Se seleccionó la arquitectura AMD64 (x86_64) para orientar SOPA hacia equipos compatibles con sistemas de 64 bits.
Esta eleccipon permite aprovechar las capacidades del HW moderno, disponer de un espacio de memoria mayor y simplificar el desarrollo inicial al mantener una única arquitectura objetivo.

**Estado:** Aprobada.

---

### DT-004 - Kernel

**Decisión:** Utilizar el kernel proporcionado por Debian.

**Justificación:**

Se decidió emplear el kernel oficial proporcionado por Debian debido a que el desarrollo de un kernel propio requiere conocimientos avanzados de arquitectura de computadoras, gestión de memoria, controladores y SS.OO.
Esta elección permite aprovechar un kernel mantenido y probado, concentrando los esfuerzos de desarrollo en la personalización e integración de los componentes en SOPA.

**Estado:** Aprobada.

---


### DT-005 - Herraminentas de construcción

**Decisión:** Debian Live-Build.

**Justificación:**

Se seleccionó Debian Live-Build por su integración con el ecosistema DEbian y por ofrecer herramientas para automatizar y personalizar la construcción de imágenes ISO.
Permite definir los paquetes, configuraciones y componentes que formarán parte de SOPA, facilitando la reprodución y el mantenimiento del proceso de construción.

**Estado:** Aprobada.

---
