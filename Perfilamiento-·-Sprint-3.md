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
| Condiciones | Modo oscuro, conectado por USB, batería entre 82 y 91 %, entre 37,2 y 38,9 °C | Pendiente | Pendiente |

## Cómo se midió

- Se miden dos versiones de la app. La versión antes es el commit [3842236](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/3842236), con las 12 historias y todas las correcciones de las pruebas del sprint. La versión después es [3f99e4c](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/3f99e4c), con las optimizaciones, y llega a develop con el [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135).
- Cada recorrido de la sección 2.8.3 se ejecuta automáticamente por ADB, siempre con los mismos toques y desplazamientos, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados.
- Cada historia se repite tres veces y se reporta la mediana. La primera repetición graba una traza del sistema con Perfetto, que se abre en el Profiler de Android Studio, y de ella salen la CPU del hilo principal, los cuadros lentos y el cuadro más largo.
- Los cuadros, la memoria y la CPU se miden con la versión release perfilable. Las peticiones de red y el volcado de memoria se toman con la versión de depuración, en un recorrido aparte, con un registro de cada petición que se agrega solo para medir y no queda en el repositorio.
- La API tiene 65 álbumes, 57 artistas, 57 coleccionistas y 12 premios. Lo que crean HU07, HU08, HU12, HU13, HU14 y HU15 se borra al terminar cada repetición, y los premios y álbumes que usan HU14 y HU15 los crea la preparación del recorrido.
- Las dos versiones se instalan como actualización del mismo paquete de medición, porque el teléfono pide confirmar en pantalla cada paquete nuevo.

## Arranque

Mediana de 10 arranques con am start de ADB.

| Dispositivo | En frío, antes / después | En caliente, antes / después |
|---|---|---|
| POCO F8 Pro | 106,0 ms / 105,5 ms | 22,0 ms / 24,0 ms |
| Samsung Galaxy S23 Ultra | Pendiente | Pendiente |
| Redmi Note 9S | Pendiente | Pendiente |

## Resultados por historia

Cada celda muestra el valor antes / después de las optimizaciones.

### POCO F8 Pro

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API | Imágenes descargadas | Fugas |
|---|---|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 138 / 140 | 3113 / 3495 | 0,0 % / 0,2 % | 13 / 15 | 0 / 0 | 67 · 7,1 MB / 64 · 7,1 MB | 0 / 0 |
| HU02 · Detalle de álbum | 98 / 98 | 445 / 524 | 1,3 % / 1,9 % | 22 / 21 | 2 · 27 KB / 2 · 27 KB | 1 · 308 KB / 1 · 308 KB | 0 / 0 |
| HU03 · Listado de artistas | 121 / 122 | 919 / 973 | 0,8 % / 0,5 % | 24 / 30 | 0 / 0 | 47 · 8,1 MB / 47 · 8,1 MB | 0 / 0 |
| HU07 · Crear álbum | 116 / 116 | 1393 / 1418 | 0,9 % / 0,8 % | 39 / 38 | 2 · 65 KB / 2 · 65 KB | 1 · 40 KB / 1 · 40 KB | 0 / 0 |
| HU04 · Detalle de artista | 116 / 117 | 661 / 633 | 1,7 % / 1,4 % | 23 / 30 | 3 · 7,9 KB / 3 · 7,5 KB | 2 · 178 KB / 2 · 178 KB | 0 / 0 |
| HU05 · Coleccionistas | 85 / 85 | 841 / 824 | 0,8 % / 1,0 % | 22 / 22 | 1 · 25 KB / 1 · 25 KB | 0 / 0 | 0 / 0 |
| HU08 · Agregar track | 94 / 95 | 793 / 827 | 0,4 % / 0,4 % | 44 / 43 | 1 · 0,4 KB / 1 · 0,4 KB | 0 / 0 | 0 / 0 |
| HU12 · Agregar integrante | 114 / 115 | 1017 / 996 | 0,6 % / 0,5 % | 28 / 29 | 5 · 57 KB / 5 · 57 KB | 1 · 108 KB / 1 · 108 KB | 0 / 0 |
| HU06 · Detalle de coleccionista | 93 / 94 | 570 / 558 | 1,4 % / 1,6 % | 17 / 29 | 3 · 66 KB / 3 · 66 KB | 1 · 176 KB / 1 · 176 KB | 0 / 0 |
| HU13 · Crear premio | 119 / 121 | 877 / 854 | 0,3 % / 0,1 % | 30 / 29 | 1 · 0,1 KB / 1 · 0,1 KB | 0 / 0 | 0 / 0 |
| HU14 · Agregar premio | 133 / 135 | 1889 / 1849 | 0,6 % / 0,5 % | 40 / 44 | 5 · 14 KB / 4 · 10 KB | 2 · 220 KB / 3 · 527 KB | 0 / 0 |
| HU15 · Agregar álbum a un artista | 119 / 120 | 888 / 878 | 0,3 % / 0,3 % | 21 / 30 | 3 · 69 KB / 2 · 3,4 KB | 5 · 2,6 MB / 5 · 2,6 MB | 0 / 0 |

