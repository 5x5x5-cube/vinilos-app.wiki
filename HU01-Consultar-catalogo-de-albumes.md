## Historia de Usuario HU01

| Campo                  | Detalle                                                                 |
|------------------------|-------------------------------------------------------------------------|
| **ID**| HU01                                                                   |
| **Título**             | Consultar catálogo de álbumes                                         |
| **Resumen**               | Como usuario visitante quiero navegar el catalogo de los álbumes para escoger los que mas me interesan  |
| **Criterios de Aceptación** | 1. El usuario debe poder visualizar una lista de álbumes con su imagen de portada, nombre y artista principal. |
| | 2. La lista de álbumes debe obtenerse desde la API REST previamente desarrollada. |
| | 3. La interfaz debe ser responsive y adaptarse a diferentes tamaños de pantalla en dispositivos móviles. |
| | 4. El usuario debe poder hacer scroll para ver más álbumes |
| | 5. En caso de error en la carga del catálogo, debe mostrarse un mensaje de error claro. |
| | 6. Al seleccionar un álbum, el usuario debe ser redirigido a la pantalla de detalles del álbum (HU02). |
| **Flujo Principal**    | 1. El usuario abre la aplicación. |
| | 2. La aplicación muestra el catálogo de álbumes. |
| | 3. Si la carga es exitosa, se muestra la lista de álbumes con su nombre y artista principal. |
| | 4. Si hay un error en la carga, se muestra un mensaje de error. |
| | 5. El usuario puede desplazarse por la lista y seleccionar un álbum. |
| | 6. Al seleccionar un álbum, el usuario es dirigido a la pantalla de detalles (HU02). |
| **Diseño/UI**          | <img width="129" alt="image" src="https://github.com/user-attachments/assets/069c01ce-62d7-4f96-9870-1dad5a32fdc4" />                                 |

### Tareas


| #  | Tarea                                                                                      |
|----|---------------------------------------------------------------------------------------------|
| 1  |  Configurar proyecto en Android Studio                                      |
| 2  |      Conectar API para obtener lista de álbumes          |
| 3 | Diseñar UI de lista de álbumes |
| 4  |  Mostrar álbumes con RecyclerView o LazyColumn.       |
| 5  |  Implementar navegación a detalle del álbum  |
| 6 | Manejo de errores en carga de datos  |
| 7 |  Pruebas unitarias.   |

