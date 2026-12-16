# Especificación general de SOPA

## 1. Información general

**Nombre:** SOPA.
**Significado:** Sistema Operativo Personalizado y Argentino.
**Tipo:** Distribución GNU/Linux.
**Distribución base:** Debian 13 (Trixie).
**Arquitectura:** AMD64.
**Entorno de escritorio:** GNOME.
**Estado:** En desarrollo.
**Versionado:** MAJOR.MINOR.PATCH.
**Significado:**
- _MAJOR:_ Cambios importantes que pueden introducir incompatibilidades o nuevas etapas del sistema.
- _MINOR:_ Incorporación de funcionalidades nuevas compatibles.
- _PATCH:_ Correcciones y mejoras sin incorporación de nuevas funcionalidades.

## 2. Objetivo del proyecto

SOPA está diseñada para ofrecer un S.O. de propósito general, personalizable, accesible y con una identidad visual propia.

El proyecto busca integrar herramientas existentes, personalizaciones del entorno de escritorio y apps desarrolladas específicamente para SOPA.

## 3. Principios de diseño

- Facilidad de uso.
- Personalización del entorno.
- Estabilidad y seguridad.
- Privacidad del usuario.
- Compatibilidad con HW.
- Documentación técnica.
- Desarrollo progresivo y modular.

## 4. Componentes principales

### 4.1. Sistema base

Debian 13 (Trixie), arquitectura AMD64 y kernel mantenido por Debian.

### 4.2. Entorno de escritorio

GNOME personalizado con una interfaz clara, acentos verdes y estética retro.

### 4.3. Aplicaciones

Apps del ecosistema GNU/Linux y herramientas propias de SOPA.

### 4.4. Administración del sistema

Gestión de usuarios, actualizaciones, energía, conectividad, seguridad y mantenimiento.

### 4.5. Instalación y recuperación

Instalador con opciones guiadas y avanzadas, junto con herramientas de recuperación y respaldo.

## 5. Estado de desarrollo

Las características descritas en este documento representan los objetivos y decisiones de diseño del proyecto. Su inclusión no implica que ya estén implementadas.

Cada componente deberá pasar por las siguientes etapas:
1. Diseño.
2. Implementación.
3. Pruebas.
4. Validación.

## 6. Conectividad y compatibilidad con el HW

- Administración de redes mediante NetworkManager.
- Compatibilidad con conexiones Wi-Fi y Ethernet.
- Bluetooth disponible, con activación manual.
- Compatibilidad amplia con firmware, incluyendo firmware no libre cuando sea necesario. 
- Soporte para periféricos: impresoras, dispositivos USB, audio y cámaras.
- Administración de dispositivos mediante los servicios correspondientes de Debian.

## 7. Seguridad y privacidad

- Sin telemetría de SOPA.
- Firewall habilitado por defecto.
- Bloqueo automático de pantalla tras 15 minutos de inactividad.
- Autenticación obligatoria para todas las operaciones de administrador.
- Administración mediante `sudo`.
- Inicio de sesión directo como root deshabilitado.
- Permisos tradicionales de Linux y controles adicionales cuando sean compatibles.
- Panel de privacidad personalizable.

## 8. Actualizaciones y mantenimiento

- Administrador de actualizaciones integrado.
- Integración de las actualizaciones de SOPA y GNOME Software.
- Comprobación diaria de actualizaciones disponibles.
- Instalación bajo decisión del usuario.
- Notificaciones prioritarias para actualizaciones de seguridad.
- Reinicio del sistema bajo control del usuario.
- Actualizaciones continuas dentro de la versión instalada.
- Nuevas versiones con frecuencia de publicación indeterminada.
- Versionado semántico `MAJOR.MINOR.PATCH`.
- Correcciones y mejoras dentro de la versión instalada.
- Pruebas de estabilidad antes de cada publicación.
- Documentación de cambios entre versiones.
- Las actualizaciones de paquetes serán dentro de la versión instalada.
- Las nuevas versiones de SOPA serán lanzamientos independientes.

## 9. Cuentas de usuario

- Compatibilidad con cuentas de administrador y estándar.
- Creación de usuarios mediante contraseña (durante y posterior a la instalación).
- Cambio de contraseña.
- Personalización de imagen de perfil.
- Bloqueo y cierre de sesión.
- Configuración independiente para cada usuario.
- Acceso administrativo mediante `sudo`.

## 10. Administración de energía

- Perfiles de energía: ahorro, equilibrado y rendimiento.
- Perfil equilibrado como configuración predeterminada.
- Selección manual de perfiles y recomendaciones automáticas.
- Suspensión al cerrar la tapa de PCs portátiles.
- Suspensión ante batería críticamente baja.
- Menú de energía completo.
- Confirmación para todas las operaciones de energía.
- Suspensión mediante el botón físico de encendido.

## 11. Instalación y almacenamiento

- Instalador con modalidad guiada y avanzada.
- Particionado automático y manual.
- Instalación directa desde el medio USB, sin iniciar sesión Live.
- Sistema de archivos EXT4 predeterminado.
- Compatibilidad opcional con Btrfs.
- Administración automática del espacio de intercambio (Swap).
- Configuración flexible por particiones.

## 12. Recuperación y respaldos

- Sistema de recuperación integrado.
- Compatibilidad con instantáneas (snapshots).
- Herramientas de recuperación externas mediante medios de arranque.
- App propia de SOPA para realizar respaldos.
- Compatibilidad con herramientas externas de respaldo y recuperación.

## 13. Multimedia y sonido

- Servidor de audio de PipeWire.
- Compatibilidad con apps PulseAudio mediante PipeWire.
- Selección automática de dispositivos de audio.
- Posibilidad de seleccionar manualmente los dispositivos.
- Compatibilidad amplia con códec multimedia.
- Integración con dispositivos de audio y multimedia.

## 14. Accesibilidad

- Configuración de accesibilidad personalizada.
- Ampliación del tamaño del texto.
- Escalado de la interfaz.
- Modo de alto contraste.
- Teclado en pantalla.
- Navegación mediante teclado.
- Lector de pantalla.
- Posibilidad de reducir/desactivar las animaciones.
- Escalado automático según resolución, densidad de píxeles y capacidades del monitor.

## 15. Aplicaciones propias de SOPA

- *SOPA Monitor:* supervisión detallada del HW y los recursos del sistema.
- *InfOPA (Información completa del HW y SW de SOPA):* consulta de información completa del HW y SW.
- *SOPA Mantenimiento:* herramientas guiadas para el mantenimiento del sistema.
- Autorización del usuario antes de ejecutar operaciones administrativas.
- Interfaces integradas con la identidad visual SOPA.
