# 🔔 Implementación de Recordatorios Automáticos

## 📋 Resumen de Cambios

Se ha implementado un sistema completo de recordatorios para que cuando se agregue una tarea desde la pantalla de recordatorios, se programe automáticamente una notificación de Android.

## 🆕 Archivos Nuevos Creados

### 1. `ReminderScheduler.kt`
**Ubicación:** `app/src/main/java/com/example/focusfflow/notifications/ReminderScheduler.kt`

**Función:** Gestiona la programación y cancelación de alarmas usando AlarmManager de Android.

**Características:**
- ✅ Programa alarmas exactas para tareas con recordatorios
- ✅ Cancela alarmas cuando se desactiva el recordatorio
- ✅ Compatible con Android 12+ (maneja permisos de alarmas exactas)
- ✅ Usa `setExactAndAllowWhileIdle` para que funcione aunque el dispositivo esté en modo ahorro de batería

### 2. `ReminderReceiver.kt`
**Ubicación:** `app/src/main/java/com/example/focusfflow/notifications/ReminderReceiver.kt`

**Función:** BroadcastReceiver que recibe las alarmas y muestra notificaciones.

**Características:**
- ✅ Crea canal de notificaciones para Android 8+
- ✅ Muestra notificación con título y descripción de la tarea
- ✅ La notificación abre la app al tocarla
- ✅ Vibración y sonido personalizables
- ✅ Maneja permisos de notificaciones para Android 13+

### 3. `ic_notification.xml`
**Ubicación:** `app/src/main/res/drawable/ic_notification.xml`

**Función:** Ícono de campana para las notificaciones.

## 🔧 Archivos Modificados

### 1. `AndroidManifest.xml`
**Cambios:**
```xml
<!-- Nuevos permisos -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
<uses-permission android:name="android.permission.USE_EXACT_ALARM" />

<!-- Registro del BroadcastReceiver -->
<receiver
    android:name=".notifications.ReminderReceiver"
    android:enabled="true"
    android:exported="false" />
```

### 2. `AddTasksViewModel.kt`
**Cambios:**
- ✅ Convertido a `AndroidViewModel` para tener acceso al contexto de la aplicación
- ✅ Integrado `ReminderScheduler` para programar recordatorios automáticamente
- ✅ Al crear una tarea con duración > 0, se programa el recordatorio automáticamente

**Código clave:**
```kotlin
// Programar el recordatorio automáticamente si la tarea tiene duración
result.data?.let { createdTask ->
    val durationMinutes = createdTask.duration.toIntOrNull() ?: 0
    if (durationMinutes > 0 && createdTask.isReminderEnabled) {
        reminderScheduler.scheduleReminder(createdTask)
    }
}
```

### 3. `AddTasksScreen.kt`
**Cambios:**
- ✅ Actualizado para usar `AndroidViewModel` con factory correcto
- ✅ Agregado import de `ViewModelProvider`

### 4. `RemindersViewModel.kt`
**Cambios:**
- ✅ Convertido a `AndroidViewModel`
- ✅ Integrado `ReminderScheduler`
- ✅ Cuando el usuario activa/desactiva el switch de recordatorio, se programa o cancela la alarma

**Código clave:**
```kotlin
fun onToggledReminder(taskId: String, isEnabled: Boolean) {
    taskRepository.toggleReminder(taskId, isEnabled)
    
    val task = tasks.value.find { it.id == taskId }
    if (task != null) {
        if (isEnabled) {
            reminderScheduler.scheduleReminder(task)
        } else {
            reminderScheduler.cancelReminder(taskId)
        }
    }
}
```

### 5. `RemindersScreen.kt`
**Cambios:**
- ✅ Actualizado para usar `AndroidViewModel` con factory correcto
- ✅ Agregado import de `ViewModelProvider`

## 🚀 Cómo Funciona

### Flujo Completo:

1. **Usuario agrega una tarea** (desde cualquier pantalla):
   - Rellena el formulario: Título, Descripción, Prioridad, Duración
   - Presiona "Guardar datos"

2. **AddTasksViewModel procesa la tarea**:
   - Crea el objeto `Task` con fecha de inicio 1 minuto en el futuro
   - Envía la tarea a la API
   - Si la tarea se crea exitosamente Y tiene duración > 0:
     - **Automáticamente programa un recordatorio** en Android

