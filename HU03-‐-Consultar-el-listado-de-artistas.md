## Historia de Usuario

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **ID**| HU03                                                                   |
| **Título**             | Consultar el listado de artistas                                          |
| **Resumen**               | Como usuario visitante quiero ver el listado de artistas para escoger los que mas me interesan                                                    |
| **Criterios de Aceptación** | 1. El listado debe mostrar el nombre y foto de cada artista. <br> 2. El listado debe estar ordenado alfabéticamente por defecto. <br> 3. El usuario debe poder hacer scroll para ver más artistas. <br> 4. El diseño debe adaptarse a diferentes tamaños de pantalla. <br> 5. Si no hay artistas disponibles, se debe mostrar un mensaje “No se encontraron artistas”. <br> 6. Al tocar un artista, debe redirigir a su vista de información detallada (HU04). |
| **Flujo Principal**    | 1. El usuario abre la app. <br> 2. Navega a la sección de artistas. <br> 3. Visualiza la lista de artistas disponibles. <br> 4. Toca un artista para ver más información.                             |
| **Diseño/UI**          | [Enlace al mockup o decir “No aplica”]                                  |

### Tareas

| #  | Tarea                                                                                       | Estado |
|----|----------------------------------------------------------------------------------------------|--------|
| 1  | Definir el modelo de datos `PerformerDTO`                                                    | ⬜      |
| 2  | Crear la interfaz `PerformerService` con Retrofit (`GET /performers`)                        | ⬜      |
| 3  | Implementar la clase `PerformerRepository`                                                   | ⬜      |
| 4  | Crear el `ArtistListViewModel` y manejar estados (loading, éxito, error)                     | ⬜      |
| 5  | Diseñar el componente de pantalla `ArtistListScreen` en Jetpack Compose                      | ⬜      |
| 6  | Crear el componente `ArtistListItem` para mostrar cada artista (nombre + imagen)             | ⬜      |
| 7  | Implementar la navegación hacia el detalle del artista (HU04)                                | ⬜      |
| 8  | Mostrar mensaje si no se encuentran artistas                                                  | ⬜      |
| 9  | Agregar indicador de carga mientras se consultan los datos                                   | ⬜      |
| 10 | Manejar errores de red y mostrar mensaje amigable                                             | ⬜      |
| 11 | Validar que el diseño sea responsive y soporte modo oscuro                                    | ⬜      |
| 12 | Agregar prueba unitaria o de integración para el `ArtistListViewModel`                       | ⬜      |
