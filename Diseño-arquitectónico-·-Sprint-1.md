Diseño arquitectónico de la aplicación Vinilos al cierre del Sprint 1. La app sigue el patrón MVVM con Repository y Service Adapter, en una sola actividad con navegación por fragments, y cubre las historias HU01, HU02, HU03 y HU07.

## Diagrama de clases

<img width="3788" height="2488" alt="Diagrama de clases · Sprint 1@1x" src="https://github.com/user-attachments/assets/b4a5c1da-5198-4036-a08d-433f63e7b822" />

- MainActivity aloja el NavHost y la barra inferior. Cada pantalla es un fragment que solo observa el estado de su ViewModel y le delega las acciones del usuario.
- Los ViewModel exponen el estado con StateFlow (cargando, error y contenido) y los eventos de una sola vez, como AlbumCreateEvent, con Flow. RoleViewModel y ThemeModeViewModel se comparten entre pantallas.
- Cada repositorio es una interfaz con su implementación. Los remotos usan un Service Adapter que llama a la API con Retrofit y convierte los DTO en modelos, y los locales guardan el rol y el tema en DataStore.
- Al arrancar, VinilosApplication crea el AppContainer, que construye los repositorios y se los entrega a los ViewModel.

## Diagrama de paquetes

!<img width="2560" height="1720" alt="Diagrama de paquetes · Sprint 1@1x" src="https://github.com/user-attachments/assets/9095f243-bf9d-4226-9002-46c47bcbfa85" />


- En la raíz de com.equipo2.vinilos están VinilosApplication, MainActivity y AppContainer.
- El paquete ui agrupa las pantallas por funcionalidad (role, thememode, albums, artists y collectors). Los estados de carga, error y vacío están en state y los avisos y utilidades en common.
- El paquete data se divide en model, repository, network (cliente HTTP, API, DTO y Service Adapters) y local (DataStore).
- Las dependencias van en un solo sentido, ui depende de data y data no conoce la interfaz.

## Diagrama de componentes

!<img width="3788" height="2488" alt="Diagrama de clases · Sprint 1@1x" src="https://github.com/user-attachments/assets/986df4fe-32e5-444b-b6e3-b0308886a9be" />


- La interfaz observa a los ViewModels, estos usan los repositorios y el contenedor de dependencias los crea y los provee.
- Los Service Adapters se comunican con BackVynils, una API REST en NestJS desplegada en Render, por HTTPS y JSON.
- Las preferencias del usuario (rol y tema) se guardan en el dispositivo con DataStore.
- Las portadas y fotos de intérpretes se cargan con Coil desde las URL que entrega la API.
