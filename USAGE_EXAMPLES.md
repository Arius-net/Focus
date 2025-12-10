# 📖 Ejemplos de Uso - Repositories

## 🔐 AuthRepository

### Uso en ViewModels

```kotlin
import com.example.focusfflow.data.remote.Resource
import com.example.focusfflow.data.remote.api.RetrofitClient
import com.example.focusfflow.data.repository.AuthRepository

class MiViewModel : ViewModel() {
    
    private val authRepository = AuthRepository(
        RetrofitClient.apiService,
        RetrofitClient.getTokenManager()
    )
    
    // LOGIN
    fun login(email: String, password: String) {
        viewModelScope.launch {
            when (val result = authRepository.login(email, password)) {
                is Resource.Success -> {
                    // Login exitoso
                    val token = result.data?.token
                    val usuario = result.data?.usuario
                    // El token ya está guardado automáticamente
                }
                is Resource.Error -> {
                    // Manejar error
                    val mensaje = result.message
                }
                is Resource.Loading -> {
                    // Mostrar cargando
                }
            }
        }
    }
    
    // REGISTRO
    fun register(nombre: String, email: String, password: String) {
        viewModelScope.launch {
            when (val result = authRepository.register(nombre, email, password)) {
                is Resource.Success -> {
                    // Registro exitoso, usuario ya está logueado
                    val usuario = result.data?.usuario
                }
                is Resource.Error -> {
                    // Error
                }
                is Resource.Loading -> {}
            }
        }
    }
    
    // VER PERFIL
    fun getProfile() {
        viewModelScope.launch {
            when (val result = authRepository.getProfile()) {
                is Resource.Success -> {
                    val nombre = result.data?.nombre
                    val email = result.data?.correo
                }
                is Resource.Error -> {}
                is Resource.Loading -> {}
            }
        }
    }
    
    // ACTUALIZAR PERFIL
    fun updateProfile(nuevoNombre: String? = null, nuevoEmail: String? = null) {
        viewModelScope.launch {
            when (val result = authRepository.updateProfile(
                nombre = nuevoNombre,
                correo = nuevoEmail,
                contrasena = null // O nueva contraseña
            )) {
                is Resource.Success -> {
                    // Perfil actualizado
                }
                is Resource.Error -> {}
                is Resource.Loading -> {}
            }
        }
    }
    
    // LOGOUT
    fun logout() {
        viewModelScope.launch {
            authRepository.logout()
            // Redirigir a login
        }
    }
    
    // ELIMINAR CUENTA
    fun deleteAccount() {
        viewModelScope.launch {
            when (val result = authRepository.deleteAccount()) {
                is Resource.Success -> {
                    // Cuenta eliminada, redirigir a login
                }
                is Resource.Error -> {}
                is Resource.Loading -> {}
            }
        }
    }
}
```

---

## 📋 TaskRepository

### Uso en ViewModels

```kotlin
import com.example.focusfflow.data.model.Task
import com.example.focusfflow.data.remote.Resource
import com.example.focusfflow.data.remote.api.RetrofitClient
import com.example.focusfflow.data.repository.TaskRepository

class MiTaskViewModel : ViewModel() {
    
    private val taskRepository = TaskRepository(RetrofitClient.apiService)
    
    // Observar la lista de tareas
    val tasks = taskRepository.tasks
    
    // CARGAR TODAS LAS TAREAS
    fun loadTasks() {
        viewModelScope.launch {
            when (val result = taskRepository.fetchActivities()) {
                is Resource.Success -> {
                    // Tareas cargadas en taskRepository.tasks
                    val tareas = result.data // Lista de Tasks
                }
                is Resource.Error -> {
                    // Error al cargar
                }
                is Resource.Loading -> {}
            }
        }
    }
    
    // CREAR NUEVA TAREA
    fun createTask(titulo: String, descripcion: String, duracionMin: String) {
        viewModelScope.launch {
            val nuevaTarea = Task(
                title = titulo,
                description = descripcion,
                priority = "Media",
                duration = duracionMin,
                fechaInicio = Task.createFechaInicio() // Fecha actual
            )
            
            when (val result = taskRepository.addTask(nuevaTarea)) {
                is Resource.Success -> {
                    // Tarea creada exitosamente
                    val tareaCreada = result.data
                }
                is Resource.Error -> {
                    // Error al crear
                }
                is Resource.Loading -> {}
            }
        }
    }
    
    // ACTUALIZAR TAREA
    fun updateTask(tarea: Task) {
        viewModelScope.launch {
            when (val result = taskRepository.updateTask(tarea)) {
                is Resource.Success -> {
                    // Tarea actualizada
                }
                is Resource.Error -> {}
                is Resource.Loading -> {}
            }
        }
    }
    
    // MARCAR COMO COMPLETADA
    fun completeTask(taskId: String) {
        viewModelScope.launch {
            when (val result = taskRepository.completeTask(taskId)) {
                is Resource.Success -> {
                    // Tarea completada
                    val tareaCompletada = result.data
                }
                is Resource.Error -> {}
                is Resource.Loading -> {}
            }
        }
    }
    
    // ELIMINAR TAREA
    fun deleteTask(taskId: String) {
        viewModelScope.launch {
            when (val result = taskRepository.deleteTask(taskId)) {
                is Resource.Success -> {
                    // Tarea eliminada
                }
                is Resource.Error -> {}
                is Resource.Loading -> {}
            }
        }
    }
    
    // ALTERNAR RECORDATORIO (solo local)
    fun toggleReminder(taskId: String, enabled: Boolean) {
        taskRepository.toggleReminder(taskId, enabled)
    }
}
```

---

## 🎨 En Composables (UI)

### Observar cambios en tiempo real

