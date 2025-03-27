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


| #  | Tarea                                                                                      |
|----|---------------------------------------------------------------------------------------------|
| 1  | Crear el modelo de datos del artista                                                |
| 2  | Crear el servicio y definir el método para obtener los artistas      |
| 3  | Implementar el repository para conectar el servicio                 |
| 4  | Crear el ViewModel para consultar y exponer los datos a la UI                    |
| 5  | Manejar estados de carga, éxito y error en el ViewModel                                   |
| 6  | Crear la pantalla de la lista de artistas usando Jetpack Compose                               |
| 7  | Implementar el componente para visualizar a cada artista     |
| 8  | Conectar el evento de clic al detalle del artista (navegación hacia HU04)                 |
| 9  | Mostrar mensaje si no se encuentran artistas                                               |
| 10| Manejar errores y mostrar mensaje informativo si la API falla                             |
| 11| Validar que la UI funcione correctamente en diferentes tamaños de pantalla  |
| 12 | Agregar pruebas unitarias                                        |
| 13| Agregar pruebas de integración (ViewModel + Repository + Service)        |
| 14| Agregar prueba end to end para verificar la carga y navegación desde la UI                |

