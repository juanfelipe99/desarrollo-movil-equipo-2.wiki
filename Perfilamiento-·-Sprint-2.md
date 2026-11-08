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

- Los tres teléfonos miden las mismas dos versiones de la app. La versión antes es el commit [43616f2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/43616f2) y la versión después es la que queda al terminar las optimizaciones.
- Cada recorrido de la sección 2.6.3 se ejecuta automáticamente por ADB, siempre con los mismos toques y desplazamientos, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados.
- Cada historia se repite tres veces y se reporta la mediana. La primera repetición graba una traza del sistema que se abre en el Profiler de Android Studio.
- Los cuadros, la memoria y la CPU se miden con la versión release perfilable. Las peticiones de red y el volcado de memoria se toman con la versión de depuración, en un recorrido aparte, porque necesitan acceso que la release no da.
- La API tiene 65 álbumes, 57 artistas y 57 coleccionistas. Lo que crean HU07, HU08 y HU12 se borra al terminar cada repetición.
- Un cuadro es lento si tarda más de lo que dura un refresco de la pantalla, 8,3 ms a 120 Hz y 16,7 ms a 60 Hz.
- En HU01 se vuelve al inicio del catálogo con toques cortos que no alcanzan a activar el gesto de deslizar para recargar, que pediría el catálogo a la API y no es parte del recorrido.
- En el S23 Ultra y el Redmi Note 9S los recorridos se ejecutan con un script de ADB con las animaciones del sistema en 1x. Los cuadros lentos salen de gfxinfo, la memoria de dumpsys meminfo y la CPU del hilo principal del tiempo que el sistema le cuenta a ese hilo durante el recorrido (/proc, en pasos de 10 ms). La traza de la primera repetición se graba con Perfetto. En la versión de depuración se agregó solo para esta medición un registro de cada petición en logcat, que no queda en el repositorio.
- En el Redmi Note 9S la traza se grabó en un recorrido aparte, con la escritura directa al archivo, porque con el búfer en memoria Android 11 solo conservaba los últimos 8 segundos. Android 11 tampoco registra la línea de tiempo de cuadros, así que ahí el cuadro más largo es el doFrame más largo del hilo principal.
- En el S23 Ultra y el Redmi Note 9S algunos recorridos terminan con desplazamientos hacia arriba de la lista o del detalle que, al llegar al inicio, activan el gesto de deslizar para recargar. Esas recargas piden los datos a la API a propósito, así que no se cuentan en las peticiones. Se identificaron por el momento en que ocurren en el registro de cada recorrido.
- En el POCO F8 Pro las peticiones y las imágenes se cuentan desde que la pantalla del recorrido ya está cargada. En el S23 Ultra y el Redmi Note 9S se cuentan desde que se abre la app, por eso ahí aparecen además la carga inicial del catálogo o del listado y algunas portadas más. Las peticiones se comparan entre el antes y el después de cada teléfono, no entre teléfonos.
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
| HU01 · Catálogo de álbumes | 136 / 155 | 3709 / 3712 | 0,1 % / 0,2 % | 16 / 17 | 0 / 0 | 66 · 7,1 MB / 66 · 7,1 MB | 0 / 0 |
| HU02 · Detalle de álbum | 106 / 103 | 607 / 554 | 1,4 % / 1,1 % | 23 / 19 | 4 · 53 KB / 2 · 27 KB | 1 · 0,3 MB / 1 · 0,3 MB | 0 / 0 |
| HU03 · Listado de artistas | 127 / 126 | 925 / 898 | 0,4 % / 0,4 % | 22 / 25 | 0 / 0 | 47 · 8,1 MB / 43 · 6,7 MB | 0 / 0 |
| HU07 · Crear álbum | 123 / 122 | 1576 / 1497 | 1,4 % / 1,2 % | 48 / 40 | 2 · 64 KB / 2 · 64 KB | 1 · 0,04 MB / 1 · 0,04 MB | 0 / 0 |
| HU04 · Detalle de artista | 126 / 123 | 663 / 570 | 1,4 % / 1,1 % | 30 / 23 | 5 · 33 KB / 3 · 7 KB | 2 · 0,2 MB / 2 · 0,2 MB | 0 / 0 |
| HU05 · Coleccionistas | 93 / 90 | 859 / 869 | 0,6 % / 0,6 % | 28 / 29 | 1 · 25 KB / 1 · 25 KB | 0 / 0 | 0 / 0 |
| HU08 · Agregar track | 102 / 100 | 720 / 751 | 0,7 % / 0,4 % | 52 / 44 | 1 · 0,4 KB / 1 · 0,4 KB | 0 / 0 | 0 / 0 |
| HU12 · Agregar integrante | 123 / 120 | 892 / 914 | 0,9 % / 0,6 % | 30 / 30 | 5 · 57 KB / 5 · 57 KB | 1 · 0,1 MB / 1 · 0,1 MB | 1 / 0 |

