Reporte del perfilamiento de las 12 historias de la app en el Sprint 3, antes y después de las optimizaciones del sprint. El método completo, las métricas y el recorrido de cada historia están en la sección 2.8 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3), y las optimizaciones en [Micro-optimizaciones · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-3).

Los tres teléfonos se miden con las mismas dos versiones de la app. El POCO F8 Pro ya está medido, y el Samsung Galaxy S23 Ultra y el Redmi Note 9S están pendientes.

## Dispositivos

| | POCO F8 Pro | Samsung Galaxy S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Modelo | 2510DPC44G | SM-S918B | Redmi Note 9S (curtana) |
| Gama | Alta | Alta | Media |
| Procesador | Snapdragon 8 Elite (SM8750) | Snapdragon 8 Gen 2 (SM8550) | Snapdragon 720G (SM7125) |
| RAM | 12 GB | 12 GB | 4 GB |
| Android | 17 (API 37), HyperOS | Pendiente | Pendiente |
| Pantalla | 1156 x 2510, 120 Hz | 1080 x 2316, 120 Hz | 1080 x 2400, 60 Hz |
| Condiciones | Modo oscuro, conectado por USB, batería entre 82 y 100 %, entre 37,2 y 38,9 °C | Pendiente | Pendiente |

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
| Samsung Galaxy S23 Ultra | Pendiente | Pendiente |
| Redmi Note 9S | Pendiente | Pendiente |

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
- En el antes, 13 portadas del catálogo quedaban sin imagen porque Wikimedia responde 429 a las ráfagas de peticiones. Ahora se espera lo que pide y se intenta otra vez, y en el después hubo 5 respuestas 429 que el reintento recuperó. The Dark Side of the Moon siguió sin portada en todas las repeticiones, antes y después, y queda abierta en el issue [#138](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/138).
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

Pendiente. La pantalla va a 120 Hz, así que un cuadro es lento si pasa de 8,3 ms.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | | | | | | | |
| HU02 · Detalle de álbum | | | | | | | |
| HU03 · Listado de artistas | | | | | | | |
| HU07 · Crear álbum | | | | | | | |
| HU04 · Detalle de artista | | | | | | | |
| HU05 · Coleccionistas | | | | | | | |
| HU08 · Agregar track | | | | | | | |
| HU12 · Agregar integrante | | | | | | | |
| HU06 · Detalle de coleccionista | | | | | | | |
| HU13 · Crear premio | | | | | | | |
| HU14 · Agregar premio | | | | | | | |
| HU15 · Agregar álbum a un artista | | | | | | | |

Lo que se ve en el Samsung Galaxy S23 Ultra.

- Pendiente.

#### Comparación con el Sprint 2

Pendiente. Las historias de los sprints 1 y 2 se comparan con la versión optimizada del Sprint 2 en este mismo teléfono.

### Redmi Note 9S

Pendiente. La pantalla va a 60 Hz, así que un cuadro es lento si pasa de 16,7 ms.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | | | | | | | |
| HU02 · Detalle de álbum | | | | | | | |
| HU03 · Listado de artistas | | | | | | | |
| HU07 · Crear álbum | | | | | | | |
| HU04 · Detalle de artista | | | | | | | |
| HU05 · Coleccionistas | | | | | | | |
| HU08 · Agregar track | | | | | | | |
| HU12 · Agregar integrante | | | | | | | |
| HU06 · Detalle de coleccionista | | | | | | | |
| HU13 · Crear premio | | | | | | | |
| HU14 · Agregar premio | | | | | | | |
| HU15 · Agregar álbum a un artista | | | | | | | |

Lo que se ve en el Redmi Note 9S.

- Pendiente.

#### Comparación con el Sprint 2

Pendiente. Las historias de los sprints 1 y 2 se comparan con la versión optimizada del Sprint 2 en este mismo teléfono.

## Cumplimiento de los criterios

Los criterios son los de la sección 2.8.2 de la estrategia. Cada celda muestra si se cumple y el valor más alto entre las 12 historias.

Antes de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 106,0 y 22,0 ms | Pendiente | Pendiente |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, ninguna pasa de 50 ms | Pendiente | Pendiente |
| Sin fugas en el volcado de memoria | Cumple | Pendiente | Pendiente |
| Volver a una pantalla no repite sus peticiones | No cumple en HU14, que repite los premios, y HU15, que repite el catálogo, issue [#137](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/137) | Pendiente | Pendiente |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,7 % en HU04 | Pendiente | Pendiente |

Después de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 98,5 y 24,0 ms | Pendiente | Pendiente |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, ninguna pasa de 50 ms | Pendiente | Pendiente |
| Sin fugas en el volcado de memoria | Cumple | Pendiente | Pendiente |
| Volver a una pantalla no repite sus peticiones | Cumple | Pendiente | Pendiente |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,8 % en HU02 | Pendiente | Pendiente |

En el POCO F8 Pro ninguna historia tuvo cuadros congelados, de más de 700 ms.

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

Las capturas del Samsung Galaxy S23 Ultra y del Redmi Note 9S se agregan cuando se midan.
