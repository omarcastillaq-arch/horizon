# Modelo de Precios — Horizon Medical SaaS

## Planes de Suscripción

### 1. Plan Básico — $300/mes
- **Target**: Clínicas pequeñas, consultorios individuales
- **Estudios**: 30/mes incluidos
- **Pay-per-study extra**: $45/estudio
- **Usuarios**: Hasta 5
- **Dispositivos**: Hasta 3
- **Features**: Grabación ECG, reportes básicos, PDF, notificaciones email

### 2. Plan Pro — $900/mes
- **Target**: Clínicas medianas, grupos médicos
- **Estudios**: Ilimitados
- **Pay-per-study**: $35/estudio (para créditos adicionales)
- **Usuarios**: Hasta 25
- **Dispositivos**: Hasta 15
- **Features**: Todo Básico + reportes avanzados, EDF/HL7 export, API access, branding personalizado, RPM ($25/paciente), análisis IA, alertas en tiempo real

### 3. Plan Enterprise — Personalizado
- **Target**: Hospitales, redes de clínicas, aseguradoras
- **Estudios**: Ilimitados
- **Usuarios/Dispositivos**: Sin límite
- **Features**: Todo Pro + SLA dedicado, white-label, integraciones custom, on-premise opcional, soporte premium 24/7
- **Precio**: Contrato anual $5K-30K según volumen

### 4. Plan RPM — $25/paciente/mes
- **Target**: Organizaciones con monitoreo remoto
- **Monitoreo**: Continuo, evento, programado
- **Features**: Alertas automáticas, portal médico, reportes de adherencia

### 5. Plan B2C Individual — Pay-per-study
- **Target**: Pacientes individuales
- **Precio**: $60/estudio
- **RPM**: $40/mes (monitoreo personal)
- **Features**: Portal paciente, reportes PDF, notificaciones

## Sistema de Créditos (Pay-per-study)

| Concepto | Descripción |
|---|---|
| Compra | Créditos prepagados para estudios adicionales |
| Deducción | Automática al procesar estudio sobre el límite |
| Reembolso | Manual por admin en caso de errores |
| Alertas | Notificación cuando balance < 5 créditos |

## Facturación

- **Ciclo**: Mensual o anual
- **Método**: Manual (banco, efectivo, tarjeta, cheque)
- **IVA**: 16% (configurable por región)
- **PDF**: Generación automática con PDFKit
- **Vencimiento**: 30 días desde emisión
- **Estados**: Draft → Pending → Paid / Overdue / Cancelled

## Modelo Híbrido B2B + B2C

```
B2B (Clínicas/Hospitales)          B2C (Pacientes)
├── Suscripción mensual            ├── Sin suscripción
├── Límite de estudios/mes         ├── Pay-per-study ($60)
├── Créditos para excedentes       ├── Monitoreo RPM opcional
├── Múltiples usuarios/roles       └── Portal simplificado
└── Facturación mensual
```