La memoria es el PSS total de la app al terminar el recorrido. Todas las historias empiezan cerca de 83 MB, salvo HU03, HU04, HU08 y HU12, que parten de una pantalla ya cargada (entre 92 y 123 MB). La memoria de Java varía hasta unos 20 MB entre repeticiones según cuándo pasa el recolector de basura, por eso diferencias de memoria menores a eso no son significativas, como la de HU01. La CPU depende de la duración del recorrido, por eso HU01 y HU07, los más largos, tienen los valores más altos.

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

El cuadro más largo sale de la traza de la primera repetición. La CPU cuenta solo el recorrido, no la apertura de la app, y en la traza da lo mismo que la medida por /proc (por ejemplo 921 contra 930 ms en HU02). La tarea más larga del hilo principal fue de 62 ms en HU08 antes y de 66 ms en HU07 después, todas de dibujo de cuadros (Choreographer#doFrame). La versión después es la última de la rama feature/optimizaciones (PR #101).

Lo que se ve en el S23 Ultra.

- La única petición repetida es la de HU02. Al abrir el mismo álbum por segunda vez se vuelven a pedir el álbum y los coleccionistas. Con las optimizaciones ya no se repiten (de 4 a 2 peticiones y de 53 a 27 KB), igual que en el POCO. Cambiar de filtro en HU03 y volver a la banda en HU04 no repiten peticiones ni antes ni después.
- En HU07 la vista previa de la portada intenta cargar la imagen con cada letra que se escribe en la URL: 42 peticiones fallidas antes de terminar de escribirla. Sigue igual después de las optimizaciones.
- HU07 y HU08 pasan del 5 % de cuadros lentos antes (6,9 % y 5,6 %) y después (8,0 % y 6,3 %). Son las dos historias con formulario y teclado. Las listas se mantienen entre 0,6 % y 1,8 %. Las optimizaciones no tocan el dibujo de estas pantallas, por eso la fluidez, la CPU y la memoria quedan iguales dentro de la variación entre repeticiones.
- La memoria es más alta que en el POCO en todas las historias, por ejemplo 189 MB contra 136 MB en el catálogo, con una cantidad parecida de portadas descargadas.
- No hay fugas ni antes ni después. El análisis de los volcados con LeakCanary (shark-cli) no encontró actividades ni fragments retenidos en ninguna historia, tampoco en HU12, donde el POCO mostró una instancia retenida.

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

El cuadro más largo es el doFrame más largo del hilo principal en la traza (ver Cómo se midió). Un cuadro es lento aquí si pasa de 16,7 ms, porque la pantalla va a 60 Hz.

Lo que se ve en el Redmi Note 9S.

- La fluidez es el problema principal en la gama media. Solo HU04 queda por debajo del 5 % de cuadros lentos. Los formularios son los peores, HU08 con 27,4 % y HU07 con 18,4 %, y el detalle de álbum (HU02) llega a 15,9 %.
- El hilo principal pasa de 100 ms en HU07 (182 ms, al abrir el formulario de Crear álbum) y en HU12 (110 ms), y HU08 queda justo en el límite con 99 ms.
- El hilo principal trabaja casi el doble que en el S23 en las mismas historias, por ejemplo 1600 contra 780 ms en HU02 y 3010 contra 1890 ms en HU07.
- Las peticiones son las mismas que en los otros teléfonos. La única repetida es la de HU02, que vuelve a pedir el álbum y los coleccionistas al abrir el mismo álbum por segunda vez.
- La memoria es menor que en los teléfonos de gama alta (144 MB en el catálogo contra 189 MB en el S23), porque Android le da menos espacio a la app y a la caché de imágenes en un teléfono con 4 GB de RAM.
- El arranque cumple con margen aunque es el más lento de los tres: 385 ms en frío y 97,5 ms en caliente.
- No hay fugas ni antes ni después. LeakCanary (shark-cli) no encontró actividades ni fragments retenidos en ninguna historia.
- Con las optimizaciones el Redmi mejora mucho más que los teléfonos de gama alta. El hilo principal trabaja entre 27 % y 43 % menos en todas las historias (por ejemplo de 1600 a 980 ms en HU02 y de 3010 a 1940 ms en HU07), porque la red y la conversión de los datos ya no corren en él, y los cuadros lentos bajan en todas: HU08 de 27,4 % a 9,2 %, HU05 de 8,6 % a 1,4 % y HU12 de 14,8 % a 5,6 %. HU01, HU03, HU04 y HU05 pasan a cumplir el 5 %.
- Aun así HU02 (13,7 %), HU07 (12,2 %), HU08 (9,2 %) y HU12 (5,6 %) siguen por encima del 5 %, y el hilo principal sigue pasando de 100 ms en HU07 (130 ms), HU01 (119 ms) y HU02 (102 ms). Son cuadros de armar y dibujar las pantallas (inflate, layout, RecyclerView), que las optimizaciones no tocan. El de HU01 es un solo cuadro de la traza de la primera repetición. Como en los otros teléfonos, HU02 ya no repite peticiones.

## Cumplimiento de los criterios

| Criterio (sección 2.6.2) | POCO F8 Pro antes | POCO F8 Pro después | S23 Ultra antes | S23 Ultra después | Redmi Note 9S antes | Redmi Note 9S después |
|---|---|---|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 2 s | Cumple | Cumple | Cumple, 190 ms y 40 ms | Cumple, 192 ms y 44 ms | Cumple, 385 ms y 97,5 ms | Cumple, 405 ms y 73 ms |
| Ningún trabajo del hilo principal pasa de 100 ms | Cumple, máximo 52 ms en HU08 | Cumple, máximo 44 ms en HU08 | Cumple, máximo 62 ms en HU08 | Cumple, máximo 66 ms en HU07 | No cumple en HU07 (182 ms) y HU12 (110 ms) | No cumple en HU07 (130 ms), HU01 (119 ms) y HU02 (102 ms) |
| Sin fugas en el volcado de memoria | No cumple en HU12 | Cumple | Cumple, 0 fugas en las ocho historias | Cumple, 0 fugas en las ocho historias | Cumple, 0 fugas en las ocho historias | Cumple, 0 fugas en las ocho historias |
| Volver a una pantalla no repite sus peticiones | No cumple en HU02 | Cumple | No cumple en HU02 | Cumple | No cumple en HU02 | Cumple |
| Menos del 5 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,4 % | Cumple, máximo 1,2 % | No cumple en HU07 (6,9 %) y HU08 (5,6 %), ninguno congelado | No cumple en HU07 (8,0 %) y HU08 (6,3 %), ninguno congelado | No cumple en siete historias, máximo 27,4 % en HU08, solo HU04 cumple (3,2 %) y ninguno está congelado | No cumple en HU02 (13,7 %), HU07 (12,2 %), HU08 (9,2 %) y HU12 (5,6 %), las otras cuatro cumplen y ninguno está congelado |

## Hallazgos de la línea base

1. Las portadas y fotos son lo que más memoria usa. Al recorrer el catálogo con unas 65 portadas la app llega a entre 136 y 189 MB según el teléfono, la mayor parte en memoria gráfica.
2. Hay peticiones repetidas. Cada vez que se abre un álbum se vuelve a pedir el álbum y la lista completa de coleccionistas, en los tres teléfonos.
3. El detalle de artista (HU04) y el de banda en HU12 descargan todas las bandas y todos los premios para mostrar un solo artista.
4. HU12 deja una instancia retenida en el volcado de memoria después de agregar el integrante.
5. En la gama media la fluidez no cumple. En el Redmi Note 9S siete de las ocho historias pasan del 5 % de cuadros lentos, los formularios de Crear álbum y Agregar track son los peores, y hay trabajos del hilo principal de más de 100 ms. En la gama alta casi todo cumple, salvo los dos formularios en el S23 Ultra.
6. La vista previa de la portada en Crear álbum intenta cargar la imagen con cada letra que se escribe en la URL.
7. El arranque cumple con margen en los tres teléfonos, muy por debajo de los 5 s del criterio.

Los hallazgos 1 a 4 guían las optimizaciones del sprint, que se describen en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2). Los hallazgos 5 y 6 aparecieron en los otros dos teléfonos.

