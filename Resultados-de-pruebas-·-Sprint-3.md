Resultados de la ejecución de las pruebas del Sprint 3, definidas en la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3). Las pruebas se ejecutaron sobre la rama del [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135), que integra en develop las correcciones de la revisión, del reconocimiento y de accesibilidad y las optimizaciones de desempeño.

## Pruebas E2E automatizadas con Espresso

Están en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/develop/app/src/androidTest/java/com/equipo2/vinilos), con una carpeta por historia. Usan la API real y crean sus propios datos con un nombre único por ejecución, así solo revisan y borran lo que crean. Algunas reemplazan los repositorios por unos en memoria para provocar estados que la API no permite, como la carga, la lista vacía o el error de conexión.

| Historia | Qué cubren | Pruebas |
|---|---|---:|
| HU06 · Detalle de coleccionista | Iniciales, nombre y cantidad de álbumes, teléfono y correo, favoritos, colección con precio, portada y estado, comentarios con su calificación, paso al álbum comentado, mensajes sin favoritos, álbumes o comentarios, carga, error con reintento, giro de pantalla y regreso con la flecha y con la barra inferior | 14 |
| HU13 · Crear premios | Crear premio nuevo desde Agregar premio, errores de los campos vacíos o con solo espacios, progreso sin envíos duplicados, premio creado primero, elegido y marcado como nuevo y guardado en la API, entrega al artista, error al crear conservando lo escrito, Cancelar, la X y Atrás | 13 |
| HU14 · Agregar un premio a un artista | Botón solo para el coleccionista, premios con su organización y sus fechas ya recibidas, errores sin premio ni fecha, selector de fecha, premio agregado primero y marcado como nuevo con su aviso y en la API, a un músico y a una banda, Cancelar y Atrás, giro de pantalla, descripción que sigue expandida, carga, vacío, errores al cargar y al guardar, y artista o premio que ya no existe | 23 |
| HU15 · Agregar un álbum a un artista | Botón solo para el coleccionista, álbumes con portada, año, género e intérpretes, los que ya tiene al final deshabilitados, buscador con su conteo y sin coincidencias, aviso y confirmación de reemplazo en una banda, Elige un álbum, progreso sin envíos duplicados, álbum agregado primero con su aviso y en la API, vacío, errores con reintento y Cancelar | 28 |
| HU01 a HU05, HU07, HU08 y HU12 (regresión de los sprints 1 y 2) | Las pruebas de las historias anteriores, descritas en los resultados del [Sprint 1](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-1) y del [Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-2), con las que se agregaron en este sprint para HU13 y para lo que encontró Monkey | 113 |
| Total | | 191 |

Además hay dos clases de auditoría de accesibilidad, con 22 pruebas, que solo corren con un argumento, así no cambian la suite.

## Ejecución por versión de Android

La regresión completa se corrió en los siete emuladores con la rama en 3f99e4c, con todas las correcciones de las pruebas, y en los dos Samsung físicos con 8ceeec2, que agrega el anuncio de los mensajes de error. Los cambios que llegaron después se probaron como se explica debajo de la tabla.

| Entorno | Android | Pantalla | Versión | Resultado | Evidencia |
|---|---|---|---|---|---|
| Emulador Nexus 6 | 5.0 (API 21) | 1440 × 2560 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api21.txt) · [Repetición](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api21-repeticion.txt) |
| Emulador Nexus 5 | 7.0 (API 24) | 1080 × 1920 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api24.txt) · [Repetición](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api24-repeticion.txt) |
| Emulador Nexus 4 | 8.0 (API 26) | 768 × 1280 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api26.txt) |
| Emulador | 9 (API 28) | 1080 × 2340 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api28.txt) · [Repetición](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api28-repeticion.txt) |
| Emulador Pixel 3a con fuente al 130 % | 11 (API 30) | 1080 × 2220 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api30.txt) |
| Emulador Galaxy A | 13 (API 33) | 720 × 1600 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api33.txt) |
| Emulador Medium Phone | 17 (API 37) | 1080 × 2400 | 3f99e4c | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-api37.txt) |
| Samsung Galaxy A10 (dispositivo físico en Firebase Test Lab) | 10 (API 29) | 720 × 1520 | 8ceeec2 | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-samsung-a10.txt) |
| Samsung Galaxy S24 (dispositivo físico en Firebase Test Lab) | 14 (API 34) | 1080 × 2340 | 8ceeec2 | 191 de 191 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint3-E2E-samsung-s24.txt) |

En los emuladores de Android 5.0, 7.0 y 9 algunas pruebas de las últimas clases, HU13, HU14 y HU15, fallaron después de más de una hora de ejecución porque la ventana de la app se quedó sin foco o porque el sistema del emulador se trabó. Se repitieron esas clases en un emulador recién iniciado y pasaron todas. En las corridas anteriores pasó lo mismo, siempre en el emulador y nunca por la app, como mostraron los registros del sistema.

