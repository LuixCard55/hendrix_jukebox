# 🏗️ Arquitectura Técnica - Fase 1

## Descripción General

La Fase 1 implementa un sistema de control de sesiones mediante QR para un jukebox colaborativo. Utiliza Firebase Realtime Database para manejar estados en tiempo real y tokens únicos para evitar múltiples conexiones por mesa.

---

## Stack Tecnológico

| Capa | Tecnología | Por qué |
|------|-----------|--------|
| **Frontend** | HTML5 + CSS3 + Vanilla JS | Sin dependencias, cero latencia |
| **Backend** | Firebase Realtime Database | Tiempo real, sin servidor, gratis hasta 100 conexiones |
| **Autenticación** | Session Tokens + Timestamps | Simple, sin overhead |
| **Hosting** | Vercel / Netlify / Local | Gratis, deployment automático |

---

## Flujo de Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENTE (Browser)                         │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  1. Lee ?mesa=5 de la URL                              │  │
│  │  2. Genera sessionToken único                          │  │
│  │  3. Intenta conectar a Firebase                        │  │
│  └────────────────────────────────────────────────────────┘  │
└─────────────────────┬──────────────────────────────────────┘
                      │ HTTPS
                      │
              ┌───────▼────────┐
              │   FIREBASE     │
              │ Realtime DB    │
              │                │
              │ GET /mesas/5   │ (Verificar estado)
              │ SET /mesas/5   │ (Activar mesa)
              │ ON VALUE       │ (Escuchar cambios)
              └────────────────┘
                      │
        ┌─────────────┴─────────────┐
        │                           │
    ACTIVA ✅                   INACTIVA ❌
    (Conectar)              (Mesa ocupada)
```

---

## Estructura de Datos en Firebase

```
hendrix-jukebox (proyecto)
│
└── Realtime Database
    │
    └── mesas (nodo raíz)
        │
        ├── 1 (mesa)
        │   ├── estado: "activa" | "inactiva"
        │   ├── sessionToken: "sess_abc123_1234567890"
        │   ├── lastActivity: 1234567890 (timestamp)
        │   ├── createdAt: 1234567800 (timestamp)
        │   ├── activationTime: 1234567850 (timestamp)
        │   └── dispositivos (mapa de sesiones activas)
        │       └── sess_abc123_1234567890 (sessionToken)
        │           ├── conectadoEn: 1234567850
        │           └── userAgent: "Mozilla/5.0..."
        │
        ├── 2 (mesa)
        │   ├── estado: "inactiva"
        │   └── lastActivity: 1234567700
        │
        ├── 3 (mesa)
        │   └── ... (similar)
        │
        └── ... (más mesas)
```

### Explicación de campos:

| Campo | Tipo | Propósito |
|-------|------|----------|
| `estado` | string | "activa" o "inactiva" |
| `sessionToken` | string | Token único de la sesión (previene múltiples accesos) |
| `lastActivity` | number | Timestamp Unix (ms) del último evento |
| `createdAt` | number | Timestamp Unix (ms) de creación de la mesa |
| `activationTime` | number | Timestamp Unix (ms) de la última activación |
| `dispositivos` | object | Mapa de todos los dispositivos/sesiones activas |
| `conectadoEn` | number | Timestamp del dispositivo conectado |
| `userAgent` | string | Información del navegador (para debugging) |

---

## Lógica de Sesiones

### Generación de Token

```javascript
function generateSessionToken() {
    return 'sess_' + Math.random().toString(36).substr(2, 9) + '_' + Date.now();
}

// Ejemplo: sess_a1b2c3d4_1716307890000
```

**Por qué este formato:**
- `sess_` → Prefijo identificable
- `random()` → Evita colisiones
- `Date.now()` → Timestamp incluido en el token

---

### Ciclo de Vida de una Sesión

```
1. INICIO
   └─► Usuario escanea QR
       └─► URL recibida: ?mesa=5

2. LECTURA
   └─► Aplicación lee parámetro ?mesa
       └─► Verifica que no sea null/undefined

3. CONSULTA FIREBASE
   └─► GET /mesas/5
       ├─► Si NO existe → crear nueva
       ├─► Si existe e INACTIVA → reutilizar
       └─► Si existe e ACTIVA → verificar expiración

