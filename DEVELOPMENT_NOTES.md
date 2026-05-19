# 📝 Notas de Desarrollo - Futuras Fases

## Plan General

```
Fase 1 ✅ (Completada)
├─ QR + Sesiones + Firebase
└─ Duración: 1 semana

Fase 2 ⏳ (Próxima)
├─ Búsqueda + Cola + Reproductor
└─ Duración: 1-2 semanas

Fase 3 ⏳
├─ Géneros + Auto-completion
└─ Duración: 1-2 semanas

Fase 4 ⏳
├─ Admin + Estadísticas + Export
└─ Duración: 1 semana
```

---

## Fase 2: Sistema de Búsqueda, Cola y Reproducción

### Archivos a Crear
- `playlist.html` - Vista de cliente con búsqueda y cola
- `bar.html` - Pantalla grande del bar (reproductor)
- `api.js` - Funciones compartidas de Firebase
- `youtube-helper.js` - Funciones de YouTube API

### Nuevos Nodos en Firebase

```json
{
  "mesas": {
    "N": {
      // ...existente...
      "cola": {
        "1": {
          "idYoutube": "dQw4w9WgXcQ",
          "titulo": "Never Gonna Give You Up",
          "artista": "Rick Astley",
          "duracion": 213,
          "portada": "https://...",
          "agregadoPor": "cliente-1",
          "agregatEn": 1234567890,
          "estado": "pendiente|reproduciendo|completada"
        }
      },
      "estadoReproduccion": {
        "cancionActual": "1",
        "tiempoTranscurrido": 45,
        "estado": "reproduciendo|pausa|detenida",
        "ultimaActualizacion": 1234567890
      }
    }
  },
  "generos": {
    "rock": { "cancionesTotales": 15, "veces": 3 },
    "reggaeton": { "cancionesTotales": 2, "veces": 1 }
  }
}
```

### APIs a Integrar
1. **YouTube Data API v3**
   - Buscar canciones
   - Obtener metadatos
   - Obtener IDs de videos
   - Límite: 10,000 requests/día (GRATIS)

2. **Last.fm API** (Alternativa)
   - Detectar géneros
   - Información de artistas
   - Límite: 120 requests/min (GRATIS)

### Funcionalidades Fase 2

#### En cliente (playlist.html):
```javascript
// 1. Búsqueda
async function searchSongs(query) {
    // Llamar a YouTube Data API
    // Retornar [{ id, title, artist, image }, ...]
}

// 2. Agregar a cola
async function addToQueue(songId, mesaId) {
    // SET /mesas/{mesaId}/cola/{timestamp}
    // Actualizar estadísticas de género
}

// 3. Ver cola en tiempo real
onValue(ref(db, `mesas/${mesaId}/cola`), (snapshot) => {
    // Actualizar lista visible
    // Mostrar orden de reproducción
})

// 4. Remover de cola (si es el que agregó)
async function removeFromQueue(mesaId, queueId) {
    // SET /mesas/{mesaId}/cola/{queueId} = null
}
```

#### En bar (bar.html):
```javascript
// 1. Reproductor automático
async function playNextSong() {
    // GET primera canción de cola
    // Reproducir en YouTube Player
    // SET estado = "reproduciendo"
    // Mover a siguiente cuando termine
}

// 2. Listener de cambios de cola
onValue(ref(db, `mesas/${mesaId}/cola`), (snapshot) => {
    // Si cola vacía → buscar canciones automáticas
    // Si hay nueva canción → mostrar avance
})

// 3. Pantalla de información
// Mostrar:
// - Portada de canción actual
// - Nombre + Artista
// - Barra de progreso
// - Próximas 5 canciones en cola
```

### Estructura de Proyecto Fase 2

```
hendrix_jukebox/
├── index.html           (Fase 1: Control de mesa)
├── playlist.html        (NUEVO: Búsqueda + Agregar)
├── bar.html            (NUEVO: Reproductor grande)
├── assets/
│   ├── style.css       (Estilos compartidos)
│   ├── firebase-api.js (Funciones de DB)
│   ├── youtube-api.js  (Funciones de YouTube)
│   └── utils.js        (Funciones útiles)
├── docs/
│   ├── README.md
│   ├── SETUP_FIREBASE.md
│   ├── ARCHITECTURE.md
│   ├── TESTING.md
│   └── DEVELOPMENT_NOTES.md
└── .env.example        (Template de variables)
```

### Configuración YouTube API

**Paso a paso:**
1. Ve a https://console.cloud.google.com
2. Crea un nuevo proyecto
3. Activa "YouTube Data API v3"
4. Crea credenciales: API Key (pública)
5. Guarda la key en tu `index.html` o `.env`

**Limite gratuito:**
- 10,000 units/día
- 1 búsqueda = 100 units
- = ~100 búsquedas/día (suficiente)

### Considera en Fase 2

```javascript
// Puntos de decisión:

// 1. ¿Autorizar reproducción de YouTube en el bar?
//    - Opción A: Usar YouTube IFrame (pero autoplay está limitado)
//    - Opción B: Usar audio de YouTube (mp3 descargado)
//    - Recomendación: Opción A con interacción manual inicial

// 2. ¿Filtrar canciones automáticamente?
//    - Opción A: Mostrar advertencia si cambia género
//    - Opción B: Bloquear directamente
//    - Recomendación: Opción A para MVP

// 3. ¿Limitar cola por cliente?
//    - Opción A: Sin límite (caos)
//    - Opción B: Máximo 3 canciones por mesa
//    - Recomendación: Opción B

// 4. ¿Detectar géneros cómo?
//    - Opción A: Tags de YouTube (inconsistente)
//    - Opción B: API de Last.fm (mejor precisión)
//    - Recomendación: Opción B
```

