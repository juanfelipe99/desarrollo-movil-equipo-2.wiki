Reporte del perfilamiento de las 12 historias de la app en el Sprint 3, antes y después de las optimizaciones del sprint. El método completo, las métricas y el recorrido de cada historia están en la sección 2.8 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3), y las optimizaciones en [Micro-optimizaciones · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-3).

Los tres teléfonos se midieron con las mismas dos versiones de la app.

## Dispositivos

| | POCO F8 Pro | Samsung Galaxy S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Modelo | 2510DPC44G | SM-S918B | Redmi Note 9S (curtana) |
| Gama | Alta | Alta | Media |
| Procesador | Snapdragon 8 Elite (SM8750) | Snapdragon 8 Gen 2 (SM8550) | Snapdragon 720G (SM7125) |
| RAM | 12 GB | 12 GB | 4 GB |
| Android | 17 (API 37), HyperOS | 17 (API 37), One UI 9 | 11 (API 30), MIUI 12.5.5 |
| Pantalla | 1156 x 2510, 120 Hz | 1080 x 2316, 120 Hz | 1080 x 2400, 60 Hz |
| Condiciones | Modo oscuro, conectado por USB, batería entre 82 y 100 %, entre 37,2 y 38,9 °C | Modo oscuro, conectado por USB, batería entre 73 y 77 %, entre 32,4 y 34,5 °C | Modo oscuro, pantalla siempre encendida y autocompletado desactivado durante la medición, conectado por USB, batería entre 82 y 92 %, entre 31,5 y 34,8 °C |

## Cómo se midió

- Se miden dos versiones de la app. La versión antes es el commit [3842236](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/3842236), con las 12 historias y todas las correcciones de las pruebas del sprint. La versión después es [bd14f39](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/bd14f39), con todas las optimizaciones de [Micro-optimizaciones · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-3), y llega a develop con el [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135).
- Cada recorrido de la sección 2.8.3 se ejecuta automáticamente por ADB, siempre con los mismos toques y desplazamientos, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados.
- Cada historia se repite tres veces y se reporta la mediana. La primera repetición graba una traza del sistema con Perfetto, que se abre en el Profiler de Android Studio, y de ella salen la CPU del hilo principal, los cuadros lentos y el cuadro más largo.
- Los cuadros, la memoria y la CPU se miden con la versión release perfilable. Las peticiones de red y el volcado de memoria se toman con la versión de depuración, en un recorrido aparte, con un registro de cada petición que se agrega solo para medir y no queda en el repositorio.
- La API tiene 65 álbumes, 57 artistas, 57 coleccionistas y 12 premios. Lo que crean HU07, HU08, HU12, HU13, HU14 y HU15 se borra al terminar cada repetición, y los premios y álbumes que usan HU14 y HU15 los crea la preparación del recorrido.
- Las dos versiones se instalan como actualización del mismo paquete de medición, porque el teléfono pide confirmar en pantalla cada paquete nuevo.

## Arranque

Mediana de 10 arranques con am start de ADB.

| Dispositivo | En frío, antes / después | En caliente, antes / después |
|---|---|---|
| POCO F8 Pro | 106,0 ms / 98,5 ms | 22,0 ms / 24,0 ms |
| Samsung Galaxy S23 Ultra | 180,5 ms / 169,0 ms | 34,0 ms / 35,5 ms |
| Redmi Note 9S | 397,5 ms / 393,5 ms | 68,5 ms / 70,0 ms |

## Resultados por historia

Cada celda muestra el valor antes / después de las optimizaciones.