4. VALIDACIÓN
   ├─► Si sesión anterior < 10 min → RECHAZAR (Mesa ocupada)
   └─► Si sesión anterior > 10 min → LIMPIAR y activar nueva

5. ACTIVACIÓN
   └─► SET /mesas/5 con:
       ├─► estado: "activa"
       ├─► sessionToken: "sess_..." (nuevo)
       ├─► lastActivity: ahora
       └─► dispositivos: { sess_... }

6. MONITOR
   ├─► Cada 1 segundo: actualizar timer visual
   ├─► Si pasa 10 min → EXPIRACIÓN
   └─► ON VALUE listener: detectar cambios externos

7. EXPIRACIÓN
   └─► sessionExpiryTime <= ahora
       └─► SET /mesas/5 a:
           ├─► estado: "inactiva"
           └─► lastActivity: ahora

8. LIMPIEZA
   └─► beforeunload → limpiar sesión
       └─► visibilitychange → notificar
```

---

## Flujos de Control Principal

### Flujo 1: Acceso Exitoso

```
URL: ?mesa=5
     │
     ├─ firebaseConfig válido? ✓
     │
     ├─ Firebase conectado? ✓
     │
     ├─ ?mesa= existe? ✓
     │
     ├─ /mesas/5 existe? ✓
     │ └─ ¿Está activa? ✓
     │   └─ ¿Sesión expirada (>10min)? ✓
     │
     ├─ Crear sessionToken único
     │
     ├─ SET /mesas/5
     │
     └─ Mostrar: ✅ Conectado
```

### Flujo 2: Mesa Ocupada

```
URL: ?mesa=6
     │
     ├─ Firebase conectado? ✓
     │
     ├─ /mesas/6 existe? ✓
     │ └─ ¿Está activa? ✓
     │   └─ ¿Sesión RECIENTE? ✓ (< 10 min)
     │
     └─ Mostrar: ❌ Mesa Ocupada
```

### Flujo 3: Error de Configuración

```
URL: ?mesa=7
     │
     ├─ firebaseConfig válido? ✗
     │ └─ apiKey === "YOUR_API_KEY"
     │
     └─ Mostrar: ❌ Error Configuración
```

---

## Componentes Clave del Código

### 1. Inicialización

```javascript
async function initializeFirebase() {
    // Valida firebaseConfig
    // Importa SDKs
    // Lee parámetro ?mesa
    // Llama a checkAndActivateMesa()
}
```

**Ubicación en código:** Línea ~420  
**Responsabilidad:** Entry point principal

---

### 2. Verificación y Activación

```javascript
async function checkAndActivateMesa(mesaId) {
    // GET /mesas/{mesaId}
    // Evalúa: ¿Activa? ¿Expirada?
    // SET nuevos datos
    // Inicia timers
    // Configura listeners
}
```

**Ubicación:** Línea ~450  
**Responsabilidad:** Lógica central de sesiones

---

### 3. Timer de Cuenta Regresiva

```javascript
function updateCountdownTimer() {
    // Calcula tiempo restante
    // Actualiza DOM cada 1 segundo
    // Detecta expiración
}
```

**Ubicación:** Línea ~250  
**Responsabilidad:** UI reactiva

---

### 4. Limpieza de Sesión

```javascript
function clearSession() {
    // Cancela todos los intervals
    // SET mesa a inactiva
    // Limpia variables globales
}
```

**Ubicación:** Línea ~330  
**Responsabilidad:** Teardown correcto

---

## Patrones de Diseño Utilizados

### 1. Observer Pattern
```javascript
// Escucha cambios en tiempo real
onValue(mesaRef, (snapshot) => {
    // Reacciona a cambios
});
```

### 2. State Management
```javascript
let currentMesa = null;
let sessionToken = null;
let sessionExpiryTime = null;
// Simula un pequeño estado global
```

### 3. Timer-based Expiration
```javascript
const SESSION_TIMEOUT_MS = 10 * 60 * 1000;
// Configurable, fácil de cambiar
```

### 4. Progressive Enhancement
```javascript
// Primero valida config
// Luego conecta a Firebase
// Luego activa sesión
// Luego muestra UI
```

---

## Consideraciones de Seguridad

### Actual (Desarrollo):
- ✅ Tokens en URL? NO, en sesión del navegador
- ✅ Credenciales en Firebase? SÍ, pero es CDN público (se revela igual)
- ✅ CORS? Manejado por Firebase
- ⚠️ Sin autenticación real? CORRECTO para acceso público

### Necesario para Producción:
- [ ] Reglas de seguridad en Realtime Database
- [ ] Rate limiting en Firebase
- [ ] HTTPS forzado
- [ ] Validación de origen (CORS)
- [ ] Rotar credenciales regularmente

---

## Performance

### Optimizaciones Implementadas:

1. **Sin frameworks pesados**
   - Vanilla JS = 0 ms de overhead
   - Total bundle: ~12 KB (HTML + inline JS/CSS)

2. **Conexión única a Firebase**
   - Reutiliza la misma conexión
   - No duplica listeners

3. **Timer eficiente**
   - 1 interval por sesión (no por elemento)
   - Cancela cuando no es necesario

4. **Lazy loading de SDKs**
   - Firebase solo se carga cuando se necesita
   - Via CDN (caché global)

### Métrica esperada:
- Tiempo de carga: < 500 ms
- Tiempo a "Conectado": < 2 segundos
- Uso de memoria: < 15 MB
- Consumo de banda: < 100 KB / sesión

---

## Puntos de Extensión para Fase 2

Estos son los lugares donde se conectará la Fase 2:

```javascript
// Después de "Conectado exitoso", agregar:

