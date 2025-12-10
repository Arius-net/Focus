# 🔗 Configuración de Integración API - FocusFlow

## ✅ Implementación Completada

Se ha integrado exitosamente la API REST con la aplicación Android usando:
- ✅ Retrofit 2.9.0
- ✅ OkHttp 4.12.0
- ✅ Coroutines para operaciones asíncronas
- ✅ DataStore para persistencia de tokens JWT
- ✅ Arquitectura MVVM con Repository Pattern

---

## 📡 Configuración de la URL del Servidor

### Ubicación del archivo:
`app/src/main/java/com/example/focusfflow/data/remote/api/RetrofitClient.kt`

### URL Actual (línea 17):
```kotlin
private const val BASE_URL = "http://10.0.2.2:9090/"
```

### Opciones según tu entorno:

#### 1. **Emulador Android + API en localhost**
```kotlin
private const val BASE_URL = "http://10.0.2.2:9090/"
```
✅ **Ya está configurado así por defecto**

#### 2. **Dispositivo físico + API en tu PC (misma red WiFi)**
```kotlin
private const val BASE_URL = "http://TU_IP_LOCAL:9090/"
```
Ejemplo: `http://192.168.1.100:9090/`

Para obtener tu IP local en Windows:
```powershell
ipconfig
# Busca "Dirección IPv4" de tu adaptador WiFi/Ethernet
```

#### 3. **Servidor remoto o en la nube**
```kotlin
private const val BASE_URL = "https://tu-dominio.com/"
```

#### 4. **IMPORTANTE para HTTP (no HTTPS) en Android**
Si tu API usa HTTP (no HTTPS), ya está configurado el permiso en `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

Si Android bloquea HTTP, agrega esto en `AndroidManifest.xml` dentro de `<application>`:
```xml
android:usesCleartextTraffic="true"
```

---

## 🏗️ Arquitectura Implementada

### 1. **DTOs (Data Transfer Objects)**
- `AuthDto.kt` - Login/Registro
- `ActivityDto.kt` - Actividades/Tareas
- `MultimediaDto.kt` - Archivos multimedia

### 2. **API Service**
- `ApiService.kt` - Definición de endpoints Retrofit
- `RetrofitClient.kt` - Configuración de Retrofit + OkHttp
- `AuthInterceptor.kt` - Inyección automática del token JWT

### 3. **Gestión de Tokens**
- `TokenManager.kt` - Persistencia segura con DataStore
- Guarda: token, userId, nombre, email
- Se recupera automáticamente en cada request

### 4. **Repositories**
- `AuthRepository.kt` - Login, registro, perfil, logout
- `TaskRepository.kt` - CRUD de actividades

### 5. **ViewModels Actualizados**
- `LoginViewModel.kt` - Autenticación real
- `RegisterViewModel.kt` - Registro de usuarios
- `TasksViewModel.kt` - Listado y gestión de tareas
- `AddTasksViewModel.kt` - Creación de tareas

### 6. **Modelo de Datos**
- `Task.kt` - Adaptado para la API
- Conversión automática desde `ActivityDto`
- Formato de fechas ISO 8601

---

## 🚀 Cómo Probar la Integración

### 1. **Sincronizar Gradle**
```powershell
./gradlew --refresh-dependencies
```

### 2. **Verificar que tu API esté corriendo**
Abre en el navegador:
- Emulador: `http://10.0.2.2:9090/health`
- Físico: `http://TU_IP:9090/health`

Deberías ver la respuesta del endpoint `/health`

### 3. **Compilar y ejecutar la app**
```powershell
./gradlew assembleDebug
```

### 4. **Flujo de prueba**
1. Abre la app
2. Haz clic en "Registrarse"
3. Crea una cuenta nueva
4. La app debería:
   - Llamar a `POST /api/auth/registro`
   - Guardar el token JWT
   - Redirigir al Home