La última corrección, el anuncio del mensaje de error con TalkBack, se probó con la suite completa en Android 5.0 y en Android 17, y pasaron 191 de 191 en los dos. Con esa misma versión corrió la suite completa en los dos Samsung físicos de Firebase Test Lab, sin ninguna falla. Las 22 pruebas omitidas en cada uno son las de las dos clases de auditoría de accesibilidad. Por último, las optimizaciones de imágenes y peticiones del final de la rama, hasta bd14f39, se probaron otra vez con la suite completa en Android 5.0 y en Android 17, y pasaron 191 de 191 en los dos, en Android 5.0 después de repetir las clases que fallaron por el foco del emulador.

En cada pull request los workflows de GitHub Actions corren las pruebas E2E en Android 5.0 (API 21) y 14 (API 34), y las pruebas unitarias con Lint.

## Regresión de las historias de los sprints 1 y 2

Las pruebas E2E de HU01, HU02, HU03, HU04, HU05, HU07, HU08 y HU12 se ejecutaron junto con las nuevas en los siete emuladores y en los dos Samsung de Firebase Test Lab después de integrar las historias y las correcciones, y otra vez en Android 5.0 y 17 con las últimas optimizaciones. Todas pasaron.

## Pruebas unitarias

Las 384 pruebas unitarias pasan. Cubren la capa de datos, los repositorios contra un servidor local, las cachés en memoria, incluidas las nuevas del catálogo de álbumes y de premios, los formularios y los ViewModel de todas las pantallas.

## Pruebas manuales e integración con la API

En cada versión se instaló el APK de la versión final, [bd14f39](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/commit/bd14f39), y se recorrieron las pantallas nuevas del sprint, primero como visitante y luego como coleccionista. Se revisaron el detalle de un coleccionista con sus artistas favoritos, su colección con precio y estado y sus comentarios, el paso al álbum comentado, las validaciones de Agregar premio y de Crear premio, el premio creado que vuelve primero, elegido y marcado como nuevo, el listado y el buscador de Agregar álbum, la confirmación al reemplazar los intérpretes de un álbum en una banda, y el detalle del coleccionista en tema oscuro. La tableta se probó en horizontal y el emulador de Android 11 con la letra al 130 %. El premio creado se borró de la API al terminar, y no se entregó ningún premio ni se agregó ningún álbum. En los Samsung Galaxy A10 y Galaxy S24 físicos de Firebase Test Lab corrieron las 191 pruebas E2E, y los cuadros de sus videos muestran las pantallas nuevas en dispositivos reales, incluidos el premio y el álbum agregados.

<details>
<summary>Android 5.0 (API 21) · Nexus 6 · 1440 × 2560</summary>

![Pruebas manuales en Android 5.0 (API 21) · Nexus 6 · 1440 × 2560](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api21.png)

</details>

<details>
<summary>Android 7.0 (API 24) · Nexus 5 · 1080 × 1920</summary>

![Pruebas manuales en Android 7.0 (API 24) · Nexus 5 · 1080 × 1920](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api24.png)

</details>

<details>
<summary>Android 8.0 (API 26) · Nexus 4 · 768 × 1280</summary>

![Pruebas manuales en Android 8.0 (API 26) · Nexus 4 · 768 × 1280](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api26.png)

</details>

<details>
<summary>Android 9 (API 28) · 1080 × 2340</summary>

![Pruebas manuales en Android 9 (API 28) · 1080 × 2340](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api28.png)

</details>

<details>
<summary>Android 11 (API 30) · Pixel 3a · 1080 × 2220 · fuente al 130 %</summary>

![Pruebas manuales en Android 11 (API 30) · Pixel 3a · 1080 × 2220 · fuente al 130 %](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api30.png)

</details>

<details>
<summary>Android 13 (API 33) · Galaxy A · 720 × 1600</summary>

![Pruebas manuales en Android 13 (API 33) · Galaxy A · 720 × 1600](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api33.png)

</details>

<details>
<summary>Android 17 (API 37) · Medium Phone · 1080 × 2400</summary>

![Pruebas manuales en Android 17 (API 37) · Medium Phone · 1080 × 2400](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api37.png)

</details>

<details>
<summary>Android 15 (API 35) · tableta horizontal · 2560 × 1600</summary>

![Pruebas manuales en Android 15 (API 35) · tableta horizontal · 2560 × 1600](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-manuales-api35-tableta.png)

</details>

<details>
<summary>Android 10 (API 29) · Samsung Galaxy A10 · 720 × 1520 · Firebase Test Lab</summary>

