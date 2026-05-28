# Microservicios, Resiliencia y AWS

> Página de Wiki — UniReserve · Entrega 2 Arquitectura de Software · EAFIT 2026-I

Esta página documenta la evolución del sistema desde el monolito Django
(Entrega 1) hasta el ecosistema híbrido de microservicios desplegado en
AWS Academy.

## 1. Visión general

UniReserve pasó de **un monolito + un microservicio (pagos)** a un
**ecosistema de 8 servicios coordinados por Nginx**:

```
                              Internet
                                  |
                                  v
                  +---------------------------------+
                  |   Nginx API Gateway (puerto 80) |
                  |  rate-limit + security headers  |
                  +-------+----------+--------+-----+
                          |          |        |  \
                          |          |        |   `---> /api/v1/reports/
                          |          |        v
                          |          v   /api/v1/notifications/
                          |    /api/v2/payments/
                          v
                /, /admin/, /api/, /i18n/
                          |
                  +---------------+         +-------------+
                  | Django (8000) |         | Celery      |
                  |  apps.web     |<------->| Worker      |
                  |  apps.res...  |  Redis  | x N         |
                  +-------+-------+ pub/sub +-------------+
                          |                        |
                          v                        v
                 Adapters (DIP)          Adapters reuse
                  - PaymentsGateway      mismas clases
                  - WeatherGateway
                  - AllyClient
                  - NotificationProvider
                          |
              +-----------+----------+----------+
              v           v          v          v
        payments_svc  notif_svc  reports_svc  ally_mock
          (Flask)     (Flask)     (Flask)     (Flask)
           :5000       :5002       :5003       :5050
              \                                  /
               `------ Open-Meteo (3rd party) --'
```

## 2. Microservicios extraídos (rumbo al bono >70 %)

| Microservicio | Endpoint | Patrones internos | Justificación |
|---------------|----------|-------------------|---------------|
| `payments_service` | `POST /api/v2/payments/process` | Factory (gateways) + Strategy | Volatilidad alta de pasarelas externas. |
| `notifications_service` | `POST /api/v1/notifications/send` | Factory (canales) | Diferentes canales (email, push, SMS) que cambian de forma independiente. |
| `reports_service` | `POST /api/v1/reports/generate` | Factory (formateadores CSV/JSON) | Generación pesada que merece pool de workers propio. |
| `ally_mock` | `GET /api/v1/system/info` | n/a (stub) | Simula el contrato del equipo aliado hasta tener URL real. |

Cada microservicio:

- Tiene su **propio Dockerfile** y dependencias mínimas (`flask`, `gunicorn`).
- Expone un endpoint funcional + `/health` para que el Gateway descarte
  instancias caídas.
- Implementa al menos un patrón creacional propio (Factory).
- Es **stateless**, escalable horizontalmente y desplegable sin tocar
  Django.

## 3. Comunicación asíncrona (Celery + Redis)

`config/celery.py` configura una app Celery con Redis como broker y
result-backend. Las tareas registradas viven en
`apps/reservations/tasks.py`:

| Tarea | Encolada por | Acción |
|-------|--------------|--------|
| `reservations.process_payment_async` | `CreateReservationService` (opcional) | Llama a `payments_service` con autoretry exponencial sobre fallos del adapter. |
| `reservations.send_notification_async` | Confirmación de reserva | Resuelve el provider vía `NotificationFactory` y dispara el canal seleccionado. |
| `reservations.generate_report_async` | API administrativa | Llama a `reports_service` y devuelve el body formateado. |

`celery_worker` corre como un contenedor independiente en el compose con
el mismo image de Django para reutilizar configuración y código.

## 4. Patrones estructurales (Adapter / DIP)

El servicio de reservas **depende de interfaces**, no de proveedores
concretos:

```python
class CreateReservationService:
    def __init__(
        self,
        payment_provider: str = "fake",
        notification_provider: NotificationProvider | None = None,
        payments_gateway: PaymentsGateway | None = None,
    ):
        self.payments_gateway = payments_gateway or HttpPaymentsGateway()
        self.notifications = notification_provider or NotificationFactory.create()
```

### Tres puertos + adapters concretos

1. **`PaymentsGateway` → `HttpPaymentsGateway`** — habla con
   `payments_service` por HTTP.
