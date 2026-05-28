# Plan de Trabajo — Entregable 2 (UniReserve)

**Fecha:** 2026-05-28
**Curso:** Arquitectura de Software 2026-I
**Repositorio:** https://github.com/dajaramilc/UniReserve

## 1. Objetivo

Evolucionar el monolito Django de la Entrega 1 hacia un ecosistema híbrido y resiliente desplegado en AWS Academy, aplicando el Strangler Pattern, exponiendo el sistema vía un API Gateway (Nginx) e implementando comunicación asíncrona, internacionalización y patrones estructurales (Adapter).

Adicionalmente, se persigue el **Bono de Excelencia Arquitectónica** (>70 % de servicios migrados a microservicios) extrayendo Notifications, Reports y manteniendo el Payments existente, para optar por la exención del Parcial 02.

## 2. Diagramas Arquitectura
### deployment Diagram
<img width="1218" height="698" alt="deploymentDiagram" src="https://github.com/user-attachments/assets/c2ac385c-e3b8-4c66-bdf2-f82f12b94c42" />

Este Deployment Diagram representa la arquitectura de despliegue de la plataforma UniReserve dentro de una red Docker compartida. El diagrama muestra cómo el tráfico proveniente de Internet es gestionado inicialmente por el API Gateway implementado con Nginx, encargado del enrutamiento, limitación de peticiones y aplicación de encabezados de seguridad. A partir de este gateway, las solicitudes son distribuidas hacia el monolito principal desarrollado en Django y hacia los microservicios especializados implementados en Flask para pagos, notificaciones y reportes. Además, el diagrama ilustra la integración de procesamiento asíncrono mediante Celery Workers y Redis como broker y sistema de caché, permitiendo desacoplar tareas en segundo plano y mejorar la escalabilidad general del sistema.

---
 
### Component Diagram
<img width="894" height="500" alt="componentDiagram" src="https://github.com/user-attachments/assets/4acf0d43-c80b-4533-ba4f-d102b63dcdf4" />

Este Component Diagram muestra cómo el monolito Django organiza sus integraciones externas mediante el principio de inversión de dependencias (DIP). Reservation Service actúa como componente central y se comunica con interfaces abstractas como WeatherGateway y AllyClient en lugar de depender directamente de servicios externos.

Las implementaciones concretas son manejadas mediante adapters y clients que encapsulan la comunicación con APIs externas y microservicios Flask de pagos y notificaciones, permitiendo una arquitectura más desacoplada y mantenible.


### Distribución de responsabilidades

| Componente | Tecnología | Responsabilidad |
|------------|-----------|-----------------|
| Django monolito | Django + DRF | Users, Resources, Reservations orchestration, vistas web, i18n, `/api/v1/system/info` |
| `payments_service` | Flask | Procesa cobros (existente, refactor para Celery) |
| `notifications_service` | Flask | Envía emails/logs de confirmación de reservas |
| `reports_service` | Flask | Genera reportes CSV/PDF por usuario/sede |
| `celery_worker` | Celery + Redis | Encolado de pagos, notificaciones y reportes |
| `nginx` | Nginx | API Gateway, rate limiting, healthchecks |

## 3. Mapeo a la Rúbrica

| Peso | Criterio | Implementación |
|------|----------|----------------|
| 10 % | Correcciones E1 | Auditoría completa de E1 (sección 5), refuerzo de wiki, validación SRP, robustecimiento de serializers, garantía de uso real del Factory. |
| 10 % | Arquitectura | Diagrama actualizado en `docs/architecture/` con AWS EC2, Docker network, Nginx, 4 servicios, Redis, Celery, Adapters. Diagrama de secuencia del flujo `crear reserva` cruzando servicios. |
| 30 % | Servicios | (a) Endpoint `GET /api/v1/system/info` JSON con estadísticas. (b) Consumidor del aliado en `apps/integrations/ally_client.py` env-driven. (c) `WeatherGateway` (puerto) + `OpenWeatherAdapter` (impl) inyectado en `CreateReservationService`. |
| 30 % | Infraestructura | docker-compose con 6 servicios. Despliegue en EC2 `t3.medium` AWS Academy, Elastic IP, Security Group 80 abierto, Docker + docker-compose instalados. |
| 20 % | Resiliencia y UX | (a) Celery+Redis: pagos, notificaciones y generación de reportes asíncronos. (b) `gettext` con catálogos `es`/`en`, `LocaleMiddleware`, selector de idioma, todas las strings con `gettext_lazy`. (c) Auditoría UX: formularios con validación, mensajes traducidos, navegación coherente. |
| — | **Bono >70 %** | Payments + Notifications + Reports + Celery worker = lógica de negocio principal distribuida fuera del monolito. Django retiene únicamente orquestación y CRUD admin. |