![Pruebas E2E en Samsung Galaxy A10 · Android 10 (API 29) · Firebase Test Lab](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-samsung-a10.png)

</details>

<details>
<summary>Android 14 (API 34) · Samsung Galaxy S24 · 1080 × 2340 · Firebase Test Lab</summary>

![Pruebas E2E en Samsung Galaxy S24 · Android 14 (API 34) · Firebase Test Lab](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-pruebas-samsung-s24.png)

</details>

## Revisión antes de las pruebas de reconocimiento

Antes de lanzar Monkey y Robo se revisó el código de las historias del sprint y se compararon las pantallas con el prototipo, midiendo colores, tamaños y espacios sobre capturas. Se corrigieron la portada de la colección del coleccionista, la línea entre álbumes y el espacio de los títulos de HU06, el espacio y el tamaño del conteo, la lista y «Sin resultados» de HU15 y HU12, y el texto del coleccionista en la selección de rol. HU13 no tenía pruebas E2E contra la API real y se agregaron.

## Pruebas de reconocimiento

### Aleatorias con Monkey

La app release, con R8, se recorrió con Monkey en los siete emuladores, con las semillas 2026 y 3001, 5000 eventos cada una y 150 ms entre eventos. La app se fijó en pantalla para que Monkey no saliera de ella.

La primera ronda encontró dos errores, que se corrigieron antes de seguir.

- En Android 8 la app se cerraba al salir de un formulario con el teclado abierto. La limpieza de memoria que suelta el texto de los campos chocaba con el teclado, que quitaba sus marcas del mismo texto al mismo tiempo.
- En Android 5 la versión release se congelaba al abrir. Una optimización nueva de R8 en las corrutinas de Kotlin las deja girando sin fin en esa versión de Android. Se agregó una regla de R8 que la evita.

En la segunda ronda, con las correcciones, los 70 000 eventos pasaron sin cierres ni ANR de la app. Monkey llegó a guardar premios, integrantes y álbumes de artistas, y todo lo que creó en la API se deshizo al terminar.

### Exploración sistemática con Robo

Robo de Firebase Test Lab recorrió la app 5 minutos por rol en un Samsung Galaxy S24 (Android 14), un Google Pixel 11 (Android 17) y una Lenovo Tab M11 (Android 15), en español y en vertical. Entró con el rol de cada día gracias a sus directivas y no lo cambió.

| Dispositivo | Coleccionista | Visitante |
|---|---|---|
| Galaxy S24 | Passed, 110 acciones, 47 pantallas | Passed, 108 acciones, 42 pantallas |
| Pixel 11 | Passed, 127 acciones, 49 pantallas | Passed, 130 acciones, 57 pantallas |
| Lenovo Tab M11 | Passed, 76 acciones, 33 pantallas | Passed, 76 acciones, 28 pantallas |

No hubo cierres ni ANR, y la API quedó igual. La pestaña de accesibilidad de Robo encontró el enlace del álbum comentado de 19 dp de ancho, que se corrigió.

## Accesibilidad

La revisión con la auditoría automática de Accessibility Test Framework, que hace las mismas revisiones de Accessibility Scanner, con Accessibility Scanner en el teléfono, TalkBack, la letra al 200 %, el registro de anuncios y la pestaña de accesibilidad de Robo encontró 15 errores, todos corregidos dentro del sprint. El detalle por herramienta y por pantalla está en [Análisis de accesibilidad · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Análisis-de-accesibilidad-·-Sprint-3), y las prácticas que quedaron en el código en [Buenas prácticas · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Buenas-prácticas-·-Sprint-3).

## Desempeño

Las 12 historias se perfilaron antes y después de las optimizaciones en el POCO F8 Pro, el Samsung Galaxy S23 Ultra y el Redmi Note 9S. En el POCO F8 Pro cumplen los cinco criterios después de las optimizaciones, con arranque en frío de 98,5 ms, ningún trabajo del hilo principal de más de 50 ms, ninguna fuga y menos del 2 % de cuadros lentos. En el S23 Ultra y el Redmi Note 9S el arranque en frío es de 169 y 394 ms, el trabajo más largo del hilo principal de 69 y 145 ms y los cuadros lentos no pasan de 7,5 y 8,1 %, y tampoco hay fugas. Agregar álbum, Agregar premio y el detalle de coleccionista dejaron de repetir peticiones, y las imágenes de Wikimedia se piden del tamaño en que se muestran, así el listado de artistas descarga 1,0 MB en lugar de 8,1 MB en el POCO F8 Pro y 1,0 y 1,1 MB en lugar de 8,9 MB en los otros dos.

