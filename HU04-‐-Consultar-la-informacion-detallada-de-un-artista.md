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
| 1  | Validar o extender el modelo de datos del artista si es necesario                                |
| 2  | Crear el servicio y definir el método para obtener el artista por ID    |
| 3  | Implementar el repository para conectar el servicio con la lógica de negocio                     |
| 4  | Crear el ViewModel para consultar el artista y exponer los datos a la UI                         |
| 5  | Manejar estados de carga, éxito y error en el ViewModel                                           |
| 6  | Crear la pantalla de detalle del artista                                   |
| 7  | Mostrar nombre, imagen y descripción del artista                                                  |
| 8  | Permitir volver al listado de artistas (HU03) mediante navegación o botón                         |
| 9  | Mostrar mensaje si ocurre un error al cargar el detalle del artista                              |
| 10 | Validar que la UI funcione correctamente en diferentes tamaños de pantalla                       |
| 11 | Agregar pruebas unitarias                                                                         |
| 12 | Agregar pruebas de integración (ViewModel + Repository + Service)                                |
| 13 | Agregar prueba end to end para verificar la visualización del detalle y retorno al listado       |