La memoria es el PSS total de la app al terminar el recorrido. La CPU depende de la duración del recorrido, por eso HU01, HU07 y HU14, los más largos, tienen los valores más altos.

Lo que se ve en el POCO F8 Pro.

- Agregar álbum (HU15) pedía el catálogo completo cada vez que se abría, aunque la app ya lo tenía cargado. Con las optimizaciones pasa de 3 peticiones y 69 KB a 2 peticiones y 3,4 KB.
- Agregar premio (HU14) pedía otra vez todos los premios, que el detalle del artista acababa de pedir. Con las optimizaciones pasa de 5 a 4 peticiones y de 14 a 10 KB. La imagen de más en el después es la portada de Buscando América en el carrusel del artista, que esta vez alcanzó a verse antes de abrir Agregar premio.
- Las demás historias quedan iguales dentro de la variación entre corridas, unos 2 MB de memoria, hasta 12 % de CPU del hilo principal y unos 10 ms en el cuadro más largo.
- Todas las historias cumplen el criterio de fluidez antes y después, con un máximo de 1,9 % de cuadros lentos en HU02. Los cuadros más largos, de unos 44 ms, salen al abrir la hoja de Agregar track o el selector de fecha, cuando la GPU compila los shaders de esas formas.
- Ningún trabajo del hilo principal pasa de 50 ms en ninguna historia.
- Ningún volcado de memoria tiene actividades ni fragments retenidos, ni antes ni después.

#### Comparación con el Sprint 2

Las historias de los sprints 1 y 2 se comparan con la versión optimizada del Sprint 2 medida en el mismo teléfono, que entonces tenía Android 16. Cada celda muestra Sprint 2 / Sprint 3 después.

| Historia | Memoria al final (MB) | CPU del hilo principal (ms) | Cuadros lentos | Cuadro más largo (ms) | Peticiones a la API |
|---|---|---|---|---|---|
| HU01 · Catálogo de álbumes | 155 / 140 | 3712 / 3495 | 0,0 % / 0,2 % | 17 / 15 | 0 / 0 |
| HU02 · Detalle de álbum | 103 / 98 | 554 / 524 | 0,6 % / 1,9 % | 19 / 21 | 2 · 27 KB / 2 · 27 KB |
| HU03 · Listado de artistas | 126 / 122 | 898 / 973 | 0,0 % / 0,5 % | 25 / 30 | 0 / 0 |
| HU07 · Crear álbum | 122 / 116 | 1497 / 1418 | 0,3 % / 0,8 % | 40 / 38 | 2 · 64 KB / 2 · 65 KB |
| HU04 · Detalle de artista | 123 / 117 | 570 / 633 | 0,5 % / 1,4 % | 23 / 30 | 3 · 7 KB / 3 · 7,5 KB |
| HU05 · Coleccionistas | 90 / 85 | 869 / 824 | 0,1 % / 1,0 % | 29 / 22 | 1 · 25 KB / 1 · 25 KB |
| HU08 · Agregar track | 100 / 95 | 751 / 827 | 1,6 % / 0,4 % | 44 / 43 | 1 · 0,4 KB / 1 · 0,4 KB |
| HU12 · Agregar integrante | 120 / 115 | 914 / 996 | 0,6 % / 0,5 % | 30 / 29 | 5 · 57 KB / 5 · 57 KB |

Las historias nuevas y los cambios de accesibilidad no empeoraron las historias anteriores. La memoria del catálogo bajó de 155 a 140 MB, las peticiones son las mismas y los cuadros lentos siguen por debajo del 2 %.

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
| Volver a una pantalla no repite sus peticiones | No cumple en HU14, que repite los premios, y HU15, que repite el catálogo | Pendiente | Pendiente |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,7 % en HU04 | Pendiente | Pendiente |

Después de las optimizaciones

| Criterio | POCO F8 Pro | S23 Ultra | Redmi Note 9S |
|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 1,5 s | Cumple, 105,5 y 24,0 ms | Pendiente | Pendiente |
| Ninguna tarea del hilo principal llega a 5 s | Cumple, ninguna pasa de 50 ms | Pendiente | Pendiente |
| Sin fugas en el volcado de memoria | Cumple | Pendiente | Pendiente |
| Volver a una pantalla no repite sus peticiones | Cumple | Pendiente | Pendiente |
| Menos del 10 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,9 % en HU02 | Pendiente | Pendiente |

En el POCO F8 Pro ninguna historia tuvo cuadros congelados, de más de 700 ms.
