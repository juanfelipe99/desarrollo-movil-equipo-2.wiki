La app sigue el patrón MVVM con Repository y Service Adapter, en una sola actividad con navegación por fragments, y cubre las historias HU01, HU02, HU03 y HU07.

## Diagrama de clases

<img width="947" height="667" alt="Diagrama de clases · Sprint 1" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-diagrama-de-clases.png" />

- MainActivity aloja el NavHost y la barra inferior. Cada pantalla es un fragment que solo observa el estado de su ViewModel y le delega las acciones del usuario.
- Los ViewModel del catálogo, del detalle de álbum y de artistas exponen un UiState con StateFlow (cargando, vacío, error o contenido), y el error dice si falló la conexión o el servidor. Los eventos de una sola vez, como AlbumCreateEvent, van por Flow. RoleViewModel y ThemeModeViewModel se comparten entre pantallas.
- Cada repositorio es una interfaz con su implementación. Los remotos usan un Service Adapter que llama a la API con Retrofit y convierte los DTO en modelos, y devuelven sus fallos como DataError. Los locales guardan el rol y el tema en DataStore.
- Al arrancar, VinilosApplication crea el AppContainer, que construye los repositorios y se los entrega a los ViewModel.

## Diagrama de paquetes

<img width="947" height="636" alt="Diagrama de paquetes · Sprint 1" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-diagrama-de-paquetes.png" />

- En la raíz de com.equipo2.vinilos están VinilosApplication, MainActivity y AppContainer.
- El paquete ui agrupa las pantallas por funcionalidad (role, thememode, albums, artists y collectors). Los estados de carga, error y vacío están en state y los avisos y utilidades en common.
- El paquete data se divide en model, repository, network (cliente HTTP, API, DTO y Service Adapters) y local (DataStore).
- Las dependencias van en un solo sentido, ui depende de data y data no conoce la interfaz.

## Diagrama de componentes

<img width="947" height="655" alt="Diagrama de componentes · Sprint 1" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-diagrama-de-componentes.png" />

- La interfaz observa a los ViewModels, estos usan los repositorios y el contenedor de dependencias los crea y los provee.
- Los Service Adapters se comunican con BackVynils, una API REST en NestJS desplegada en Replit, por HTTPS y JSON.
- Las preferencias del usuario (rol y tema) se guardan en el dispositivo con DataStore.
- Las portadas y fotos de intérpretes se cargan con Coil desde las URL que entrega la API, con un cliente propio que se identifica ante Wikipedia y agrega la raíz de Let's Encrypt en Android 7.0 o anterior.

## Otros diagramas

La [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1) incluye otros diagramas de la aplicación.

- [Diagrama de arquitectura](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1#15-diagrama-de-arquitectura)
- [Diagrama de contexto](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1#16-diagrama-de-contexto)
- [Modelo de datos](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1#17-modelo-de-datos)
- [Modelo de GUI](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1#18-modelo-de-gui)
