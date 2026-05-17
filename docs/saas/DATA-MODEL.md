# Modelo de Datos — Horizon Medical SaaS

## Diagrama de Entidades

```
┌─────────────────┐      ┌──────────────────┐
│  SubscriptionPlan│      │   Organization   │
│─────────────────│      │──────────────────│
│ _id             │◄─────│ planId           │
│ name            │      │ name             │
│ tier            │      │ slug             │
│ priceMonthly    │      │ type             │
│ studyLimit      │      │ email            │
│ isUnlimited     │      │ subscriptionStatus│
│ features (JSON) │      │ creditsBalance   │
│ payPerStudyPrice│      │ settings         │
│ rpmPricePerPat. │      │ isActive         │
└─────────────────┘      └────────┬─────────┘
                                  │ 1:N
           ┌──────────────────────┼──────────────────────┐
           │                      │                      │
    ┌──────┴───────┐    ┌────────┴────────┐    ┌────────┴────────┐
    │ Subscription │    │   MedicalUser   │    │    Patient      │
    │──────────────│    │─────────────────│    │─────────────────│
    │ organizationId│   │ organizationId  │    │ organizationId  │
    │ planId       │    │ userId          │    │ patientId       │
    │ status       │    │ email           │    │ firstName       │
    │ startDate    │    │ role            │    │ lastName        │
    │ endDate      │    │ firstName       │    │ dateOfBirth     │
    │ billingCycle │    │ lastName        │    │ gender          │
    │ autoRenew    │    │ permissions     │    │ active          │
    └──────────────┘    └─────────────────┘    └─────────────────┘
           │
    ┌──────┴───────────────────────────────────────────────┐
    │                      │                               │
┌───┴──────────┐  ┌───────┴───────┐  ┌────────────────────┴─┐
│   Credit     │  │ UsageTracking │  │      Invoice         │
│──────────────│  │───────────────│  │──────────────────────│
│ organizationId│ │ organizationId│  │ organizationId       │
│ amount       │  │ month, year   │  │ invoiceNumber        │
│ balance      │  │ studiesProc.  │  │ total                │
│ txType       │  │ creditsConsum.│  │ status               │
│ studyId      │  │ rpmPatients   │  │ items (JSON)         │
│ unitPrice    │  │ limitReached  │  │ issueDate, dueDate   │
└──────────────┘  └───────────────┘  └──────────────────────┘

┌────────────────┐  ┌──────────────────┐
│  Invitation    │  │  RPMEnrollment   │
│────────────────│  │──────────────────│
│ organizationId │  │ organizationId   │
│ email          │  │ patientId        │
│ role           │  │ status           │
│ token          │  │ monitoringType   │
│ status         │  │ alertThresholds  │
│ expiresAt      │  │ pricePerMonth    │
└────────────────┘  └──────────────────┘
```

## Modelos Nuevos (SaaS)

| Modelo | Colección | Descripción |
|---|---|---|
| Organization | organizations | Clínicas, hospitales, pacientes B2C |
| SubscriptionPlan | subscription_plans | Planes: Básico, Pro, Enterprise, RPM, B2C |
| Subscription | subscriptions | Suscripción activa org→plan |
| Credit | credits | Transacciones de créditos pay-per-study |
| UsageTracking | usage_tracking | Consumo mensual por organización |
| Invoice | invoices | Facturas manuales |
| Invitation | invitations | Invitaciones de usuarios |
| RPMEnrollment | rpm_enrollments | Pacientes en monitoreo remoto |

## Modelos Modificados

| Modelo | Campo Agregado | Propósito |
|---|---|---|
| Patient | organizationId | Aislamiento multi-tenant |
| MedicalUser | organizationId | Aislamiento multi-tenant |
| MedicalUser | role (enum expandido) | super_admin, clinic_admin, cardiologist, patient_b2c |
| DeviceAssignment | organizationId | Aislamiento multi-tenant |
| ECGSession | organizationId | Aislamiento multi-tenant |
| Notification | organizationId | Aislamiento multi-tenant |

## Índices Clave

```javascript
// Organization queries
{ subscriptionStatus: 1, isActive: 1 }
{ type: 1, isActive: 1 }

// Tenant-scoped queries
{ organizationId: 1, active: 1 }            // Patients, Users
{ organizationId: 1, year: 1, month: 1 }    // UsageTracking (unique)
{ organizationId: 1, status: 1 }            // Subscriptions, Invoices

// Billing
{ dueDate: 1, status: 1 }                   // Overdue invoice detection
{ nextBillingDate: 1 }                      // Subscription renewal
```
