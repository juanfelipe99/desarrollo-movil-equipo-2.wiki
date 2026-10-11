| **Identificador** | HU04 |
|---|---|
| **Nombre** | Consultar la información detallada de un artista |
| **Descripción** | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él |
| **Criterios de aceptación** | * Al seleccionar un artista del listado, se muestra su detalle con su imagen (o sus iniciales), nombre y una etiqueta que indica si es Músico o Banda |
| | * Si el artista es un músico, se muestra su fecha de nacimiento y, si pertenece a una banda, el nombre de la banda; al seleccionarlo se navega al detalle de la banda |
| | * Si el artista es una banda, se muestra su fecha de creación y la sección Integrantes con la cantidad y el nombre de cada músico; al seleccionar un integrante se navega a su detalle |
| | * Si la banda no tiene integrantes, se muestra un mensaje informativo indicando que los integrantes aparecerán cuando se registren |
| | * La sección de descripción permite consultar el contenido disponible y acceder a la opción Ver más cuando corresponda |
| | * Se muestra la sección Álbumes con la cantidad y, en un listado horizontal, la portada, el nombre, el año y el género de cada álbum |
| | * Si el artista no tiene álbumes, se muestra un mensaje informativo indicando que aún no tiene álbumes registrados |
| | * Se muestra la sección Premios con la cantidad y, para cada premio, su nombre, la organización que lo otorga y la fecha de premiación |
| | * Si el artista no tiene premios, se muestra un mensaje informativo indicando que no tiene premios registrados |
| | * Mientras se carga el detalle, se muestra un indicador de progreso, el texto Cargando artista… y una representación visual de carga |
| | * Si ocurre un error de conexión al cargar el artista, se muestra el mensaje No pudimos cargar el artista y la opción Reintentar |
| | * Al seleccionar Reintentar, se vuelve a intentar cargar la información del artista |
| | * El usuario puede regresar mediante la flecha de navegación y acceder a las secciones Álbumes, Artistas y Coleccionistas desde la navegación inferior |
| **Mockups** | <img width="977.6" height="691.2" alt="Sprint 2 · HU04 · Detalle de artista" src="https://github.com/user-attachments/assets/2d06faa5-11fb-49cd-a6d7-67a55a6d200a" /> |
| **Autor** | Juan Felipe Quiñonez |

## Tareas

| **Descripción** | **Responsable** | **Issue** |
|---|---|---|
| Construir la interfaz del detalle del artista según el mockup, con sus variantes de músico (fecha de nacimiento y banda) y banda (fecha de creación e integrantes), incluyendo descripción, álbumes y premios | Juan Felipe Quiñonez | [HU04 · T1 · #32](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/32) |
| Implementar la consulta del detalle del artista mediante la capa de red y MVVM, incluyendo la navegación desde el listado de artistas y los estados de carga, vacíos y error de conexión con reintento | Juan Felipe Quiñonez | [HU04 · T2 · #33](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/33) |
| Realizar las pruebas de la historia, verificando la carga exitosa, los estados vacíos de álbumes y premios y los errores de conexión | Juan Felipe Quiñonez | [HU04 · T3 · #34](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/34) |
