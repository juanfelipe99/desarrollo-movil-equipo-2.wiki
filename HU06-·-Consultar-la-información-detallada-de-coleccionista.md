| **Identificador** | HU06 |
|---|---|
| **Nombre** | Consultar la información detallada de coleccionista |
| **Descripción** | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales |
| **Criterios de aceptación** | * Al seleccionar un coleccionista del listado, se muestra su detalle con sus iniciales, su nombre y la cantidad de álbumes de su colección |
| | * Se muestran los datos de contacto del coleccionista: teléfono y correo electrónico |
| | * Se muestra la sección Artistas favoritos con la imagen (o las iniciales) y el nombre de cada artista |
| | * Se muestra la sección Colección de álbumes con la cantidad y, para cada álbum, su nombre, su precio y su estado (Activo o Inactivo) |
| | * Se muestra la sección Comentarios con el álbum comentado, la calificación en estrellas (sobre 5) y el texto de cada comentario; al seleccionar el nombre del álbum se navega a su detalle |
| | * Si el coleccionista no tiene artistas favoritos, álbumes o comentarios, se muestra en la sección correspondiente un mensaje informativo indicándolo |
| | * Mientras se carga el detalle, se muestra un indicador de progreso, el texto Cargando coleccionista… y una representación visual de carga |
| | * Si ocurre un error de conexión al cargar el coleccionista, se muestra el mensaje No pudimos cargar el coleccionista y la opción Reintentar |
| | * Al seleccionar Reintentar, se vuelve a intentar cargar la información del coleccionista |
| | * El usuario puede regresar mediante la flecha de navegación y acceder a las secciones Álbumes, Artistas y Coleccionistas desde la navegación inferior |
| **Mockups** | <img width="1000" height="700" alt="Sprint 3 · HU06 · Detalle de coleccionista" src="https://github.com/user-attachments/assets/e3709af2-12d4-4366-a2e6-b9c17bc194b3" /> |
| **Autor** | Juan Felipe Quiñonez |

## Tareas

| **Descripción** | **Responsable** | **Issue** |
|---|---|---|
| Construir la interfaz del detalle del coleccionista según el mockup, incluyendo datos de contacto, artistas favoritos, álbumes y comentarios | Juan Felipe Quiñonez | [HU06 · T1 · #36](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/36) |
| Implementar la consulta del detalle del coleccionista mediante la capa de red y MVVM, incluyendo la navegación desde el listado de coleccionistas y los estados de carga, vacíos y error de conexión con reintento | Juan Felipe Quiñonez | [HU06 · T2 · #37](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/37) |
| Realizar las pruebas de la historia, verificando la carga exitosa, los estados vacíos de favoritos, álbumes y comentarios y los errores de conexión | Juan Felipe Quiñonez | [HU06 · T3 · #38](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/38) |
