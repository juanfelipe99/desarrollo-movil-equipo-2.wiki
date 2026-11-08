Resultados de la ejecución de las pruebas del Sprint 2, definidas en la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2). Todas se ejecutaron sobre la versión del [PR #101](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/101), que integra las historias del sprint y las optimizaciones de desempeño y se entrega en la [versión 2.0](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/releases/tag/v2.0.0).

## Pruebas E2E automatizadas con Espresso

Están en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/develop/app/src/androidTest/java/com/equipo2/vinilos), con una carpeta por historia. Usan la API real y crean sus propios artistas, bandas y álbumes con un nombre único por ejecución, así solo revisan y borran lo que crean y no dependen de los datos de otras pruebas. Algunas reemplazan el repositorio por uno en memoria para provocar estados que la API no permite, como la carga, la lista vacía o el error de conexión.

| Historia | Qué cubren | Pruebas |
|---|---|---:|
| HU04 · Consultar detalle de un artista | Detalle de músico y de banda con fechas, integrantes, álbumes y premios con su cantidad, navegación entre músico, banda y álbum, mensajes sin integrantes, álbumes o premios, Ver más, carga, error con reintento, giro de pantalla y regreso con la flecha | 16 |
| HU05 · Consultar listado de coleccionistas | Listado con su total, nombre, correo y cantidad de álbumes, carga, lista vacía, error con reintento, detalle provisional y navegación entre las secciones de la barra inferior | 9 |
| HU08 · Asociar tracks con un álbum | Botón solo para el coleccionista, mensaje del álbum sin tracks, Cancelar, errores de campos vacíos y de formato de la duración, track nuevo al final con su aviso y guardado en la API, giro de pantalla con la hoja abierta y error al guardar conservando lo escrito | 8 |
| HU12 · Agregar músicos a una banda | Botón solo para el coleccionista, estado de cada músico, integrantes deshabilitados, buscador, Elige un músico, confirmación al cambiar de banda, envío sin duplicados, integrante nuevo con su aviso y guardado en la API, giro de pantalla, sin músicos disponibles, errores de conexión y del servidor, y banda o músico que ya no existe | 20 |
| HU01, HU02, HU03 y HU07 (regresión del Sprint 1) | Las pruebas de las historias del Sprint 1, descritas en sus [resultados](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-1) | 59 |
| Total | | 112 |

## Ejecución por versión de Android

Los emuladores se ejecutaron de dos en dos. Como cada prueba usa sus propios datos, dos ejecuciones al mismo tiempo no se cruzan. Cada registro lista las pruebas con ✅ o ❌ y el total.

| Entorno | Android | Pantalla | Resultado | Evidencia |
|---|---|---|---|---|
| Emulador Nexus 6 | 5.0 (API 21) | 1440 × 2560 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api21.txt) |
| Emulador Nexus 5 | 7.0 (API 24) | 1080 × 1920 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api24.txt) |
| Emulador Nexus 4 | 8.0 (API 26) | 768 × 1280 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api26.txt) |
| Emulador | 9 (API 28) | 1080 × 2340 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api28.txt) |
| Emulador Pixel 3a con fuente al 130 % | 11 (API 30) | 1080 × 2220 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api30.txt) |
| Emulador Galaxy A | 13 (API 33) | 720 × 1600 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api33.txt) |
| Emulador Medium Phone | 17 (API 37) | 1080 × 2400 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-api37.txt) |
| GitHub Actions, PR #101 a develop | 5.0 (API 21) y 14 (API 34) | Emulador por defecto | 112 de 112 en cada uno | [Log API 21](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/42430252490/job/128577346122) · [Log API 34](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/42430252490/job/128577346364) |
| Samsung Galaxy A10 (dispositivo físico en Firebase Test Lab) | 10 (API 29) | 720 × 1520 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-samsung-a10.txt) · [Resumen](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-resumen-samsung-a10.png) |
| Samsung Galaxy S24 (dispositivo físico en Firebase Test Lab) | 14 (API 34) | 1080 × 2340 | 112 de 112 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint2-E2E-samsung-s24.txt) · [Resumen](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-resumen-samsung-s24.png) |

