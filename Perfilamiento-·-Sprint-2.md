Reporte del perfilamiento de las historias de las iteraciones 1 y 2 en tres teléfonos físicos, antes y después de las optimizaciones del sprint. El método completo, las métricas y el recorrido de cada historia están en la sección 2.6 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2), y las optimizaciones en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2).

Los tres teléfonos están medidos antes y después de las optimizaciones.

## Dispositivos

| | POCO F8 Pro | Samsung Galaxy S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Modelo | 2510DPC44G | SM-S918B | Redmi Note 9S (curtana) |
| Gama | Alta | Alta | Media |
| Procesador | Snapdragon 8 Elite (SM8750) | Snapdragon 8 Gen 2 (SM8550) | Snapdragon 720G (SM7125) |
| RAM | 12 GB | 12 GB | 4 GB |
| Android | 16 (API 36), HyperOS 3.0 | 16 (API 36), One UI 8.5 | 11 (API 30), MIUI 12.5 |
| Pantalla | 1156 x 2510, 120 Hz | 1080 x 2316, 120 Hz | 1080 x 2400, 60 Hz |
| Condiciones | Modo oscuro, conectado por USB, batería al 100 %, entre 38,9 y 39,5 °C | Modo oscuro, conectado por USB, batería entre 67 y 69 %, entre 32,1 y 35 °C | Modo oscuro, conectado por USB, batería entre 95 y 98 %, entre 30,1 y 30,5 °C |

## Cómo se midió

