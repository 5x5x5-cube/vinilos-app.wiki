| Campo | Detalle |
|------------------------|-------------------------------------------------------------------------|
| ID|HU07 |
| Título | Crear un album |
| Resumen | Como coleccionista quiero agregar un álbum al listado para mantener actualizado mi catálogo de música |
| Criterios de Aceptación | 1. El formulario debe incluir todos los campos obligatorios: <br> - Nombre del álbum <br> - URL de la portada <br> - Fecha de lanzamiento <br> - Descripción <br> - Género (selección desde lista predefinida, ENUM GENRE) <br> - Sello discográfico (selección desde lista predefinidam ENUM RECORD_LABEL) <br><br> 2. Validaciones de campos: <br> - Todos los campos son obligatorios <br> - La URL de la portada debe ser válida <br> - La fecha de lanzamiento no puede ser futura <br><br> 3. Manejo de estados: <br> - Mostrar indicador de carga durante el proceso <br> - Mostrar mensaje de éxito al completar <br> - Mostrar mensajes de error específicos <br><br> 4. Interfaz de usuario: <br> - Botones de "Guardar" y "Cancelar" <br> - Validación en tiempo real <br> - Preview de la imagen de portada |
| Flujo Principal | 1. El coleccionista accede a la sección de álbumes <br> 2. Selecciona la opción "Agregar álbum" <br> 3. Completa el formulario con los datos requeridos <br> 4. Presiona el botón "Guardar" <br> 5. Recibe confirmación de éxito <br> 6. Es redirigido al listado de álbumes |
| Diseño/UI | ![Formulario Album](https://github.com/user-attachments/assets/1ff3e670-3149-4939-bfaa-f370ddd50b56) |


Tareas
| # | Tarea |
|----|---------------------------------------------------------------------------------------------|
| 1 | Diseño de UI |
| 2 | Implementar lógica de negocio en formulario |
| 3 | Integración con backend y manejo de errores |
| 4 | Pruebas unitarias |