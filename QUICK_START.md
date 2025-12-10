# 🚀 INICIO RÁPIDO - Conectar API

## ⚡ LO ÚNICO QUE NECESITAS CAMBIAR

### 📍 Archivo: `RetrofitClient.kt`
**Ruta**: `app/src/main/java/com/example/focusfflow/data/remote/api/RetrofitClient.kt`

**Línea 17** - Cambia la URL según tu caso:

```kotlin
// OPCIÓN 1: Emulador Android (ya configurado por defecto)
private const val BASE_URL = "http://10.0.2.2:9090/"

// OPCIÓN 2: Dispositivo físico (misma WiFi que tu PC)
private const val BASE_URL = "http://192.168.X.X:9090/"  // Pon tu IP local

// OPCIÓN 3: Servidor remoto
private const val BASE_URL = "https://tu-servidor.com/"
```

### 🔧 Cómo obtener tu IP local (Windows):
```powershell
ipconfig
```
Busca: "Dirección IPv4" → Ejemplo: `192.168.1.100`

---

## ✅ TODO LO DEMÁS YA ESTÁ LISTO

### Ya implementado:
- ✅ Retrofit configurado
- ✅ Todos los endpoints conectados
- ✅ Login y Registro funcionando
- ✅ Crear, listar, editar, eliminar tareas
- ✅ Token JWT automático
- ✅ Manejo de errores
- ✅ Estados de carga

### Pantallas actualizadas:
- ✅ LoginScreen → Llama a la API real
- ✅ RegisterScreen → Llama a la API real  
- ✅ TasksScreen → Carga tareas desde la API
- ✅ AddTasksScreen → Guarda tareas en la API

---

## 🎯 PASOS PARA PROBAR

1. **Inicia tu API REST**
   ```bash
   # Asegúrate de que esté corriendo en el puerto 9090
   ```

2. **Abre el proyecto en Android Studio**
   - Espera a que Gradle sincronice
   - Las dependencias se descargarán automáticamente

3. **Ajusta la URL** (si es necesario)
   - Abre `RetrofitClient.kt`
   - Cambia `BASE_URL` según tu entorno

4. **Compila y ejecuta**
   - Botón ▶️ Run
   - O presiona `Shift + F10`

5. **Prueba el flujo**
   - Registra un usuario nuevo
   - Crea algunas tareas
   - Verifica que se guarden en tu base de datos

---

## 🐛 Si algo falla

### Error: "Unable to resolve host"
→ La URL está mal configurada en `RetrofitClient.kt`

### Error: "Cleartext HTTP traffic not permitted"
→ Agrega en `AndroidManifest.xml` dentro de `<application>`:
```xml
android:usesCleartextTraffic="true"
```

### Los logs no muestran nada
→ Abre Logcat en Android Studio y filtra por: `OkHttp`

---

## 📚 Más información

Lee el archivo completo: `API_INTEGRATION_README.md`

---

**¡Eso es todo! Tu app está conectada a la API 🎉**

