Resultados de la revisión de accesibilidad del Sprint 3, definida en la sección 2.7 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3). Se revisaron las pantallas de las 12 historias en los dos roles, en tema claro y oscuro, en sus estados con datos, vacío y error, con la letra al 200 % y con lector de pantalla. Las prácticas que quedaron en el código están en [Buenas prácticas · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Buenas-prácticas-·-Sprint-3), y todas las correcciones llegan a develop con el [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135).

## Herramientas y entornos

| Herramienta | Qué se revisó | Dónde |
|---|---|---|
| Revisiones de Accessibility Scanner automatizadas (Accessibility Test Framework) | 14 pantallas con datos de la API y 29 pantallas y estados más (vacío, error, formularios con sus errores y rol visitante), cada una en tema claro y oscuro | Emulador Medium Phone API 37 y POCO F8 Pro |
| Accessibility Scanner 2.5.1 | Las 14 pantallas principales, con instantáneas | POCO F8 Pro, Android 17 |
| TalkBack 17.1 | Las 14 pantallas recorridas elemento por elemento con gestos, y la activación con doble toque | POCO F8 Pro |
| Registro de anuncios | Lo que TalkBack leería sin mover el foco al guardar, al guardar con campos vacíos, al buscar y al fallar la carga | Emulador Medium Phone API 37 |
| Letra al 200 % y tamaño de pantalla al máximo | Las mismas 43 pantallas y estados, con una captura de cada una | Emulador Medium Phone API 37 a 320 dp de ancho, y emulador Galaxy A de 360 dp |
| Pestaña de accesibilidad de Robo | Las seis ejecuciones de Robo, 1 493 sugerencias | Galaxy S24, Pixel 11 y Lenovo Tab M11 en Firebase Test Lab |
| Lint de Android | Las reglas de accesibilidad como errores que detienen la compilación | Android Studio y GitHub Actions |

TalkBack no responde a los toques de adb, que le llegan a la app como toques normales. Para recorrerlo sin manos se hizo gestos-talkback, una app de pruebas con un servicio de accesibilidad que envía los gestos de TalkBack, como hace Voice Access, y registra lo que se enfoca y lo que se anuncia.

## Resultados por herramienta

### Revisiones automáticas

| Versión | Emulador API 37 | POCO F8 Pro |
|---|---|---|
| Antes de corregir | 0 errores, 65 avisos | 0 errores, 59 avisos |
| Después de las correcciones de contraste, descripciones y TalkBack | 0 errores, 56 avisos | 0 errores, 55 avisos |

Los estados vacío y de error, los formularios con sus errores y el rol visitante sumaron 58 revisiones, ninguna con errores y 22 sin avisos. Todos los avisos que quedan son de los tipos de la tabla de lo que se dejó igual.

### Accessibility Scanner en el POCO F8 Pro

| Pantalla | Sugerencias |
|---|---|
| Selección de rol | 0 |
| Catálogo (HU01) | 4 |
| Detalle de álbum (HU02) | 5 |
| Artistas (HU03) | 15 |
| Detalle de banda (HU04) | 5 |
| Detalle de músico (HU04) | 1 |
| Coleccionistas (HU05) | 14 |
| Detalle de coleccionista (HU06) | 5 |
| Crear álbum (HU07) | 1 |
| Agregar track (HU08) | 5 |
| Agregar integrante (HU12) | 9 |
| Agregar premio (HU14) | 1 |
| Crear premio (HU13) | 2 |
| Agregar álbum (HU15) | 3 |

Scanner confirmó el error de las descripciones repetidas de Crear álbum y no encontró ninguno nuevo. Sus sugerencias son las mismas de las revisiones automáticas.

### TalkBack

Todo se puede alcanzar, el orden sigue la lectura de la pantalla y ningún elemento queda sin nombre. Las tarjetas y filas de las listas se leen en un paso con su contenido, las fotos tienen descripción y los filtros y las listas para elegir dicen si están seleccionados. Lo que no funcionaba bien eran los detalles, que se leían en pedazos y sin encabezados, el teléfono leído como una cifra, el calendario anunciado como casilla y dos textos que se oían dos veces. Después de corregirlo, el detalle de Buscando América pasó de 31 a 22 pasos, Queen de 34 a 24 y Jaime Monsalve de 21 a 18.

