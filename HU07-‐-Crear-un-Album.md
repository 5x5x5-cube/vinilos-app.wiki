| Campo | Detalle |
|------------------------|-------------------------------------------------------------------------|
| ID|HU07 |
| Título | Crear un album |
| Resumen | Como coleccionista quiero agregar un álbum al listado para mantener actualizado mi catálogo de música |
| Criterios de Aceptación | 1. El formulario debe incluir todos los campos obligatorios: <br> - Nombre del álbum <br> - URL de la portada <br> - Fecha de lanzamiento <br> - Descripción <br> - Género (selección desde lista predefinida, ENUM GENRE) <br> - Sello discográfico (selección desde lista predefinidam ENUM RECORD_LABEL) <br><br> 2. Validaciones de campos: <br> - Todos los campos son obligatorios <br> - La URL de la portada debe ser válida <br> - La fecha de lanzamiento no puede ser futura <br><br> 3. Manejo de estados: <br> - Mostrar indicador de carga durante el proceso <br> - Mostrar mensaje de éxito al completar <br> - Mostrar mensajes de error específicos <br><br> 4. Interfaz de usuario: <br> - Botones de "Guardar" y "Cancelar" <br> - Validación en tiempo real <br> - Preview de la imagen de portada |
| Flujo Principal | 1. El coleccionista accede a la sección de álbumes <br> 2. Selecciona la opción "Agregar álbum" <br> 3. Completa el formulario con los datos requeridos <br> 4. Presiona el botón "Guardar" <br> 5. Recibe confirmación de éxito <br> 6. Es redirigido al listado de álbumes |
| Diseño/UI | No aplica |
Tareas
| # | Tarea |
|----|---------------------------------------------------------------------------------------------|
| 1 | Crear el modelo de datos del álbum para la app móvil |
| 2 | Implementar el servicio para comunicación con el endpoint POST /albums |
| 3 | Crear el ViewModel para manejar la lógica del formulario |
| 4 | Diseñar e implementar la UI del formulario de álbum |
| 5 | Implementar la validación de campos en tiempo real |
| 6 | Crear el componente de preview de imagen |
| 7 | Implementar los selectores para género y sello discográfico |
| 8 | Agregar el manejo de estados (loading, success, error) |
| 9 | Implementar la navegación post-creación |
| 10 | Crear componentes de feedback (mensajes de éxito/error) |
| 11 | Implementar la lógica de cancelación y limpieza de formulario |
| 12 | Agregar pruebas unitarias para validaciones y lógica de negocio |
| 13 | Agregar pruebas de integración con el backend |
| 14 | Realizar pruebas de UI en diferentes dispositivos |
| 15 | Documentar el flujo de creación de álbumes |