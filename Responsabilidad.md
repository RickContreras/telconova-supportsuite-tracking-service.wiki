El Tracking‑Service de TelcoNova SupportSuite actúa como el corazón del seguimiento de campo, garantizando visibilidad, trazabilidad y control de calidad en cada orden de trabajo. Sus responsabilidades clave son:

Registro de Avances Técnicos

Recibir y almacenar logs de progreso (ProgressLog) con mensajes, estado y timestamp.

Asociar cada registro a una orden (order_id) y un técnico (technician_id).

Validar reglas: campos obligatorios, longitud de texto, formato de datos.

Gestión de Evidencias Multimedia

Recepción de archivos (fotos, documentos, firmas) a través de multipart/form-data.

Subida segura a Blob Storage (Azure/S3) y persistencia de metadata (Evidence): URL, tipo y fecha de carga.

Validar tamaño, tipo de archivo y esquemas de naming/carpeta.

Captura de Ubicaciones GPS

Registrar coordenadas (Location) enviadas periódicamente por la app móvil: lat/lng + timestamp.

Validar rango de coordenadas y coherencia temporal.

Facilitar consultas históricas y cálculos de ruta (distancia, duración).

Actualizaciones en Tiempo Real via WebSockets

Exponer un canal WS por orden (/ws/tracking/{orderId}) para push de eventos de progreso y ubicación.

Gestionar suscripciones, reconexiones y difusión eficiente a múltiples clientes (dashboards, apps de supervisión).

Publicación de Eventos Asíncronos

Emitir a RabbitMQ eventos clave:

tracking.progress.logged

tracking.evidence.uploaded

tracking.location.recorded

Permitir que otros servicios (History‑Analytics, Notification) reaccionen de forma desacoplada.

APIs de Consulta

Endpoints REST para obtener:

Historial de avances (GET /api/tracking/progress/{orderId})

Listado de evidencias (GET /api/tracking/evidences/{orderId})

Trayectoria de ubicaciones (GET /api/tracking/location/{orderId})

Paginación y filtros por rango de fechas.

Validación y Seguridad

Autenticación JWT/OAuth2 para todos los endpoints y WS.

Autorización basada en roles (solo técnicos pueden escribir, supervisores leer).

Protección contra inyección de datos y control de tamaño de payload.

Métricas y Monitoreo

Exposición de métricas (Prometheus) de:

Número de logs/evidencias/ubicaciones recibidas.

Latencia de procesamiento y push WS.

Integración con Grafana para alertas (p. ej. técnicos sin enviar ubicación en X minutos).

Persistencia Reactiva (opcional)

Uso de Spring WebFlux & R2DBC para escalabilidad no bloqueante en flujos intensivos de tracking.

Con estas responsabilidades, el Tracking‑Service garantiza que cada paso que da el técnico en campo quede registrado, monitorizado y disponible para análisis y alertas en toda la plataforma
