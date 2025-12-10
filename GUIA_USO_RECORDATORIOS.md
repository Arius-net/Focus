# 🎯 Guía Rápida de Uso - Sistema de Recordatorios

## ✅ ¿Qué se ha implementado?

Ahora tu app **FocusFlow** tiene un sistema completo de recordatorios con notificaciones de Android. Cuando creas una tarea con duración, automáticamente se programa un recordatorio que sonará cuando se cumpla el tiempo.

## 📱 Cómo Usar

### 1. Crear una Tarea con Recordatorio

#### Opción A: Desde la pantalla de Tareas
1. Abre la app
2. Ve a la pantalla "Tareas" (ícono de lista)
3. Presiona el botón "+" verde
4. Rellena el formulario:
   - **Título**: Nombre de tu tarea (ejemplo: "Estudiar matemáticas")
   - **Descripción**: Detalles adicionales (opcional)
   - **Prioridad**: Alta/Media/Baja
   - **Duración**: Número de minutos (ejemplo: 5)
5. Presiona "Guardar datos"
6. ✅ **El recordatorio se programa automáticamente**

#### Opción B: Desde la pantalla de Recordatorios
1. Ve a la pantalla "Recordatorios" (ícono de campana 🔔)
2. Presiona el botón "+" verde
3. Sigue los mismos pasos que la Opción A
4. ✅ **El recordatorio se programa automáticamente**

### 2. Gestionar Recordatorios

1. Ve a la pantalla "Recordatorios"
2. Verás una lista de todas tus tareas que tienen duración configurada
3. Cada tarea muestra:
   - **Título** de la tarea
   - **"Sonará en: X min (a las HH:MM)"** - Cuándo recibirás la notificación
   - **Switch (interruptor)** para activar/desactivar el recordatorio

4. Para **desactivar** un recordatorio:
   - Desliza el switch hacia la izquierda (gris)
   - La alarma se cancela automáticamente

5. Para **activar** un recordatorio:
   - Desliza el switch hacia la derecha (azul/verde)
   - La alarma se programa automáticamente

### 3. Recibir Notificaciones

Cuando llegue el momento (duración cumplida):
1. Recibirás una notificación en tu dispositivo con:
   - 🔔 Ícono de campana
   - Título: "⏰ [Nombre de tu tarea]"
   - Mensaje: "Es hora de completar tu tarea: [descripción]"
   - Vibración y sonido

2. Al tocar la notificación:
   - Se abre la app FocusFlow automáticamente

## ⏰ Ejemplo Práctico

### Escenario:
Quieres recordarte estudiar en 10 minutos.

### Pasos:
1. **Hora actual**: 14:30
2. Creas una tarea:
   - Título: "Estudiar inglés"
   - Duración: 10 minutos
3. La app programa:
   - Inicio: 14:31 (1 minuto en el futuro por restricción de BD)
   - Notificación: 14:41 (14:30 + 1 min + 10 min)
4. A las **14:41** recibirás la notificación ✅

## 🔐 Permisos Necesarios

### Primera Vez que usas Recordatorios:

#### Android 13 o superior:
1. Al entrar a la pantalla de Recordatorios, verás una solicitud de permisos
2. Presiona **"Permitir"** para habilitar notificaciones
3. Si presionaste "No permitir", puedes habilitarlo manualmente:
   - Ve a **Configuración** de Android
   - **Aplicaciones** → **FocusFlow**
   - **Notificaciones** → Activa "Mostrar notificaciones"

#### Android 12 o superior (algunos dispositivos):
Si las notificaciones no funcionan:
1. Ve a **Configuración** de Android
2. **Aplicaciones** → **FocusFlow**
3. **Alarmas y recordatorios**
4. Activa "Permitir configurar alarmas y recordatorios"

## ❓ Preguntas Frecuentes

### ¿Qué pasa si cierro la app?
- ✅ **Las alarmas siguen funcionando** aunque cierres la app o reinicies el dispositivo
- Android mantiene las alarmas programadas en segundo plano

### ¿Puedo crear una tarea sin recordatorio?
- ✅ Sí, simplemente deja la duración vacía o en "0"
- La tarea se creará pero no se programará ningún recordatorio

### ¿Qué pasa si desinstalo y reinstalo la app?
- ❌ Todas las alarmas programadas se borrarán
- Deberás crear las tareas nuevamente

### ¿Por qué mi tarea dice "Sonará en 11 minutos" si puse duración de 10?
- Esto es normal. La app programa el inicio para 1 minuto en el futuro (requisito de la base de datos)
- Entonces: 1 min (inicio) + 10 min (duración) = 11 min total

### ¿Puedo cambiar el sonido de la notificación?
- Por ahora, usa el sonido predeterminado del sistema
- Puedes cambiar el sonido general de notificaciones en:
  - **Configuración de Android** → **Sonido** → **Sonido de notificación predeterminado**

### ¿Las notificaciones funcionan en modo silencio/no molestar?
- Depende de tu configuración de Android
- Para asegurar que suenen:
  - Ve a **Configuración** → **No molestar**
  - Agrega FocusFlow a las excepciones

## 🐛 Solución de Problemas

### No recibo notificaciones:

1. **Verifica permisos**:
   - Configuración → Aplicaciones → FocusFlow → Notificaciones → ✅ Activado

2. **Verifica que la tarea tenga duración**:
   - Solo las tareas con duración > 0 tienen recordatorio

3. **Verifica el switch en Recordatorios**:
   - Debe estar activado (azul/verde)

4. **Reinicia la app**:
   - Cierra completamente la app y ábrela de nuevo

5. **Verifica restricciones del fabricante**:
   - Algunos fabricantes (Xiaomi, Huawei, Samsung) tienen optimización agresiva
   - Desactiva la "optimización de batería" para FocusFlow:
     - Configuración → Batería → Optimización de batería → FocusFlow → No optimizar

### La app crashea al crear tarea:

1. **Verifica la conexión a internet**:
   - La app necesita conexión para comunicarse con la API

2. **Verifica que el servidor esté corriendo**:
   - El backend debe estar activo en `http://10.0.2.2:9090`

3. **Verifica los logs**:
   - Abre Logcat en Android Studio y busca mensajes de error

## 🎨 Personalización Futura

En futuras versiones podrías agregar:
- 🎵 Selector de sonido personalizado
- 🔁 Recordatorios recurrentes (diario, semanal)
- ⏰ Hora específica en lugar de duración
- 📅 Calendario de recordatorios
- 🎯 Categorías y etiquetas
- 📊 Estadísticas de tareas completadas

## 📞 Soporte

Si tienes problemas:
1. Revisa los logs en Android Studio (Logcat)
2. Verifica que el backend esté funcionando
3. Asegúrate de tener los permisos correctos
4. Revisa el archivo `RECORDATORIOS_IMPLEMENTACION.md` para detalles técnicos

---

**¡Disfruta de tus recordatorios! 🎉**

