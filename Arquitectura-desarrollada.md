# Arquitectura de UniReserve

> Documento técnico complementario a la Wiki. Cubre los puntos exigidos por
> la rúbrica de la Entrega 1: justificación de la estructura de carpetas,
> diagrama de secuencia del flujo más complejo y explicación de cómo el
> sistema está preparado para un API Gateway.

## 1. Estructura de carpetas y justificación

```
reservas/
├── apps/
│   └── reservations/                 ← Aplicación Django del dominio principal
│       ├── domain/                   ← Núcleo del dominio (sin dependencias del framework)
│       │   ├── builders.py           ←   Builder de Reservation (patrón Builder)
│       │   └── exceptions.py         ←   Excepciones de dominio tipadas
│       ├── notifications/            ← Puerto + adaptadores de notificaciones
│       │   ├── providers.py          ←   NotificationProvider (puerto) + impls
│       │   └── factories.py          ←   NotificationFactory (patrón Factory)
│       ├── models.py                 ← Persistencia (Django ORM)
│       ├── serializers.py            ← Capa de Presentación (entrada/salida JSON)
│       ├── services.py               ← Capa de Aplicación (Service Layer)
│       ├── views.py                  ← APIViews delgadas (DRF)
│       └── urls.py                   ← Ruteo HTTP
├── config/                           ← Configuración del proyecto Django
│   ├── settings.py                   ←   Settings env-driven (SECRET_KEY, DEBUG, hosts)
│   └── urls.py                       ←   URLconf raíz
├── flask_microservice/               ← Microservicio Flask (Strangler extracción de Pagos)
│   ├── app.py                        ←   Punto de entrada Flask
│   ├── services/                     ←   Capa de aplicación del microservicio
│   ├── gateways/                     ←   Puertos + adaptadores (FakePaymentGateway, etc.)
│   └── factories/                    ←   PaymentGatewayFactory (Factory)
├── nginx/
│   └── nginx.conf                    ← API Gateway (reverse proxy + ruteo)
├── docs/
│   ├── architecture.md               ← Este documento
│   └── wiki/                         ← Wiki técnica detallada
├── docker-compose.yml                ← Orquestación local del ecosistema
├── Dockerfile                        ← Imagen del monolito Django
└── manage.py
```

### Razones de cada capa

- **`apps/<bounded_context>/`**: encapsulamos cada contexto delimitado del
  dominio en una app Django independiente. Esto permite a futuro extraer
  el contexto entero a un microservicio sin tocar el resto.
- **`domain/`** *dentro de la app*: aísla la lógica de negocio pura
  (builders, excepciones tipadas) de Django. Si mañana cambiamos de
  framework, esto sobrevive.
- **`notifications/`** como subpaquete con `providers.py` + `factories.py`:
  expresa explícitamente el patrón **Factory** y la **Inversión de
  Dependencias** que pide la rúbrica. El servicio que crea reservas no
  conoce el medio de notificación: pide al Factory y este decide.
- **`services.py`**: la capa de aplicación orquesta el caso de uso. Esto
  evita "Fat Views" y "Fat Models".
- **`config/`**: configuración aislada del código de negocio.
- **`flask_microservice/`** como **carpeta hermana**: refleja la decisión
  del Strangler — el microservicio es un servicio independiente, no un
  submódulo de Django. Tiene su propio `Dockerfile`, sus propios
  `requirements`, su propio `services/`, `gateways/`, `factories/`.
- **`nginx/`**: el API Gateway vive en su propia carpeta para tratarlo
  como infraestructura versionada.

## 2. Diagrama de secuencia: flujo "Crear Reserva" (caso premium)

Este es el flujo más complejo del sistema: atraviesa Builder, Service Layer,
validaciones de dominio, persistencia transaccional, microservicio Flask
(vía red Docker) y notificaciones.