### Avisos con lector de pantalla

| Flujo | Lo que se anuncia |
|---|---|
| Guardar en los seis formularios | «Álbum creado», «Track agregado», «Integrante agregado», «Premio creado», «Premio agregado» y «Álbum agregado» |
| Guardar con los campos vacíos | El error de cada campo, por ejemplo «Escribe el nombre del álbum.» o «Elige un músico.» |
| Buscar en Agregar álbum | La cantidad de resultados, «59 resultados» o «1 resultado» |
| Abrir catálogo, artistas o coleccionistas sin conexión | Nada antes de corregir. Después «No pudimos cargar los álbumes» y lo mismo en las otras pantallas y al reintentar |

### Letra al 200 % y tamaño de pantalla al máximo

Todo se puede alcanzar. Antes de corregir, los botones de los formularios partían la palabra («Cancel» y «ar»), el texto de ejemplo de Crear álbum quedaba encima de la etiqueta, y algunas palabras se partían en cualquier letra. Después de corregir, los botones se apilan, el ejemplo queda en una línea y las palabras se parten con guion.

### Pestaña de accesibilidad de Robo

De las 1 493 sugerencias, 1 022 son de ajuste de texto en contenedores de alto fijo, que se revisaron con la letra al 200 %. Las de contraste y descripciones repetidas son las mismas de las revisiones automáticas. Las de «Toca para…» solo salen el primer día, con la versión anterior a la corrección. La única nueva fue el enlace del álbum comentado, que con un nombre corto como «Re» medía 19 dp de ancho.

## Hallazgos y correcciones

