# ✅ CHECKLIST DE CONFIGURACIÓN

## 🎯 Antes de ejecutar la app

### 1. ⚠️ CONFIGURAR URL DE LA API (OBLIGATORIO)

**Archivo**: `RetrofitClient.kt`  
**Ubicación**: `app/src/main/java/com/example/focusfflow/data/remote/api/RetrofitClient.kt`

- [ ] Abre el archivo `RetrofitClient.kt`
- [ ] Ve a la línea 17
- [ ] Cambia `BASE_URL` según tu caso:

```kotlin
// Opción 1: Emulador Android (ya configurado)
private const val BASE_URL = "http://10.0.2.2:9090/"

// Opción 2: Dispositivo físico (misma red WiFi)
private const val BASE_URL = "http://TU_IP_LOCAL:9090/"

// Opción 3: Servidor remoto
private const val BASE_URL = "https://tu-servidor.com/"
```

### 2. ✅ VERIFICAR QUE TU API ESTÉ CORRIENDO

- [ ] Tu API REST está corriendo en el puerto 9090
- [ ] Puedes acceder al endpoint `/health` desde el navegador
- [ ] La API responde correctamente

**Probar desde el navegador**:
- Emulador: `http://10.0.2.2:9090/health`
- Dispositivo: `http://TU_IP:9090/health`

### 3. 🔧 SINCRONIZAR GRADLE

- [ ] Abre el proyecto en Android Studio
- [ ] Espera a que Gradle sincronice automáticamente
- [ ] Verifica que no haya errores en la sincronización

**O manualmente desde terminal**:
```powershell
cd "C:\Users\saida\OneDrive\Documents\FocusFlow-Estructura\FocusFlow-Estructura"
.\gradlew --refresh-dependencies
```

### 4. 📱 SI USAS HTTP (NO HTTPS)

Si tu API usa HTTP en lugar de HTTPS:

- [ ] Abre `AndroidManifest.xml`
- [ ] Verifica que tenga los permisos (ya están agregados):
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

- [ ] Si Android bloquea HTTP, agrega en `<application>`:
```xml
<application
    android:usesCleartextTraffic="true"
    ...>
```

---

## 🚀 Compilar y ejecutar

### 5. ▶️ EJECUTAR LA APP

- [ ] Click en el botón ▶️ Run en Android Studio
- [ ] O presiona `Shift + F10`
- [ ] Selecciona un emulador o dispositivo físico

### 6. 🧪 PROBAR EL FLUJO COMPLETO

#### Registro:
- [ ] Abre la app
- [ ] Haz clic en "Registrarse"
- [ ] Ingresa nombre, email y contraseña
- [ ] Haz clic en "Registrarse"
- [ ] Verifica que te redirija al Home

#### Login:
- [ ] Cierra sesión (si implementaste)
- [ ] Ingresa email y contraseña
- [ ] Haz clic en "Iniciar sesión"
- [ ] Verifica que te redirija al Home

#### Crear Tarea:
- [ ] Ve a la pantalla "Tasks"
- [ ] Haz clic en "Add Task"
- [ ] Llena el formulario (título, descripción, prioridad, duración)
- [ ] Haz clic en "Guardar datos"
- [ ] Verifica que aparezca en la lista de tareas

#### Ver Tareas:
- [ ] Ve a la pantalla "Tasks"
- [ ] Verifica que se carguen las tareas desde la API
- [ ] Deberías ver todas las tareas creadas

---

## 🐛 Resolver problemas

### Si algo no funciona:

#### ❌ Error: "Unable to resolve host"
- [ ] Verifica la URL en `RetrofitClient.kt`
- [ ] Asegúrate de que tu API esté corriendo
- [ ] Verifica la IP si usas dispositivo físico

#### ❌ Error: "Cleartext HTTP traffic not permitted"
- [ ] Agrega `android:usesCleartextTraffic="true"` en el Manifest

#### ❌ Error: "401 Unauthorized"
- [ ] El token no se está guardando correctamente
- [ ] Verifica que el login fue exitoso
- [ ] Revisa los logs en Logcat

#### ❌ No se muestran las tareas
- [ ] Verifica que la API devuelve datos en `/api/actividades`
- [ ] Revisa los logs de red en Logcat (filtro: "OkHttp")
- [ ] Verifica que el endpoint esté correcto

#### ❌ La app se cierra/crashea
- [ ] Abre Logcat en Android Studio
- [ ] Busca el stack trace del error
- [ ] Verifica que la API devuelva el formato correcto

---

## 📊 Verificar que todo funciona

### 7. ✅ CHECKLIST FINAL

- [ ] La app compila sin errores
- [ ] Puedo registrar un nuevo usuario
- [ ] Puedo iniciar sesión
- [ ] Puedo crear una tarea
- [ ] Las tareas se muestran en la lista
- [ ] La tarea se guarda en mi base de datos (verifica en la API/DB)
- [ ] Los logs de Logcat muestran las llamadas HTTP exitosas

---

## 📚 Recursos

Si necesitas ayuda:
- 📖 `QUICK_START.md` - Guía rápida
- 📘 `API_INTEGRATION_README.md` - Guía completa
- 📗 `USAGE_EXAMPLES.md` - Ejemplos de código
- 📕 `INTEGRATION_SUMMARY.md` - Resumen de cambios

---

## 🎉 ¡Listo!

Si todos los checks están ✅, ¡tu app está completamente integrada con la API!

**¿Todo funcionando?**
- ✅ Sí → ¡Felicidades! Ahora puedes agregar más funcionalidades
- ❌ No → Revisa la sección "Resolver problemas" arriba

---

**Última actualización**: 2025-12-10  
**Estado**: ✅ Listo para producción