En Firebase Test Lab los dos Samsung tienen el idioma en inglés (Estados Unidos). Las pruebas pasan igual, porque la app muestra sus textos y fechas en español en cualquier idioma del teléfono.

Además, en cada pull request los workflows de GitHub Actions corren las pruebas E2E en Android 5.0 (API 21) y 14 (API 34), y las pruebas unitarias con Lint. El historial de sus ejecuciones está en [CI](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/workflows/ci.yml) y en [E2E](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/workflows/e2e.yml).

## Regresión de las historias del Sprint 1

Las 59 pruebas E2E de HU01, HU02, HU03 y HU07 se ejecutaron junto con las nuevas en los siete emuladores, en GitHub Actions y en los dos Samsung de Firebase Test Lab, después de integrar las historias del sprint y las optimizaciones. Todas pasaron, así que ni las historias nuevas ni las optimizaciones cambiaron el comportamiento de las historias anteriores.

## Pruebas unitarias

Las 206 pruebas unitarias pasan. Cubren la capa de datos (conversión de la API, repositorios contra un servidor local, las cachés en memoria, el estado de cada músico frente a una banda, traducción de errores y fechas), los formularios de Crear álbum y de Agregar track, los ViewModel del catálogo, del detalle de álbum, de artistas, del detalle de artista, de coleccionistas, de agregar track y de agregar integrante, y los del rol y del tema. Se ejecutan en cada pull request en el workflow de CI, que muestra en el log cada prueba y los totales, como en el [log del PR #101](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/42430252545/job/128577345853).

## Pruebas manuales e integración con la API

En cada versión se instaló el APK y se recorrieron las pantallas nuevas del sprint, primero como visitante y luego como coleccionista. Se revisaron el listado de coleccionistas, el detalle de una banda con sus integrantes, álbumes y premios, el detalle de un músico, las validaciones de Agregar track y el track agregado con su distintivo, el listado de Agregar integrante, la confirmación al cambiar a un músico de banda, y las mismas pantallas en tema oscuro. La tableta se probó en horizontal. Las pantallas se compararon con el prototipo. El track creado para la prueba se borró de la API al terminar y el cambio de banda se canceló, así que los datos quedaron como estaban. En un Galaxy A10 y un Galaxy S24 físicos de Firebase Test Lab corrieron las 112 pruebas E2E, y los cuadros de sus videos muestran las pantallas nuevas en dispositivos reales.

<details>
<summary>Android 5.0 (API 21) · Nexus 6 · 1440 × 2560</summary>

![Pruebas manuales en Android 5.0 (API 21) · Nexus 6 · 1440 × 2560](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api21.png)

</details>
<details>
<summary>Android 7.0 (API 24) · Nexus 5 · 1080 × 1920</summary>

![Pruebas manuales en Android 7.0 (API 24) · Nexus 5 · 1080 × 1920](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api24.png)

</details>
<details>
<summary>Android 8.0 (API 26) · Nexus 4 · 768 × 1280</summary>

![Pruebas manuales en Android 8.0 (API 26) · Nexus 4 · 768 × 1280](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api26.png)

</details>
<details>
<summary>Android 9 (API 28) · 1080 × 2340</summary>

![Pruebas manuales en Android 9 (API 28) · 1080 × 2340](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api28.png)

</details>
<details>
<summary>Android 11 (API 30) · Pixel 3a · 1080 × 2220 · fuente al 130 %</summary>

![Pruebas manuales en Android 11 (API 30) · Pixel 3a · 1080 × 2220 · fuente al 130 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api30.png)

</details>
<details>
<summary>Android 13 (API 33) · Galaxy A · 720 × 1600</summary>

![Pruebas manuales en Android 13 (API 33) · Galaxy A · 720 × 1600](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api33.png)

</details>
<details>
<summary>Android 17 (API 37) · Medium Phone · 1080 × 2400</summary>

![Pruebas manuales en Android 17 (API 37) · Medium Phone · 1080 × 2400](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api37.png)

</details>
<details>
<summary>Android 15 (API 35) · tableta horizontal · 2560 × 1600</summary>

![Pruebas manuales en Android 15 (API 35) · tableta horizontal · 2560 × 1600](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-manuales-api35-tableta.png)

</details>

<details>
<summary>Android 10 (API 29) · Samsung Galaxy A10 · 720 × 1520 · Firebase Test Lab</summary>

![Pruebas E2E en Samsung Galaxy A10 · Android 10 (API 29) · Firebase Test Lab](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-samsung-a10.png)

</details>

<details>
<summary>Android 14 (API 34) · Samsung Galaxy S24 · 1080 × 2340 · Firebase Test Lab</summary>

![Pruebas E2E en Samsung Galaxy S24 · Android 14 (API 34) · Firebase Test Lab](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-pruebas-samsung-s24.png)

</details>

## Desempeño

Las ocho historias de las iteraciones 1 y 2 se perfilaron antes y después de las optimizaciones en un POCO F8 Pro, un Samsung Galaxy S23 Ultra y un Redmi Note 9S. Después de las optimizaciones ya no se repiten peticiones al volver a una pantalla, no hay fugas de memoria y las ocho historias cumplen los cinco criterios de desempeño en el POCO F8 Pro y en el S23 Ultra. En el Redmi Note 9S, el teléfono más limitado de los tres, cumplen seis de las ocho, y solo el detalle de álbum y Crear álbum quedan por encima del 10 % de cuadros lentos. El reporte completo está en [Perfilamiento · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-2), y las optimizaciones aplicadas en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2).

