7. Vistas de Arquitectura
7.1 Vista de Contexto
Actores principales:
Usuarios finales: Acceden desde la aplicación móvil/web para configurar reglas, visualizar datos y recibir notificaciones.
Operadores de monitoreo: Gestionan eventos en la central de control.
-Sensores IoT (gas, temperatura, humo, movimiento, etc.): Generan señales hacia el sistema.
-Plataformas externas (API/servicios en la nube): Usadas para almacenamiento, autenticación o notificaciones push.

Administradores del sistema: Encargados de la configuración global, mantenimiento y auditoría.

Interacciones clave:
-Los sensores IoT envían datos al sistema central de monitoreo.
-El sistema central procesa reglas y genera alertas/notificaciones hacia los usuarios finales.
-Los operadores de monitoreo consultan y gestionan eventos desde la central.
-Los administradores configuran reglas de negocio, usuarios y seguridad.

7.2 Vista Funcional
Módulos principales:
Módulo de Ingreso y Autenticación:

-Login de usuarios y operadores con roles diferenciados.
-Gestión de permisos y seguridad.

Módulo de Integración con Sensores:

-Recibe señales en tiempo real (gas, humo, temperatura, etc.).
-Normaliza y valida datos antes de enviarlos al sistema central.

Módulo de Procesamiento de Reglas:

-Evalúa condiciones (ejemplo: “si gas > límite → generar alerta”)

Módulo de Notificaciones y Alertas:

-Envía notificaciones push, correos o mensajes instantáneos.
-Garantiza entrega rápida (<2s).

Módulo de Monitoreo Central:

-Panel para operadores con eventos en tiempo real
-Permite gestionar incidencias y priorizar alarmas

Módulo de Administración y Auditoría:

-Configuración global (usuarios, reglas, dispositivos)
-Registro de operaciones, seguridad y trazabilidad

Flujo funcional simplificado:

Un sensor IoT envía datos al sistema.
-El módulo de integración recibe y valida los datos.
-El módulo de procesamiento de reglas evalúa condiciones.

Si hay alerta, se dispara el módulo de notificaciones hacia usuarios y operadores.

-Los operadores ven el evento en el módulo de monitoreo central.
-Los administradores supervisan auditorías y reglas de negocio.