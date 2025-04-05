| Campo | Detalle |
|------------------------|-------------------------------------------------------------------------|
| ID| HU08 |
| Título | Asociar tracks con un álbum |
| Resumen | Como usuario quiero poder agregar tracks a un álbum para actualizar el catálogo |
| Criterios de Aceptación | 1. Datos requeridos del track: <br> - Nombre de la canción (obligatorio) <br> - Duración en formato "mm:ss" (obligatorio) <br><br> 2. Validaciones: <br> - El álbum al que se agregará el track debe existir <br> - El formato de duración debe ser válido <br><br> 3. Manejo de estados: <br> - Mostrar indicador de carga durante el proceso <br> - Mostrar mensaje de éxito al completar <br> - Mostrar mensajes de error específicos <br><br> 4. Interfaz de usuario: <br> - Botones de "Guardar" y "Cancelar" <br> - Validación en tiempo real |
| Flujo Principal | 1. El usuario selecciona un álbum existente <br> 2. Accede a la sección de tracks del álbum <br> 3. Selecciona "Agregar track" <br> 4. Ingresa nombre y duración del track <br> 5. Guarda la información <br> 6. Recibe confirmación de éxito <br> 6. Es redirigido al detalle del album |
| Diseño/UI | ![Formulario Track](https://github.com/user-attachments/assets/29f6d85a-ab91-442d-a762-28fab2a40c1f) |


Tareas
| # | Tarea |
|----|---------------------------------------------------------------------------------------------|
| 1 | Diseño de UI |
| 2 | Implementar lógica de negocio en formulario |
| 3 | Integración con backend y manejo de errores |
| 4 | Pruebas unitarias |