## Efecto de las optimizaciones

1. Volver a una pantalla ya consultada no repite sus peticiones en ningún teléfono, y el detalle de artista pide menos datos al abrirse.
2. La fuga de HU12 desapareció y ningún volcado muestra instancias retenidas.
3. El hilo principal trabaja menos, sobre todo en la gama media, donde la red y la conversión de los datos ocupaban buena parte de su tiempo. Ahí los cuadros lentos bajan en todas las historias.
4. En la gama alta la memoria, el arranque y la fluidez quedaron igual, dentro de la variación entre repeticiones, porque ya cumplían sus criterios. Se probó achicar la caché de portadas en memoria y se revirtió, porque no bajó la memoria.
5. Los formularios de Crear álbum y Agregar track siguen por encima del criterio de fluidez, y en la gama media también el detalle de álbum y Agregar integrante, porque su costo está en armar y dibujar las pantallas, que estas optimizaciones no tocan.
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

Las optimizaciones corrigieron en los tres teléfonos los dos criterios que no se cumplían en la línea base, las peticiones repetidas y la fuga de memoria, y redujeron las peticiones y el trabajo del hilo principal en las pantallas de detalle. Su efecto depende de la gama. En los teléfonos de gama alta la app ya arrancaba rápido y se veía fluida, así que la diferencia casi no se nota. En el de gama media es donde más se nota que la red y la conversión de los datos ya no corren en el hilo principal, porque los cuadros lentos bajan en todas las historias.

Queda pendiente la fluidez de los formularios de Crear álbum y Agregar track, y en la gama media también la del detalle de álbum y Agregar integrante, donde el costo está en armar y dibujar las pantallas. También queda que la vista previa de la portada en Crear álbum pide la imagen con cada letra que se escribe. Son los puntos de partida para las optimizaciones del siguiente sprint.