```mermaid
sequenceDiagram
    autonumber

    actor Cliente
    participant Nginx as Nginx API Gateway
    participant DRF as ReservationCreateAPIView
    participant Ser as InputSerializer
    participant Svc as CreateReservationService
    participant Build as ReservationBuilder
    participant DB as Django ORM
    participant Fact as NotificationFactory
    participant Notif as NotificationProvider
    participant Flask as Flask Payments Service

    Cliente->>Nginx: POST reservation request
    Nginx->>DRF: Forward request

    DRF->>Ser: Validate request
    Ser-->>DRF: Valid data

    DRF->>Svc: Execute service

    Svc->>DB: Get user
    DB-->>Svc: User found

    Svc->>DB: Get resource
    DB-->>Svc: Resource found

    Note over Svc: Validate availability and schedule

    Svc->>DB: Check reservation overlap
    DB-->>Svc: No overlap

    Svc->>DB: Save schedule
    DB-->>Svc: Schedule persisted

    Svc->>Svc: Calculate reservation cost

    Svc->>Build: Build reservation object
    Build-->>Svc: Reservation created

    Svc->>DB: Save reservation
    DB-->>Svc: Reservation persisted

    alt Premium resource
        Svc->>Flask: Process payment
        Flask-->>Svc: Payment approved
    end

    Svc->>DB: Update reservation status
    DB-->>Svc: Status updated

    Svc->>Fact: Create notification provider
    Fact-->>Svc: Provider returned

    Svc->>Notif: Send notification
    Notif-->>Svc: Notification delivered

    Svc-->>DRF: Reservation confirmed

    DRF->>Ser: Serialize response

    DRF-->>Nginx: HTTP 201
    Nginx-->>Cliente: HTTP 201
```

### Puntos a destacar del diagrama

- **Toda la lógica de negocio vive en `Svc`**, no en la `APIView`.
- El **Builder** se usa para garantizar invariantes antes de persistir la
  reserva.
- El **Factory** se invoca para resolver la dependencia externa de
  notificaciones según configuración del entorno.
- El microservicio Flask se ejecuta **solo si el recurso es premium**,
  cumpliendo el Strangler Pattern incremental.
- **Códigos HTTP** correctos: `201` éxito, `400` validación,
  `404` user/resource, `409` solape de horario.

## 3. Preparación para API Gateway

El sistema ya nace pensado para un API Gateway. Hoy lo cumplimos con
Nginx; el modelo es trasladable a Kong, AWS API Gateway o Traefik sin
cambios de código.

### Decisiones que lo habilitan

1. **Cliente externo siempre habla con un único host (`:80`).** No hay
   acoplamiento a puertos internos de Django o Flask.
2. **El monolito y el microservicio son *upstream* anónimos** desde la
   perspectiva del cliente: `django_backend`, `flask_payments_backend`.
3. **Las rutas están versionadas por prefijo** (`/api/v1/`, `/api/v2/`)
   para permitir migración progresiva sin romper consumidores.
4. **Variables de entorno** controlan dónde están los servicios:
   `PAYMENTS_SERVICE_URL`, `NOTIFICATIONS_SERVICE_URL`, etc. Cambiar de
   infra (EC2, ECS, K8s) es cambiar variables, no código.
5. **Stateless**: ningún servicio almacena estado en disco local. Esto
   permite escalado horizontal detrás del Gateway.
6. **Headers de proxy** (`X-Forwarded-For`, `X-Real-IP`, `Host`,
   `X-Forwarded-Proto`) se propagan ya desde Nginx para observabilidad y
   construcción correcta de URLs en respuestas.
7. **Health checks** disponibles en cada servicio (`/health` en Flask,
   `/admin/login/` en Django) para que el Gateway descarte instancias no
   sanas.

### Próximos pasos (cubiertos en Entrega 2)

- Rate limiting por ruta y por IP (`limit_req_zone`).
- Autenticación centralizada en el Gateway (JWT validation).
- Routing a nuevos microservicios extraídos (`notifications_service`,
  `reports_service`).
- Cache de respuestas idempotentes en el Gateway.
- Despliegue en AWS EC2 con Elastic IP, manteniendo el mismo
  `nginx.conf`.