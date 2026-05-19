# 🧪 Testing & Validación - Fase 1

## Casos de Testing Funcionales

Use esta lista para validar que todo funciona correctamente:

### Test 1: Acceso con QR Válido ✅

**Objetivo:** Verificar que una mesa nueva se activa correctamente

**Pasos:**
1. Abre `http://localhost:5500/?mesa=1`
2. Espera 2-3 segundos

**Resultado esperado:**
- Punto verde "Conectado"
- Mensaje: "¡Bienvenido a la mesa!"
- Mostrar: Mesa 1, Estado: ACTIVA, Timer contando

**Resultado real:** [   ]

---

### Test 2: Mesa Ocupada ❌

**Objetivo:** Verificar que otro dispositivo no pueda acceder si uno ya está activo

**Pasos:**
1. Abre `http://localhost:5500/?mesa=2` en dispositivo A
2. En dispositivo B (otro navegador, pestaña nueva o móvil), abre la misma URL
3. Espera 2-3 segundos

**Resultado esperado (Dispositivo B):**
- Punto rojo "Error"
- Mensaje: "Mesa ocupada"
- Botón "Reintentar"

**Resultado real:** [   ]

---

### Test 3: Timeout de Sesión

**Objetivo:** Verificar que la sesión expira después de 10 minutos

**Pasos:**
1. Abre `http://localhost:5500/?mesa=3`
2. Observa el timer de sesión
3. Espera 10 minutos (o modifica `SESSION_TIMEOUT_MS` a 30000 ms = 30 segundos para testing)
4. Observa qué sucede cuando expira

**Resultado esperado:**
- Después del timeout, se limpie la sesión
- El dispositivo debería mostrar un mensaje de error
- Otro dispositivo debería poder acceder a esa mesa

**Resultado real:** [   ]

---

### Test 4: URL Inválida

**Objetivo:** Verificar que sin parámetro ?mesa= se muestra error

**Pasos:**
1. Abre `http://localhost:5500/` (sin ?mesa=)
2. Espera 2-3 segundos

**Resultado esperado:**
- Punto rojo "Error"
- Mensaje: "Código QR inválido"
- Detalles: "No se detectó número de mesa"

**Resultado real:** [   ]

---

### Test 5: Responsividad Móvil

**Objetivo:** Verificar que funciona en celulares

**Pasos:**
1. Abre en el navegador del celular: `http://TU_IP:5500/?mesa=4`
   (Nota: Reemplaza TU_IP con la IP de tu PC, ej: `192.168.1.100`)
2. Interactúa con la interfaz

**Resultado esperado:**
- Todo se ve bien en pantalla pequeña
- Botones son fáciles de tocar
- No hay contenido cortado

**Resultado real:** [   ]

---

### Test 6: Consistencia en Firebase

**Objetivo:** Verificar que los datos se guardan correctamente en la base de datos

**Pasos:**
1. Abre `http://localhost:5500/?mesa=5`
2. Inmediatamente ve a Firebase → Realtime Database
3. Busca la mesa 5 en el árbol de datos

**Resultado esperado:**
```json
{
  "mesas": {
    "5": {
      "estado": "activa",
      "sessionToken": "sess_...",
      "lastActivity": 1234567890,
      "dispositivos": {
        "sess_...": {
          "conectadoEn": 1234567890,
          "userAgent": "..."
        }
      }
    }
  }
}
```

**Resultado real:** [   ]

---

## Casos de Testing - UI/UX

### Test 7: Diseño Oscuro

**Objetivo:** Verificar que la estética es consistente

