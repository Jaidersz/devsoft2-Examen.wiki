Escenarios de Disponibilidad (Prioridad Alta – P1)

ASR: El sistema debe tener 99,95% de disponibilidad.

-Escenario: Si ocurre una falla en un servidor de la central de monitoreo, el sistema debe mantenerse operativo sin afectar a los usuarios.
-Respuesta esperada: Recuperación automática en segundos sin pérdida de servicio.
-Prioridad: P1.

Escenarios de Rendimiento (Prioridad Alta – P1)

ASR: Procesar señales en menos de 2 segundos.

-Escenario: Cuando un sensor de gas envía una alerta, el sistema debe notificar al usuario antes de 2 segundos.
-Respuesta esperada: Notificación inmediata en la app y registro en la central.
-Prioridad: P1.

ASR: Aplicar reglas en máximo 5 segundos.

-Escenario: Si un usuario define una regla de “temperatura > 35 °C → enviar notificación”, esta debe ejecutarse al instante.
-Respuesta esperada: Notificación disparada en menos de 5 segundos.
-Prioridad: P1.

Escenarios de Escalabilidad (Prioridad Media – P2)

ASR: Soportar 50,000 señales por minuto.

-Escenario: Durante un pico de tráfico (ejemplo: miles de sensores reportando a la vez), el sistema debe seguir funcionando sin caídas.
-Respuesta esperada: El sistema procesa todas las señales sin retrasos mayores a 2 segundos.
-Prioridad: P2.

ASR: Permitir hasta 100 operadores simultáneos.

-Escenario: En hora pico, 100 operadores acceden al sistema de forma concurrente.
-Respuesta esperada: No debe haber caídas ni tiempos de espera excesivos.
-Prioridad: P2.

Escenarios de Seguridad (Prioridad Media – P2)

ASR: Prevenir suplantación de usuarios y proteger la privacidad de datos.

-Escenario: Un atacante intenta ingresar al sistema con credenciales falsas.
-Respuesta esperada: El sistema bloquea el acceso y registra el intento en la auditoría.
-Prioridad: P2.

Escenarios de Confiabilidad y Auditoría (Prioridad Baja – P3)

ASR: Registrar todas las operaciones de los operadores.

-Escenario: Un operador elimina una regla de monitoreo.
-Respuesta esperada: El sistema guarda el evento con usuario, fecha y hora.
-Prioridad: P3.

ASR: Minimizar falsas alarmas.

-Escenario: Un sensor defectuoso envía señales erróneas.
-Respuesta esperada: El sistema filtra la señal falsa y no genera alarma.
-Prioridad: P3.