5. Crea una tarea:
   - Ve a "Tasks" → "Add Task"
   - Llena el formulario
   - Guarda
   - Debería llamar a `POST /api/actividades`

6. Verifica que las tareas se cargan:
   - La pantalla Tasks llama a `GET /api/actividades`
   - Deberías ver tus tareas

---

## 🔍 Debugging

### Ver logs de red en Logcat
Filtra por: `OkHttp`

Verás:
- URLs llamadas
- Headers (incluido Authorization)
- Request/Response bodies
- Errores de conexión

### Errores comunes

#### ❌ "Unable to resolve host" o "Failed to connect"
**Solución**: Verifica la URL del servidor en `RetrofitClient.kt`

#### ❌ "401 Unauthorized" en endpoints protegidos
**Solución**: El token no se está enviando correctamente
- Verifica que el login fue exitoso
- Revisa `AuthInterceptor.kt`

#### ❌ "Network security configuration" o "Cleartext HTTP traffic not permitted"
**Solución**: Agrega en `AndroidManifest.xml`:
```xml
<application
    android:usesCleartextTraffic="true"
    ...>
```

#### ❌ Las tareas no se muestran después de crearlas
**Solución**: Llama a `loadTasks()` después de crear/editar
- Ya está implementado en `TasksViewModel.init {}`

---

## 📝 Endpoints Implementados

### Auth
- ✅ `POST /api/auth/registro` - Registro
- ✅ `POST /api/auth/login` - Login
- ✅ `GET /api/usuarios/perfil` - Ver perfil
- ✅ `PUT /api/usuarios/perfil` - Actualizar perfil
- ✅ `DELETE /api/usuarios/perfil` - Eliminar cuenta

### Actividades
- ✅ `POST /api/actividades` - Crear actividad
- ✅ `GET /api/actividades` - Listar todas
- ✅ `GET /api/actividades/{id}` - Ver una
- ✅ `PUT /api/actividades/{id}` - Actualizar
- ✅ `PATCH /api/actividades/{id}/completar` - Marcar como completada
- ✅ `DELETE /api/actividades/{id}` - Eliminar

### Multimedia
- ✅ `POST /api/multimedia` - Crear multimedia
- ✅ `GET /api/multimedia?actividad_id={id}` - Listar por actividad
- ✅ `GET /api/multimedia/{id}` - Ver uno
- ✅ `PUT /api/multimedia/{id}` - Actualizar
- ✅ `DELETE /api/multimedia/{id}` - Eliminar

---

## 🎯 Próximos Pasos (Opcional)

### 1. Implementar pantalla de perfil
Usa `AuthRepository.getProfile()` y `updateProfile()`

### 2. Agregar funcionalidad de multimedia
Ya tienes los DTOs y endpoints en `ApiService.kt`

### 3. Mejorar manejo de errores
Agrega más validaciones y mensajes personalizados

### 4. Agregar refresh automático
Implementa SwipeRefresh en TasksScreen

### 5. Persistencia local (opcional)
Integra Room Database para modo offline

---

## 📦 Dependencias Agregadas

```kotlin
// Retrofit
implementation("com.squareup.retrofit2:retrofit:2.9.0")
implementation("com.squareup.retrofit2:converter-gson:2.9.0")

// OkHttp
implementation("com.squareup.okhttp3:okhttp:4.12.0")
implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

// Coroutines
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.7.3")

// DataStore
implementation("androidx.datastore:datastore-preferences:1.0.0")
```

---

## ✨ ¡Todo listo!

La integración está completa. Solo necesitas:
1. **Ajustar la URL del servidor** en `RetrofitClient.kt` según tu entorno
2. **Asegurarte de que tu API esté corriendo**
3. **Compilar y probar la app**

Si tienes problemas, revisa la sección de **Debugging** arriba.

---

**Desarrollado con ❤️ usando Kotlin + Jetpack Compose + Retrofit**