**Validar:**
- [ ] Fondo oscuro (#1a1a1a)
- [ ] Texto blanco legible
- [ ] Bordes rojo Hendrix (#ff3333)
- [ ] Acentos amarillo (#ffcc00)
- [ ] Sin parpadeos ni inconsistencias visuales

---

### Test 8: Mensajes de Estado

**Objetivo:** Verificar que los mensajes cambian correctamente

**Estados a validar:**
- [ ] "Inicializando..." al cargar
- [ ] "Conectando..." mientras carga Firebase
- [ ] "Conectado" con punto verde cuando funciona
- [ ] "Error" con punto rojo cuando falla
- [ ] "Mesa ocupada" cuando hay otro dispositivo

---

## Casos de Testing - Rendimiento

### Test 9: Velocidad de Conexión

**Objetivo:** Verificar que la conexión es rápida

**Pasos:**
1. Abre DevTools (F12)
2. Ve a la pestaña Network
3. Abre `?mesa=6`
4. Observa los tiempos

**Resultado esperado:**
- Tiempo desde que abres la URL hasta "Conectado": < 3 segundos
- Llamadas a Firebase: 2-3 máximo

**Resultado real:** [   ]

---

### Test 10: Uso de Memoria

**Objetivo:** Verificar que no hay memory leaks

**Pasos:**
1. DevTools → Performance
2. Abre/cierra sesiones varias veces
3. Busca si la memoria crece sin parar

**Resultado esperado:**
- Uso de memoria estable
- No hay gráfico ascendente constante

**Resultado real:** [   ]

---

## Casos de Testing - Errores

### Test 11: Firebase Offline

**Objetivo:** Ver qué pasa si Firebase está offline

**Pasos:**
1. Desactiva internet (apaga WiFi)
2. Abre `?mesa=7`
3. Observa el error

**Resultado esperado:**
- Error claro indicando "Error de conexión"
- Botón "Reintentar" disponible
- No se congela la aplicación

**Resultado real:** [   ]

---

### Test 12: Credenciales Inválidas

**Objetivo:** Verificar manejo de errores de configuración

**Pasos:**
1. Abre index.html
2. Busca `firebaseConfig`
3. Cambia `apiKey` a algo inválido (ej: "INVALID_KEY")
4. Guarda
5. Abre `?mesa=8`

**Resultado esperado:**
- Mensaje: "Error: Firebase no está configurado"
- O un error específico de autenticación
- No muestra datos sensibles

**Resultado real:** [   ]

---

## Matriz de Testing - Navegadores

Prueba en al menos estos navegadores:

| Navegador | Desktop | Mobile | OK? |
|-----------|---------|--------|-----|
| Chrome    | [ ]     | [ ]    | [ ] |
| Firefox   | [ ]     | [ ]    | [ ] |
| Safari    | [ ]     | [ ]    | [ ] |
| Edge      | [ ]     | [ ]    | [ ] |

---

## Matriz de Testing - Dispositivos Móviles

| Dispositivo | OS | Versión | OK? |
|------------|----|---------|----|
| iPhone     | iOS | 14+     | [ ] |
| Samsung    | Android | 10+ | [ ] |
| Tablet     | - | - | [ ] |
| Celular antiguo | Android | 8 | [ ] |

---

## Bugs Conocidos / A Revisar

- [ ] ¿Funciona en conexión lenta?
- [ ] ¿Qué pasa si el usuario fuerza refresh mientras espera?
- [ ] ¿Se limpia bien la sesión si cierro la pestaña?
- [ ] ¿Puedo cambiar ?mesa= en la URL después de conectar? (no debería funcionar)

---

## Checklist Final

- [ ] Todos los tests funcionales pasaron
- [ ] La interfaz se ve bien en todos los navegadores
- [ ] No hay errores en la consola de JS
- [ ] Firebase está conectado y guardando datos
- [ ] Los códigos QR funcionan
- [ ] 2+ dispositivos activos simultáneamente sin conflictos

## Firmar aquí cuando TODO esté OK:

**Tester:** _______________  
**Fecha:** _______________  
**Versión:** 1.0  

---

**¡Si todo pasa, la Fase 1 está COMPLETA! 🎸✅**

Siguiente: Fase 2 - Sistema de búsqueda y cola
