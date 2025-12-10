# 🚀 CÓMO EJECUTAR EL PROYECTO - Guía Paso a Paso

## ✅ OPCIÓN 1: Desde Android Studio (RECOMENDADO)

### 1. Abrir el Proyecto
1. Abre **Android Studio**
2. Click en **"Open"**
3. Navega a: `C:\Users\saida\OneDrive\Documents\FocusFlow-Estructura\FocusFlow-Estructura`
4. Click en **"OK"**

### 2. Esperar Sincronización de Gradle
- Android Studio empezará a sincronizar automáticamente
- Verás un mensaje: "Gradle Sync in Progress..."
- **ESPERA** a que termine (puede tomar 2-5 minutos la primera vez)
- Si pide descargar componentes, acepta

### 3. Configurar SDK (si es necesario)
Si aparece error de SDK:
1. Click en **File** → **Settings** (o `Ctrl + Alt + S`)
2. Navega a: **Languages & Frameworks** → **Android SDK**
3. Verifica que esté instalado:
   - ✅ Android SDK Platform 34 o superior
   - ✅ Android SDK Build-Tools
4. Click **Apply** → **OK**

### 4. Crear/Iniciar Emulador
**Opción A: Crear nuevo emulador**
1. Click en **Device Manager** (icono de teléfono en la toolbar)
2. Click en **"Create Device"**
3. Selecciona un dispositivo (ej: Pixel 5)
4. Click **Next**
5. Selecciona una imagen del sistema (ej: API 34)
6. Click **Next** → **Finish**

**Opción B: Usar dispositivo físico**
1. Conecta tu teléfono Android por USB
2. Habilita **Depuración USB** en el teléfono:
   - Ajustes → Acerca del teléfono
   - Toca 7 veces en "Número de compilación"
   - Regresa → Opciones de desarrollador
   - Activa "Depuración USB"

### 5. Ejecutar la App
1. Selecciona el dispositivo/emulador en la toolbar
2. Click en el botón **▶️ Run** (o presiona `Shift + F10`)
3. Espera a que compile y se instale
4. La app se abrirá automáticamente

---

## ⚙️ OPCIÓN 2: Desde Terminal/Línea de Comandos

### 1. Navegar al Proyecto
```powershell
cd "C:\Users\saida\OneDrive\Documents\FocusFlow-Estructura\FocusFlow-Estructura"
```

### 2. Compilar el Proyecto
```powershell
.\gradlew assembleDebug
```

### 3. Instalar en Dispositivo/Emulador
**Primero, inicia el emulador o conecta tu dispositivo físico**

Luego instala:
```powershell
.\gradlew installDebug
```

### 4. Iniciar la App
Desde el emulador/dispositivo:
- Busca el icono "FocusFFlow"
- Toca para abrir

O desde terminal:
```powershell
adb shell am start -n com.example.focusfflow/.MainActivity
```

---

## 🔧 SOLUCIÓN DE PROBLEMAS

### ❌ Error: "SDK location not found"

**Solución**: Ya se creó el archivo `local.properties` automáticamente, pero verifica que la ruta sea correcta.

Edita el archivo `local.properties` y asegúrate que apunte a tu SDK:

```properties
# Ruta típica en Windows:
sdk.dir=C\:\\Users\\saida\\AppData\\Local\\Android\\Sdk

# Si está en otro lugar, cámbialo aquí
```

Para encontrar tu SDK:
1. Abre Android Studio
2. File → Settings → Android SDK
3. Copia la ruta que aparece en "Android SDK Location"

---

### ❌ Error: "Gradle Sync Failed"

**Soluciones**:

1. **Limpiar caché de Gradle**:
```powershell
.\gradlew clean
```

2. **Invalidar caché de Android Studio**:
   - File → Invalidate Caches → Invalidate and Restart

3. **Actualizar Gradle Wrapper**:
```powershell
.\gradlew wrapper --gradle-version=8.13
```

---

### ❌ Error: "Unable to start ADB server"

**Solución**:
```powershell
adb kill-server
adb start-server
```

---

### ❌ No aparece el emulador en la lista

**Solución**:
1. Abre Device Manager en Android Studio
2. Verifica que el emulador esté creado
3. Click en ▶️ junto al emulador para iniciarlo manualmente

