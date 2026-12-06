# Estructura de directorios de SOPA

## Propósito

Este documento describe la organización del sistema de archivos del proyecto SOPA.

Su objetivo es establecer una estructura ordenada y modular que facilite el desarrollo, mantenimiento, documentación y construcción de la distribución.

## Estructura general

SOPA/
|----applications/
|----assets/
|----build/
|----documentation/
|----source/
|----README.md

## Descripción de los directorios

*applications/*

Contiene las aplicaciones y herramientas que se pretende incorporar a SOPA.

- `system/`: aplicaciones y herramientas del sistema.
- `desktop/`: aplicaciones gráficas y herramientas de escritorio.
- `utilities/`: utilidades generales.
- `development/`: herramientas destinadas al desarrollo y programación.

*assets/*

Almacena los recursos visuales y multimedia de la distribución.

- `wallpapers/`: fondos de pantalla.
- `icons/`: íconos del sistema y aplicaciones.
- `logos/`: logotipos e identidad visual.
- `sounds/`: sonidos y notificaciones.

*build/*

Contiene los archivos y recursos necesarios para construir la imagen (ISO) de instalación de SOPA.

- `packages/`: listas y configuraciones de paquetes.
- `scripts/`: scripts automatizados de construcción.
- `includes/`: archivos que se incorporarán al sistema durante la construcción.

*documentation/*

Almacena la documentación técnica y administrativa del proyecto.

- `architecture/`: arquitectura y organización del proyecto.
- `development/`: procedimientos y registros de desarrollo.
- `decisions/`: decisiones técnicas y sus justificaciones.
- `testing/`: pruebas, resultados y verificaciones.

*source/*

Contiene archivos fuente, configuraciones y definiciones de los componentes de SOPA.

- `kernel/`: recursos relacionados con el kernel de Linux utilizado por la distribución.
- `system/`: componentes y configuraciones.
- `desktop/`: configuraciones y personalizaciones del entorno de escritorio.
- `packages/`: definiciones y archivos fuente de paquetes personalizados.

## Criterios de organización

La estructura del proyecto sigue los siguientes criterios:

1. Separación de responsabilidades.
2. Organización modular de los componentes.
3. Facilidad de mantenimiento y ampliación.
4. Documentación de los cambios importantes.
5. Compatibilidad con herramientas de control de versiones.

## Consideraciones 

La estructura definida es inicial y podrá modificarse durante el desarrollo de SOPA.

Cualquier modificación significativa deberá mantener la coherencia organizativa y quedar documentada cuando corresponda.

---

*Proyecto:* SOPA
*Documento:* Estructura de directorios
*Versión:* 1.0
*Estado:* Inicial

