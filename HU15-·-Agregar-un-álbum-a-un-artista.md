## HU15 · Agregar un álbum a un artista
Identificador | HU15
-- | --
Nombre | Agregar un álbum a un artista
Descripción | Como coleccionista quiero agregar un álbum a un artista para actualizar su información
Criterios de aceptación | En el detalle de un artista (músico o banda), la opción **Agregar álbum** solo está visible si el usuario ingresó con el rol **Coleccionista**. |
| | Al seleccionar **Agregar álbum**, se muestra el listado de álbumes disponibles con su carátula y título. El listado excluye los álbumes que ya están asociados al artista. |
| | Si el artista es una banda y el álbum ya tiene otro artista asociado, se advierte que esa asociación será reemplazada. |
| | El botón **Confirmar** permanece deshabilitado hasta que se selecciona un álbum. |
| | Mientras se guarda la asociación, se muestra un indicador de carga y se deshabilitan las acciones para evitar envíos duplicados. |
| | Si la asociación es exitosa, se muestra un mensaje de confirmación, se regresa al detalle del artista y el álbum aparece en su discografía. |
|  | Si no hay álbumes disponibles para asociar, se muestra un mensaje informativo indicando ese estado. |
| | Si ocurre un error de conexión, se muestra un mensaje informativo con la opción **Reintentar** y se conserva la selección del usuario. |
| | El usuario puede cancelar la operación y regresar al detalle del artista con la navegación superior sin guardar cambios. |
Mockups |  
Autor | Juan David Zea Gonzalez

## Tareas
| # | Tarea |  Responsable | Issue |
| -- | -- | -- | -- |
| T1 | Capa de datos: obtenvcion de datos; el repositorio elige el endpoint según el tipo de artista y filtra los álbumes ya asociados | Juan David Zea González | [HU15 ·T1](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/66) |
| T2 | Creacion del vies model con estados de carga, selección, envío en curso, éxito y error, evitando envíos duplicados | Juan David Zea González | [HU15 ·T2](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/67) |
| T3 | Pantalla de selección reutilizando el ítem de álbum de HU01: **Confirmar** deshabilitado sin selección, **Cancelar**, estado vacío, error con **Reintentar** y diálogo de reemplazo para bandas | Juan David Zea González | [HU15 ·T3](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/68) |
| T4 | Integración con el detalle del artista: botón **Agregar álbum** solo para el coleccionista, mensaje de éxito y refresco de la discografía | Juan David Zea González | [HU15 ·T4](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/69) |
| T5 | Pruebas de la historia: validacion de  todos los criterios, ejecución, errores y Reintentos | Juan David Zea González | [HU15 ·T5](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/70) |