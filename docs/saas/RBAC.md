# Roles y Permisos (RBAC) — Horizon Medical SaaS

## Jerarquía de Roles

```
Nivel 1: SUPER_ADMIN (100)    → Horizon Medical (plataforma)
Nivel 2: CLINIC_ADMIN (80)    → Administrador de clínica (cliente B2B)
Nivel 3: DOCTOR/CARDIOLOGIST (60) → Médicos especialistas
Nivel 4: NURSE (50)           → Enfermeros/as
Nivel 5: TECHNICIAN (40)      → Técnicos de ECG
Nivel 6: PATIENT_B2C (10)     → Pacientes individuales
```

## Matriz de Permisos

| Recurso | Acción | Super Admin | Clinic Admin | Doctor | Nurse | Technician | Patient B2C |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Organizations | create/list | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Organizations | read/update | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Organizations | suspend | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Subscriptions | manage | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Subscriptions | view | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Credits | purchase | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Credits | view | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Billing | manage | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Billing | view | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Users | create/invite | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Users | list/update | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Patients | create | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Patients | read | ✅ | ✅ | ✅ | ✅ | ✅ | ✅* |
| Devices | manage | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Sessions | create/list | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Sessions | read | ✅ | ✅ | ✅ | ✅ | ✅ | ✅* |
| Reports | generate | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| RPM | manage | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| RPM | view | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| System | admin | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Analytics | global | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Analytics | org-level | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

*Patient B2C solo puede ver sus propios datos.

## Implementación

### Middleware checkPermission
```javascript
const { checkPermission } = require('../middleware/rbac.middleware');

// En route handler:
if (!checkPermission('patients.create')(req, res)) return;
```

### Middleware requireRole
```javascript
const { requireRole } = require('../middleware/rbac.middleware');

// Permitir solo admin y super admin:
if (!requireRole(['clinic_admin', 'super_admin'])(req, res)) return;
```

## Reglas Especiales

1. **Super Admin** siempre tiene acceso a todo (bypass automático)
2. **Clinic Admin** solo accede a datos de su organización
3. **Patient B2C** solo ve sus propios datos (filtro adicional)
4. Un usuario no puede asignar roles superiores al suyo
