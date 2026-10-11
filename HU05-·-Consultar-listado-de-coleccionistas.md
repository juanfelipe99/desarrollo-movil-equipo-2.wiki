| **Identificador** | HU05 |
|---|---|
| **Nombre** | Consultar listado de coleccionistas |
| **Descripción** | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese |
| **Criterios de aceptación** | * Al ingresar a la sección Coleccionistas, se muestra el listado de coleccionistas registrados y la cantidad total |
| | * Cada elemento del listado muestra el nombre del coleccionista, la cantidad de álbumes en su colección, su correo electrónico y un indicador para acceder al detalle |
| | * Mientras se consulta el listado, se muestra un indicador de carga con elementos visuales de espera |
| | * Si no existen coleccionistas registrados, se muestra el mensaje No hay coleccionistas registrados |
| | * Si ocurre un error de conexión al cargar el listado, se muestra un mensaje informativo y la opción Reintentar |
| | * Al seleccionar Reintentar, se vuelve a intentar cargar el listado de coleccionistas |
| | * El usuario puede navegar entre las secciones Álbumes, Artistas y Coleccionistas mediante la navegación inferior |
| **Mockups** | <img width="984" height="601.5" alt="Sprint 2 · HU05 · Lista de coleccionistas" src="https://github.com/user-attachments/assets/0d0c18eb-e8a6-4caa-bc64-12c032a028b3" /> |
| **Autor** | Jesus Sebastian Gomez |

## Tareas

| **Descripción** | **Responsable** | **Issue** |
|---|---|---|
| Construir la interfaz del listado de coleccionistas según el mockup, incluyendo nombre, correo, cantidad de álbumes e indicador de navegación | Jesus Sebastian Gomez | [HU05 · T1 · #40](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/40) |
| Implementar la consulta del listado de coleccionistas mediante la capa de red y MVVM, incluyendo el conteo de registros | Jesus Sebastian Gomez | [HU05 · T2 · #41](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/41) |
| Implementar los estados de carga, lista vacía, error de conexión y la acción Reintentar | Jesus Sebastian Gomez | [HU05 · T3 · #42](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/42) |
| Dejar habilitada la selección de cada coleccionista para abrir su detalle, que se conectará cuando esté lista HU06 (sprint 3) | Jesus Sebastian Gomez | [HU05 · T4 · #43](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/43) |
| Realizar las pruebas de la historia, verificando el listado, la carga, el estado vacío y los errores de conexión | Jesus Sebastian Gomez | [HU05 · T5 · #44](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/44) |