1. Listeners para cambios en cola
   onValue(ref(db, `mesas/${mesaId}/cola`), ...)

2. Botón "Ir a Playlist"
   btnGoToPlaylist.addEventListener('click', () => {
       // Navegar a playlist.html
   })

3. Sincronización de búsqueda
   // En index.html o playlist.html
   set(ref(db, `busquedas/${sessionToken}`), ...)
```

---

## Debugging

### Habilitar logs (opcional):

Agrega esto al inicio del `<script>`:

```javascript
const DEBUG = true;

function log(msg, data) {
    if (DEBUG) {
        console.log(`[HENDRIX] ${msg}`, data || '');
    }
}

// Uso:
log('Mesa conectada', { mesa: currentMesa });
```

### Acceder a Firebase desde consola:

```javascript
// En DevTools Console (F12):
db  // Ver instancia de database
currentMesa  // Mesa actual
sessionToken  // Token actual
```

---

## Diagrama de Estados

```
        START
          │
          ▼
    ┌──────────────┐
    │  LOADING     │ (Firebase conectando)
    └──────┬───────┘
           │
      ┌────┴────┐
      │          │
   ERROR      CHECKING
      │          │
      │          ▼
      │      ┌──────────────┐
      │      │ MESA OCUPADA │ (Otro device activo)
      │      └──────┬───────┘
      │             │
      │      ┌──────▼──────┐
      │      │  ACTIVATED  │ (Sesión activa) ◄──┐
      │      └──────┬──────┘                    │
      │             │                           │
      │             ├─ Timer                    │
      │             │ countdowns                │
      │             │ (10 min)                  │
      │             │                           │
      │             ▼                           │
      │      ┌──────────────┐                   │
      │      │  EXPIRING    │ ──── RENEW ──────┘
      │      └──────┬───────┘ (Usuario activo)
      │             │
      │             ▼
      │      ┌──────────────┐
      └─────►│  INACTIVE    │ (Sesión terminada)
             └──────────────┘
```

---

## Roadmap Futuro

### Fase 2: Cola y Reproducción
- Pantalla de bar (reproductor)
- Búsqueda de canciones
- Cola colaborativa

### Fase 3: Inteligencia
- Detección de géneros
- Autocompletado de cola
- Learning de preferencias

### Fase 4: Admin
- Panel de control
- Estadísticas
- Exportación de playlists

---

**Versión:** 1.0 (Fase 1)  
**Última actualización:** Mayo 2026  
**Mantenedor:** Equipo Hendrix
