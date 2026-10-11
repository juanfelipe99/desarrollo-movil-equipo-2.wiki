| **Identificador** | HU12 |
|---|---|
| **Nombre** | Agregar músicos a una banda |
| **Descripción** | Como coleccionista quiero agregar músicos a una banda para actualizar su información |
| **Criterios de aceptación** | * Al seleccionar Agregar músico, se muestra el listado de músicos disponibles. El listado excluye a los músicos que ya son integrantes de la banda |
| | * El botón Confirmar permanece deshabilitado hasta que se selecciona un músico |
| | * Mientras se procesa la asociación, se muestra un indicador de carga y se deshabilitan las acciones para evitar envíos duplicados |
| | * Si la asociación es exitosa, se muestra un mensaje de confirmación, se regresa al detalle de la banda y el músico aparece en la lista de integrantes |
| | * Si no hay músicos disponibles para asociar, se muestra un mensaje informativo indicando ese estado |
| | * Si ocurre un error de conexión, se muestra un mensaje informativo con la opción Reintentar y se conserva la selección del usuario |
| | * Si la banda o el músico ya no existen, se muestra un mensaje indicándolo y se actualiza el listado |
| **Mockups** | <img width="977" height="847" alt="Sprint 2 · HU12 · Agregar integrante a una banda" src="https://github.com/user-attachments/assets/6c4e88be-2860-4dc7-aed0-987e08f6d06d" /> |
| **Autor** | Juan David Zea González |

## Tareas

| **Descripción** | **Responsable** | **Issue** |
|---|---|---|
| Obtener del servidor los músicos y las bandas, y armar la lista de músicos que se pueden agregar | Juan David Zea González | [HU12 · T1 · #59](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/59) |
| ViewModel con estados de carga, selección, envío en curso, éxito y error, evitando envíos duplicados | Juan David Zea González | [HU12 · T2 · #60](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/60) |
| Pantalla de selección: lista de selección única, Confirmar deshabilitado sin selección | Juan David Zea González | [HU12 · T3 · #61](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/61) |
| Integración con el detalle de la banda: botón Agregar músico solo para el coleccionista, mensaje de éxito y refresco de la lista de integrantes | Juan David Zea González | [HU12 · T4 · #62](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/62) |
| Manejo de errores: sin conexión con Reintentar conservando la selección, y banda o músico inexistente (404) | Juan David Zea González | [HU12 · T5 · #63](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/63) |
| Pruebas de la historia: validación de todos los criterios, ejecución, errores y reintentos | Juan David Zea González | [HU12 · T6 · #64](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/64) |
