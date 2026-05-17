# API Reference — Horizon Medical SaaS

## Autenticación

Todos los endpoints requieren autenticación via headers:
```
X-User-Role: super_admin | clinic_admin | doctor | technician | patient_b2c
X-Organization-Id: <MongoDB ObjectId>
```

En producción, estos valores se extraen del JWT token.

---

## Organizations

### `POST /api/v1/organizations`
Crear nueva organización (público para onboarding).

**Body:**
```json
{
  "name": "Clínica Ejemplo",
  "type": "clinic",
  "email": "admin@clinica.com",
  "phone": "+52 55 1234 5678"
}
```

### `GET /api/v1/organizations`
Listar organizaciones (super_admin). Soporta paginación y búsqueda.

**Query:** `?page=1&limit=20&search=clinica&type=clinic&status=active`

### `GET /api/v1/organizations/:id`
Obtener detalle de organización.

### `PUT /api/v1/organizations/:id`
Actualizar organización.

### `DELETE /api/v1/organizations/:id`
Suspender organización.

### `POST /api/v1/organizations/:id/reactivate`
Reactivar organización suspendida.

### `GET /api/v1/organizations/:id/usage`
Obtener consumo mensual. Query: `?month=5&year=2026`

### `GET /api/v1/organizations/:id/statistics`
Estadísticas del dashboard.

---

## Subscriptions

### `GET /api/v1/plans`
Listar planes disponibles (público).

### `GET /api/v1/organizations/:id/subscription`
Obtener suscripción activa.

### `POST /api/v1/organizations/:id/subscription`
Asignar plan.

**Body:**
```json
{
  "planId": "...",
  "isTrial": true,
  "billingCycle": "monthly"
}
```

### `PUT /api/v1/organizations/:id/subscription/upgrade`
Upgrade de plan. Body: `{ "planId": "..." }`

### `PUT /api/v1/organizations/:id/subscription/downgrade`
Downgrade de plan. Body: `{ "planId": "..." }`

### `DELETE /api/v1/organizations/:id/subscription`
Cancelar suscripción.

### `GET /api/v1/organizations/:id/subscription/limits`
Verificar límites de uso.

---

## Credits

### `GET /api/v1/organizations/:id/credits`
Obtener balance de créditos.

### `POST /api/v1/organizations/:id/credits/purchase`
Comprar créditos.

**Body:**
```json
{
  "amount": 10,
  "pricePerCredit": 45,
  "currency": "USD"
}
```

### `POST /api/v1/organizations/:id/credits/refund`
Reembolsar créditos. Body: `{ "amount": 5, "reason": "Error en estudio" }`

### `GET /api/v1/organizations/:id/credits/history`
Historial de transacciones. Query: `?page=1&limit=20&type=purchase`

---

## Billing

### `GET /api/v1/organizations/:id/invoices`
Listar facturas. Query: `?status=pending`

### `POST /api/v1/organizations/:id/invoices`
Generar factura.

**Body:**
```json
{
  "month": 5,
  "year": 2026,
  "taxRate": 16,
  "notes": "Factura mensual"
}
```

### `GET /api/v1/organizations/:id/invoices/:invoiceId`
Detalle de factura.

### `GET /api/v1/organizations/:id/invoices/:invoiceId/pdf`
Descargar PDF de factura.

### `POST /api/v1/organizations/:id/invoices/:invoiceId/pay`
Marcar factura como pagada.

**Body:**
```json
{
  "method": "bank_transfer",
  "reference": "TXN-12345"
}
```

---

## Invitations

### `POST /api/v1/organizations/:id/invitations`
Invitar usuario.

**Body:**
```json
{
  "email": "doctor@email.com",
  "role": "cardiologist",
  "message": "Te invitamos a unirte"
}
```

### `GET /api/v1/invitations/:token`
Validar invitación por token.

### `POST /api/v1/invitations/:token/accept`
Aceptar invitación y crear cuenta.

**Body:**
```json
{
  "firstName": "Dr. Juan",
  "lastName": "García",
  "password": "securepassword"
}
```

---

## RPM (Remote Patient Monitoring)

### `GET /api/v1/organizations/:id/rpm/patients`
Listar pacientes en RPM. Query: `?status=active`

### `POST /api/v1/organizations/:id/rpm/patients`
Enrollar paciente en RPM.

**Body:**
```json
{
  "patientId": "PAT-001",
  "monitoringType": "continuous",
  "deviceId": "DEV-001",
  "pricePerMonth": 25,
  "diagnosis": "Fibrilación auricular"
}
```

### `GET /api/v1/organizations/:id/rpm/patients/:patientId`
Detalle de enrollment RPM.

### `PUT /api/v1/organizations/:id/rpm/patients/:patientId`
Actualizar enrollment RPM.

### `DELETE /api/v1/organizations/:id/rpm/patients/:patientId`
Remover paciente de RPM.

### `GET /api/v1/organizations/:id/rpm/analytics`
Analytics de RPM (activos, completados, ingreso mensual).