Cada hallazgo es un issue con su descripción, los pasos, la evidencia antes y después y el commit que lo corrige, agrupados en el issue [#127](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/127). Todos se clasificaron como medios o altos y se corrigieron dentro del sprint.

| Issue | Historia | Hallazgo | Encontrado con | Nivel |
|---|---|---|---|---|
| [#111](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/111) | HU02 | El detalle del álbum se lee en pedazos y sin encabezados | TalkBack | Medio |
| [#112](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/112) | HU04 | El detalle del artista se lee en pedazos y sin encabezados | TalkBack | Medio |
| [#113](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/113) | HU06 | El teléfono se lee como una cifra y los datos van en pedazos | TalkBack | Medio |
| [#114](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/114) | HU07 y HU14 | El botón del calendario dice «no marcado» | TalkBack | Medio |
| [#115](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/115) | HU08 | El texto de la hoja Agregar track se lee dos veces | TalkBack | Medio |
| [#116](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/116) | HU13 | El texto de introducción de Crear premio se lee dos veces | TalkBack | Medio |
| [#117](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/117) | HU15 | El texto de ayuda del buscador tiene contraste 2,30 | Revisiones automáticas | Alto |
| [#118](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/118) | HU12 | Lo mismo en el buscador de músicos | Revisiones automáticas | Alto |
| [#119](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/119) | HU07 | Los dos desplegables tienen la misma descripción | Revisiones automáticas y Scanner | Medio |
| [#120](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/120) | HU02, HU04 y HU06 | Las descripciones dicen «Toca para ver su detalle» | Revisiones automáticas en el POCO | Medio |
| [#130](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/130) | HU06 | El enlace del álbum comentado mide 19 dp de ancho con un nombre corto | Robo | Alto |
| [#131](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/131) | HU07, HU12 a HU15 | Con la letra al 200 % los botones parten la palabra | Letra al 200 % | Medio |
| [#132](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/132) | HU07 | Con la letra al 200 % el texto de ejemplo queda debajo de la etiqueta | Letra al 200 % | Medio |
| [#133](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/133) | Varias | Con la letra al 200 % las palabras se parten en cualquier letra | Letra al 200 % | Bajo |
| [#134](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/134) | Varias | Con TalkBack no se anuncia que no se pudieron cargar los datos | Registro de anuncios | Medio |

## Evidencia antes y después

Cada hallazgo con la captura antes de corregir y después. Las de TalkBack muestran el elemento que enfocó el lector en cada paso.

<details>
<summary>#111 · HU02 · Detalle de álbum con TalkBack</summary>

![#111 antes de corregir, HU02 · Detalle de álbum con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU02-error-1-talkback-detalle-album-en-pedazos-poco.png)

![#111 corregido, HU02 · Detalle de álbum con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU02-error-1-talkback-detalle-album-corregido-poco.png)

</details>

<details>
<summary>#112 · HU04 · Detalle de artista con TalkBack</summary>

![#112 antes de corregir, HU04 · Detalle de artista con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU04-error-1-talkback-detalle-artista-en-pedazos-poco.png)

![#112 corregido, HU04 · Detalle de artista con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU04-error-1-talkback-detalle-artista-corregido-poco.png)

</details>

<details>
<summary>#113 · HU06 · Detalle de coleccionista con TalkBack</summary>

![#113 antes de corregir, HU06 · Detalle de coleccionista con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU06-error-1-talkback-detalle-coleccionista-en-pedazos-poco.png)

![#113 corregido, HU06 · Detalle de coleccionista con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU06-error-1-talkback-detalle-coleccionista-corregido-poco.png)

</details>

<details>
<summary>#114 · HU07 · Calendario con TalkBack</summary>

![#114 antes de corregir, HU07 · Calendario con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU07-error-5-talkback-calendario-no-marcado-poco.png)

![#114 corregido, HU07 · Calendario con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU07-error-5-talkback-calendario-corregido-poco.png)

</details>

<details>
<summary>#115 · HU08 · Hoja Agregar track con TalkBack</summary>

![#115 antes de corregir, HU08 · Hoja Agregar track con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU08-error-4-talkback-texto-de-la-hoja-repetido-poco.png)

![#115 corregido, HU08 · Hoja Agregar track con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU08-error-4-talkback-hoja-corregida-poco.png)

</details>

<details>
<summary>#116 · HU13 · Crear premio con TalkBack</summary>

![#116 antes de corregir, HU13 · Crear premio con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU13-error-1-talkback-texto-de-crear-premio-repetido-poco.png)

![#116 corregido, HU13 · Crear premio con TalkBack](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU13-error-1-talkback-crear-premio-corregido-poco.png)

</details>

<details>
<summary>#117 · HU15 · Contraste del buscador de álbumes</summary>

![#117 antes de corregir, HU15 · Contraste del buscador de álbumes](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU15-error-1-buscador-texto-de-ayuda-poco-contraste-poco.png)

![#117 corregido, HU15 · Contraste del buscador de álbumes](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU15-error-1-buscador-corregido-poco.png)

</details>

<details>
<summary>#118 · HU12 · Contraste del buscador de músicos</summary>

![#118 antes de corregir, HU12 · Contraste del buscador de músicos](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU12-error-4-buscador-texto-de-ayuda-poco-contraste-poco.png)

![#118 corregido, HU12 · Contraste del buscador de músicos](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU12-error-4-buscador-corregido-poco.png)

</details>

<details>
<summary>#119 · HU07 · Descripciones de los desplegables en Accessibility Scanner</summary>

![#119 antes de corregir, HU07 · Descripciones de los desplegables en Accessibility Scanner](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU07-error-6-desplegables-misma-descripcion-scanner-poco.png)

![#119 corregido, HU07 · Descripciones de los desplegables en Accessibility Scanner](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU07-error-6-desplegables-corregido-scanner-poco.png)

</details>

<details>
<summary>#120 · HU02, HU04 y HU06 · «Toca para» en las descripciones</summary>

![#120 antes de corregir, HU02, HU04 y HU06 · «Toca para» en las descripciones](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU02-error-2-talkback-toca-para-poco.png)

![#120 corregido, HU02, HU04 y HU06 · «Toca para» en las descripciones](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU02-error-2-talkback-toca-para-corregido-poco.png)

</details>

<details>
<summary>#130 · HU06 · Enlace del álbum comentado</summary>

![#130 antes de corregir, HU06 · Enlace del álbum comentado](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU06-error-4-robo-album-comentado-angosto-tb330fu.png)

![#130 corregido, HU06 · Enlace del álbum comentado](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU06-error-4-album-comentado-48dp-corregido-emulador.png)

</details>

<details>
<summary>#131 · Formularios · Botones con la letra al 200 %</summary>

![#131 antes de corregir, Formularios · Botones con la letra al 200 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Accesibilidad-error-1-letra-200-botones-antes.png)

![#131 corregido, Formularios · Botones con la letra al 200 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Accesibilidad-error-1-letra-200-botones-corregido.png)

</details>

<details>
<summary>#132 · HU07 · Texto de ejemplo con la letra al 200 %</summary>

![#132 antes de corregir, HU07 · Texto de ejemplo con la letra al 200 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU07-error-8-letra-200-texto-de-ejemplo-antes.png)

![#132 corregido, HU07 · Texto de ejemplo con la letra al 200 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/HU07-error-8-letra-200-texto-de-ejemplo-corregido.png)

</details>

<details>
<summary>#133 · General · Palabras partidas con la letra al 200 %</summary>

![#133 antes de corregir, General · Palabras partidas con la letra al 200 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Accesibilidad-error-2-letra-200-palabras-partidas-antes.png)

![#133 corregido, General · Palabras partidas con la letra al 200 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Accesibilidad-error-2-letra-200-palabras-partidas-corregido.png)

</details>

<details>
<summary>#134 · General · Anuncio del error de carga</summary>

![#134 antes de corregir, General · Anuncio del error de carga](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Accesibilidad-error-3-error-sin-anuncio-antes.png)

![#134 corregido, General · Anuncio del error de carga](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Accesibilidad-error-3-error-sin-anuncio-corregido.png)

</details>

## Lo que se dejó igual y por qué

| Aviso | Dónde | Por qué no es un error |
|---|---|---|
| Contraste 4,12 en campos, textos de ejemplo y botones Cancelar | Formularios | La revisión no conoce el color del texto. Cuenta los píxeles del elemento y toma el más común como fondo y el segundo como texto. En un campo con borde, el borde ocupa más píxeles que las letras del ejemplo. Medido en los píxeles, el borde es #7C7290 (4,3 % del área) y el texto #4F4760 (2,6 %), con contraste 7,2 |
| Contraste bajo en las últimas filas de las listas | Coleccionistas y Agregar álbum | La fila está cortada por la barra inferior y se mide solo la franja visible, donde se ven las puntas de las letras. Las filas completas miden 10,17 en tema oscuro |
| Contraste de imagen bajo | Portadas y fotos | Son fotos de la API, no íconos |
| Contraste de las iniciales en tema oscuro | Artistas, integrantes | Las iniciales quedan detrás de la foto y no se leen con el lector |
| Texto hablado repetido «Álbumes», «Artistas» y «Coleccionistas» | Barra inferior | La otra aparición es el título de la pantalla, que no es un botón, y TalkBack dice «pestaña» en la barra |
| Texto hablado repetido «Crear premio» | HU13 | Es el título de la pantalla y el botón que guarda, como en el prototipo |
| Reintentar detrás de la barra inferior con la letra al 200 % | Errores de las pestañas | Es la posición antes de desplazar. Al desplazar hasta el final se ve completo por encima de la barra |
| Ajuste de texto en contenedores de alto fijo | Barra superior, selector de rol, iniciales, número del track | Con la letra al 200 % no se corta nada salvo el título de la barra, que comparte el espacio con el selector de rol. TalkBack lo lee completo y la barra inferior marca la pestaña |
| La barra inferior se lee antes de la lista y el botón de tema al final | Pantallas principales y selección de rol | Siguen el orden del diseño |

## Cumplimiento de los criterios

| Aspecto | Resultado |
|---|---|
| Contraste | Cumple. Los dos textos de ayuda que no llegaban a 4,5 se corrigieron. Lo demás que marcan las herramientas son bordes, fotos o filas cortadas, explicados arriba |
| Tamaño de las áreas táctiles | Cumple. El enlace del álbum comentado se corrigió, y con la letra al 200 % todos los botones miden al menos 48 dp |
| Descripción de los elementos | Cumple. Ningún elemento sin nombre, las descripciones ya no repiten la acción y las imágenes decorativas se ignoran |
| Etiquetas de los campos | Cumple. Cada campo lee su etiqueta, si es obligatorio y su mensaje de error |
| Lectura con TalkBack | Cumple. El orden sigue la pantalla, cada fila se lee en un paso, los títulos son encabezados y los avisos se anuncian sin mover el foco |
| Texto ampliado | Cumple. Con la letra al 200 % no hay texto encimado ni palabras partidas en cualquier letra, y se llega a todos los botones |
| Uso del color | Cumple. Activo, Inactivo y Nuevo tienen texto e ícono, y los filtros dicen si están seleccionados |