2. **`WeatherGateway` → `OpenMeteoAdapter` / `OpenWeatherAdapter`** —
   dos implementaciones intercambiables del mismo puerto; demuestra el
   patrón Adapter completo.
3. **`AllyClient` → `HttpAllyClient`** — encapsula el endpoint del
   equipo aliado; cambiar la URL no requiere recompilar.

Las Factories (`WeatherGatewayFactory`, `NotificationFactory`) eligen la
implementación en runtime por env var, sin tocar las llamadas en services.

## 5. Internacionalización

- `LocaleMiddleware` activo en `settings.py`.
- `LANGUAGES = [('es', ...), ('en', ...)]`.
- `LOCALE_PATHS = [BASE_DIR / 'locale']`.
- `locale/en/LC_MESSAGES/django.po` con traducción completa de UI y
  mensajes de servicio.
- Todas las strings de usuario marcadas con `gettext` (services) o
  `{% trans %}` (templates).
- Selector de idioma en `base.html` que postea a
  `{% url 'set_language' %}`. La preferencia se persiste en sesión.
- Dockerfile instala `gettext` y ejecuta `compilemessages` durante el build.

## 6. Servicios proveídos / consumidos

- **Proveer:** `GET /api/v1/system/info` devuelve JSON con stats agregadas
  (usuarios, recursos, reservas por estado) y `capabilities[]`.
- **Consumir aliado:** `GET /api/v1/partner/info` invoca al `HttpAllyClient`
  contra `ALLY_SERVICE_URL`. En desarrollo apunta a `ally_mock`; en
  sustentación basta cambiar la URL.
- **API de terceros (Adapter):** `GET /api/weather/?lat=&lon=` consulta
  `OpenMeteoAdapter` (sin API key). Si se quiere usar OpenWeather, basta
  con setear `WEATHER_PROVIDER=open_weather` y `OPENWEATHER_API_KEY=...`.

## 7. Despliegue en AWS Academy

- **Región:** us-east-1.
- **Instancia:** `t3.medium` con Amazon Linux 2023 (AMI
  `ami-08e6829e013be2292`), 20 GB gp3.
- **Elastic IP:** `13.216.154.19` (persistente entre reinicios de la
  instancia).
- **Security Group:** 22, 80 y 8080 abiertos al mundo.
- **Bootstrap:** `deploy/user-data.sh` instala Docker, docker compose v2,
  clona el repo y ejecuta `docker compose up -d --build`. La instancia
  queda lista sin SSH manual.

Ver `deploy/README.md` para el paso a paso completo y los comandos
para reproducir el ambiente desde cero.

## 8. Rate limiting y resiliencia en Nginx

```nginx
limit_req_zone $binary_remote_addr zone=api_rl:10m rate=20r/s;

location /api/v2/payments/ {
    limit_req zone=api_rl burst=10 nodelay;
    proxy_pass http://payments_backend;
}
```

- **Burst** de 10 acomoda picos sin tirar respuestas válidas.
- **Headers de seguridad** (`X-Frame-Options: DENY`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy:
  strict-origin-when-cross-origin`) en cada respuesta.
- **`proxy_read_timeout 15s`** rompe conexiones colgadas antes de
  saturar a Nginx.
- **`/gateway/health`** sirve para que load balancers externos (ALB,
  Route53) descarten al gateway si está caído.

## 9. Cumplimiento de la rúbrica

| Peso | Criterio | Estado |
|------|----------|--------|
| 10 % | Correcciones E1 | Cubierto en commit `474f9d8` (NotificationFactory + arquitectura + secuencia + settings env). |
| 10 % | Arquitectura | Esta página + `docs/architecture.md` actualizados con AWS, Nginx, Flask, Redis, Celery. |
| 30 % | Servicios | Proveer (`/system/info`), consumir aliado (`/partner/info`), Adapter (`OpenMeteoAdapter` + `OpenWeatherAdapter`). |
| 30 % | Infraestructura | EC2 + Elastic IP + Docker Compose + Nginx Gateway con rate-limit. |
| 20 % | Resiliencia + UX | Celery+Redis con 3 tareas, i18n es/en, UI con templates server-rendered. |
| Bono | >70 % microservicios | Payments, Notifications, Reports, Ally-mock + Celery worker fuera del monolito. |