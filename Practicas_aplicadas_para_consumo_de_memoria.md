## Buenas prácticas aplicadas para consumo de memoria

Durante el desarrollo de la aplicación Vinilos App, se implementaron diversas buenas prácticas enfocadas en garantizar un uso eficiente de la memoria, evitando fugas y asegurando un rendimiento estable en dispositivos con recursos limitados. A continuación se describen las principales:

### 1. Uso de ViewModel para preservar datos entre recomposiciones

Se emplearon clases que extienden de AndroidViewModel para almacenar y gestionar el estado de cada pantalla. Esto evita la recreación innecesaria de datos en cada recomposición de Compose, reduciendo el uso de memoria en tiempo de ejecución.

Ejemplo: AlbumViewModel.kt, PerformerViewModel.kt, CollectorViewModel.kt

### 2. Aplicación de LiveData + observeAsState() en lugar de recargas constantes
Se utilizó LiveData en combinación con observeAsState() en Jetpack Compose para observar los cambios sin forzar recargas pesadas o innecesarias de la UI, lo cual evita el consumo excesivo de recursos y asegura una actualización eficiente.

Ejemplo: AlbumsScreen.kt observa albumViewModel.albums

### 3. Implementación de LazyColumn para listas largas
Las listas de álbumes, artistas y coleccionistas se renderizan usando LazyColumn, lo cual asegura que solo los elementos visibles se mantengan en memoria, evitando que toda la lista sea cargada de forma inmediata.

Ejemplo: AlbumsScreen.kt, PerformerScreen.kt, CollectorScreen.kt

### 4. Carga de imágenes con AsyncImage y tamaños controlados
Se integró la librería Coil con AsyncImage y tamaños específicos (modifier.size(48.dp)) para evitar que imágenes en alta resolución consuman más memoria de la necesaria. Esto previene saturaciones innecesarias del heap al manipular imágenes grandes.

Ejemplo: AlbumRow.kt, PerformerRow.kt, CollectorRow.kt

### 5. Separación de lógica pesada en Dispatchers.IO
La lógica de red (parsing de JSON y llamadas HTTP) fue desplazada a hilos de entrada/salida usando withContext(Dispatchers.IO) dentro de corrutinas, permitiendo que el hilo principal no cargue operaciones pesadas que puedan provocar picos de uso de memoria.

Ejemplo: AlbumDetailViewModel.kt, PerformerDetailViewModel.kt