## Historia de Usuario HU02

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **ID**| HU02                                                                   |
| **Título**             | Consultar la información detallada de un álbum                                       |
| **Resumen**               | Como usuario visitante quiero ver el detalle de un álbum para ampliar información sobre él.  |
| **Criterios de Aceptación** | 1. La aplicación debe mostrar el nombre, portada, fecha de lanzamiento, descripción, genero y sello discográfico.|
| | 2. La información debe obtenerse de la API REST.|
| | 3. Si hay un error al obtener los datos, se debe mostrar un mensaje genérico de error.|
| | 4. Debe haber un botón para volver al catálogo de álbumes. |
| **Flujo Principal**    |          1. El usuario selecciona un álbum desde el catálogo (HU01).|
| | 2. La aplicación muestra la pantalla de detalles del álbum.|
| | 3. Si la carga es exitosa, se muestra la información del álbum (nombre, portada, fecha de lanzamiento, descripción, género y sello discográfico).|
| | 4. Si hay un error en la carga, se muestra un mensaje de error.|
| | 5. El usuario puede regresar al catálogo tocando un botón de "Volver".                    |
| **Diseño/UI**          | [Enlace al mockup o decir “No aplica”]                                  |

### Tareas


| #  | Tarea                                                                                      |
|----|---------------------------------------------------------------------------------------------|
| 1  |   Implementar la conexión con la API REST para obtener los detalles de un álbum específico.                       |
| 2  |         Diseñar la interfaz de usuario para la pantalla de detalle del álbum según el diseño UX/UI definido en el Sprint 0.       |
| 3  |      Implementar la funcionalidad del botón de regreso al catálogo de álbumes.      |
| 4  |            Manejo de errores y mensajes en caso de fallo en la carga de datos.                      |
| 5 |               Pruebas unitarias                         |