### POCO F8 Pro

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 138 / 137 | 3113 / 3578 | 0,0 % / 0,2 % | 13 / 16 | 0 / 0 | 67 · 7,1 MB / 62 · 4,5 MB | 0 / 0 |
| HU02 · Detalle de álbum | 98 / 98 | 445 / 575 | 1,3 % / 1,8 % | 22 / 22 | 2 · 27 KB / 2 · 27 KB | 1 · 308 KB / 1 · 7,2 KB | 0 / 0 |
| HU03 · Listado de artistas | 121 / 109 | 919 / 988 | 0,8 % / 0,5 % | 24 / 26 | 0 / 0 | 47 · 8,1 MB / 44 · 996 KB | 0 / 0 |
| HU07 · Crear álbum | 116 / 116 | 1393 / 1363 | 0,9 % / 1,2 % | 39 / 38 | 2 · 65 KB / 2 · 65 KB | 1 · 40 KB / 1 · 40 KB | 0 / 0 |
| HU04 · Detalle de artista | 116 / 116 | 661 / 649 | 1,7 % / 0,9 % | 23 / 31 | 3 · 7,9 KB / 3 · 7,9 KB | 2 · 178 KB / 3 · 236 KB | 0 / 0 |
| HU05 · Coleccionistas | 85 / 85 | 841 / 791 | 0,8 % / 1,3 % | 22 / 22 | 1 · 25 KB / 1 · 25 KB | 0 / 0 | 0 / 0 |
| HU08 · Agregar track | 94 / 95 | 793 / 745 | 0,4 % / 0,4 % | 44 / 42 | 1 · 0,4 KB / 1 · 0,4 KB | 0 / 0 | 0 / 0 |
| HU12 · Agregar integrante | 114 / 114 | 1017 / 887 | 0,6 % / 0,6 % | 28 / 26 | 5 · 57 KB / 5 · 57 KB | 1 · 108 KB / 2 · 111 KB | 0 / 0 |
| HU06 · Detalle de coleccionista | 93 / 94 | 570 / 517 | 1,4 % / 1,3 % | 17 / 17 | 3 · 66 KB / 2 · 1,6 KB | 1 · 176 KB / 1 · 176 KB | 0 / 0 |
| HU13 · Crear premio | 119 / 111 | 877 / 751 | 0,3 % / 0,6 % | 30 / 30 | 1 · 0,1 KB / 1 · 0,1 KB | 0 / 0 | 0 / 0 |
| HU14 · Agregar premio | 133 / 131 | 1889 / 1728 | 0,6 % / 0,9 % | 40 / 37 | 5 · 14 KB / 3 · 7,4 KB | 2 · 220 KB / 3 · 252 KB | 0 / 0 |
| HU15 · Agregar álbum a un artista | 119 / 118 | 888 / 767 | 0,3 % / 0,4 % | 21 / 22 | 3 · 69 KB / 1 · 1,1 KB | 5 · 2,6 MB / 6 · 354 KB | 0 / 0 |

La memoria es el PSS total de la app al terminar el recorrido. La CPU depende de la duración del recorrido, por eso HU01, HU07 y HU14, los más largos, tienen los valores más altos.

Lo que se ve en el POCO F8 Pro.

- Las fotos de artistas (HU03) pasan de 8,1 a 1,0 MB descargados, y la memoria al final del listado baja de 121 a 109 MB. La API guarda miniaturas de 960 px para avatares de 56 dp, y ahora se pide la de 120 o 250 px según la pantalla.
- El catálogo (HU01) pasa de 7,1 a 4,5 MB. Las portadas de la Wikipedia en inglés ya eran pequeñas y no cambian, y las de Commons se piden de 500 px para celdas de unos 540 px.
- Agregar álbum (HU15) pasa de 3 peticiones y 69 KB a 1 petición y 1,1 KB, y de 2,6 a 0,35 MB de imágenes. Usa el catálogo y el artista que la app ya tenía, y la portada de 2 MB se pide del tamaño de la fila.
- El detalle de coleccionista (HU06) pasa de 3 peticiones y 66 KB a 2 y 1,6 KB, porque el álbum de cada comentario sale del catálogo en memoria. Agregar premio (HU14) pasa de 5 peticiones a 3.
- En el antes, 13 portadas del catálogo quedaban sin imagen porque Wikimedia responde 429 a las ráfagas de peticiones. Ahora se espera lo que pide y se intenta otra vez, y en el después hubo 5 respuestas 429 que el reintento recuperó. The Dark Side of the Moon siguió sin portada en todas las repeticiones, antes y después.
- La CPU de la app baja en las historias con menos imágenes que decodificar, HU03 5 % y HU15 14 %. En HU01 sube 13 %, de 12,4 a 14,0 s en todos los hilos durante el minuto de recorrido, dentro de la variación de esa historia, y el hilo principal sigue sin trabajos de más de 50 ms.
- En las demás historias la memoria queda igual, con 1 MB de diferencia o menos, salvo Crear premio (HU13), que baja de 119 a 111 MB. La CPU del hilo principal cambia entre corridas sin que haya cambiado el código de esas pantallas, de 13 % menos en HU12 a 29 % más en HU02, que pasa de 445 a 575 ms. En HU02 la portada ahora pesa 7,2 KB en lugar de 308 KB, así que esa subida no viene de las optimizaciones.
- Todas las historias cumplen el criterio de fluidez antes y después, con un máximo de 1,8 % de cuadros lentos. Los cuadros más largos, de 37 a 44 ms, salen al abrir la hoja de Agregar track o el selector de fecha, cuando la GPU compila los shaders de esas formas.
- Ningún trabajo del hilo principal pasa de 50 ms en ninguna historia.
- Ningún volcado de memoria tiene actividades ni fragments retenidos, ni antes ni después.