---

### ❌ Error al compilar: "dependencies not found"

**Solución**:
```powershell
.\gradlew --refresh-dependencies
```

---

### ❌ La app se cierra inmediatamente

**Solución**:
1. Abre Logcat en Android Studio
2. Filtra por: `com.example.focusfflow`
3. Busca el error (usualmente en rojo)
4. Posibles causas:
   - **API no está corriendo** → Inicia tu servidor en puerto 9090
   - **URL incorrecta** → Verifica `RetrofitClient.kt` línea 17

---

## 🎯 PASOS RÁPIDOS (Resumen)

### Primera vez:
1. ✅ Abre Android Studio
2. ✅ Open Project → Selecciona la carpeta
3. ✅ Espera Gradle Sync
4. ✅ Crea/inicia emulador
5. ✅ Click en ▶️ Run

### Después:
1. ✅ Abre Android Studio
2. ✅ Click en ▶️ Run
3. ✅ ¡Listo!

---

## 📝 ANTES DE EJECUTAR

### ⚠️ IMPORTANTE: Configura la URL de tu API

**Archivo**: `app/src/main/java/com/example/focusfflow/data/remote/api/RetrofitClient.kt`

**Línea 17**:
```kotlin
// Para emulador (ya configurado)
private const val BASE_URL = "http://10.0.2.2:9090/"

// Para dispositivo físico (tu IP local)
private const val BASE_URL = "http://192.168.X.X:9090/"
```

### ✅ Asegúrate de que tu API esté corriendo
```bash
# Tu servidor debe estar activo en el puerto 9090
```

---

## 🎮 PROBAR LA APP

Una vez que la app esté corriendo:

1. **Pantalla de Login**:
   - Verás el formulario de inicio de sesión
   - Click en "Registrarse" para crear cuenta

2. **Registro**:
   - Ingresa nombre, email y contraseña
   - Click en "Registrarse"
   - Si todo está bien, te redirigirá al Home

3. **Home**:
   - Verás el dashboard principal
   - Navega a "Tasks"

4. **Tasks**:
   - Click en "Add Task"
   - Crea una tarea de prueba
   - Verifica que aparezca en la lista

---

## 🔍 VERIFICAR QUE TODO FUNCIONA

### En Android Studio:

1. **Abrir Logcat**:
   - View → Tool Windows → Logcat
   - Filtra por: `OkHttp`

2. **Buscar logs de red**:
   - Deberías ver las llamadas HTTP
   - Ejemplo: `POST http://10.0.2.2:9090/api/auth/login`

3. **Verificar respuestas**:
   - Status 200 = Éxito ✅
   - Status 401/403 = Error de autenticación ❌
   - Status 500 = Error del servidor ❌

---

## 🚀 ATAJOS ÚTILES

| Acción | Atajo |
|--------|-------|
| Ejecutar app | `Shift + F10` |
| Detener app | `Ctrl + F2` |
| Limpiar proyecto | `Build → Clean Project` |
| Reconstruir proyecto | `Build → Rebuild Project` |
| Abrir Device Manager | `Ctrl + Shift + A` → "Device Manager" |
| Abrir Logcat | `Alt + 6` |
| Sync Gradle | `File → Sync Project with Gradle Files` |

---

## 📱 VERSIONES REQUERIDAS

- ✅ **Android Studio**: Hedgehog o superior
- ✅ **Gradle**: 8.13 (incluido)
- ✅ **Android SDK**: API 29 o superior
- ✅ **Kotlin**: 2.0.21 (configurado)
- ✅ **Java**: JDK 11 o superior

---

## ✨ RESUMEN

### Método más fácil:
1. **Abre Android Studio**
2. **Open** → Selecciona carpeta del proyecto
3. **Espera** a que sincronice
4. **Click** en ▶️ Run
5. **¡Listo!**

### Si hay problemas:
- Revisa la sección "Solución de Problemas"
- Verifica Logcat para ver errores
- Asegúrate de que tu API esté corriendo

---

**¿Todo funcionando?** 
→ ¡Empieza a usar tu app! 🎉

**¿Algún error?** 
→ Revisa la sección de problemas arriba o los logs en Logcat

---

*Última actualización: 2025-12-10*

