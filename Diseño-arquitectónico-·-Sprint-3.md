La app sigue el patrón MVVM con Repository y Service Adapter, en una sola actividad con navegación por fragments. Con el Sprint 3 cubre las 12 historias del MVP, HU01, HU02, HU03 y HU07 del Sprint 1, HU04, HU05, HU08 y HU12 del Sprint 2 y HU06, HU13, HU14 y HU15 de este sprint. Los diagramas parten de los del [Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Diseño-arquitectónico-·-Sprint-2) y agregan lo de este sprint. Cada clase nueva lleva la historia a la que pertenece. Al abrir una imagen se ve en tamaño completo.

## Diagrama de clases

![Diagrama de clases · Sprint 3](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-diagrama-de-clases.png)

- HU06 convierte CollectorDetailFragment en el detalle real del coleccionista, con CollectorDetailViewModel y tres listas, los artistas favoritos (FavoriteArtistAdapter), su colección de álbumes (CollectorAlbumAdapter) y sus comentarios (CommentAdapter). Los datos llegan en CollectorDetail, con cada álbum en CollectorAlbum, su estado en AlbumStatus y cada comentario en CollectorComment. Desde un comentario se navega al detalle del álbum.
- HU14 agrega PrizeAddFragment, al que se navega desde el detalle de un artista, con PrizeAddViewModel y la lista de premios PrizeCandidateAdapter. Cada premio llega como PrizeCandidate, con las fechas en que el artista ya lo recibió, porque el mismo premio se puede entregar otra vez en otra fecha. La entrega va en un repositorio propio, PrizeRepository, con PrizeServiceAdapter, que usa la ruta de músicos o la de bandas según el artista.
- HU13 agrega PrizeCreateFragment, al que se navega desde Agregar premio, con PrizeCreateViewModel y el formulario PrizeForm. PrizeRepository suma createPrize, que crea el premio en la API con NewPrize, y al volver el premio nuevo queda listo para elegirlo.
- HU15 agrega ArtistAlbumAddFragment, al que se navega desde el detalle de un artista, con ArtistAlbumAddViewModel, la lista de selección AlbumCandidateAdapter y PerformerReplaceDialog, que pide confirmar cuando el álbum ya tiene otros intérpretes. Cada álbum llega como AlbumCandidate, que dice si ya está asociado. La asociación va en un repositorio propio, ArtistAlbumRepository, con ArtistAlbumServiceAdapter.
- Las pantallas de agregar devuelven lo que agregaron al detalle del artista, que lo pone primero y lo marca como nuevo sin volver a pedir el artista. Para eso se usan collectResult y ownBackStackEntry, de ui/common. Después de agregar, PrizeRepository y ArtistAlbumRepository avisan para que los repositorios de artistas y álbumes olviden lo guardado y los detalles se vean al día.
- Los ViewModel de los detalles de álbum y de artista guardan en descriptionExpanded si la descripción está completa, para que siga igual al volver de otra pantalla y al girar.

## Diagrama de paquetes

![Diagrama de paquetes · Sprint 3](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-diagrama-de-paquetes.png)

- En ui/artists se agregan prizes, compartido entre HU13 y HU14, y albums para HU15.
- En ui/collectors, detail pasa a tener el detalle completo de HU06.
- ui/common suma la recepción del resultado de otra pantalla (Navigation.kt).
- En data se agregan los repositorios de premios y de álbumes de un artista, PrizeServiceAdapter en network/artist, ArtistAlbumServiceAdapter en network/album, CollectorDetailDto en network/collector y los modelos nuevos. Las dependencias siguen en un solo sentido, ui depende de data y data no conoce la interfaz.

## Diagrama de componentes

![Diagrama de componentes · Sprint 3](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-diagrama-de-componentes.png)

- Los componentes son los mismos de los sprints anteriores. Cambia lo que contiene cada uno, con las pantallas, ViewModels, repositorios y Service Adapters de las historias nuevas.
- El contenedor de dependencias crea los dos repositorios nuevos, PrizeRepository y ArtistAlbumRepository.
- La app usa rutas nuevas de BackVynils para consultar el detalle de un coleccionista y sus álbumes, crear premios, entregar un premio a un músico o a una banda y asociar un álbum a un músico o a una banda.

## Otros diagramas

La [estrategia de pruebas del Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3) incluye otros diagramas de la aplicación y explica qué cambió en cada uno.

- [Diagrama de arquitectura](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3#15-diagrama-de-arquitectura)
- [Diagrama de contexto](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3#16-diagrama-de-contexto)
- [Modelo de datos](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3#17-modelo-de-datos)
- [Modelo de GUI](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3#18-modelo-de-gui)