#### Comparación con el Sprint 2

Las historias de los sprints 1 y 2 se comparan con la versión optimizada del Sprint 2 medida en el mismo teléfono, que entonces tenía Android 16. Cada celda muestra Sprint 2 / Sprint 3 después.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API |
|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 155 / 137 | 3712 / 3578 | 0,0 % / 0,2 % | 17 / 16 | 0 / 0 |
| HU02 · Detalle de álbum | 103 / 98 | 554 / 575 | 0,6 % / 1,8 % | 19 / 22 | 2 · 27 KB / 2 · 27 KB |
| HU03 · Listado de artistas | 126 / 109 | 898 / 988 | 0,0 % / 0,5 % | 25 / 26 | 0 / 0 |
| HU07 · Crear álbum | 122 / 116 | 1497 / 1363 | 0,3 % / 1,2 % | 40 / 38 | 2 · 64 KB / 2 · 65 KB |
| HU04 · Detalle de artista | 123 / 116 | 570 / 649 | 0,5 % / 0,9 % | 23 / 31 | 3 · 7 KB / 3 · 7,9 KB |
| HU05 · Coleccionistas | 90 / 85 | 869 / 791 | 0,1 % / 1,3 % | 29 / 22 | 1 · 25 KB / 1 · 25 KB |
| HU08 · Agregar track | 100 / 95 | 751 / 745 | 1,6 % / 0,4 % | 44 / 42 | 1 · 0,4 KB / 1 · 0,4 KB |
| HU12 · Agregar integrante | 120 / 114 | 914 / 887 | 0,6 % / 0,6 % | 30 / 26 | 5 · 57 KB / 5 · 57 KB |

Las historias nuevas y los cambios de accesibilidad no empeoraron las historias anteriores. La memoria del catálogo bajó de 155 a 137 MB, las peticiones son las mismas y los cuadros lentos siguen por debajo del 2 %.

### Samsung Galaxy S23 Ultra

La pantalla va a 120 Hz, así que un cuadro es lento si pasa de 8,3 ms.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 182 / 158 | 3270 / 3380 | 0,7 % / 0,6 % | 40 / 30 | 0 / 0 | 65 · 10,0 MB / 57 · 4,3 MB | 0 / 0 |
| HU02 · Detalle de álbum | 129 / 124 | 830 / 850 | 4,0 % / 3,8 % | 50 / 56 | 2 · 27 KB / 2 · 27 KB | 7 · 776 KB / 7 · 476 KB | 0 / 0 |
| HU03 · Listado de artistas | 162 / 143 | 2300 / 2670 | 1,0 % / 2,7 % | 80 / 97 | 2 · 51 KB / 2 · 51 KB | 56 · 8,9 MB / 56 · 1,0 MB | 0 / 0 |
| HU07 · Crear álbum | 132 / 125 | 1950 / 1890 | 7,5 % / 7,5 % | 62 / 77 | 2 · 65 KB / 2 · 65 KB | 7 · 486 KB / 7 · 486 KB | 0 / 0 |
| HU04 · Detalle de artista | 159 / 150 | 910 / 940 | 1,6 % / 1,5 % | 44 / 45 | 4 · 29 KB / 4 · 29 KB | 3 · 251 KB / 4 · 244 KB | 0 / 0 |
| HU05 · Coleccionistas | 112 / 106 | 2010 / 2030 | 0,8 % / 0,9 % | 52 / 53 | 1 · 25 KB / 1 · 25 KB | 6 · 469 KB / 6 · 469 KB | 0 / 0 |
| HU08 · Agregar track | 140 / 134 | 970 / 890 | 5,1 % / 5,6 % | 70 / 66 | 3 · 27 KB / 3 · 27 KB | 1 · 308 KB / 1 · 7,2 KB | 0 / 0 |
| HU12 · Agregar integrante | 149 / 141 | 830 / 870 | 3,3 % / 3,2 % | 57 / 52 | 5 · 57 KB / 5 · 57 KB | 3 · 209 KB / 4 · 75 KB | 0 / 0 |
| HU06 · Detalle de coleccionista | 133 / 129 | 430 / 430 | 3,2 % / 3,8 % | 55 / 53 | 5 · 93 KB / 4 · 29 KB | 2 · 120 KB / 5 · 106 KB | 0 / 0 |
| HU13 · Crear premio | 140 / 134 | 1130 / 1070 | 4,4 % / 5,3 % | 69 / 43 | 3 · 5,2 KB / 1 · 0,1 KB | 0 / 0 | 0 / 0 |
| HU14 · Agregar premio | 154 / 147 | 1000 / 940 | 2,8 % / 3,4 % | 73 / 46 | 3 · 5,7 KB / 1 · 0,5 KB | 0 / 0 | 0 / 0 |
| HU15 · Agregar álbum a un artista | 148 / 141 | 730 / 670 | 3,6 % / 3,8 % | 51 / 30 | 3 · 66 KB / 1 · 0,6 KB | 6 · 2,4 MB / 7 · 2,4 MB | 0 / 0 |

