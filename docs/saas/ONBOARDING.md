# Guía de Onboarding — Horizon Medical SaaS

## Flujo de Onboarding para Nuevas Clínicas

### Wizard de 4 pasos: `/onboarding`

#### Paso 1: Datos de la Clínica
- Nombre de la organización
- Tipo (clínica, hospital, empresa)
- Email de contacto
- Teléfono

#### Paso 2: Administrador Principal
- Nombre y apellido del admin
- Email (será login principal)
- Contraseña

#### Paso 3: Selección de Plan
- Básico ($300/mes) — 30 estudios
- Pro ($900/mes) — Ilimitado
- Enterprise — Contactar ventas
- Incluye 14 días de prueba gratuita

#### Paso 4: Confirmación
- Resumen de datos
- Creación automática de organización
- Redirección al dashboard

## API de Onboarding

```bash
# 1. Crear organización (público)
POST /api/v1/organizations
{
  "name": "Clínica Cardiológica",
  "type": "clinic",
  "email": "admin@clinica.com",
  "phone": "+52 55 1234 5678"
}

# 2. Asignar plan (tras verificación)
POST /api/v1/organizations/:id/subscription
{
  "planId": "...",
  "isTrial": true,
  "billingCycle": "monthly"
}
```

## Onboarding B2C (Pacientes Individuales)

### Registro simplificado: `/patient/register`

1. Nombre, email, contraseña
2. Acepta términos de servicio
3. Creación automática de organización tipo `b2c_patient`
4. Acceso inmediato al portal de paciente

## Post-Onboarding

- [ ] Configurar logo y colores de la organización
- [ ] Invitar usuarios adicionales (médicos, técnicos)
- [ ] Registrar dispositivos IoT Holter
- [ ] Registrar primer paciente
- [ ] Realizar primer estudio ECG