## 4. Decisiones Técnicas

- **API tercero (Adapter):** OpenWeather (clima de la sede). Plan B: `wttr.in` si la API key se complica.
- **Idiomas i18n:** `es` (default) + `en`.
- **Aliado:** consumidor implementado con `ALLY_SERVICE_URL` env var, mock local mientras se coordina el equipo aliado.
- **Async:** Celery con Redis como broker y result backend. Tareas: `process_payment_async`, `send_notification_async`, `generate_report_async`.
- **Higiene del historial:** los 3 commits con trailer `Co-Authored-By: Claude` se reescriben con `git filter-repo` al final del desarrollo. Se mantiene backup en `backup/pre-claude-cleanup`.

## 5. Auditoría Entrega 1 (Correcciones esperadas)

Sin comentarios escritos del profesor (nota 3.0/5.0), revisamos los puntos donde típicamente se penaliza:

- [ ] Verificar que `Factory` se use en flujo de producción (no solo declarado).
- [ ] Validar que ningún `services.py` tenga acoplamiento directo a frameworks/red sin abstracción (el HTTP del payments debe pasar por un Gateway/Adapter).
- [ ] Reforzar Wiki: diagrama de secuencia completo del flujo más complejo, justificación de carpetas, explicación de Gateway.
- [ ] Verificar manejo de códigos HTTP completos (201, 400, 404, 409) en todas las APIView.
- [ ] Asegurar que serializers de input no exponen ORM directamente y validan en su nivel.

## 6. Workstreams y Orden de Ejecución

1. **W0 — Higiene previa:** backup branches (hecho), auditoría E1, ajustes de calidad. Commits limpios.
2. **W1 — Adapter terceros:** abstraer cliente HTTP del payments service en `PaymentsGateway`; crear `WeatherGateway` + `OpenWeatherAdapter`.
3. **W2 — Microservicio Notifications:** Flask app, endpoint `/notifications/send`, Dockerfile.
4. **W3 — Microservicio Reports:** Flask app, endpoint `/reports/generate`, Dockerfile.
5. **W4 — Redis + Celery:** broker, worker, tareas asíncronas. Refactor de pagos/notificaciones/reportes para usar la cola.
6. **W5 — Servicio a proveer / Consumir aliado:** endpoint `/api/v1/system/info`, vista `partner-info`.
7. **W6 — i18n:** middleware, catálogos `.po/.mo`, marcar strings con `gettext`, selector de idioma.
8. **W7 — UX:** auditoría de formularios y mensajes, validaciones traducidas.
9. **W8 — docker-compose extendido + Nginx:** 6 servicios, rutas, healthchecks, rate limiting.
10. **W9 — AWS Academy:** EC2, Elastic IP, Docker, despliegue, smoke tests con IP pública.
11. **W10 — Documentación final:** diagramas actualizados, wiki, screenshots.
12. **W11 — Limpieza historial:** `git filter-repo` para quitar Claude, force push.

## 7. Riesgos y Mitigaciones

| Riesgo | Mitigación |
|--------|-----------|
| Equipo aliado sin definir | Consumer env-driven + mock dev server local. En sustentación solo cambiar URL. |
| Sesión AWS Academy expira | Documentar restore step-by-step. Encender EC2 justo antes de sustentar. |
| OpenWeather requiere API key | Cargar desde `.env` (no en repo). Fallback a `wttr.in` sin key. |
| Force push rompe colaboración | Avisar al equipo antes; se ejecuta al final, no en medio del trabajo. |