La CPU del hilo principal es el tiempo que el sistema le cuenta a ese hilo durante el recorrido (/proc, en pasos de 10 ms), como en el Sprint 2. En la traza de la primera repetición da casi lo mismo, por ejemplo 942 y 940 ms en HU02 antes. El cuadro más largo sale de la línea de tiempo de cuadros de esa traza.

Diferencias con la medición del POCO.

- Las peticiones y las imágenes se cuentan desde la pantalla donde empieza cada recorrido. En HU02, HU05, HU07 y HU08 esa pantalla es la elección de rol, así que aparecen además el detalle del álbum o el listado que se abre. La app pide el catálogo al abrirse, antes de elegir el rol, por eso HU01 no cuenta esa petición.
- Las recargas de deslizar hacia abajo con la lista arriba se descuentan de las peticiones, según el momento en que aparecen en el registro.
- HU06 abre a Andrés Gómez, que tiene dos artistas favoritos, dos álbumes y dos comentarios, y el álbum de su primer comentario, Abbey Road. HU13, HU14 y HU15 usan al músico Atahualpa Yupanqui. El premio y el álbum de prueba se crean por la API antes de abrir la app y se borran al terminar cada repetición.

Lo que se ve en el Samsung Galaxy S23 Ultra.

- La memoria al final baja en las 12 historias, entre 4 y 24 MB. Las bajas más grandes son las del catálogo, de 182 a 158 MB, y del listado de artistas, de 162 a 143 MB.
- Las fotos de artistas (HU03) pasan de 8,9 a 1,0 MB descargados y el catálogo (HU01) de 10,0 a 4,3 MB. En HU08 la portada del álbum pasa de 308 a 7,2 KB, y en HU12 las fotos de 209 a 75 KB.
- HU13, HU14 y HU15 hacen solo la petición de guardar, porque usan el músico, los premios y el catálogo que la app ya tenía. Antes volvían a pedir el músico, y además los premios en HU13 y HU14 y el catálogo en HU15. En HU06 el álbum de cada comentario sale del catálogo en memoria, de 5 peticiones y 93 KB a 4 y 29 KB.
- En HU15 casi todo el peso es la portada de «Bach: suites para violonchelo», un PNG original de Commons de 2,1 MB que se descarga igual antes y después. La optimización solo cambia las fotos JPG de Commons y las miniaturas, no los PNG.
- En el antes ninguna imagen recibió 429 de Wikimedia. En el después, Wikimedia respondió 429 a cinco fotos en HU03 y a cinco portadas en HU01, y en los segundos siguientes no se descargó ninguna otra imagen de Wikimedia. La espera del reintento ocupa los cinco cupos que OkHttp permite por servidor, porque Coil manda las descargas por la cola de OkHttp. Al final del recorrido quedaron 5 de 56 fotos sin cargar en HU03, y en HU01 otras 8 portadas no se alcanzaron a pedir mientras el catálogo pasaba por ellas.
- Los cuadros lentos quedan iguales dentro de la variación entre corridas, salvo HU03, que sube de 1,0 a 2,7 %, con 16 % más de CPU del hilo principal y el cuadro más largo de 80 a 97 ms, en la corrida con las esperas de Wikimedia. HU07 sigue con la proporción más alta, 7,5 % antes y después, por el teclado y la vista previa de la portada.
- La tarea más larga del hilo principal fue de 68 ms en HU08 antes y de 69 ms en HU03 después, todas de dibujo de cuadros salvo una de 52 ms en HU07 antes, al inflar el formulario de Crear álbum. Ninguna se acerca a los 5 s de un ANR.
- En el antes y en el después ninguna historia tuvo cuadros congelados, de más de 700 ms.
- Ningún volcado de memoria tiene actividades ni fragments retenidos, ni antes ni después. El análisis de los 24 volcados de este teléfono con LeakCanary (shark-cli) dio 0 fugas de la app y 0 de librerías.