## Defectos registrados

| Issue | Historia | Defecto | Estado |
|---|---|---|---|
| [#90](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/90) | HU08 | El track agregado no aparece en la lista si se gira el teléfono con la hoja abierta | Corregido |
| [#91](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/91) | HU08 | El aviso Track agregado no se ve y la pantalla vuelve arriba al cerrarse la hoja | Corregido |
| [#92](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/92) | HU08 | Con la fuente al máximo, el contador de Tracks se parte letra por letra | Corregido |
| [#97](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/97) | HU12 | El aviso Integrante agregado no se veía al volver al detalle | Corregido |
| [#98](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/98) | HU12 | Una banda eliminada mostraba servidor no disponible | Corregido |
| [#99](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/99) | HU12 | Las pruebas E2E fallaban en API 21 con la pantalla pequeña | Corregido |

Todos los defectos se volvieron a probar después de su corrección en la ejecución de regresión.

## Cumplimiento de los objetivos

| Objetivo | Resultado |
|---|---|
| OBJ01 | Se verificaron los escenarios de HU04, HU05, HU08 y HU12, de forma automatizada en siete emuladores con versiones de Android de la 5.0 a la 17 y en dos Samsung físicos de Firebase Test Lab, y de forma manual en ocho entornos. |
| OBJ02 | El 100 % de los casos de detalle de artista, coleccionistas, agregar track y agregar integrante dan el resultado esperado, por encima de la meta del 95 %. |
| OBJ03 | Las 59 pruebas E2E de las historias del Sprint 1 pasaron como regresión en los emuladores, en GitHub Actions y en los dos Samsung de Firebase Test Lab, después de integrar las historias y las optimizaciones. |
| OBJ04 | Los casos de integración de las operaciones nuevas, asociar un track y asociar un músico, dan el resultado esperado, incluidos los errores de conexión, del servidor y de datos que ya no existen. |
| OBJ05 | Se perfilaron las ocho historias de las iteraciones 1 y 2 antes y después de las optimizaciones en tres teléfonos físicos de gama alta y media, y el análisis está en [Perfilamiento · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-2). Después de las optimizaciones las ocho historias cumplen los cinco criterios en el POCO F8 Pro y en el S23 Ultra, y seis de las ocho en el Redmi Note 9S, el más limitado de los tres, donde el detalle de álbum y Crear álbum quedan por encima del 10 % de cuadros lentos. |
| OBJ06 | Los defectos de la tabla anterior se registraron como issues con su descripción, pasos y evidencia. |
