Identificador | HU03
-- | --
Nombre | Consultar el listado de artistas
Descripción | Como usuario visitante quiero ver el artistas para saber todos los artistas existentes
Criterios de aceptación | * Al ingresar a la sección Artistas desde la navegación inferior, se muestra el listado de todos los artistas registrados, incluyendo músicos y bandas
 | | * Cada artista del listado muestra su imagen y su nombre
 | | * Si la imagen de un artista no está disponible o no carga, se muestra una imagen por defecto sin afectar el resto del listado
 | | * El listado se presenta ordenado alfabéticamente por nombre
 | | * Si no hay artistas registrados, se muestra un mensaje informativo indicando que los artistas aparecerán cuando se registren
 | | * Mientras se carga el listado, se muestra un indicador de progreso y una representación visual de carga
 | | * Si ocurre un error de conexión al cargar el listado, se muestra un mensaje informativo y la opción «Reintentar»
 | | * Al seleccionar «Reintentar», se vuelve a intentar cargar el listado de artistas
 | | * Al seleccionar un artista, se navega a su detalle
Mockups | <img width="1000" height="700" alt="Sprint 1 · HU03 · Lista de artistas" src="https://github.com/user-attachments/assets/30174895-7d5a-49e0-8a79-41c9c7437da4" />
Autor | Juan Felipe Quiñonez


## Tareas

Descripción | Responsable | Issue
-- | -- | --
Construir la interfaz del listado de artistas según el mockup, mostrando la imagen y el nombre de cada artista | Juan Felipe Quiñonez | [HU03 · T1](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/28)
Implementar la consulta del listado de artistas (músicos y bandas) mediante la capa de red y MVVM, incluyendo los estados de carga, vacío y error de conexión con reintento | Juan Felipe Quiñonez | [HU03 · T2](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/29)
Realizar las pruebas de la historia, verificando la carga exitosa del listado, el estado vacío y los errores de conexión | Juan Felipe Quiñonez | [HU03 · T3](https://github.com/juanfelipe99/desarrollo-movil-dream-team/issues/30)