#### Comparación con el Sprint 2

Las historias de los sprints 1 y 2 se comparan con la versión optimizada del Sprint 2 medida en el mismo teléfono, que entonces tenía Android 16 y One UI 8. Cada celda muestra Sprint 2 / Sprint 3 después.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API |
|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 183 / 158 | 3100 / 3380 | 0,7 % / 0,6 % | 80 / 30 | 1 · 64 KB / 0 |
| HU02 · Detalle de álbum | 130 / 124 | 800 / 850 | 4,9 % / 3,8 % | 51 / 56 | 2 · 27 KB / 2 · 27 KB |
| HU03 · Listado de artistas | 162 / 143 | 2180 / 2670 | 1,4 % / 2,7 % | 86 / 97 | 2 · 51 KB / 2 · 51 KB |
| HU07 · Crear álbum | 131 / 125 | 1960 / 1890 | 8,0 % / 7,5 % | 70 / 77 | 2 · 64 KB / 2 · 65 KB |
| HU04 · Detalle de artista | 157 / 150 | 940 / 940 | 1,8 % / 1,5 % | 41 / 45 | 4 · 28 KB / 4 · 29 KB |
| HU05 · Coleccionistas | 113 / 106 | 1890 / 2030 | 0,8 % / 0,9 % | 55 / 53 | 1 · 25 KB / 1 · 25 KB |
| HU08 · Agregar track | 139 / 134 | 850 / 890 | 6,3 % / 5,6 % | 66 / 66 | 3 · 27 KB / 3 · 27 KB |
| HU12 · Agregar integrante | 149 / 141 | 840 / 870 | 3,1 % / 3,2 % | 55 / 52 | 5 · 56 KB / 5 · 57 KB |

Las historias nuevas y los cambios de accesibilidad no empeoraron las historias anteriores. La memoria bajó en las ocho, por ejemplo de 183 a 158 MB en el catálogo, las peticiones son las mismas y los cuadros lentos siguen por debajo del 10 %. En el Sprint 2 HU01 contaba la carga del catálogo, y ahora la app lo pide al abrirse, antes de que empiece el recorrido. La CPU de HU03 sube 22 %, con las esperas de Wikimedia descritas arriba.

### Redmi Note 9S

La pantalla va a 60 Hz, así que un cuadro es lento si pasa de 16,7 ms.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 142 / 142 | 2200 / 2270 | 1,8 % / 3,4 % | 110 / 123 | 0 / 0 | 62 · 7,6 MB / 62 · 4,8 MB | 0 / 0 |
| HU02 · Detalle de álbum | 120 / 116 | 1090 / 1080 | 4,9 % / 8,1 % | 144 / 105 | 2 · 27 KB / 2 · 27 KB | 7 · 776 KB / 7 · 476 KB | 0 / 0 |
| HU03 · Listado de artistas | 114 / 130 | 1890 / 2160 | 1,9 % / 2,3 % | 98 / 145 | 2 · 51 KB / 2 · 51 KB | 56 · 8,9 MB / 56 · 1,1 MB | 0 / 0 |
| HU07 · Crear álbum | 132 / 128 | 1980 / 1980 | 13,1 % / 6,7 % | 135 / 134 | 2 · 65 KB / 2 · 65 KB | 7 · 486 KB / 7 · 486 KB | 0 / 0 |
| HU04 · Detalle de artista | 142 / 136 | 1010 / 1040 | 1,4 % / 1,2 % | 68 / 48 | 4 · 29 KB / 4 · 29 KB | 3 · 251 KB / 4 · 223 KB | 0 / 0 |
| HU05 · Coleccionistas | 105 / 104 | 1610 / 1630 | 1,7 % / 1,5 % | 125 / 118 | 1 · 25 KB / 1 · 25 KB | 6 · 469 KB / 6 · 469 KB | 0 / 0 |
| HU08 · Agregar track | 108 / 108 | 920 / 920 | 9,4 % / 5,5 % | 66 / 69 | 3 · 27 KB / 3 · 27 KB | 1 · 308 KB / 1 · 7,2 KB | 0 / 0 |
| HU12 · Agregar integrante | 136 / 132 | 970 / 970 | 5,3 % / 4,8 % | 88 / 88 | 5 · 57 KB / 5 · 57 KB | 3 · 180 KB / 4 · 62 KB | 0 / 0 |
| HU06 · Detalle de coleccionista | 111 / 110 | 560 / 560 | 5,5 % / 5,2 % | 61 / 56 | 5 · 93 KB / 4 · 29 KB | 2 · 120 KB / 5 · 106 KB | 0 / 0 |
| HU13 · Crear premio | 133 / 131 | 1090 / 1080 | 4,8 % / 5,5 % | 132 / 110 | 3 · 5,2 KB / 1 · 0,1 KB | 0 / 0 | 0 / 0 |
| HU14 · Agregar premio | 138 / 137 | 1840 / 1100 | 15,6 % / 6,1 % | 205 / 130 | 3 · 5,7 KB / 1 · 0,5 KB | 0 / 0 | 0 / 0 |
| HU15 · Agregar álbum a un artista | 135 / 132 | 1440 / 760 | 14,2 % / 5,7 % | 81 / 79 | 3 · 66 KB / 1 · 0,6 KB | 7 · 2,7 MB / 8 · 2,4 MB | 0 / 0 |