---

## Fase 3: Inteligencia Artificial (Géneros + Auto-completion)

### Funcionalidades

```javascript
// 1. Aprendizaje de preferencias
async function recordGenrePreference(mesaId, genre) {
    // Incrementar contador de género
    // POST /generos/{genre}/{ veces: +1 }
}

// 2. Género predominante
async function getMainGenreOfNight() {
    // Sumar todos los géneros del día
    // Retornar el que más aparece
}

// 3. Auto-sugerencias cuando cola vacía
async function suggestNextSongs(genre, avoid = []) {
    // Buscar en YouTube: "{genre} music"
    // Filtrar canciones ya reproducidas
    // Retornar top 5
}

// 4. Estadísticas por hora
async function getGenresByHour() {
    // Agrupar canciones por hora
    // Mostrar cuál hora tuvo qué género
}
```

### Base de Datos Fase 3

```json
{
  "estadisticas": {
    "2026-05-19": {
      "generos": {
        "rock": 15,
        "reggaeton": 3,
        "pop": 8
      },
      "cancionesTopadas": [
        "dQw4w9WgXcQ",  // IDs de canciones
        "..."
      ],
      "por_hora": {
        "20": { "rock": 5, "pop": 2 },
        "21": { "rock": 8, "reggaeton": 3 },
        "22": { "pop": 4, "rock": 2 }
      }
    }
  }
}
```

---

## Fase 4: Panel Admin + Exportación

### Funcionalidades

```javascript
// 1. Panel admin (protegido con contraseña)
async function loginAdmin(password) {
    // Comparar contra ADMIN_PASSWORD
    // Si correcto → mostrar panel
}

// 2. Controles del encargado
- Ver todas las mesas
- Forzar salida de mesa
- Skip de canción
- Bloquear géneros
- Reset de estadísticas

// 3. Exportar playlist
async function exportPlaylist(formato) {
    // formato: "youtube" | "spotify" | "m3u" | "json"
    // Generar URL de playlist
    // Retornar enlace descargable
}

// 4. Estadísticas
- Gráficos de géneros por hora
- Top 10 canciones más pedidas
- Horarios de mayor actividad
```

### URLs Fase 4

```
/
├── index.html       (Mesa cliente)
├── playlist.html    (Búsqueda cliente)
├── bar.html        (Pantalla bar)
└── admin.html      (Panel admin - protegido)
```

---

## Decisiones Técnicas Pendientes

### 1. Storage de Canciones Reproducidas
- ¿Guardar todas en Firebase (dinero)?
- ¿Guardar en localStorage del cliente?
- **Recomendación:** localStorage + backup en Firebase 1x/hora

### 2. Sincronización de Reproductor
- ¿Usar WebSockets (Firebase)?
- ¿Polling cada N segundos?
- **Recomendación:** Firebase listeners (listeners automáticos)

### 3. Despliegue
- ¿Vercel (recomendado)?
- ¿Netlify?
- ¿Servidor propio?
- **Recomendación:** Vercel (integración GitHub + automático)

---

## Bugs/Mejoras Identificadas Fase 1

- [ ] Verificar qué pasa si cambias ?mesa= en URL después de conectar
- [ ] ¿Debería refrescar automáticamente si la sesión expira?
- [ ] ¿Agregar sonido de "conectado"?
- [ ] ¿Mostrar contador de usuarios activos del bar?

---

## Recursos Útiles

### APIs
- YouTube Data API: https://developers.google.com/youtube/v3
- Last.fm API: https://www.last.fm/api
- Firebase Docs: https://firebase.google.com/docs/database

### Herramientas
- QR Generator: https://www.qr-code-generator.com/
- YouTube IFrame API: https://www.youtube.com/iframe_api
- Spotify API: https://developer.spotify.com/

### Librerías (Opcionales)
```javascript
// Para Fase 2+, considera:
- axios (HTTP requests)
- lodash (utilidades)
- date-fns (manejo de fechas)
```

---

## Estimaciones de Tiempo

| Fase | Task | Horas | Notas |
|------|------|-------|-------|
| 2 | Setup YouTube API | 0.5 | Rápido |
| 2 | Búsqueda funcional | 2 | La mayor complejidad |
| 2 | Cola en Firebase | 1.5 | Ya tiene estructura |
| 2 | Reproductor bar | 2 | Sincronización tricky |
| 2 | Testing | 1 | Casos nuevos |
| **Total Fase 2** | | **7** | 1-2 semanas |

---

## Checklist Antes de Iniciar Fase 2

- [ ] Fase 1 está 100% testeada
- [ ] Todos los documentos están actualizados
- [ ] Código está en Git
- [ ] Decisiones técnicas están validadas
- [ ] YouTube API key obtenida
- [ ] Diseño de UI para playlist.html definido
- [ ] Estructura de datos en Firebase validada

---

**Última actualización:** Mayo 2026  
**Próxima revisión:** Antes de iniciar Fase 2
