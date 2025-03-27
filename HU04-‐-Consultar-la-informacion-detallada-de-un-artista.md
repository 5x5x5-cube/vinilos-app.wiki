## Historia de Usuario

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **ID**| HU04                                                                   |
| **Título**             | Consultar la información detallada de un artista                                        |
| **Resumen**               | Como usuario visitante quiero ver el detalle de un artista para ampliar información sobre el                                                 |
| **Criterios de Aceptación** | 1. El detalle debe mostrar el nombre, foto y descripción del artista. <br> 2. Si el artista no existe o hay un error en la carga, se debe mostrar un mensaje informativo. <br> 3. La vista debe ser responsive para móviles. <br> 4. Debe existir un botón o acción para volver al listado de artistas.  |
| **Flujo Principal**    | 1. El usuario toca un artista desde el listado. <br> 2. Se navega a la vista de detalle. <br> 3. Se muestra el nombre, imagen y descripción del artista. <br> 4. El usuario puede volver al listado.                        |
| **Diseño/UI**          | [Enlace al mockup o decir “No aplica”]                                  |

### Tareas

| #  | Tarea                                                                                             |
|----|----------------------------------------------------------------------------------------------------|
| 1  | Reutilizar o adaptar el modelo `PerformerDTO`                                                     |
| 2  | Crear endpoint de detalle en `PerformerService` (`GET /performers/{id}`)                          |
| 3  | Implementar función `getArtistById(id)` en `PerformerRepository`                                  |
| 4  | Crear `ArtistDetailViewModel` para manejar la lógica y estados                                    |
| 5  | Diseñar la pantalla `ArtistDetailScreen` en Jetpack Compose                                       |
| 6  | Mostrar nombre, imagen y descripción del artista                                                  |
| 7  | Agregar indicador de carga mientras se obtiene la información                                     |
| 8  | Manejar errores (404, conexión, etc.) con mensajes amigables                                      |
| 9  | Permitir scroll si la descripción es extensa                                                      |
| 10 | Agregar botón o navegación para volver al listado de artistas (HU03)                              |
| 11 | Validar compatibilidad con modo oscuro                                                            |
| 12 | Agregar prueba unitaria para `ArtistDetailViewModel`                                              |
| 13 | Agregar prueba de integración para `ArtistDetailViewModel`                                        |
| 14 | Agregar prueba end to end para el flujo de detalle de artista                                     |