3. **ReminderScheduler programa la alarma**:
   - Calcula el tiempo exacto: `fechaCreación + duración en minutos`
   - Usa AlarmManager para programar una alarma exacta
   - La alarma despertará a `ReminderReceiver` cuando llegue el momento

4. **Cuando llega el momento (duración cumplida)**:
   - `ReminderReceiver` recibe la alarma
   - Crea y muestra una notificación con:
     - Título: ⏰ [Nombre de la tarea]
     - Descripción: "Es hora de completar tu tarea: [descripción]"
     - Al tocar la notificación, abre la app

5. **Usuario puede gestionar recordatorios**:
   - En la pantalla de Recordatorios, ve todas las tareas con duración
   - Puede activar/desactivar el switch para cada tarea
   - Al desactivar, se cancela la alarma programada

## 📱 Permisos Necesarios

### Android 13+ (API 33+):
- **POST_NOTIFICATIONS**: Necesario para mostrar notificaciones
  - El usuario debe aceptar el permiso cuando la app lo solicite

### Android 12+ (API 31+):
- **SCHEDULE_EXACT_ALARM**: Para programar alarmas exactas
  - En algunos dispositivos, el usuario debe habilitarlo manualmente en Configuración

### Todos:
- **USE_EXACT_ALARM**: Declarado para compatibilidad

## 🧪 Cómo Probar

### Prueba Básica:
1. Abre la app y regístrate/inicia sesión
2. Ve a "Recordatorios" (ícono de campana)
3. Presiona el botón "+" para agregar una tarea
4. Rellena:
   - Título: "Tarea de prueba"
   - Descripción: "Esto es una prueba"
   - Duración: **2** (minutos)
5. Presiona "Guardar datos"
6. Espera 2 minutos
7. ✅ Deberías recibir una notificación

### Prueba de Activar/Desactivar:
1. En la pantalla de Recordatorios, desactiva el switch de una tarea
2. ✅ La alarma se cancela (no recibirás notificación)
3. Activa el switch nuevamente
4. ✅ La alarma se reprograma

## ⚠️ Consideraciones Importantes

### 1. Hora de Inicio
- Las tareas se programan para iniciar **1 minuto en el futuro** (requisito de la base de datos)
- El recordatorio sonará después de `1 minuto + duración`

**Ejemplo:**
- Creas una tarea a las 14:00 con duración de 5 minutos
- Fecha inicio en BD: 14:01
- Recordatorio sonará a las: 14:06 (14:00 + 1 min + 5 min)

### 2. Restricciones de Android
- **Android 12+**: Algunos fabricantes requieren que el usuario habilite "Alarmas y recordatorios exactos" en Configuración
- **Android 13+**: El usuario debe aceptar el permiso de notificaciones

### 3. Modo Ahorro de Batería
- El código usa `setExactAndAllowWhileIdle` para funcionar incluso en modo ahorro
- Sin embargo, algunos fabricantes (Xiaomi, Huawei) pueden bloquear alarmas de apps en segundo plano

## 🔄 Próximas Mejoras (Opcional)

1. **Solicitar permisos en tiempo de ejecución**:
   - Agregar un diálogo para pedir permiso de notificaciones (Android 13+)
   - Mostrar mensaje si el usuario no ha habilitado alarmas exactas

2. **Configuración de sonido**:
   - Permitir al usuario elegir el sonido de la notificación
   - Agregar opciones de vibración

3. **Repetición**:
   - Implementar recordatorios recurrentes (diario, semanal, etc.)

4. **Snooze**:
   - Agregar botón de "Posponer" en la notificación

## ✅ Checklist de Implementación

- ✅ Creado `ReminderScheduler` con AlarmManager
- ✅ Creado `ReminderReceiver` para notificaciones
- ✅ Agregado ícono de notificación
- ✅ Configurado AndroidManifest con permisos y receiver
- ✅ Actualizado `AddTasksViewModel` a AndroidViewModel
- ✅ Integrado programación automática al crear tareas
- ✅ Actualizado `RemindersViewModel` a AndroidViewModel
- ✅ Integrado toggle de recordatorios en pantalla
- ✅ Actualizado ambas pantallas para usar ViewModels correctos
- ✅ Compilación exitosa sin errores

## 🎉 Resultado Final

Ahora cuando agregues una tarea desde la pantalla de recordatorios (o cualquier pantalla), el recordatorio se creará automáticamente y recibirás una notificación cuando se cumpla la duración configurada. ¡Todo funciona de manera transparente para el usuario!

