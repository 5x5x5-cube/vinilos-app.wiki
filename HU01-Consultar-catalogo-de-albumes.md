## Historia de Usuario HU01

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **ID**| HU01                                                                   |
| **Título**             | Consultar catálogo de álbumes                                         |
| **Resumen**               | Como usuario visitante quiero navegar el catalogo de los álbumes para escoger los que mas me interesan  |
| **Criterios de Aceptación** | El usuario debe poder visualizar una lista de álbumes con su imagen de portada, nombre y artista principal. |
| | La lista de álbumes debe obtenerse desde la API REST previamente desarrollada. |
| | La interfaz debe ser responsive y adaptarse a diferentes tamaños de pantalla en dispositivos móviles. |
| | Debe haber un indicador de carga mientras se obtienen los datos de la API. |
| | En caso de error en la carga del catálogo, debe mostrarse un mensaje de error claro. |
| | Al seleccionar un álbum, el usuario debe ser redirigido a la pantalla de detalles del álbum (HU02). |
| **Flujo Principal**    | 1. El usuario abre la aplicación. |
| | 2. La aplicación muestra el catálogo de álbumes. |
| | 3. Si la carga es exitosa, se muestra la lista de álbumes con su nombre y artista principal. |
| | 4. Si hay un error en la carga, se muestra un mensaje de error. |
| | 5. El usuario puede desplazarse por la lista y seleccionar un álbum. |
| | 6. Al seleccionar un álbum, el usuario es dirigido a la pantalla de detalles (HU02). |
| **Diseño/UI**          | [Enlace al mockup o decir “No aplica”]                                  |

### Tareas


| #  | Tarea                                                                                      |
|----|---------------------------------------------------------------------------------------------|
| 1  |  Configurar Android Studio y crear el proyecto en Kotlin.                                       |
| 2  |      Implementar conexión con la API REST para obtener la lista de álbumes.          |
| 3 | Diseñar la interfaz de usuario para la lista de álbumes siguiendo el diseño UX/UI definido en el Sprint 0. |
| 4  |  Mostrar los álbumes en una lista usando RecyclerView o LazyColumn.       |
| 5  |  Implementar la navegación a la pantalla de detalle del álbum al hacer clic en un álbum.  |
| 6 |  Manejo de errores y mensajes en caso de fallo en la carga de datos.   |
| 7 |  Pruebas unitarias.   |

