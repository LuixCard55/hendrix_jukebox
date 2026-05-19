# 🔥 Configuración de Firebase - Guía Paso a Paso

## ⏱️ Tiempo estimado: 10 minutos

Sigue estos pasos exactos para conectar tu aplicación a Firebase.

---

## Paso 1: Crear un Proyecto en Firebase

1. Ve a **[firebase.google.com](https://firebase.google.com)**
2. Haz clic en **"Ir a la consola"** (esquina superior derecha)
3. Inicia sesión con una cuenta de Google (crea una si no tienes)
4. Haz clic en **"Agregar proyecto"**

![Firebase paso 1](https://imgur.com/placeholder1.png)

### En el formulario:
- **Nombre del proyecto:** `hendrix-jukebox` (o el nombre que prefieras)
- **Aceptar términos:** ✅ Marca ambos
- **Google Analytics:** ❌ Desactiva (no lo necesitamos)
- Haz clic en **"Crear proyecto"**

Espera 30 segundos a que se cree...

---

## Paso 2: Activar Realtime Database

1. En el menú izquierdo, busca **Build** (icono de bloques)
2. Haz clic en **"Realtime Database"**
3. Haz clic en **"Crear base de datos"**

### Configuración:
- **Región:** Selecciona la más cercana a tu ubicación (ej: `us-central1` para Latinoamérica)
- **Modo de seguridad:** Selecciona **"Comenzar en modo de prueba"**
  
⚠️ Importante: En modo de prueba, cualquiera con el código puede escribir. Está bien para desarrollo, pero antes de ir a producción necesitarás reglas de seguridad.

4. Haz clic en **"Habilitar"**

La base de datos se creará. Deberías ver algo como:
```
https://hendrix-jukebox-default-rtdb.firebaseio.com/
```

Copia ese URL, lo necesitarás después.

---

## Paso 3: Obtener tus Credenciales

1. En la esquina superior izquierda, haz clic en el **ícono de engranaje ⚙️** → **"Configuración del proyecto"**

2. En la pestaña **"General"**, baja hasta la sección **"Tus apps"**

3. Haz clic en el ícono **`</>`** (web) para registrar una app web

### En el modal:
- **Alias de la app:** `hendrix` (o lo que prefieras)
- ❌ Desactiva "Also set up Firebase Hosting"
- Haz clic en **"Registrar app"**

4. Copia el bloque de código que aparece. Se verá así:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyDxxx...",
  authDomain: "hendrix-jukebox.firebaseapp.com",
  databaseURL: "https://hendrix-jukebox-default-rtdb.firebaseio.com",
  projectId: "hendrix-jukebox",
  storageBucket: "hendrix-jukebox.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

---

## Paso 4: Reemplazar Credenciales en el Código

1. Abre el archivo **`index.html`** en tu editor de texto (VS Code, Notepad++, etc.)

2. Busca la sección **`CONFIGURACIÓN DE FIREBASE`** (está cerca del comienzo del `<script>`)

3. Reemplaza todo el bloque `firebaseConfig` que está así:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    databaseURL: "YOUR_DATABASE_URL",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_STORAGE_BUCKET",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

...con el que copiaste de Firebase en el paso anterior.

**Ejemplo final (NO uses estos valores, son falsos):**

```javascript
const firebaseConfig = {
    apiKey: "AIzaSyDxxx1111222233334444555566666777",
    authDomain: "hendrix-jukebox.firebaseapp.com",
    databaseURL: "https://hendrix-jukebox-default-rtdb.firebaseio.com",
    projectId: "hendrix-jukebox",
    storageBucket: "hendrix-jukebox.appspot.com",
    messagingSenderId: "123456789012",
    appId: "1:123456789012:web:abcdef1234567890"
};
```

4. **Guarda el archivo** (Ctrl+S o Cmd+S)

---

## Paso 5: Probar la Conexión

### Opción A: Abrir en el navegador
1. Abre el archivo `index.html` directamente en tu navegador
2. Agrega `?mesa=1` al final de la URL en la barra de direcciones
3. Presiona Enter

Deberías ver: **"¡Bienvenido a la mesa!"** en verde

### Opción B: Usar Live Server (VS Code)
1. En VS Code, haz click derecho en `index.html`
2. Selecciona **"Open with Live Server"**
3. Se abrirá automáticamente. Agrega `?mesa=1` a la URL
4. Presiona Enter

### Si ves un error:
- **"Error: Firebase no está configurado"** → Las credenciales no están bien. Revisa el paso 4.
- **"Error de conexión"** → Verifica tu conexión a internet y que Firebase esté activo.
- **En la consola (F12)** ves más detalles del error → Cópialo y búscalo en Google.

---

## Paso 6: Verificar que Funciona en Firebase

1. Ve a [firebase.google.com](https://firebase.google.com) → Tu proyecto → Realtime Database
2. Deberías ver algo como:

```
mesas
  └── 1
      ├── estado: "activa"
      ├── sessionToken: "sess_..."
      ├── lastActivity: 1234567890
      └── ...
```

Si ves esto, ¡Firebase está conectado correctamente! ✅

---

## Paso 7: Generar Códigos QR para Tus Mesas

Ahora necesitas crear URLs con QR para cada mesa:

### URLs de ejemplo:
```
http://localhost:5500/?mesa=1
http://localhost:5500/?mesa=2
http://localhost:5500/?mesa=3
http://localhost:5500/?mesa=4
http://localhost:5500/?mesa=5
```

### Para generar los QR:

1. Ve a **[qr-code-generator.com](https://www.qr-code-generator.com/)**
2. Selecciona **URL** en la izquierda
3. Pega tu URL (ej: `http://localhost:5500/?mesa=1`)
4. Haz clic en "Descargar"
5. Imprime cada QR y ponlo en tu mesa

**Nota:** Cuando despliegues a producción, cambia las URLs a:
```
https://tu-dominio.vercel.app/?mesa=1
https://tu-dominio.com/?mesa=1
```

---

## 🚀 ¡Listo!

Ya tienes:
- ✅ Firebase Realtime Database funcionando
- ✅ Tu aplicación conectada
- ✅ Sistema de sesiones por mesa
- ✅ Base de datos lista para la Fase 2

### Próximos pasos:
1. Prueba con múltiples dispositivos (abre el mismo QR en 2 celulares)
2. Verifica que solo uno se conecte y el otro vea "Mesa ocupada"
3. Espera 10 minutos para ver si la sesión expira automáticamente

---

## 🔒 Seguridad (Importante antes de ir a producción)

Tus credenciales de Firebase están públicas en el HTML. Esto está bien para desarrollo, pero **ANTES de lanzar a producción**, debes:

1. Ir a **Realtime Database** → **Reglas**
2. Reemplazar las reglas de "test mode" con:

```json
{
  "rules": {
    "mesas": {
      "$mesaId": {
        ".read": true,
        ".write": "newData.hasChildren(['estado', 'sessionToken'])"
      }
    }
  }
}
```

3. Haz clic en "Publicar"

Esto es un primer paso. Hablaremos de seguridad más adelante.

---

## 🆘 Si Algo Falla

### Firebase dice "Invalid key name"
→ Asegúrate de que `apiKey` esté completo sin caracteres especiales

### La aplicación dice "Error de conexión"
→ Abre la consola (F12) y mira si hay errores rojos. Búscalos en Google.

### La base de datos no muestra las mesas
→ Actualiza la página y prueba desde la URL `/?mesa=1` nuevamente

### ¿Necesitas más ayuda?
→ Mira la consola de JavaScript (F12 → Pestaña "Console") para ver mensajes de error detallados

---

**¡Felicidades! Ya completaste la Fase 1 de configuración.** 🎸

Próximo: Fase 2 - Sistema de búsqueda y cola de canciones
