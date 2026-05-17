# Arquitectura Multi-Tenant — Horizon Medical SaaS

## Visión General

Horizon Medical se transforma de un sistema monolítico a una **plataforma SaaS multi-tenant** que soporta múltiples organizaciones (clínicas, hospitales, aseguradoras, pacientes individuales) en una instancia compartida con aislamiento completo de datos.

## Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 14)                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Dashboard │  │  Admin   │  │   RPM    │  │   B2C    │   │
│  │  (Todos) │  │(SuperAdm)│  │(Médicos) │  │(Pacient.)│   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│         │              │              │              │       │
│  ┌──────────────────────────────────────────────────┐      │
│  │  OrganizationContext  │  SubscriptionContext      │      │
│  └──────────────────────────────────────────────────┘      │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTP/WS
┌─────────────────────┴───────────────────────────────────────┐
│                  BACKEND (Node.js/Express)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Tenancy    │  │     RBAC     │  │    Rate      │      │
│  │  Middleware  │  │  Middleware   │  │   Limiter    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                  │                  │              │
│  ┌──────┴──────────────────┴──────────────────┴──────┐      │
│  │                    API Routes                      │      │
│  │  /organizations  /subscriptions  /credits          │      │
│  │  /billing        /invitations    /rpm              │      │
│  │  /patients       /sessions       /devices          │      │
│  └──────────────────────┬────────────────────────────┘      │
│                         │                                    │
│  ┌──────────────────────┴────────────────────────────┐      │
│  │               Business Services                    │      │
│  │  OrganizationService  │  SubscriptionService       │      │
│  │  CreditService        │  BillingService            │      │
│  │  UsageTrackingService                              │      │
│  └──────────────────────┬────────────────────────────┘      │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────┐
│                    DATA LAYER                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │ MongoDB  │  │  Redis   │  │   PDF    │                  │
│  │ (Datos)  │  │ (Cache)  │  │ (Factur.)│                  │
│  └──────────┘  └──────────┘  └──────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

## Estrategia Multi-Tenant

### Modelo: Base de Datos Compartida con Discriminador (tenant_id)

- **Una base de datos MongoDB** compartida por todas las organizaciones
- Cada documento incluye `organizationId` como discriminador
- Índices compuestos `{organizationId, ...}` para queries eficientes
- Middleware automático que inyecta filtro de organización en todas las queries

### Aislamiento de Datos

1. **Middleware de Tenancy**: Extrae `organizationId` del JWT y lo inyecta en `req`
2. **Query Filtering**: Todas las queries se filtran automáticamente por `organizationId`
3. **Cross-Tenant Prevention**: Validación explícita de acceso entre organizaciones
4. **Super Admin Bypass**: Solo `super_admin` puede acceder datos cruzados

## Stack Tecnológico

| Componente | Tecnología | Versión |
|---|---|---|
| Frontend | Next.js + React | 14 |
| Backend | Node.js + Express | 18+ |
| Base de Datos | MongoDB + Mongoose | 8.x |
| Cache | Redis | 7 |
| WebSocket | ws | 8.x |
| Auth | JWT | jsonwebtoken |
| PDF | PDFKit | 0.18 |

## Flujo de Autenticación Multi-Tenant

```
1. Usuario → Login con email/password
2. Backend → Valida credenciales, obtiene organizationId del usuario
3. Backend → Genera JWT con: { userId, organizationId, role }
4. Frontend → Almacena JWT, inyecta en headers
5. Backend → Middleware extrae organizationId del JWT
6. Backend → Todas las queries filtran por organizationId
```

## Escalabilidad

- **Horizontal**: Cluster mode con múltiples workers
- **Vertical**: Redis cache para queries frecuentes
- **Datos**: Índices compuestos optimizados por organización
- **WebSocket**: Connection pooling con backpressure management
