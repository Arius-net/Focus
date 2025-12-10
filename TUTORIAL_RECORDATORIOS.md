# 📚 Tutorial Paso a Paso - Sistema de Recordatorios FocusFlow

## 📖 Índice

1. [Configuración Inicial](#configuración-inicial)
2. [Crear Tu Primera Tarea con Recordatorio](#crear-tu-primera-tarea-con-recordatorio)
3. [Gestionar Recordatorios](#gestionar-recordatorios)
4. [Entender el Flujo de Notificaciones](#entender-el-flujo-de-notificaciones)
5. [Casos de Uso Prácticos](#casos-de-uso-prácticos)
6. [Troubleshooting Avanzado](#troubleshooting-avanzado)

---

## 🔧 Configuración Inicial

### Antes de Empezar

Asegúrate de tener:
- ✅ Backend corriendo en `http://10.0.2.2:9090` (emulador) o tu IP local (dispositivo físico)
- ✅ App instalada y cuenta creada
- ✅ Conexión a internet activa

### Primera Vez - Configuración de Permisos

#### Paso 1: Permisos de Notificaciones (Android 13+)

Cuando abras la pantalla de Recordatorios por primera vez:

```
┌─────────────────────────────────────┐
│  Permitir que FocusFlow envíe      │
│  notificaciones?                    │
│                                     │
│  [Permitir]  [No permitir]         │
└─────────────────────────────────────┘
```

**Acción**: Presiona **"Permitir"**

#### Paso 2: Alarmas Exactas (Android 12+, algunos dispositivos)

Si tu dispositivo lo requiere, ve a:
1. **Configuración de Android**
2. **Aplicaciones** → **FocusFlow**
3. **Alarmas y recordatorios**
4. **Activa**: "Permitir configurar alarmas y recordatorios"

---

## 🎯 Crear Tu Primera Tarea con Recordatorio

### Tutorial Visual

#### Paso 1: Navegar a Agregar Tarea

**Desde Recordatorios:**
```
[Pantalla Principal]
    ↓
[Tocar ícono 🔔 en barra inferior]
    ↓
[Pantalla de Recordatorios]
    ↓
[Presionar botón "+" verde en la esquina inferior derecha]
    ↓
[Pantalla "Agregar Tarea"]
```

**Desde Tareas:**
```
[Pantalla Principal]
    ↓
[Tocar ícono 📋 en barra inferior]
    ↓
[Pantalla de Tareas]
    ↓
[Presionar botón "+" verde]
    ↓
[Pantalla "Agregar Tarea"]
```

#### Paso 2: Rellenar el Formulario

```
┌────────────────────────────────────────┐
│ Agregar Tarea                          │
├────────────────────────────────────────┤
│                                        │
│ Título                                 │
│ ┌────────────────────────────────────┐ │
│ │ Hacer ejercicio                    │ │
│ └────────────────────────────────────┘ │
│                                        │
│ Descripción                            │
│ ┌────────────────────────────────────┐ │
│ │ Rutina de 30 minutos              │ │
│ └────────────────────────────────────┘ │
│                                        │
│ Prioridad        Duración (min)       │
│ ┌──────────┐    ┌──────────┐         │
│ │ alta     │    │ 30       │         │
│ └──────────┘    └──────────┘         │
│                                        │
│ ┌────────────────────────────────────┐ │
│ │      Guardar datos                 │ │
│ └────────────────────────────────────┘ │
└────────────────────────────────────────┘
```

**Campos Obligatorios:**
- ✅ **Título**: Nombre descriptivo (máx. 100 caracteres)
- ✅ **Duración**: Número de minutos (1-1440)

**Campos Opcionales:**
- **Descripción**: Detalles adicionales
- **Prioridad**: alta/media/baja (default: media)

#### Paso 3: Guardar y Confirmar

1. Presiona **"Guardar datos"**
2. Verás un indicador de carga
3. Si todo es exitoso:
   - Serás redirigido a la pantalla anterior
   - La tarea aparecerá en la lista
   - El recordatorio se programa automáticamente ✅

#### Paso 4: Verificar en Recordatorios

```
┌────────────────────────────────────────┐
│ Recordatorios                          │
├────────────────────────────────────────┤
│                                        │
│ ┌────────────────────────────────────┐ │
│ │ 📋 Hacer ejercicio         [🔔 ON]│ │
│ │ Sonará en: 30 min (a las 15:30)  │ │
│ └────────────────────────────────────┘ │
│                                        │
└────────────────────────────────────────┘
```

---

## 🎛️ Gestionar Recordatorios

### Ver Todos los Recordatorios

En la pantalla de Recordatorios verás:

```
┌────────────────────────────────────────┐
│ Recordatorios                    [+]   │
├────────────────────────────────────────┤
│                                        │
│ ┌────────────────────────────────────┐ │
│ │ Estudiar matemáticas       [ON]   │ │
│ │ Sonará en: 60 min (16:00)        │ │
│ └────────────────────────────────────┘ │
│ ─────────────────────────────────────  │
│ ┌────────────────────────────────────┐ │
│ │ Llamar al doctor          [OFF]   │ │
│ │ Sonará en: 120 min (17:00)       │ │
│ └────────────────────────────────────┘ │
│ ─────────────────────────────────────  │
│ ┌────────────────────────────────────┐ │
│ │ Reunión de equipo          [ON]   │ │
│ │ Sonará en: 15 min (15:15)        │ │
│ └────────────────────────────────────┘ │
│                                        │
└────────────────────────────────────────┘
```

### Activar/Desactivar Recordatorio

#### Para Desactivar:
1. Localiza la tarea en la lista
2. Toca el **switch** (cambia de azul/verde a gris)
3. ✅ La alarma se cancela inmediatamente

```
[ON] 🔵 ────→ [OFF] ⚪
```

**Efecto:**
- La alarma programada en Android se cancela
- Ya NO recibirás notificación
- La tarea sigue existiendo (solo se desactiva el recordatorio)

#### Para Activar:
1. Localiza la tarea desactivada
2. Toca el **switch** (cambia de gris a azul/verde)
3. ✅ La alarma se programa inmediatamente

```
[OFF] ⚪ ────→ [ON] 🔵
```

**Efecto:**
- Se calcula el tiempo restante
- Se programa nueva alarma en Android
- Recibirás notificación cuando se cumpla el tiempo

---

## 🔔 Entender el Flujo de Notificaciones

### Timeline Completa

```
HORA 14:00  → Usuario crea tarea "Estudiar" con duración 30 min
              │
              ├─ Se guarda en la base de datos
              │  fecha_inicio: 14:01 (1 min futuro)
              │
              ├─ Se calcula tiempo de notificación
              │  creationTime: 14:00
              │  duration: 30 min
              │  scheduledTime: 14:00 + 30 = 14:30
              │
              └─ Se programa AlarmManager de Android
                 para las 14:30
              
HORA 14:30  → AlarmManager dispara
              │
              ├─ ReminderReceiver recibe señal
              │
              ├─ Se crea notificación
              │  Título: "⏰ Estudiar"
              │  Mensaje: "Es hora de completar tu tarea"
              │
              └─ Se muestra en barra de notificaciones
              
USUARIO     → Toca la notificación
              │
              └─ FocusFlow se abre automáticamente
```

### Componentes Técnicos

```
┌─────────────────────────────────────────────────┐
│           SISTEMA DE RECORDATORIOS              │
├─────────────────────────────────────────────────┤
│                                                 │
│  [1] AddTasksViewModel                         │
│      ├─ Crea tarea                             │
│      └─ Llama a ReminderScheduler              │
│                                                 │
│  [2] ReminderScheduler                         │
│      ├─ Calcula tiempo exacto                  │
│      ├─ Configura AlarmManager                 │
│      └─ Crea PendingIntent                     │
│                                                 │
│  [3] AlarmManager (Android)                    │
│      ├─ Mantiene alarma en cola                │
│      └─ Dispara en tiempo exacto               │
│                                                 │
│  [4] ReminderReceiver                          │
│      ├─ Recibe broadcast                       │
│      ├─ Crea canal de notificación             │
│      └─ Muestra NotificationCompat             │
│                                                 │
│  [5] NotificationManager (Android)             │
│      ├─ Muestra notificación                   │
│      ├─ Reproduce sonido/vibración             │
│      └─ Gestiona toque de usuario              │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 💡 Casos de Uso Prácticos

### Caso 1: Pomodoro Technique

**Objetivo:** Trabajar 25 minutos, descansar 5 minutos

**Configuración:**
```
Tarea 1: "Trabajo Pomodoro"
- Duración: 25 min
- Se programa recordatorio para avisarte que termines

Tarea 2: "Descanso Pomodoro"
- Duración: 5 min
- Crear DESPUÉS de completar tarea 1
```

**Flujo:**
1. Creas "Trabajo Pomodoro" (25 min)
2. Trabajas concentrado
3. A los 25 min → 🔔 Notificación
4. Creas "Descanso Pomodoro" (5 min)
5. Descansas
6. A los 5 min → 🔔 Notificación
7. Repites el ciclo

### Caso 2: Recordatorios Escalonados

**Objetivo:** Recordatorios múltiples para una reunión importante

**Configuración:**
```
Tarea 1: "Reunión en 1 hora"
- Duración: 60 min

Tarea 2: "Reunión en 30 min"
- Duración: 30 min

Tarea 3: "Reunión en 10 min"
- Duración: 10 min
```

**Resultado:**
- 🔔 Primera notificación a los 60 min
- 🔔 Segunda notificación a los 30 min
- 🔔 Tercera notificación a los 10 min

### Caso 3: Recordatorios de Medicamentos

**Objetivo:** Tomar medicamento cada 8 horas

**Configuración:**
```
Tarea: "Tomar medicamento"
- Duración: 480 min (8 horas)
```

**Flujo:**
1. Tomas el medicamento a las 08:00
2. Creas la tarea con duración 480 min
3. A las 16:00 → 🔔 Notificación
4. Creas nueva tarea igual
5. A las 00:00 → 🔔 Notificación

**Nota:** En el futuro se podría implementar recordatorios recurrentes automáticos.

### Caso 4: Temporizador de Cocina

**Objetivo:** Hornear pizza durante 15 minutos

**Configuración:**
```
Tarea: "Pizza en el horno"
- Duración: 15 min
```

**Flujo:**
1. Metes la pizza al horno
2. Inmediatamente creas la tarea
3. A los 15 min → 🔔 Notificación
4. Sacas la pizza del horno

### Caso 5: Gestión de Tareas Diarias

**Objetivo:** Completar 5 tareas a lo largo del día

**Configuración:**
```
09:00 - Tarea: "Revisar emails" (30 min)
10:00 - Tarea: "Llamada con cliente" (45 min)
12:00 - Tarea: "Almuerzo" (60 min)
14:00 - Tarea: "Trabajo proyecto X" (120 min)
17:00 - Tarea: "Gimnasio" (90 min)
```

**Ventajas:**
- Todas las tareas programadas
- Notificaciones automáticas
- Vista unificada en Recordatorios
- Activar/desactivar según necesidad

---

## 🔧 Troubleshooting Avanzado

### Problema 1: Notificación No Llega

#### Diagnóstico Paso a Paso:

**Paso 1: Verificar que la tarea existe**
```
Recordatorios → Ver lista
¿Aparece la tarea? → Sí/No
```
- ❌ **No**: La tarea no se creó correctamente
  - Solución: Crear nuevamente
  
- ✅ **Sí**: Continuar al Paso 2

**Paso 2: Verificar el switch**
```
¿El switch está en ON (azul/verde)? → Sí/No
```
- ❌ **No**: El recordatorio está desactivado
  - Solución: Activar el switch
  
- ✅ **Sí**: Continuar al Paso 3

**Paso 3: Verificar permisos**
```
Configuración → Apps → FocusFlow → Notificaciones
¿Están permitidas? → Sí/No
```
- ❌ **No**: Permisos denegados
  - Solución: Activar "Mostrar notificaciones"
  
- ✅ **Sí**: Continuar al Paso 4

**Paso 4: Verificar optimización de batería**
```
Configuración → Batería → Optimización
¿FocusFlow está optimizado? → Sí/No
```
- ✅ **Sí**: Puede estar bloqueando alarmas
  - Solución: Desactivar optimización para FocusFlow
  
- ❌ **No**: Continuar al Paso 5

**Paso 5: Verificar No Molestar**
```
¿Está activado el modo No Molestar? → Sí/No
```
- ✅ **Sí**: Puede estar silenciando notificaciones
  - Solución: Agregar FocusFlow a excepciones
  
- ❌ **No**: Continuar al Paso 6

**Paso 6: Verificar logs (Avanzado)**
```
Android Studio → Logcat
Buscar: "ReminderScheduler" o "ReminderReceiver"
```
- Busca mensajes como:
  - "Alarma programada para..." ✅
  - "Recordatorio desactivado..." ⚠️
  - "Error al programar alarma..." ❌

### Problema 2: App Crashea al Crear Tarea

#### Error: "fecha_inicio_futura violation"

**Causa:** La base de datos requiere que `fecha_inicio` sea en el futuro.

**Solución:** Ya está implementado (1 minuto en el futuro).

**Verificar:**
```kotlin
// En AddTasksViewModel.kt, línea 65
fechaInicio = Task.createFechaInicio(1) // ✅ Debe ser 1, no 0
```

#### Error: 500 Internal Server Error

**Causa:** Problema en el backend.

**Solución:**
1. Verifica que el servidor esté corriendo
2. Revisa logs del backend
3. Verifica la conexión de red

#### Error: Network timeout

**Causa:** No hay conexión o servidor inaccesible.

**Solución:**
1. Verifica WiFi/Datos móviles
2. Si es emulador, verifica que uses `10.0.2.2`
3. Si es dispositivo físico, verifica la IP local

### Problema 3: Notificación Llega Tarde o Temprano

#### Diagnóstico:

**Verificar cálculo de tiempo:**
```
Tiempo creación: 14:00
Duración: 30 min
Tiempo esperado: 14:30
Tiempo real: ?
```

**Posibles causas:**
1. **Modo Doze (Android 6+)**
   - Android posterga alarmas para ahorrar batería
   - Solución: Usar `setExactAndAllowWhileIdle` (ya implementado)

2. **Fabricante agresivo (Xiaomi, Huawei)**
   - Algunos fabricantes matan apps en segundo plano
   - Solución: Agregar FocusFlow a "apps protegidas"

3. **Reloj del dispositivo desincronizado**
   - Hora incorrecta en el dispositivo
   - Solución: Sincronizar con red

### Problema 4: No Aparece Solicitud de Permisos

**En Android 13+:**

Si no aparece el diálogo de permisos:
1. Ve a Configuración → Apps → FocusFlow → Permisos
2. Busca "Notificaciones"
3. Actívalo manualmente

**Motivo:** Ya se denegó anteriormente o ya está activado.

### Problema 5: Múltiples Notificaciones de la Misma Tarea

**Causa:** La alarma se programa múltiples veces.

**Solución:** Ya está implementado usando `PendingIntent.FLAG_UPDATE_CURRENT`.

**Verificar:**
```kotlin
// En ReminderScheduler.kt
val pendingIntent = PendingIntent.getBroadcast(
    context,
    task.id.hashCode(), // Mismo ID = reemplaza alarma anterior
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)
```

---

## 📊 Estadísticas y Monitoreo

### Ver Alarmas Programadas (Desarrollador)

**Vía ADB:**
```bash
adb shell dumpsys alarm | grep FocusFlow
```

**Output esperado:**
```
RTC_WAKEUP #0: Alarm{abc123 type 0 when 1702222200000 com.example.focusfflow}
  tag=*alarm*:android.intent.action.com.example.focusfflow.REMINDER
  when=+4h59m59s999ms
```

### Ver Notificaciones Activas

**Vía ADB:**
```bash
adb shell dumpsys notification | grep FocusFlow
```

### Logs en Tiempo Real

**En Android Studio:**
```
Logcat → Filtro: "package:com.example.focusfflow"
Tag: "ReminderScheduler" o "ReminderReceiver"
```

**Logs esperados:**
```
D/ReminderScheduler: Alarma programada para Estudiar a las 1702222200000
I/ReminderReceiver: Mostrando notificación para tarea: Estudiar
```

---

## 🎓 Mejores Prácticas

### 1. Nombra tus tareas claramente
❌ **Mal:** "Tarea 1"
✅ **Bien:** "Revisar presentación cliente ABC"

### 2. Usa descripciones útiles
❌ **Mal:** Dejar vacío
✅ **Bien:** "Slides 5-10, incluir gráficos de ventas"

### 3. Duraciones realistas
❌ **Mal:** 1 minuto para todo
✅ **Bien:** Estima correctamente (25-60 min)

### 4. Organiza por prioridad
- **Alta**: Urgente e importante
- **Media**: Importante pero no urgente
- **Baja**: Puede esperar

### 5. Revisa tus recordatorios
- Cada mañana: revisa tareas del día
- Desactiva las que ya no necesitas
- Elimina las completadas

### 6. No satures de notificaciones
- Máximo 5-7 tareas con recordatorio al día
- Agrupa tareas similares

---

## 🔮 Próximas Funcionalidades

### Planificadas:
- 🔁 Recordatorios recurrentes (diario, semanal, mensual)
- 📅 Vista de calendario
- 🎨 Categorías de colores
- 🔊 Sonidos personalizables
- ⏰ Hora específica (no solo duración)
- 📊 Estadísticas de productividad
- 🏆 Gamificación y logros
- 🌙 Modo nocturno automático
- 📱 Widget de escritorio
- 🔗 Compartir tareas

---

## 📱 Atajos de Teclado (Futuro)

```
Ctrl + N  → Nueva tarea
Ctrl + R  → Ver recordatorios
Ctrl + S  → Guardar
Escape    → Cancelar
```

---

**🎉 ¡Felicitaciones! Ya dominas el sistema de recordatorios de FocusFlow.**

Para más información técnica, consulta `RECORDATORIOS_IMPLEMENTACION.md`.