La CPU del hilo principal se mide como en el S23 Ultra. La traza se graba con escritura directa al archivo, como en el Sprint 2, y como Android 11 no registra la línea de tiempo de cuadros, el cuadro más largo es el doFrame más largo del hilo principal. Las peticiones se cuentan igual que en el S23 Ultra, con las mismas historias, el mismo coleccionista y el mismo músico.

Cómo se repitió la medición del después.

- La primera corrida del después salió entre 40 y 60 % más lenta en todas las historias, también en las que no cambian, y la causa no era la app medida. La versión de depuración, que queda abierta al terminar el registro de peticiones del antes en la pantalla final de HU15, seguía usando CPU y GPU en segundo plano.
- Después de agregar un álbum desde el detalle del artista (HU15), la app sigue usando unos 60 ms de CPU por segundo en segundo plano, siete veces más que con el mismo detalle sin agregar nada. Pasa igual antes y después de las optimizaciones, en la versión release y en la de depuración.
- El después se midió otra vez con la versión de depuración cerrada, y esa es la corrida de la tabla. Las peticiones y los volcados de la primera corrida se conservan, porque no dependen de la velocidad.
- Aun así, el Redmi alterna periodos más rápidos y más lentos que no dependen de la app. Medidas seguidas, las dos versiones dieron en HU07 entre 2950 y 3200 ms de CPU, y en un periodo rápido la misma historia da 1980 ms. Las dos corridas de la tabla quedaron en periodo rápido, como muestran las historias que no cambian entre versiones: el arranque en caliente queda en 68,5 y 70 ms, y la CPU de HU01, HU02, HU04, HU05, HU06, HU08, HU12 y HU13 queda igual dentro de 70 ms.

Lo que se ve en el Redmi Note 9S.

- Las fotos de artistas (HU03) pasan de 8,9 a 1,1 MB descargados y el catálogo (HU01) de 7,6 a 4,8 MB. En HU08 la portada del álbum pasa de 308 a 7,2 KB. La memoria al final queda igual dentro de 6 MB, salvo HU03, que sube de 114 a 130 MB.
- HU13, HU14 y HU15 hacen solo la petición de guardar, y HU06 pasa de 5 peticiones y 93 KB a 4 y 29 KB, igual que en el S23 Ultra.
- HU14 y HU15 bajan de 15,6 a 6,1 % y de 14,2 a 5,7 % de cuadros lentos, y la CPU del hilo principal de 1840 a 1100 ms y de 1440 a 760 ms. Es lo que se espera al no volver a cargar el músico, los premios y el catálogo, pero al medir HU14 seguidas en un periodo lento las dos versiones dieron lo mismo, así que esta mejora no queda confirmada.
- HU07 tiene la proporción más alta de cuadros lentos, 13,1 % antes y 6,7 % después, también variable entre periodos. Al medirla seguida en un periodo lento pasó del 20 % en las dos versiones.
- En el Redmi ninguna imagen recibió 429 de Wikimedia, ni antes ni después, y todas las fotos y portadas cargaron.
- La tarea más larga del hilo principal fue de 205 ms en HU14 antes y de 145 ms en HU03 después, todas de dibujo de cuadros. Ninguna se acerca a los 5 s de un ANR.
- En el antes y en el después ninguna historia tuvo cuadros congelados, de más de 700 ms.
- Ningún volcado de memoria tiene actividades ni fragments retenidos, ni antes ni después. El análisis de los 24 volcados de este teléfono con LeakCanary (shark-cli) dio 0 fugas de la app y 0 de librerías.

