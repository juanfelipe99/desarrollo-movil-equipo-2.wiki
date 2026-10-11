| **Identificador** | HU15 |
|---|---|
| **Nombre** | Agregar un álbum a un artista |
| **Descripción** | Como coleccionista quiero agregar un álbum a un artista para actualizar su información |
| **Criterios de aceptación** | * En el detalle de un artista (músico o banda), la opción Agregar álbum solo está visible si el usuario ingresó con el rol Coleccionista |
| | * Al seleccionar Agregar álbum, se muestra el listado de álbumes disponibles con su carátula y título. El listado excluye los álbumes que ya están asociados al artista |
| | * Si el artista es una banda y el álbum ya tiene otro artista asociado, se advierte que esa asociación será reemplazada |
| | * El botón Confirmar permanece deshabilitado hasta que se selecciona un álbum |
| | * Mientras se guarda la asociación, se muestra un indicador de carga y se deshabilitan las acciones para evitar envíos duplicados |
| | * Si la asociación es exitosa, se muestra un mensaje de confirmación, se regresa al detalle del artista y el álbum aparece en su discografía |
| | * Si no hay álbumes disponibles para asociar, se muestra un mensaje informativo indicando ese estado |
| | * Si ocurre un error de conexión, se muestra un mensaje informativo con la opción Reintentar y se conserva la selección del usuario |
| | * El usuario puede cancelar la operación y regresar al detalle del artista con la navegación superior sin guardar cambios |
| **Mockups** | <img width="1000" height="327" alt="Sprint 3 · HU15 · Agregar álbum a un artista" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-dream-team/imagenes/HU15-agregar-album-a-un-artista.png" /> |
| **Autor** | Juan David Zea González |

## Tareas

| **Descripción** | **Responsable** | **Issue** |
|---|---|---|
| Capa de datos: obtención de datos; el repositorio elige el endpoint según el tipo de artista y filtra los álbumes ya asociados | Juan David Zea González | [HU15 · T1 · #66](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/66) |
| Creación del ViewModel con estados de carga, selección, envío en curso, éxito y error, evitando envíos duplicados | Juan David Zea González | [HU15 · T2 · #67](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/67) |
| Pantalla de selección reutilizando el ítem de álbum de HU01: Confirmar deshabilitado sin selección, Cancelar, estado vacío, error con Reintentar y diálogo de reemplazo para bandas | Juan David Zea González | [HU15 · T3 · #68](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/68) |
| Integración con el detalle del artista: botón Agregar álbum solo para el coleccionista, mensaje de éxito y refresco de la discografía | Juan David Zea González | [HU15 · T4 · #69](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/69) |
| Pruebas de la historia: validación de todos los criterios, ejecución, errores y reintentos | Juan David Zea González | [HU15 · T5 · #70](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/70) |
