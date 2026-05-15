# 🫀 Horizon Medical — IoT Holter EKG Ecosystem

> Plataforma integral de monitoreo electrocardiográfico en tiempo real basada en IoT, que conecta dispositivos Holter EKG portátiles con aplicaciones móviles, servidores backend y visualizadores web mediante BLE y WebSocket.

[![Firmware](https://img.shields.io/badge/MCU-nRF52832-blue)]()
[![AFE](https://img.shields.io/badge/AFE-ADS1298-green)]()
[![Backend](https://img.shields.io/badge/Backend-Node.js-brightgreen)]()
[![Tests](https://img.shields.io/badge/Tests-34%20passing-success)]()

---

## 📑 Tabla de Contenidos

- [Visión General](#-visión-general)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Componentes del Ecosistema](#-componentes-del-ecosistema)
- [Protocolo BLE](#-protocolo-ble)
- [Flujo de Datos](#-flujo-de-datos)
- [Configuración del Entorno de Desarrollo](#-configuración-del-entorno-de-desarrollo)
- [Mejoras Implementadas (Fases 1-3)](#-mejoras-implementadas-fases-1-3)
- [Próximos Pasos y Mejoras Futuras](#-próximos-pasos-y-mejoras-futuras)
- [Licencia](#-licencia)

---

## 🔭 Visión General

Horizon Medical es un ecosistema de telemedicina diseñado para la adquisición, transmisión y visualización de señales electrocardiográficas (EKG) de 12 derivaciones en tiempo real. El sistema conecta un dispositivo Holter portátil con múltiples interfaces de visualización a través de BLE (Bluetooth Low Energy) y WebSocket.

### Características Principales

- **12 derivaciones EKG en tiempo real**: I, II, III, aVR, aVL, aVF, V1-V6
- **Hardware propio**: PCB personalizado (LDL1A) con AFE ADS1298 y MCU nRF52832
- **Múltiples interfaces**: App móvil (Ionic), visor web (Web Bluetooth), broker IoT
- **Backend seguro**: WebSocket server con JWT, validación médica y rate limiting
- **IA Edge**: Clasificación de ECG con Keras/TensorFlow para despliegue en edge
- **Firmware modular**: Arquitectura C/C++ con módulos HZM_ independientes

---

## 🏗 Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     HORIZON MEDICAL — ARQUITECTURA                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐                                                       │
│  │  HARDWARE     │                                                       │
│  │  ┌──────────┐ │     BLE (0x805B)     ┌─────────────────────────┐     │
│  │  │ ADS1298  │ │ ◄─── 8 canales ────► │  CLIENTES BLE           │     │
│  │  │ (8ch AFE)│ │     24-bit ADC       │                         │     │
│  │  └────┬─────┘ │                      │  ┌───────────────────┐  │     │
│  │       │ SPI    │                      │  │ App Móvil (Ionic) │  │     │
│  │  ┌────▼─────┐ │                      │  │ - BLE Central     │  │     │
│  │  │ nRF52832 │ │                      │  │ - WS Server local │  │     │
│  │  │ (BLE SoC)│─┼──────────────────────│  │ - Socket.IO client│  │     │
│  │  └──────────┘ │                      │  └─────────┬─────────┘  │     │
│  │  ┌──────────┐ │                      │            │            │     │
│  │  │ PCB      │ │                      │  ┌─────────▼─────────┐  │     │
│  │  │ LDL1A    │ │                      │  │ Visor Web BLE     │  │     │
│  │  └──────────┘ │                      │  │ - Web Bluetooth   │  │     │
│  └──────────────┘                      │  │ - 13 canvas leads │  │     │
│                                         │  │ - Socket.IO sink  │  │     │
│                                         │  └─────────┬─────────┘  │     │
│                                         │            │            │     │
│                                         │  ┌─────────▼─────────┐  │     │
│                                         │  │ BLE Logger (Node) │  │     │
│                                         │  │ - noble BLE       │  │     │
│                                         │  │ - MongoDB storage │  │     │
│                                         │  └───────────────────┘  │     │
│                                         └─────────────────────────┘     │
│                                                     │                   │
│                                          WebSocket / Socket.IO          │
│                                                     │                   │
│                                         ┌───────────▼───────────┐       │
│                                         │  BACKEND              │       │
│                                         │  ┌─────────────────┐  │       │
│                                         │  │ hrzmed_wss      │  │       │
│                                         │  │ - JWT Auth       │  │       │
│                                         │  │ - Rate Limiting  │  │       │
│                                         │  │ - ECG Validation │  │       │
│                                         │  │ - Winston Logger │  │       │
│                                         │  └────────┬────────┘  │       │
│                                         │           │           │       │
│                                         │  ┌────────▼────────┐  │       │
│                                         │  │ MongoDB         │  │       │
│                                         │  └─────────────────┘  │       │
│                                         │  ┌─────────────────┐  │       │
│                                         │  │ Nginx + SSL     │  │       │
│                                         │  └─────────────────┘  │       │
│                                         └───────────────────────┘       │
│                                                     │                   │
│                                         ┌───────────▼───────────┐       │
│                                         │  EDGE AI              │       │
│                                         │  - Keras/TensorFlow   │       │
│                                         │  - K8s Deployment     │       │
│                                         │  - Clasificación ECG  │       │
│                                         └───────────────────────┘       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 📦 Componentes del Ecosistema

El ecosistema está compuesto por **10 repositorios** organizados en 5 capas:

### Capa 1 — Hardware y Firmware

| Componente | Directorio | Descripción |
|------------|-----------|-------------|
| **PCB LDL1A** | `LDL1A/` | Diseño del circuito impreso en KiCad. Integra ADS1298 (AFE de 8 canales, 24-bit) con nRF52832 (MCU BLE SoC) via SPI |
| **Firmware v1 (C)** | `HRZ_IECG1A_firmware/` | Firmware original en C. Incluye módulos BLE (`HRZ_ble`), driver ADS1298, y filtro LP. **Refactorizado en Fase 3** |
| **Firmware v2 (C++)** | `HZM_IoT_Holter_Firmware_v2.0/` | Versión OOP con módulos: `HZM_BLE`, `HZM_AFE`, `HZM_LED`, `HZM_Button`, `HZM_Log`, `HZM_Power`, `HZM_Timer` |

#### Estructura del Firmware v1 (Post-Fase 3)

```
HRZ_IECG1A_firmware/
└── HRZ_IoT_Holter_BLE/
    ├── main.c                      # Punto de entrada, loop principal
    ├── config/
    │   ├── custom_board.h          # Definición de pines del PCB LDL1A
    │   └── sdk_config.h            # Configuración del nRF5 SDK
    ├── HRZ_ble/
    │   ├── HRZ_ble.c/.h            # Stack BLE: GAP, GATT, advertising
    │   └── HRZ_ecg_service.c/.h    # Servicio ECG BLE (0x805B)
    └── HRZ_ADS1298/
        ├── HRZ_ADS1298.c/.h        # Driver SPI para ADS1298
        └── HRZ_ADS1298_LP_Filter.c/.h  # Filtro FIR pasa-bajos
```

#### Estructura del Firmware v2 (OOP)

```
HZM_IoT_Holter_Firmware_v2.0/
├── src/
│   ├── main.cpp                    # Orquestación: init → loop → read → send
│   ├── HZM_BLE/
│   │   ├── HZM_BLE.cpp/.h         # Stack BLE completo
│   │   └── HZM_BLE_Service.cpp/.h # Servicio ECG con 8 características
│   ├── HZM_AFE/
│   │   └── HZM_AFE.cpp/.h         # Driver ADS1298: data_ready → read_data
│   ├── HZM_LED/                    # Control de LED indicador
│   ├── HZM_Button/                 # Lectura de botón de usuario
│   ├── HZM_Log/                    # Logging vía UART/RTT
│   ├── HZM_Power/                  # Gestión de energía: idle, sleep
│   └── HZM_Timer/                  # Timers de aplicación
└── config/
    └── sdk_config.h                # nRF5 SDK config
```

### Capa 2 — Aplicaciones de Adquisición (Clientes BLE)

| Componente | Directorio | Tecnología | Descripción |
|------------|-----------|------------|-------------|
| **App Holter v1** | `HRZ_Ionic_IoT_Holter_App/` | Ionic 3, Angular, Cordova | App móvil original con BLE scanning, conexión y visualización ECG |
| **ECG Broker v2** | `ecg-broker/` | Ionic 6, Capacitor, Angular 14 | App broker moderna: BLE → WS Server local (8888) + Socket.IO remoto. Gestiona pacientes y grabación |
| **Visor Web BLE** | `web_ble_ecg/` | TypeScript, Web Bluetooth API | Visor web directo: BLE → 13 canvas (12 derivaciones + Lead II ampliado). Modo source/sink |

### Capa 3 — Backend y Almacenamiento

| Componente | Directorio | Tecnología | Descripción |
|------------|-----------|------------|-------------|
| **WebSocket Server** | `hrzmed_wss/` | Node.js, `ws`, MongoDB, Docker | Servidor WebSocket seguro con JWT, validación ECG, rate limiting. **Mejorado en Fase 2** |
| **BLE Logger** | `ble_logger_db/` | Node.js, `noble`, MongoDB | Logger BLE para Jetson Nano/edge: escanea, conecta, parsea muestras 24-bit, almacena en MongoDB |
| **DB Retriever** | `db_retriever_distributer/` | Node.js | Recupera datos ECG de MongoDB y los distribuye a clientes |

### Capa 4 — Inteligencia Artificial

| Componente | Directorio | Tecnología | Descripción |
|------------|-----------|------------|-------------|
| **Edge AI ECG** | `Edge-AI-ECG-Jupyter-Notebook/` | Python, Keras, TensorFlow | Clasificación binaria (normal/anormal) de imágenes ECG (580×180px). Deploy en K8s (Deployment + DaemonSet) |

### Capa 5 — Infraestructura (dentro de `hrzmed_wss/`)

- **Nginx**: Reverse proxy con terminación SSL (Let's Encrypt via Certbot)
- **MongoDB**: Base de datos para almacenamiento persistente de ECG
- **Docker Compose**: Orquestación de todos los servicios backend

---

## 📡 Protocolo BLE

### Servicio ECG — UUID 0x805B

El dispositivo Holter expone un servicio BLE personalizado para transmitir los 8 canales del ADS1298:

```
Servicio ECG
├── UUID: 0x805B
├── Tipo: Custom BLE Service
└── Características (8 canales):
    ├── Canal 1 (Lead I)   → UUID: 0x8171  ← CH1P - CH1N
    ├── Canal 2 (Lead II)  → UUID: 0x8172  ← CH2P - CH2N
    ├── Canal 3            → UUID: 0x8173  ← CH3P - CH3N (V1)
    ├── Canal 4            → UUID: 0x8174  ← CH4P - CH4N (V2)
    ├── Canal 5            → UUID: 0x8175  ← CH5P - CH5N (V3)
    ├── Canal 6            → UUID: 0x8176  ← CH6P - CH6N (V4)
    ├── Canal 7            → UUID: 0x8177  ← CH7P - CH7N (V5)
    └── Canal 8            → UUID: 0x8178  ← CH8P - CH8N (V6)
```

### Formato de Datos BLE

Cada notificación BLE contiene muestras del ADC de 24 bits:

```
┌─────────────────────────────────────────────────────┐
│  BLE Notification Payload                           │
├──────────┬──────────┬──────────┬───────────────────┤
│ Byte 0-2 │ Byte 3-5 │ Byte 6-8 │ ...               │
│ Sample 0 │ Sample 1 │ Sample 2 │ (24-bit signed)   │
└──────────┴──────────┴──────────┴───────────────────┘

Cada muestra:
- Tipo: Entero con signo de 24 bits (complemento a 2)
- Rango: -8,388,608 a +8,388,607 (−2²³ a 2²³−1)
- Resolución: 24-bit ADC del ADS1298
- Byte order: Little-endian
- Muestras por paquete: ~7 (limitado por MTU BLE de ~20 bytes)
```

### Derivación de 12 Derivaciones EKG

A partir de los 8 canales BLE crudos, el visor web calcula las 12 derivaciones estándar:

| Derivación | Fórmula | Fuente |
|-----------|---------|--------|
| **I** | Canal 1 directo | `0x8171` |
| **II** | Canal 2 directo | `0x8172` |
| **III** | II − I | Calculado |
| **aVR** | −(I + II) / 2 | Calculado |
| **aVL** | I − II/2 | Calculado |
| **aVF** | II − I/2 | Calculado (**corregido en Fase 1**) |
| **V1** | Canal 3 directo | `0x8173` |
| **V2** | Canal 4 directo | `0x8174` |
| **V3** | Canal 5 directo | `0x8175` |
| **V4** | Canal 6 directo | `0x8176` |
| **V5** | Canal 7 directo | `0x8177` |
| **V6** | Canal 8 directo | `0x8178` |

### Flujo de Conexión BLE

```
1. Advertising: El Holter anuncia como "IoT Holter" con servicio 0x805B
2. Scan: El cliente BLE escanea y filtra por nombre "IoT Holter"
3. Connect: Se establece conexión BLE
4. Discover Services: El cliente descubre el servicio 0x805B
5. Discover Characteristics: Se descubren las 8 características (0x8171-0x8178)
6. Subscribe: El cliente habilita notificaciones en cada característica
7. Data Flow: El Holter envía muestras ADC continuamente vía notificaciones
```

---

## 🔄 Flujo de Datos

### Diagrama End-to-End: Hardware → Visualización

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FLUJO DE DATOS — END TO END                       │
└──────────────────────────────────────────────────────────────────────┘

    ┌─────────────┐
    │  ELECTRODOS  │ ─── Señal bioeléctrica del paciente (µV)
    │  (10 leads)  │
    └──────┬──────┘
           │ Señal analógica
           ▼
    ┌─────────────┐
    │  ADS1298     │ ─── AFE: Amplificación + ADC 24-bit, 8 canales
    │  (AFE)       │     Muestreo simultáneo, ganancia programable
    └──────┬──────┘
           │ SPI (MISO, MOSI, SCLK, CS, DRDY)
           ▼
    ┌─────────────┐
    │  nRF52832    │ ─── MCU: Lee datos SPI → Empaqueta en BLE
    │  (Firmware)  │     Filtro LP opcional (FIR, CMSIS DSP)
    └──────┬──────┘
           │ BLE Notifications (8 características × ~7 muestras)
           ▼
    ┌─────────────────────────────────────────────────────────────┐
    │                    CLIENTES BLE                              │
    │                                                             │
    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
    │  │ App Móvil    │  │ Visor Web    │  │ BLE Logger       │  │
    │  │ (ecg-broker) │  │ (web_ble_ecg)│  │ (ble_logger_db)  │  │
    │  │              │  │              │  │                  │  │
    │  │ BLE → Parse  │  │ BLE → Parse  │  │ noble → Parse    │  │
    │  │  ↓           │  │  ↓           │  │  ↓               │  │
    │  │ Derivar 12   │  │ Derivar 12   │  │ Almacenar raw    │  │
    │  │ derivaciones │  │ derivaciones │  │ en MongoDB       │  │
    │  │  ↓           │  │  ↓           │  └──────────────────┘  │
    │  │ WS local +   │  │ Canvas ×13   │                        │
    │  │ Socket.IO    │  │ (SmoothieJS) │                        │
    │  │ remoto       │  │              │                        │
    │  └──────┬───────┘  └──────────────┘                        │
    └─────────┼──────────────────────────────────────────────────┘
              │ WebSocket / Socket.IO
              ▼
    ┌─────────────────────────────────────┐
    │  BACKEND (hrzmed_wss)               │
    │                                     │
    │  1. JWT Authentication              │
    │  2. Rate Limiting (IP + conexión)   │
    │  3. Validación ECG médica           │
    │     - Rango ADC 24-bit             │
    │     - Channel IDs válidos          │
    │     - Tamaño de mensaje            │
    │     - Bloqueo PII                  │
    │  4. Broadcast a monitores          │
    │  5. Almacenamiento MongoDB         │
    │                                     │
    └──────────┬──────────────────────────┘
               │
               ▼
    ┌─────────────────────────────────────┐
    │  EDGE AI (opcional)                 │
    │                                     │
    │  Keras model → Clasificación        │
    │  Normal / Anormal                   │
    │  Deploy: K8s Deployment/DaemonSet   │
    └─────────────────────────────────────┘
```

### Formato de Mensajes WebSocket (Backend)

```json
// ECG Data
{
  "type": "ecg_data",
  "deviceId": "holter-001",
  "channelId": "8171",
  "samples": [123456, -654321, 789012],
  "timestamp": 1715788800000,
  "sequenceNumber": 42
}

// Device Status
{
  "type": "device_status",
  "deviceId": "holter-001",
  "status": "online",
  "batteryLevel": 85
}

// Patient Info
{
  "type": "patient_info",
  "patientId": "P-001",
  "firstName": "Juan",
  "lastName": "García"
}
```

---

## ⚙ Configuración del Entorno de Desarrollo

### Requisitos Generales

| Herramienta | Versión Mínima | Uso |
|-------------|---------------|-----|
| Node.js | 18+ | Backend, apps Ionic, BLE logger |
| npm | 9+ | Gestión de paquetes |
| Docker & Docker Compose | 20+ / 2.0+ | Despliegue del backend |
| Git | 2.30+ | Control de versiones |
| ARM GCC Toolchain | 9+ | Compilación del firmware |
| nRF5 SDK | 13.0.0 | SDK del firmware (incluido en repo) |
| Segger J-Link | Última | Programación/debug del nRF52832 |
| KiCad | 6+ | Edición del PCB (LDL1A) |
| Python | 3.8+ | Edge AI (Keras/TensorFlow) |

---

### 1. Firmware (`HRZ_IECG1A_firmware/` y `HZM_IoT_Holter_Firmware_v2.0/`)

#### Prerrequisitos

```bash
# Instalar ARM GCC Toolchain
sudo apt-get install gcc-arm-none-eabi

# Instalar nRF Command Line Tools (incluye nrfjprog y mergehex)
# Descargar desde: https://www.nordicsemi.com/Products/Development-tools/nrf-command-line-tools

# Verificar instalación
arm-none-eabi-gcc --version
nrfjprog --version
```

#### Compilación (Firmware v1)

```bash
cd HRZ_IECG1A_firmware/HRZ_IoT_Holter_BLE

# Editar Makefile: ajustar SDK_ROOT al path del nRF5 SDK incluido
# SDK_ROOT := ../../nRF5_SDK_13.0.0_04a0bfd

make clean
make

# Flash al dispositivo (con J-Link conectado)
make flash
make flash_softdevice  # Primera vez: flashear SoftDevice S132
```

#### Compilación (Firmware v2 — C++)

```bash
cd HZM_IoT_Holter_Firmware_v2.0

# Similar proceso con Makefile adaptado para C++
make clean
make
make flash
```

#### Configuración de Hardware

- **Pines SPI** (ADS1298 → nRF52832): Definidos en `config/custom_board.h`
- **SoftDevice**: S132 v4.0.2 (BLE central + peripheral)
- **Clock**: LFCLK externo de 32.768 kHz

---

### 2. App Móvil — ECG Broker (`ecg-broker/`)

```bash
cd ecg-broker

# Instalar dependencias
npm install

# Desarrollo en navegador (sin BLE)
ionic serve

# Build para Android
ionic cap build android
# Abrir en Android Studio: android/

# Build para iOS
ionic cap build ios
# Abrir en Xcode: ios/App/
```

**Nota**: BLE y WebSocket Server requieren dispositivo físico (no funcionan en emulador).

#### Plugins Nativos Requeridos

- `cordova-plugin-ble-central` — Escaneo y conexión BLE
- `cordova-plugin-websocket-server` — WS Server local en puerto 8888
- `cordova-plugin-networkinterface` — Obtener IP WiFi del dispositivo

---

### 3. Visor Web BLE (`web_ble_ecg/`)

```bash
cd web_ble_ecg

# Instalar dependencias
npm install

# Desarrollo
npm run dev        # Servidor de desarrollo con hot reload
npm run build      # Build de producción

# Abrir en Chrome (requiere HTTPS o localhost para Web Bluetooth)
# Ir a: https://localhost:<port>
```

**Requisitos del navegador**:
- Chrome 56+ (Web Bluetooth API)
- HTTPS obligatorio (excepto localhost)
- Flag `chrome://flags/#enable-web-bluetooth` habilitado (si es necesario)

---

### 4. Backend WebSocket Server (`hrzmed_wss/`)

#### Con Docker (Recomendado)

```bash
cd hrzmed_wss

# Copiar y configurar variables de entorno
cp .env.example .env
# Editar .env: configurar JWT_SECRET, contraseñas MongoDB, etc.

# Generar JWT_SECRET seguro
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Levantar todos los servicios
docker-compose up -d

# Verificar estado
curl http://localhost:3000/health

# Ver logs
docker-compose logs -f websocket-server
```

#### Sin Docker (Desarrollo)

```bash
cd hrzmed_wss

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env

# Iniciar MongoDB localmente
mongod --dbpath /data/db

# Iniciar servidor
npm run dev           # Con nodemon (auto-reload)
# o
node index.js         # Directo

# Ejecutar tests
npm test              # 34 tests (12 auth + 22 validator)
```

#### Generar Tokens JWT para Testing

```bash
# Token de dispositivo Holter
JWT_SECRET=<tu_secret> node scripts/generate-token.js --role device --deviceId holter-001

# Token de monitor
JWT_SECRET=<tu_secret> node scripts/generate-token.js --role monitor --userId monitor-001

# Token de administrador
JWT_SECRET=<tu_secret> node scripts/generate-token.js --role admin --userId admin-001
```

#### Variables de Entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `PORT` | `3000` | Puerto del WebSocket server |
| `NODE_ENV` | `development` | Entorno de ejecución |
| `MONGO_URI` | `mongodb://localhost:27017/hrzmed` | URI de MongoDB |
| `JWT_SECRET` | — | **Requerido**. Clave para firmar JWT |
| `JWT_ALGORITHM` | `HS256` | Algoritmo de firma |
| `JWT_MAX_AGE` | `24h` | Tiempo de expiración del token |
| `AUTH_ENABLED` | `true` | Habilitar/deshabilitar auth |
| `MAX_CONNECTIONS_PER_IP` | `10` | Límite de conexiones por IP |
| `MAX_MESSAGES_PER_SECOND` | `50` | Rate limit de mensajes |
| `MAX_AUTH_FAILURES_PER_IP` | `5` | Intentos antes de ban |
| `BAN_DURATION_MS` | `900000` | Duración del ban (15 min) |

---

### 5. BLE Logger para Edge (`ble_logger_db/`)

```bash
cd ble_logger_db

# Requiere hardware BLE compatible (no virtual)
# Diseñado para Jetson Nano / Raspberry Pi / Linux con BLE

# Instalar dependencias (noble requiere bluetooth-hci-socket)
sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev
npm install

# Iniciar MongoDB local
mongod --dbpath /data/db

# Ejecutar logger
sudo node index.js   # sudo requerido para acceso BLE en Linux
```

---

### 6. Edge AI (`Edge-AI-ECG-Jupyter-Notebook/`)

```bash
cd Edge-AI-ECG-Jupyter-Notebook

# Crear entorno virtual
python3 -m venv venv
source venv/bin/activate

# Instalar dependencias
pip install keras tensorflow numpy pillow

# Ejecutar inferencia
python main.py   # Procesa imágenes en test/

# Deploy en Kubernetes
kubectl apply -f deployment.yaml    # Deployment (1 réplica)
kubectl apply -f daemonSet.yaml     # DaemonSet (todas las nodes)
```

---

## ✅ Mejoras Implementadas (Fases 1-3)

### Fase 1 — Corrección del Bug Crítico de aVF

**Problema**: La derivación aVF se calculaba incorrectamente en el visor web, lo que podía llevar a diagnósticos erróneos de patologías de la pared inferior del corazón.

| Aspecto | Antes (Bug) | Después (Corregido) |
|---------|-------------|---------------------|
| Fórmula | `aVF = II - II/2` | `aVF = II - I/2` |
| Archivo | `BLEManager.ts:137` | `this.channel_2[i] - (this.channel_1[i])/2` |
| Alcance | `BLEManager.ts` + `Socket.ts` | Corregido en ambos archivos |
| Impacto | Derivación aVF mostraba valores incorrectos | Cálculo conforme al estándar médico |

**Archivos modificados**:
- `web_ble_ecg/src/BLEManager.ts` — Modo BLE directo
- `web_ble_ecg/src/Socket.ts` — Modo sink (Socket.IO)

---

### Fase 2 — Seguridad Básica del Backend

Se implementó un sistema de seguridad completo para el servidor WebSocket (`hrzmed_wss/`):

#### Autenticación JWT
- 3 métodos de entrega del token (query param, Authorization header, Sec-WebSocket-Protocol)
- Verificación durante el HTTP upgrade handshake (antes de la conexión WebSocket)
- Roles: `device`, `monitor`, `admin` con permisos diferenciados
- Utilidad CLI para generar tokens (`scripts/generate-token.js`)

#### Validación de Datos Médicos
- Validación de rango ADC de 24 bits para muestras ECG
- Whitelist de channel IDs BLE (0x8171-0x8178)
- Límite de tamaño de mensaje (64KB) para prevenir DoS
- Bloqueo de PII (SSN, tarjetas de crédito, cuentas bancarias)
- Validación de tipos de mensaje contra lista blanca

#### Rate Limiting
- Límite de conexiones por IP (default: 10)
- Límite de mensajes por segundo por conexión (default: 50)
- Ban automático tras 5 fallos de autenticación (15 min)

#### Logging Estructurado
- Winston con formatos JSON y metadatos
- Eventos de seguridad dedicados (`logger.security()`)
- Eventos médicos dedicados (`logger.medical()`)
- Rotación de archivos en producción

#### Testing
- **34 tests** pasando exitosamente:
  - 12 tests de autenticación (`tests/auth.test.js`)
  - 22 tests de validación ECG (`tests/ecgValidator.test.js`)
- Framework: `node:test` nativo (sin dependencias externas)

#### Configuración Externalizada
- Todas las variables sensibles en `.env` (excluido de git)
- `.env.example` como plantilla
- `docker-compose.yml` actualizado con todas las variables

**Documentación detallada**: Ver [`hrzmed_wss/SECURITY.md`](hrzmed_wss/SECURITY.md)

---

### Fase 3 — Refactorización del Firmware

Se eliminó la duplicación de código masiva en el firmware v1 (`HRZ_IECG1A_firmware/`):

#### Problema Original
El código del firmware contenía bloques repetidos para cada uno de los 8 canales del ADS1298, con funciones, variables y lógica de BLE copiada 8 veces con solo cambios en el índice del canal.

#### Mejoras Implementadas

| Aspecto | Antes | Después |
|---------|-------|---------|
| Funciones ADS1298 | 8 funciones idénticas por operación | Arrays + loops con índice de canal |
| Variables BLE | 8 conjuntos de variables globales | Arrays indexados |
| Servicio ECG BLE | 8 bloques de init repetidos | Loop de inicialización |
| Notificaciones | 8 handlers separados | Handler unificado parametrizado |
| Mantenibilidad | Cambio → modificar 8 lugares | Cambio → modificar 1 lugar |

#### Archivos Refactorizados
- `HRZ_ADS1298.c/.h` — Driver con arrays de canales
- `HRZ_ecg_service.c/.h` — Servicio BLE con inicialización en loop
- `HRZ_ble.c/.h` — Stack BLE con estructura unificada
- `main.c` — Simplificado con la nueva API

---

## 🚀 Próximos Pasos y Mejoras Futuras

### Prioridad Alta

| # | Mejora | Componente | Descripción |
|---|--------|-----------|-------------|
| 1 | **Almacenamiento ECG en MongoDB** | `hrzmed_wss` | Implementar Mongoose schemas para persistir datos ECG validados. Actualmente solo se validan y reenvían |
| 2 | **Encriptación BLE** | Firmware | Habilitar BLE Security Mode 1 Level 3 (encriptación autenticada) entre Holter y clientes |
| 3 | **Autenticación Socket.IO** | `ecg-broker`, `web_ble_ecg` | Las conexiones Socket.IO al backend no incluyen autenticación. Integrar tokens JWT |
| 4 | **Configuración centralizada** | Todos | Eliminar IPs hardcodeadas (`144.202.5.9`, `syxsens.com`) y reemplazar con variables de entorno |
| 5 | **Tests del firmware** | Firmware | Implementar tests unitarios para módulos de firmware usando CppUTest o Unity |

### Prioridad Media

| # | Mejora | Componente | Descripción |
|---|--------|-----------|-------------|
| 6 | **Migración Ionic 3 → 6** | `HRZ_Ionic_IoT_Holter_App` | La app v1 usa Ionic 3 (deprecated). Migrar o consolidar con ecg-broker |
| 7 | **Pipeline AI integrado** | `Edge-AI-ECG-Jupyter-Notebook` | Reemplazar clasificación por imagen con análisis directo de señales ECG (series temporales) |
| 8 | **Rate limiting distribuido** | `hrzmed_wss` | Migrar de Maps en memoria a Redis para soportar múltiples instancias |
| 9 | **Refresh tokens** | `hrzmed_wss` | Implementar rotación automática de tokens JWT con refresh tokens |
| 10 | **CI/CD Pipeline** | Todos | GitHub Actions para tests automatizados, linting, build y deploy |

### Prioridad Baja

| # | Mejora | Componente | Descripción |
|---|--------|-----------|-------------|
| 11 | **mTLS para dispositivos** | `hrzmed_wss`, Firmware | Certificados mutuos TLS para autenticación de dispositivos IoT |
| 12 | **Compliance HIPAA** | Backend | Auditoría completa de acceso, encriptación en reposo de datos de pacientes |
| 13 | **UI/UX mejorada** | `web_ble_ecg`, `ecg-broker` | Diseño responsive, modo oscuro, selector de derivaciones, zoom temporal |
| 14 | **Alertas en tiempo real** | Backend + AI | Notificaciones automáticas ante arritmias detectadas por el modelo AI |
| 15 | **Documentación de API** | `hrzmed_wss` | Swagger/OpenAPI para documentar endpoints WebSocket y REST |

### Deuda Técnica Conocida

- [ ] `web_ble_ecg`: Código repetitivo para crear 13 canvas de derivaciones
- [ ] `ecg-broker`: Código repetitivo para suscribirse a 8 características BLE
- [ ] `web_ble_ecg`: `Socket.ts` usa `withCredentials: false` (riesgo CORS)
- [ ] `ble_logger_db`: URL de MongoDB hardcodeada (`mongodb://localhost:27017/`)
- [ ] `hrzmed_wss`: Logs de producción requieren directorio `/var/log/hrzmed/` preexistente
- [ ] Variables globales en firmware v1 (mejorado pero no eliminado)
- [ ] Edge AI usa clasificación basada en imágenes en vez de series temporales

---

## 📋 Estructura Completa del Repositorio

```
horizon/
├── README.md                           # ← Este documento
├── HRZ_IECG1A_firmware/                # Firmware v1 (C) — Refactorizado Fase 3
├── HZM_IoT_Holter_Firmware_v2.0/       # Firmware v2 (C++ OOP)
├── LDL1A/                              # Diseño PCB (KiCad)
├── HRZ_Ionic_IoT_Holter_App/           # App móvil v1 (Ionic 3)
├── ecg-broker/                         # App broker v2 (Ionic 6)
├── web_ble_ecg/                        # Visor web BLE — Fix aVF Fase 1
├── hrzmed_wss/                         # Backend WebSocket — Seguridad Fase 2
│   ├── SECURITY.md                     # Documentación de seguridad
│   ├── src/middleware/auth.js          # JWT authentication
│   ├── src/middleware/rateLimiter.js   # Rate limiting
│   ├── src/validators/ecgValidator.js  # Validación ECG médica
│   ├── src/utils/logger.js            # Logging estructurado
│   ├── tests/                          # 34 tests
│   └── docker-compose.yml             # Deploy con Docker
├── ble_logger_db/                      # BLE Logger para edge
├── db_retriever_distributer/           # Recuperador de datos MongoDB
└── Edge-AI-ECG-Jupyter-Notebook/       # Edge AI con Keras
```

---

## 👥 Contribuir

1. Fork del repositorio
2. Crear rama feature: `git checkout -b feature/mi-mejora`
3. Commit de cambios: `git commit -m "Añadir mi mejora"`
4. Push a la rama: `git push origin feature/mi-mejora`
5. Abrir Pull Request

### Convenciones de Commits

```
feat: nueva funcionalidad
fix: corrección de bug
docs: cambios en documentación
refactor: refactorización de código
test: añadir o modificar tests
chore: tareas de mantenimiento
security: mejoras de seguridad
```

---

## 📄 Licencia

Este proyecto es parte del ecosistema Horizon Medical. Consultar las licencias individuales de cada componente.

---

> **Última actualización**: Mayo 2026 — Post Fase 4 (Documentación)  
> **Versión del documento**: 1.0.0