- Los tres teléfonos miden las mismas dos versiones de la app. La versión antes es el commit [43616f2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/43616f2) y la versión después es la del [PR #101](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/101), que se entrega en la [versión 2.0](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/releases/tag/v2.0.0).
- Cada recorrido de la sección 2.6.3 se ejecuta automáticamente por ADB, siempre con los mismos toques y desplazamientos, con las animaciones del sistema en 1x, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados.
- Cada historia se repite tres veces y se reporta la mediana. La primera repetición graba una traza del sistema con Perfetto, que se abre en el Profiler de Android Studio y de la que sale el cuadro más largo.
- Los cuadros, la memoria y la CPU se miden con la versión release perfilable. Las peticiones de red y el volcado de memoria se toman con la versión de depuración, en un recorrido aparte, con un registro de cada petición que se agregó solo para medir y no queda en el repositorio.
- La API tiene 65 álbumes, 57 artistas y 57 coleccionistas. Lo que crean HU07, HU08 y HU12 se borra al terminar cada repetición.
- Los cuadros lentos salen de gfxinfo de ADB en los tres teléfonos. Un cuadro es lento si no llega a tiempo al refresco de la pantalla, 8,3 ms a 120 Hz y 16,7 ms a 60 Hz, contando también el trabajo de la GPU.
- En caliente la app vuelve al frente con su proceso y su actividad todavía vivos, lo que Android llama arranque en caliente.
- Deslizar hacia abajo con la lista arriba recarga los datos desde la API, y eso no es parte de ningún recorrido. En el POCO, HU01 vuelve al inicio con toques cortos que no alcanzan a activar la recarga. En los otros dos teléfonos las recargas se descuentan de las peticiones según el momento en que aparecen en el registro.

Las mediciones de los tres teléfonos tienen estas diferencias.

- En el POCO las peticiones y las imágenes se cuentan desde que la pantalla del recorrido ya está cargada. En el S23 Ultra y el Redmi Note 9S se cuentan desde que se abre la app, por eso ahí aparecen además la carga inicial del catálogo o del listado y algunas portadas más. Las peticiones se comparan entre el antes y el después de cada teléfono, no entre teléfonos.
- En el POCO la CPU del hilo principal sale de la traza del sistema. En el S23 Ultra y el Redmi Note 9S sale del tiempo que el sistema le cuenta a ese hilo durante el recorrido (/proc, en pasos de 10 ms). En el S23 Ultra las dos formas dan casi lo mismo, 921 y 930 ms en HU02.
- En el Redmi Note 9S la traza se grabó en un recorrido aparte, con la escritura directa al archivo, porque con el búfer en memoria Android 11 solo conservaba los últimos 8 segundos. Android 11 tampoco registra la línea de tiempo de cuadros, así que ahí el cuadro más largo es el doFrame más largo del hilo principal.
- La instancia retenida de HU12 depende de que un servicio de accesibilidad, como el que usa uiautomator para leer la pantalla, haya consultado el buscador justo antes de cerrarla. Por eso apareció en el volcado del POCO y no en los de los otros dos teléfonos. La corrección la elimina en cualquier caso.

## Arranque

Mediana de 10 arranques con am start de ADB.

| Dispositivo | En frío, antes / después | En caliente, antes / después |
|---|---|---|
| POCO F8 Pro | 111 ms / 112 ms | 26,5 ms / 32,5 ms |
| Samsung Galaxy S23 Ultra | 190 ms / 192 ms | 40 ms / 44 ms |
| Redmi Note 9S | 385 ms / 405 ms | 97,5 ms / 73 ms |

## Resultados por historia

Cada celda muestra el valor antes / después de las optimizaciones.

### POCO F8 Pro

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 136 / 155 | 3709 / 3712 | 0,0 % / 0,0 % | 16 / 17 | 0 / 0 | 66 · 7,1 MB / 66 · 7,1 MB | 0 / 0 |
| HU02 · Detalle de álbum | 106 / 103 | 607 / 554 | 0,5 % / 0,6 % | 23 / 19 | 4 · 53 KB / 2 · 27 KB | 1 · 0,3 MB / 1 · 0,3 MB | 0 / 0 |
| HU03 · Listado de artistas | 127 / 126 | 925 / 898 | 0,0 % / 0,0 % | 22 / 25 | 0 / 0 | 47 · 8,1 MB / 43 · 6,7 MB | 0 / 0 |
| HU07 · Crear álbum | 123 / 122 | 1576 / 1497 | 0,3 % / 0,3 % | 48 / 40 | 2 · 64 KB / 2 · 64 KB | 1 · 0,04 MB / 1 · 0,04 MB | 0 / 0 |
| HU04 · Detalle de artista | 126 / 123 | 663 / 570 | 0,4 % / 0,5 % | 30 / 23 | 5 · 33 KB / 3 · 7 KB | 2 · 0,2 MB / 2 · 0,2 MB | 0 / 0 |
| HU05 · Coleccionistas | 93 / 90 | 859 / 869 | 0,1 % / 0,1 % | 28 / 29 | 1 · 25 KB / 1 · 25 KB | 0 / 0 | 0 / 0 |
| HU08 · Agregar track | 102 / 100 | 720 / 751 | 1,7 % / 1,6 % | 52 / 44 | 1 · 0,4 KB / 1 · 0,4 KB | 0 / 0 | 0 / 0 |
| HU12 · Agregar integrante | 123 / 120 | 892 / 914 | 0,5 % / 0,6 % | 30 / 30 | 5 · 57 KB / 5 · 57 KB | 1 · 0,1 MB / 1 · 0,1 MB | 1 / 0 |

La memoria es el PSS total de la app al terminar el recorrido. La memoria de Java varía hasta unos 20 MB entre repeticiones según cuándo pasa el recolector de basura, por eso diferencias menores a eso no son significativas. La CPU depende de la duración del recorrido, por eso HU01 y HU07, los más largos, tienen los valores más altos.

Lo que se ve en el POCO F8 Pro.

- La única petición repetida es la de HU02. Al abrir el mismo álbum por segunda vez se vuelven a pedir el álbum y los coleccionistas. Con las optimizaciones ya no se repiten, de 4 a 2 peticiones y de 53 a 27 KB. El detalle de artista también pide menos, de 5 a 3 peticiones y de 33 a 7 KB.
- Todas las historias cumplen el criterio de fluidez antes y después, con un máximo de 1,7 % de cuadros lentos en HU08.
- El cuadro más largo, de 52 ms en HU08, sale al abrir la hoja de Agregar track por primera vez, cuando la GPU compila los shaders de sus formas.
- HU12 dejaba una instancia retenida en el volcado de memoria. Después de la corrección no hay fugas en ninguna historia.

### Samsung Galaxy S23 Ultra

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 189 / 183 | 2900 / 3100 | 0,6 % / 0,7 % | 72 / 80 | 1 · 64 KB / 1 · 64 KB | 65 · 10,0 MB / 65 · 10,0 MB | 0 / 0 |
| HU02 · Detalle de álbum | 129 / 130 | 780 / 800 | 3,6 % / 4,9 % | 49 / 51 | 4 · 53 KB / 2 · 27 KB | 7 · 0,8 MB / 7 · 0,8 MB | 0 / 0 |
| HU03 · Listado de artistas | 167 / 162 | 2280 / 2180 | 1,1 % / 1,4 % | 78 / 86 | 2 · 51 KB / 2 · 51 KB | 56 · 8,9 MB / 56 · 8,9 MB | 0 / 0 |
| HU07 · Crear álbum | 132 / 131 | 1890 / 1960 | 6,9 % / 8,0 % | 53 / 70 | 2 · 64 KB / 2 · 64 KB | 7 · 0,5 MB / 7 · 0,5 MB | 0 / 0 |
| HU04 · Detalle de artista | 162 / 157 | 810 / 940 | 1,7 % / 1,8 % | 35 / 41 | 5 · 28 KB / 4 · 28 KB | 3 · 0,25 MB / 3 · 0,25 MB | 0 / 0 |
| HU05 · Coleccionistas | 112 / 113 | 1810 / 1890 | 0,8 % / 0,8 % | 50 / 55 | 1 · 25 KB / 1 · 25 KB | 6 · 0,5 MB / 6 · 0,5 MB | 0 / 0 |
| HU08 · Agregar track | 142 / 139 | 830 / 850 | 5,6 % / 6,3 % | 64 / 66 | 3 · 27 KB / 3 · 27 KB | 1 · 0,3 MB / 1 · 0,3 MB | 0 / 0 |
| HU12 · Agregar integrante | 158 / 149 | 730 / 840 | 3,7 % / 3,1 % | 48 / 55 | 5 · 56 KB / 5 · 56 KB | 3 · 0,2 MB / 2 · 0,1 MB | 0 / 0 |

La CPU cuenta solo el recorrido, no la apertura de la app. La tarea más larga del hilo principal fue de 62 ms en HU08 antes y de 66 ms en HU07 después, todas de dibujo de cuadros (Choreographer#doFrame).

Lo que se ve en el S23 Ultra.

- La única petición repetida es la de HU02. Al abrir el mismo álbum por segunda vez se vuelven a pedir el álbum y los coleccionistas. Con las optimizaciones ya no se repiten, de 4 a 2 peticiones y de 53 a 27 KB. Cambiar de filtro en HU03 y volver a la banda en HU04 no repiten peticiones ni antes ni después.
- HU07 y HU08, las dos historias con formulario y teclado, tienen la mayor proporción de cuadros lentos, 6,9 % y 5,6 % antes y 8,0 % y 6,3 % después. Las listas se mantienen entre 0,6 % y 1,8 %.
- En HU07 la vista previa de la portada intenta cargar la imagen con cada letra que se escribe en la URL, con 42 peticiones fallidas antes de terminar de escribirla, antes y después de las optimizaciones.
- La memoria es más alta que en el POCO en todas las historias, por ejemplo 189 MB contra 136 MB en el catálogo, con una cantidad parecida de portadas.
- No hay fugas ni antes ni después. El análisis de los volcados con LeakCanary (shark-cli) no encontró actividades ni fragments retenidos en ninguna historia.

### Redmi Note 9S

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 144 / 143 | 3530 / 2430 | 6,4 % / 3,6 % | 54 / 119 | 1 · 64 KB / 1 · 64 KB | 65 · 10,0 MB / 65 · 10,0 MB | 0 / 0 |
| HU02 · Detalle de álbum | 116 / 116 | 1600 / 980 | 15,9 % / 13,7 % | 55 / 102 | 4 · 53 KB / 2 · 27 KB | 7 · 0,8 MB / 7 · 0,8 MB | 0 / 0 |
| HU03 · Listado de artistas | 112 / 115 | 2530 / 1790 | 6,8 % / 3,8 % | 83 / 93 | 2 · 51 KB / 2 · 51 KB | 56 · 8,9 MB / 56 · 8,9 MB | 0 / 0 |
| HU07 · Crear álbum | 127 / 127 | 3010 / 1940 | 18,4 % / 12,2 % | 182 / 130 | 2 · 64 KB / 2 · 64 KB | 7 · 0,5 MB / 7 · 0,5 MB | 0 / 0 |
| HU04 · Detalle de artista | 135 / 116 | 1490 / 850 | 3,2 % / 1,6 % | 35 / 47 | 5 · 28 KB / 4 · 28 KB | 3 · 0,25 MB / 3 · 0,25 MB | 0 / 0 |
| HU05 · Coleccionistas | 100 / 102 | 2110 / 1540 | 8,6 % / 1,4 % | 72 / 99 | 1 · 25 KB / 1 · 25 KB | 6 · 0,5 MB / 6 · 0,5 MB | 0 / 0 |
| HU08 · Agregar track | 104 / 105 | 1570 / 920 | 27,4 % / 9,2 % | 99 / 69 | 3 · 27 KB / 3 · 27 KB | 1 · 0,3 MB / 1 · 0,3 MB | 0 / 0 |
| HU12 · Agregar integrante | 131 / 131 | 1490 / 890 | 14,8 % / 5,6 % | 110 / 96 | 5 · 56 KB / 5 · 56 KB | 5 · 0,35 MB / 3 · 0,18 MB | 0 / 0 |

La pantalla va a 60 Hz, así que aquí un cuadro es lento si pasa de 16,7 ms.

Lo que se ve en el Redmi Note 9S.

- La única petición repetida es la de HU02, como en los otros teléfonos. Con las optimizaciones ya no se repite.
- La fluidez es el problema principal en la gama media. Antes de las optimizaciones cuatro historias pasaban del 10 % de cuadros lentos, HU08 con 27,4 %, HU07 con 18,4 %, HU02 con 15,9 % y HU12 con 14,8 %.
- Antes de las optimizaciones el hilo principal tenía trabajos de 182 ms en HU07, al abrir Crear álbum, y de 110 ms en HU12, y trabajaba casi el doble que en el S23 Ultra, por ejemplo 1600 contra 780 ms en HU02.
- Después de las optimizaciones el hilo principal trabaja entre 27 % y 43 % menos en todas las historias, y los cuadros lentos bajan en todas, por ejemplo HU08 de 27,4 % a 9,2 % y HU12 de 14,8 % a 5,6 %. Con eso HU08 y HU12 pasan a cumplir el criterio de fluidez.
- HU02 (13,7 %) y HU07 (12,2 %) siguen por encima del 10 % de cuadros lentos, y el hilo principal tiene trabajos de 130 ms en HU07, 119 ms en HU01 y 102 ms en HU02. Son cuadros de armar y dibujar las pantallas (inflate, layout, RecyclerView), que las optimizaciones no tocan. El de HU01 es un solo cuadro de la traza de la primera repetición.
- La memoria es menor que en los teléfonos de gama alta, 144 MB en el catálogo contra 189 MB en el S23 Ultra, porque Android le da menos espacio a la app y a la caché de imágenes en un teléfono con 4 GB de RAM.
- El arranque es el más lento de los tres, 385 ms en frío y 97,5 ms en caliente, y aun así cumple con margen.
- No hay fugas ni antes ni después. LeakCanary (shark-cli) no encontró actividades ni fragments retenidos en ninguna historia.

## Cumplimiento de los criterios

Los criterios son los de la sección 2.6.2 de la estrategia. El arranque, el ANR y los cuadros congelados siguen los umbrales de Android vitals. El 10 % de cuadros lentos es un umbral del equipo, porque Android no define uno para las apps que no son juegos. Cada celda muestra si se cumple y el valor más alto entre las ocho historias. Para el hilo principal el valor es su trabajo más largo durante el recorrido.

Antes de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 111 y 26,5 ms | Cumple, 190 y 40 ms | Cumple, 385 y 97,5 ms |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, máximo 52 ms en HU08 | Cumple, máximo 62 ms en HU08 | Cumple, máximo 182 ms en HU07 |
| Sin fugas en el volcado de memoria | No cumple en HU12 | Cumple | Cumple |
| Volver a una pantalla no repite sus peticiones | No cumple en HU02 | No cumple en HU02 | No cumple en HU02 |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,7 % en HU08 | Cumple, máximo 6,9 % en HU07 | No cumple en HU02 (15,9 %), HU07 (18,4 %), HU08 (27,4 %) y HU12 (14,8 %) |

Después de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 112 y 32,5 ms | Cumple, 192 y 44 ms | Cumple, 405 y 73 ms |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, máximo 44 ms en HU08 | Cumple, máximo 66 ms en HU07 | Cumple, máximo 130 ms en HU07 |
| Sin fugas en el volcado de memoria | Cumple | Cumple | Cumple |
| Volver a una pantalla no repite sus peticiones | Cumple | Cumple | Cumple |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,6 % en HU08 | Cumple, máximo 8,0 % en HU07 | No cumple en HU02 (13,7 %) y HU07 (12,2 %) |

Ningún teléfono tuvo cuadros congelados, de más de 700 ms.

## Hallazgos de la línea base

1. Las portadas y fotos son lo que más memoria usa. Al recorrer el catálogo con unas 65 portadas la app llega a entre 136 y 189 MB según el teléfono, la mayor parte en memoria gráfica.
2. Hay peticiones repetidas. Cada vez que se abre un álbum se vuelve a pedir el álbum y la lista completa de coleccionistas, en los tres teléfonos.
3. El detalle de artista (HU04) y el de banda en HU12 descargan todas las bandas y todos los premios para mostrar un solo artista.
4. HU12 deja una instancia retenida en el volcado de memoria después de agregar el integrante.
5. La fluidez cumple con margen en los dos teléfonos de gama alta y no en el Redmi Note 9S, el teléfono más limitado de los tres (gama media, 4 GB de RAM y Android 11). Ahí cuatro historias pasan del 10 % de cuadros lentos, con Agregar track y Crear álbum como las peores, y hay trabajos del hilo principal de más de 100 ms.
6. La vista previa de la portada en Crear álbum intenta cargar la imagen con cada letra que se escribe en la URL.
7. El arranque cumple con margen en los tres teléfonos, muy por debajo de los 5 s del criterio.

Los hallazgos 1 a 4 guían las optimizaciones del sprint, que se describen en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2). Los hallazgos 5 y 6 aparecieron en los otros dos teléfonos.

## Efecto de las optimizaciones

1. Volver a una pantalla ya consultada no repite sus peticiones en ningún teléfono, y el detalle de artista pide menos datos al abrirse.
2. La fuga de HU12 desapareció y ningún volcado muestra instancias retenidas.
3. El hilo principal trabaja menos, sobre todo en el Redmi Note 9S, donde la red y la conversión de los datos ocupaban buena parte de su tiempo. Ahí los cuadros lentos bajan en todas las historias.
4. En la gama alta la memoria, el arranque y la fluidez quedaron igual, dentro de la variación entre repeticiones, porque ya cumplían sus criterios. Se probó achicar la caché de portadas en memoria y se revirtió, porque no bajó la memoria.
5. En el POCO F8 Pro y el S23 Ultra todas las historias cumplen los cinco criterios, con un máximo de 8 % de cuadros lentos. En el Redmi Note 9S, el más limitado de los tres, el detalle de álbum (13,7 %) y Crear álbum (12,2 %) quedan por encima del 10 %, porque su costo está en armar y dibujar las pantallas, que estas optimizaciones no tocan. Las otras seis historias también cumplen ahí.
6. Los MB de imágenes descargadas no cambian, porque dependen del tamaño de las imágenes en el servidor. La pantalla de agregar integrante sigue pidiendo bandas y músicos al abrirse, porque necesita esos datos al día.

## Capturas del Profiler

Por cada historia, el volcado de memoria al final del recorrido y la traza del sistema de la primera repetición, abiertos en el Profiler.

<details>
<summary>POCO F8 Pro, antes de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-antes-HU12-cpu.png) |