#### Comparación con el Sprint 2

Las historias de los sprints 1 y 2 se comparan con la versión optimizada del Sprint 2 medida en el mismo teléfono. Cada celda muestra Sprint 2 / Sprint 3 después.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API |
|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 143 / 142 | 2430 / 2270 | 3,6 % / 3,4 % | 119 / 123 | 1 · 64 KB / 0 |
| HU02 · Detalle de álbum | 116 / 116 | 980 / 1080 | 13,7 % / 8,1 % | 102 / 105 | 2 · 27 KB / 2 · 27 KB |
| HU03 · Listado de artistas | 115 / 130 | 1790 / 2160 | 3,8 % / 2,3 % | 93 / 145 | 2 · 51 KB / 2 · 51 KB |
| HU07 · Crear álbum | 127 / 128 | 1940 / 1980 | 12,2 % / 6,7 % | 130 / 134 | 2 · 64 KB / 2 · 65 KB |
| HU04 · Detalle de artista | 116 / 136 | 850 / 1040 | 1,6 % / 1,2 % | 47 / 48 | 4 · 28 KB / 4 · 29 KB |
| HU05 · Coleccionistas | 102 / 104 | 1540 / 1630 | 1,4 % / 1,5 % | 99 / 118 | 1 · 25 KB / 1 · 25 KB |
| HU08 · Agregar track | 105 / 108 | 920 / 920 | 9,2 % / 5,5 % | 69 / 69 | 3 · 27 KB / 3 · 27 KB |
| HU12 · Agregar integrante | 131 / 132 | 890 / 970 | 5,6 % / 4,8 % | 96 / 88 | 5 · 56 KB / 5 · 57 KB |

Las historias anteriores quedan parecidas al Sprint 2, con los cuadros lentos iguales o más bajos en las ocho y la CPU dentro de la variación de este teléfono, que en el Sprint 2 también cambió hasta 40 % entre corridas. La memoria de HU03 y HU04 sube 15 y 20 MB. En el Sprint 2 HU01 contaba la carga del catálogo, y ahora la app lo pide al abrirse.

## Cumplimiento de los criterios

Los criterios son los de la sección 2.8.2 de la estrategia. Cada celda muestra si se cumple y el valor más alto entre las 12 historias.

Antes de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 106,0 y 22,0 ms | Cumple, 180,5 y 34,0 ms | Cumple, 397,5 y 68,5 ms |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, ninguna pasa de 50 ms | Cumple, máximo 68 ms en HU08 | Cumple, máximo 205 ms en HU14 |
| Sin fugas en el volcado de memoria | Cumple | Cumple | Cumple |
| Volver a una pantalla no repite sus peticiones | No cumple en HU14, que repite los premios, y HU15, que repite el catálogo, issue [#137](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/137) | No cumple en HU13 y HU14, que repiten el músico y los premios, y HU15, que repite el músico y el catálogo, issue [#137](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/137) | No cumple en HU13 y HU14, que repiten el músico y los premios, y HU15, que repite el músico y el catálogo, issue [#137](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/137) |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,7 % en HU04 | Cumple, máximo 7,5 % en HU07 | No cumple en HU07, HU14 y HU15, con 13,1, 15,6 y 14,2 %. Ninguno congelado |

Después de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 98,5 y 24,0 ms | Cumple, 169,0 y 35,5 ms | Cumple, 393,5 y 70,0 ms |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, ninguna pasa de 50 ms | Cumple, máximo 69 ms en HU03 | Cumple, máximo 145 ms en HU03 |
| Sin fugas en el volcado de memoria | Cumple | Cumple | Cumple |
| Volver a una pantalla no repite sus peticiones | Cumple | Cumple | Cumple |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,8 % en HU02 | Cumple, máximo 7,5 % en HU07 | Cumple en la corrida de la tabla, máximo 8,1 % en HU02. En un periodo lento del teléfono HU07 y HU14 pasan del 10 % en las dos versiones |

En los tres teléfonos ninguna historia tuvo cuadros congelados, de más de 700 ms.

## Capturas del Profiler

Por cada historia, el volcado de memoria al final del recorrido con la versión de depuración y la traza del sistema de la primera repetición con la versión perfil, abiertos en el Profiler de Android Studio. En la traza se eligió el proceso de la app, com.equipo2.vinilos.sprint3, así que se ven sus hilos y sus cuadros lentos.

<details>
<summary>POCO F8 Pro, antes de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU12-cpu.png) |
| HU06 | ![HU06 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU06-memoria.png) | ![HU06 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU06-cpu.png) |
| HU13 | ![HU13 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU13-memoria.png) | ![HU13 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU13-cpu.png) |
| HU14 | ![HU14 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU14-memoria.png) | ![HU14 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU14-cpu.png) |
| HU15 | ![HU15 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU15-memoria.png) | ![HU15 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-antes-HU15-cpu.png) |