```kotlin
@Composable
fun MiPantalla(viewModel: MiTaskViewModel = viewModel()) {
    // Observar la lista de tareas
    val tasks by viewModel.tasks.collectAsState()
    
    LazyColumn {
        items(tasks) { tarea ->
            TaskItem(
                task = tarea,
                onComplete = { viewModel.completeTask(tarea.id) },
                onDelete = { viewModel.deleteTask(tarea.id) }
            )
        }
    }
    
    // Cargar tareas al inicio
    LaunchedEffect(Unit) {
        viewModel.loadTasks()
    }
}
```

---

## 🔄 Patrón de manejo de estados

### ViewModel con UI State

```kotlin
data class UiState<T>(
    val isLoading: Boolean = false,
    val data: T? = null,
    val error: String? = null
)

class MiViewModel : ViewModel() {
    var uiState by mutableStateOf(UiState<List<Task>>())
        private set
    
    fun loadTasks() {
        viewModelScope.launch {
            uiState = uiState.copy(isLoading = true, error = null)
            
            when (val result = taskRepository.fetchActivities()) {
                is Resource.Success -> {
                    uiState = uiState.copy(
                        isLoading = false,
                        data = result.data
                    )
                }
                is Resource.Error -> {
                    uiState = uiState.copy(
                        isLoading = false,
                        error = result.message
                    )
                }
                is Resource.Loading -> {
                    uiState = uiState.copy(isLoading = true)
                }
            }
        }
    }
}
```

### En el Composable

```kotlin
@Composable
fun MiPantalla(viewModel: MiViewModel = viewModel()) {
    val state = viewModel.uiState
    
    Box(modifier = Modifier.fillMaxSize()) {
        when {
            state.isLoading -> {
                CircularProgressIndicator(modifier = Modifier.align(Alignment.Center))
            }
            state.error != null -> {
                Text(
                    text = state.error,
                    color = MaterialTheme.colorScheme.error,
                    modifier = Modifier.align(Alignment.Center)
                )
            }
            state.data != null -> {
                LazyColumn {
                    items(state.data) { tarea ->
                        TaskItem(task = tarea)
                    }
                }
            }
        }
    }
}
```

---

## 🎯 Consejos de Uso

### 1. Siempre usar viewModelScope
```kotlin
// ✅ CORRECTO
viewModelScope.launch {
    authRepository.login(email, password)
}

// ❌ INCORRECTO
GlobalScope.launch {
    authRepository.login(email, password)
}
```

### 2. Manejar los 3 estados de Resource
```kotlin
when (result) {
    is Resource.Success -> { /* Éxito */ }
    is Resource.Error -> { /* Error */ }
    is Resource.Loading -> { /* Cargando */ }
}
```

### 3. Cancelar operaciones al salir
El `viewModelScope` se cancela automáticamente cuando el ViewModel se destruye.

### 4. Validar antes de enviar a la API
```kotlin
fun createTask() {
    if (title.isBlank()) {
        errorMessage = "El título es obligatorio"
        return
    }
    
    // Ahora sí, llamar a la API
    viewModelScope.launch {
        taskRepository.addTask(...)
    }
}
```

---

## 📱 Ejemplo Completo: Pantalla de Perfil

```kotlin
// ViewModel
class ProfileViewModel : ViewModel() {
    private val authRepository = AuthRepository(
        RetrofitClient.apiService,
        RetrofitClient.getTokenManager()
    )
    
    var nombre by mutableStateOf("")
    var email by mutableStateOf("")
    var isLoading by mutableStateOf(false)
    var errorMessage by mutableStateOf<String?>(null)
    
    init {
        loadProfile()
    }
    
    private fun loadProfile() {
        viewModelScope.launch {
            isLoading = true
            when (val result = authRepository.getProfile()) {
                is Resource.Success -> {
                    isLoading = false
                    nombre = result.data?.nombre ?: ""
                    email = result.data?.correo ?: ""
                }
                is Resource.Error -> {
                    isLoading = false
                    errorMessage = result.message
                }
                is Resource.Loading -> {}
            }
        }
    }
    
    fun updateProfile() {
        viewModelScope.launch {
            isLoading = true
            when (val result = authRepository.updateProfile(nombre, email)) {
                is Resource.Success -> {
                    isLoading = false
                    // Perfil actualizado
                }
                is Resource.Error -> {
                    isLoading = false
                    errorMessage = result.message
                }
                is Resource.Loading -> {}
            }
        }
    }
    
    fun logout(onLogout: () -> Unit) {
        viewModelScope.launch {
            authRepository.logout()
            onLogout()
        }
    }
}

// Screen
@Composable
fun ProfileScreen(
    navController: NavController,
    viewModel: ProfileViewModel = viewModel()
) {
    Column(modifier = Modifier.padding(16.dp)) {
        if (viewModel.isLoading) {
            CircularProgressIndicator()
        }
        
        if (viewModel.errorMessage != null) {
            Text(
                text = viewModel.errorMessage!!,
                color = MaterialTheme.colorScheme.error
            )
        }
        
        OutlinedTextField(
            value = viewModel.nombre,
            onValueChange = { /* viewModel.onNombreChange(it) */ },
            label = { Text("Nombre") }
        )
        
        OutlinedTextField(
            value = viewModel.email,
            onValueChange = { /* viewModel.onEmailChange(it) */ },
            label = { Text("Email") }
        )
        
        Button(onClick = { viewModel.updateProfile() }) {
            Text("Guardar cambios")
        }
        
        Button(
            onClick = { 
                viewModel.logout { 
                    navController.navigate("login") {
                        popUpTo(0) { inclusive = true }
                    }
                }
            }
        ) {
            Text("Cerrar sesión")
        }
    }
}
```

---

**¡Usa estos ejemplos como referencia para implementar nuevas funcionalidades! 🚀**