</details>

<details>
<summary>POCO F8 Pro, después de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-POCO-despues-HU12-cpu.png) |

</details>

<details>
<summary>Samsung Galaxy S23 Ultra, antes de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-antes-HU12-cpu.png) |

</details>

<details>
<summary>Samsung Galaxy S23 Ultra, después de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-S23U-despues-HU12-cpu.png) |

</details>

<details>
<summary>Redmi Note 9S, antes de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-antes-HU12-cpu.png) |

</details>

<details>
<summary>Redmi Note 9S, después de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf-Redmi-despues-HU12-cpu.png) |

</details>

## Conclusiones

Después de las optimizaciones las ocho historias cumplen los cinco criterios en el POCO F8 Pro y en el S23 Ultra. En el Redmi Note 9S, el teléfono más limitado de los tres, cumplen seis de las ocho, y solo el detalle de álbum y Crear álbum quedan por encima del 10 % de cuadros lentos. Se corrigieron las peticiones repetidas y la fuga de memoria, y se redujeron las peticiones y el trabajo del hilo principal en las pantallas de detalle. Su efecto depende de la gama. En los teléfonos de gama alta la app ya arrancaba rápido y se veía fluida, así que la diferencia casi no se nota. En el de gama media es donde más se nota que la red y la conversión de los datos ya no corren en el hilo principal, porque los cuadros lentos bajan en todas las historias.

Lo que más se puede mejorar es la fluidez de los formularios de Crear álbum y Agregar track, que están entre las pantallas con más cuadros lentos en el S23 Ultra y el Redmi Note 9S, y en el Redmi Note 9S también la del detalle de álbum y Agregar integrante, donde el costo está en armar y dibujar las pantallas. También queda que la vista previa de la portada en Crear álbum pide la imagen con cada letra que se escribe. Son los puntos de partida para las optimizaciones del siguiente sprint.
