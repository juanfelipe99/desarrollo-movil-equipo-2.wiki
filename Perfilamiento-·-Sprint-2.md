Reporte del perfilamiento de las historias de las iteraciones 1 y 2 en tres teléfonos físicos, antes y después de las optimizaciones del sprint. El método completo, las métricas y el recorrido de cada historia están en la sección 2.6 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2), y las optimizaciones en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2).

Por ahora está medida la línea base (antes) del POCO F8 Pro. Faltan el después en ese teléfono y las dos mediciones de los otros dos dispositivos.

## Dispositivos

| | POCO F8 Pro | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|
| Modelo | 2510DPC44G | Por definir | Por definir |
| Gama | Alta | Por definir | Por definir |
| Procesador | Snapdragon 8 Elite (SM8750) | Por definir | Por definir |
| RAM | 12 GB | Por definir | Por definir |
| Android | 16 (API 36), HyperOS 3.0 | Por definir | Por definir |
| Pantalla | 1156 x 2510, 120 Hz | Por definir | Por definir |
| Condiciones | Modo oscuro, conectado por USB, batería al 100 %, entre 38,9 y 39,5 °C | Por definir | Por definir |

## Cómo se midió

- Los tres teléfonos miden las mismas dos versiones de la app. La versión antes es el commit [43616f2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/43616f2) y la versión después es la que queda al terminar las optimizaciones.
- Cada recorrido de la sección 2.6.3 se ejecuta automáticamente por ADB, siempre con los mismos toques y desplazamientos, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados.
- Cada historia se repite tres veces y se reporta la mediana. La primera repetición graba una traza del sistema que se abre en el Profiler de Android Studio.
- Los cuadros, la memoria y la CPU se miden con la versión release perfilable. Las peticiones de red y el volcado de memoria se toman con la versión de depuración, en un recorrido aparte, porque necesitan acceso que la release no da.
- La API tiene 65 álbumes, 57 artistas y 57 coleccionistas. Lo que crean HU07, HU08 y HU12 se borra al terminar cada repetición.
- Un cuadro es lento si tarda más de lo que dura un refresco de la pantalla, 8,3 ms a 120 Hz y 16,7 ms a 60 Hz.
- En HU01 se vuelve al inicio del catálogo con toques cortos que no alcanzan a activar el gesto de deslizar para recargar, que pediría el catálogo a la API y no es parte del recorrido.

## Arranque

Mediana de 10 arranques con am start de ADB.

| Dispositivo | En frío, antes / después | En caliente, antes / después |
|---|---|---|
| POCO F8 Pro | 111 ms / 112 ms | 26,5 ms / 32,5 ms |
| Dispositivo 2 | Pendiente | Pendiente |
| Dispositivo 3 | Pendiente | Pendiente |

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

### Dispositivo 2

Pendiente.

### Dispositivo 3

Pendiente.

## Cumplimiento de los criterios

| Criterio (sección 2.6.2) | POCO F8 Pro antes | POCO F8 Pro después | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|---|
| Arranque en frío menor a 5 s y en caliente menor a 2 s | Cumple | Cumple | Pendiente | Pendiente |
| Ningún trabajo del hilo principal pasa de 100 ms | Cumple, máximo 52 ms en HU08 | Cumple, máximo 44 ms en HU08 | Pendiente | Pendiente |
| Sin fugas en el volcado de memoria | No cumple en HU12 | Cumple | Pendiente | Pendiente |
| Volver a una pantalla no repite sus peticiones | No cumple en HU02 | Cumple | Pendiente | Pendiente |
| Menos del 5 % de cuadros lentos y ninguno congelado | Cumple, máximo 1,4 % | Cumple, máximo 1,2 % | Pendiente | Pendiente |

## Hallazgos de la línea base

1. Las portadas y fotos son lo que más memoria usa. Al recorrer el catálogo la app pasa de 81 a 136 MB con 66 portadas descargadas, la mayor parte en memoria gráfica, y el listado de artistas descarga 47 fotos que suman 8,1 MB.
2. Hay peticiones repetidas. Cada vez que se abre un álbum se vuelve a pedir el álbum y la lista completa de coleccionistas (25 KB).
3. El detalle de artista (HU04) y el de banda en HU12 descargan todas las bandas y todos los premios para mostrar un solo artista.
4. HU12 deja una instancia retenida en el volcado de memoria después de agregar el integrante.
5. La fluidez y el arranque ya cumplen con margen. Ninguna historia pasa del 1,4 % de cuadros lentos y el arranque en frío tarda 111 ms, lejos de los 5 s del criterio.

Los hallazgos 1 a 4 guían las optimizaciones del sprint, que se describen en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2).

## Efecto de las optimizaciones

1. Volver a abrir un álbum ya no repite peticiones. HU02 pasó de 4 a 2 peticiones y de 53 a 27 KB.
2. El detalle de artista ya no descarga todas las bandas y los premios en cada apertura. HU04 pasó de 5 a 3 peticiones y de 33 a 7 KB.
3. La fuga de HU12 desapareció y ninguna historia deja instancias retenidas.
4. El hilo principal trabaja menos en las historias con detalle o formulario, entre 5 y 14 % menos CPU en HU02, HU04 y HU07, y el cuadro más largo bajó en HU02, HU04, HU07 y HU08.
5. La memoria, el arranque y la fluidez quedaron igual, dentro de la variación entre repeticiones. Ya cumplían sus criterios. Se probó achicar la caché de portadas en memoria y se revirtió, porque no bajó la memoria del catálogo.
6. Los MB de imágenes descargadas no cambian, porque dependen del tamaño de las imágenes en el servidor. HU12 mantiene sus 5 peticiones porque la pantalla de agregar integrante necesita las bandas y los músicos al día.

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
<summary>Dispositivo 2</summary>

Pendiente.

</details>

<details>
<summary>Dispositivo 3</summary>

Pendiente.

</details>

## Conclusiones

En el POCO F8 Pro las optimizaciones corrigieron los dos criterios que no se cumplían, las peticiones repetidas de HU02 y la fuga de HU12, y redujeron las peticiones y el trabajo del hilo principal en las pantallas de detalle. La app ya arrancaba rápido y se veía fluida en un teléfono de gama alta, así que ahí no se esperaba una mejora visible. Las conclusiones generales se completan con los otros dos dispositivos.