</details>

<details>
<summary>POCO F8 Pro, después de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU12-cpu.png) |
| HU06 | ![HU06 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU06-memoria.png) | ![HU06 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU06-cpu.png) |
| HU13 | ![HU13 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU13-memoria.png) | ![HU13 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU13-cpu.png) |
| HU14 | ![HU14 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU14-memoria.png) | ![HU14 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU14-cpu.png) |
| HU15 | ![HU15 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU15-memoria.png) | ![HU15 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-POCO-despues-HU15-cpu.png) |

</details>

<details>
<summary>Samsung Galaxy S23 Ultra, antes de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU12-cpu.png) |
| HU06 | ![HU06 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU06-memoria.png) | ![HU06 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU06-cpu.png) |
| HU13 | ![HU13 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU13-memoria.png) | ![HU13 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU13-cpu.png) |
| HU14 | ![HU14 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU14-memoria.png) | ![HU14 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU14-cpu.png) |
| HU15 | ![HU15 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU15-memoria.png) | ![HU15 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-antes-HU15-cpu.png) |

</details>

<details>
<summary>Samsung Galaxy S23 Ultra, después de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU12-cpu.png) |
| HU06 | ![HU06 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU06-memoria.png) | ![HU06 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU06-cpu.png) |
| HU13 | ![HU13 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU13-memoria.png) | ![HU13 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU13-cpu.png) |
| HU14 | ![HU14 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU14-memoria.png) | ![HU14 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU14-cpu.png) |
| HU15 | ![HU15 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU15-memoria.png) | ![HU15 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-S23U-despues-HU15-cpu.png) |

</details>

<details>
<summary>Redmi Note 9S, antes de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU12-cpu.png) |
| HU06 | ![HU06 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU06-memoria.png) | ![HU06 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU06-cpu.png) |
| HU13 | ![HU13 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU13-memoria.png) | ![HU13 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU13-cpu.png) |
| HU14 | ![HU14 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU14-memoria.png) | ![HU14 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU14-cpu.png) |
| HU15 | ![HU15 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU15-memoria.png) | ![HU15 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-antes-HU15-cpu.png) |

</details>

<details>
<summary>Redmi Note 9S, después de las optimizaciones</summary>

| Historia | Memoria | CPU |
|---|---|---|
| HU01 | ![HU01 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU01-memoria.png) | ![HU01 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU01-cpu.png) |
| HU02 | ![HU02 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU02-memoria.png) | ![HU02 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU02-cpu.png) |
| HU03 | ![HU03 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU03-memoria.png) | ![HU03 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU03-cpu.png) |
| HU07 | ![HU07 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU07-memoria.png) | ![HU07 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU07-cpu.png) |
| HU04 | ![HU04 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU04-memoria.png) | ![HU04 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU04-cpu.png) |
| HU05 | ![HU05 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU05-memoria.png) | ![HU05 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU05-cpu.png) |
| HU08 | ![HU08 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU08-memoria.png) | ![HU08 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU08-cpu.png) |
| HU12 | ![HU12 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU12-memoria.png) | ![HU12 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU12-cpu.png) |
| HU06 | ![HU06 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU06-memoria.png) | ![HU06 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU06-cpu.png) |
| HU13 | ![HU13 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU13-memoria.png) | ![HU13 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU13-cpu.png) |
| HU14 | ![HU14 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU14-memoria.png) | ![HU14 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU14-cpu.png) |
| HU15 | ![HU15 memoria](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU15-memoria.png) | ![HU15 CPU](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Perf3-Redmi-despues-HU15-cpu.png) |

</details>

En el Samsung Galaxy S23 Ultra y el Redmi Note 9S el paquete de medición es com.equipo2.vinilos.antes, con las dos versiones instaladas como actualización de ese paquete.
