La app sigue el patrón MVVM con Repository y Service Adapter, en una sola actividad con navegación por fragments, y cubre las historias HU01, HU02, HU03 y HU07 del Sprint 1 y HU04, HU05, HU08 y HU12 del Sprint 2. Los diagramas parten de los del [Sprint 1](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Diseño-arquitectónico-·-Sprint-1) y agregan lo de este sprint. Cada clase nueva lleva la historia a la que pertenece. Al abrir una imagen se ve en tamaño completo.

## Diagrama de clases

![Diagrama de clases · Sprint 2](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-diagrama-de-clases.png)

- HU04 convierte ArtistDetailFragment en el detalle real del artista, con ArtistDetailViewModel, un carrusel de álbumes (ArtistAlbumAdapter) y la lista de integrantes (MemberAdapter). Los datos llegan en ArtistDetail, con sus premios en ArtistPrize.
- HU05 llena CollectorListFragment con CollectorListViewModel y CollectorAdapter, y agrega su propia capa de datos, CollectorRepository, CollectorServiceAdapter y CollectorApi, con el modelo Collector. Desde el listado se navega a CollectorDetailFragment, que se completa con HU06 en el Sprint 3.
- HU08 agrega TrackAddSheet, una hoja inferior que abre AlbumDetailFragment, con TrackAddViewModel, el formulario TrackForm y el evento TrackAddEvent. AlbumRepository suma addTrack, que crea el track en la API con NewTrack.
- HU12 agrega MemberAddFragment, al que se navega desde el detalle de una banda, con MemberAddViewModel, la lista de selección MemberCandidateAdapter y BandChangeDialog, que pide confirmar cuando el músico ya está en otra banda. Cada músico llega como MusicianCandidate, con su estado frente a la banda en MusicianStatus. La asociación va en un repositorio propio, BandRepository, con BandServiceAdapter.
- Para el desempeño, los repositorios guardan en memoria lo que ya consultaron y lo olvidan con clearCache(), que llaman los ViewModel al recargar y VinilosApplication cuando Android pide memoria. Todas las llamadas a la API pasan por resultOf, que las corre en Dispatchers.IO para no bloquear el hilo principal. VinilosApplication también configura la caché de portadas de Coil. Los Service Adapters de álbumes y artistas guardan además los autores de los comentarios, las bandas y los premios. Al agregar un integrante, BandRepository avisa para que ArtistRepository olvide lo guardado y el detalle de la banda se vea al día.

## Diagrama de paquetes

![Diagrama de paquetes · Sprint 2](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-diagrama-de-paquetes.png)

- En ui/albums se agrega tracks para HU08, y detail queda compartido entre HU02 y HU08.
- En ui/artists, detail pasa a tener el detalle completo de HU04 y se agrega members para HU12.
- ui/collectors tiene ahora el listado de HU05 en list y el detalle provisional de HU06 en detail.
- ui/common suma deslizar para recargar, la tolerancia de las barras al desplazar y liberar el texto de los campos al cerrar una pantalla, que corrige una fuga de memoria.
- En data se agregan el paquete network/collector, los repositorios de coleccionistas y de bandas, BandServiceAdapter en network/artist, ResultOf y los modelos nuevos. Las dependencias siguen en un solo sentido, ui depende de data y data no conoce la interfaz.

## Diagrama de componentes

![Diagrama de componentes · Sprint 2](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-diagrama-de-componentes.png)

- Los componentes son los mismos del Sprint 1. Cambia lo que contiene cada uno, con las pantallas, ViewModels, repositorios y Service Adapters de las historias nuevas.
- Los repositorios guardan en memoria lo consultado y hacen el trabajo de red en Dispatchers.IO. VinilosApplication les pide soltar esa memoria con clearCache() cuando Android lo necesita.
- Coil guarda las portadas en memoria según la RAM del teléfono y en disco hasta 50 MB.
- La app usa rutas nuevas de BackVynils para crear tracks, consultar el detalle de músicos, bandas y premios, y asociar músicos a una banda.

## Otros diagramas

La [estrategia de pruebas del Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2) incluye otros diagramas de la aplicación y explica qué cambió en cada uno.

- [Diagrama de arquitectura](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2#15-diagrama-de-arquitectura)
- [Diagrama de contexto](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2#16-diagrama-de-contexto)
- [Modelo de datos](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2#17-modelo-de-datos)
- [Modelo de GUI](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2#18-modelo-de-gui)