El perfilamiento del S23 Ultra y del Redmi Note 9S dejó tres hallazgos. En el S23 Ultra, mientras la imagen espera para reintentar después de un 429 de Wikimedia, no se descarga ninguna otra imagen de ese servidor, y en el recorrido quedaron fotos y portadas sin cargar. En los dos teléfonos, después de agregar un álbum desde el detalle del artista la app sigue usando CPU en segundo plano, antes y después de las optimizaciones. Y en el Redmi Note 9S, Crear álbum, Agregar premio y Agregar álbum pasan del 10 % de cuadros lentos antes de las optimizaciones, y en los periodos en que el teléfono va más lento también después. El reporte está en [Perfilamiento · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-3) y las optimizaciones en [Micro-optimizaciones · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-3).

## Defectos registrados

Los issues de cada grupo están dentro de un issue padre, así el tablero del proyecto muestra un solo elemento por grupo.

| Issue | Historia | Defecto | Estado |
|---|---|---|---|
| [#129](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/129) | Revisión | Grupo de los errores de la revisión y la comparación con el prototipo | Corregidos |
| [#123](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/123) | HU06 | La colección muestra siempre el disco y no la portada del álbum | Corregido |
| [#124](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/124) | HU06 | La colección no tiene la línea entre álbumes ni el espacio del prototipo en los títulos | Corregido |
| [#125](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/125) | HU15 y HU12 | El conteo, la lista y «Sin resultados» no tienen el espacio ni el tamaño del prototipo | Corregido |
| [#126](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/126) | HU07 | La selección de rol dice que el coleccionista solo crea álbumes y les agrega tracks | Corregido |
| [#128](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/128) | Monkey | Grupo de los errores encontrados con Monkey | Corregidos |
| [#121](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/121) | Formularios | La app se cierra al salir de un formulario con el teclado abierto en Android 8 | Corregido |
| [#122](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/122) | General | La versión release se congela al abrir en Android 5 | Corregido |
| [#127](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/127) | Accesibilidad | Grupo de los 15 errores de accesibilidad, detallados en el análisis de accesibilidad | Corregidos |
| [#136](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/136) | Perfilamiento | Grupo de los errores encontrados en el perfilamiento | Corregido |
| [#137](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/137) | HU14 y HU15 | Agregar premio y Agregar álbum vuelven a pedir datos que la app ya tiene | Corregido |
| [#108](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/108) | HU14 | La descripción expandida del artista se colapsa al volver de agregar un premio, encontrado durante el desarrollo de la historia | Corregido |

Todos los defectos corregidos se volvieron a probar en la ejecución de regresión, y los del perfilamiento con la medición después.

## Cumplimiento de los objetivos

| Objetivo | Resultado |
|---|---|
| OBJ01 | Se verificaron los escenarios de HU06, HU13, HU14 y HU15 con 78 pruebas E2E en siete emuladores con versiones de Android de la 5.0 a la 17 y en dos Samsung físicos, de forma manual en ocho entornos, con Robo en tres dispositivos físicos y con los recorridos de perfilamiento y de TalkBack en el POCO F8 Pro. |
| OBJ02 | El 100 % de los casos de detalle de coleccionista, crear premios, agregar un premio y agregar un álbum a un artista dan el resultado esperado, por encima de la meta del 95 %. |
| OBJ03 | Las 113 pruebas E2E de las historias de los sprints 1 y 2 pasaron como regresión en los siete emuladores y en los dos Samsung de Firebase Test Lab después de integrar las historias y las correcciones, y en Android 5.0 y 17 con las últimas optimizaciones. |
| OBJ04 | Los casos de integración de las operaciones nuevas, crear un premio, asociar un premio y asociar un álbum a un artista, dan el resultado esperado, incluidos los errores de conexión, del servidor, de fecha rechazada y de datos que ya no existen. |
| OBJ05 | Monkey recorrió 70 000 eventos y Robo seis ejecuciones en tres dispositivos físicos. Los dos errores que encontró Monkey se corrigieron y el sprint termina sin cierres ni ANR. |
| OBJ06 | Se revisaron las pantallas de las 12 historias en los dos roles con la auditoría automática de Accessibility Test Framework, Accessibility Scanner, TalkBack, la letra al 200 %, el registro de anuncios y Lint, y se corrigieron los 15 errores encontrados. |
| OBJ07 | Se perfilaron las 12 historias antes y después de las optimizaciones en el POCO F8 Pro, el S23 Ultra y el Redmi Note 9S. Después de las optimizaciones cumplen los criterios en los tres teléfonos, sin fugas en ninguno de los 72 volcados de memoria, aunque en el Redmi Note 9S la fluidez de Crear álbum y Agregar premio depende del estado del teléfono. |
| OBJ08 | Los defectos de la revisión, del reconocimiento, de accesibilidad y del perfilamiento se registraron como issues con su descripción, pasos y evidencia. |
