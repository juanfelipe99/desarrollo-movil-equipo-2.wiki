Resultados de la ejecución de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas) en el Sprint 1.

Resultados de la [versión 1.0.0](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/releases/tag/v1.0.0) del 25 de octubre de 2026.

## 1. Pruebas E2E automatizadas con Espresso

Están en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/main/app/src/androidTest/java/com/equipo2/vinilos) del repositorio, con una carpeta por historia de usuario. Usan la API real, y algunas reemplazan el repositorio por uno en memoria para provocar estados que la API no permite, como la carga, la lista vacía o el error de conexión.

| Historia | Qué cubren | Pruebas |
|---|---|---:|
| HU01 · Consultar catálogo de álbumes | Catálogo de la API, estados de carga, vacío y error con reintento, álbum nuevo con su distintivo, giro de pantalla, doble toque, portadas que no cargan y certificados en Android 5 a 7.0 | 17 |
| HU02 · Consultar detalle de un álbum | Detalle desde el catálogo, Ver más, tracks y comentarios, volver al catálogo y error con reintento | 6 |
| HU03 · Consultar listado de artistas | Músicos y bandas de la API, filtros, contador, estados de carga, vacío y error, y navegación al detalle | 12 |
| HU07 · Crear un álbum | Selección y menú de rol, control de tema, formulario con sus validaciones, selector de fecha, vista previa de la portada, creación en la API y error al guardar | 19 |
| Total | | 54 |

## 2. Ejecución por versión de Android

Cada emulador se ejecutó solo, uno después del otro, para que las pruebas que crean y borran álbumes no se crucen. Cada registro lista las pruebas con ✅ o ❌ y el total.

| Entorno | Android | Pantalla | Resultado | Evidencia |
|---|---|---|---|---|
| Emulador Nexus 6 | 5.0 (API 21) | 1440 × 2560 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api21.txt) |
| Emulador Nexus 5 | 7.0 (API 24) | 1080 × 1920 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api24.txt) |
| Emulador Nexus 4 | 8.0 (API 26) | 768 × 1280 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api26.txt) |
| Emulador | 9 (API 28) | 1080 × 2340 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api28.txt) |
| Emulador Pixel 3a con fuente al 130 % | 11 (API 30) | 1080 × 2220 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api30.txt) |
| Emulador Galaxy A | 13 (API 33) | 720 × 1600 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api33.txt) |
| Emulador Medium Phone | 17 (API 37) | 1080 × 2400 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-api37.txt) |
| GitHub Actions, PR #89 a main | 5.0 (API 21) y 14 (API 34) | Emulador por defecto | 54 de 54 en cada uno | [Log API 21](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/40251707229/job/121348087868) · [Log API 34](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/40251707229/job/121348087450) |
| Samsung Galaxy A10 (dispositivo físico en Firebase Test Lab) | 10 (API 29) | 720 × 1520 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-samsung-a10.txt) · [Resumen](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-resumen-samsung-a10.png) |
| Samsung Galaxy S24 (dispositivo físico en Firebase Test Lab) | 14 (API 34) | 1080 × 2340 | 54 de 54 | [Registro](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/evidencias/Sprint1-E2E-samsung-s24.txt) · [Resumen](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-resumen-samsung-s24.png) |

Además, en cada pull request los workflows de GitHub Actions corren las pruebas E2E en Android 5.0 (API 21) y 14 (API 34), y las pruebas unitarias con Lint. El historial de todas sus ejecuciones está en [CI](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/workflows/ci.yml) y en [E2E](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/workflows/e2e.yml).

## 3. Pruebas unitarias

Las 89 pruebas unitarias pasan. Cubren la capa de datos (conversión de la API, repositorios contra un servidor local, traducción de errores y fechas), el formulario de Crear álbum, los ViewModel del catálogo, del detalle de álbum, de artistas, del rol y del tema, y el cliente de imágenes. Se ejecutan en cada pull request en el workflow de CI, que muestra en el log cada prueba y los totales, como en el [log del PR #89](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/40251707187/job/121344831365).

## 4. Pruebas manuales e integración con la API

En cada versión se instaló el APK y se recorrieron a mano las pantallas principales: selección de rol, catálogo, detalle de álbum con sus tracks y comentarios, las validaciones de Crear álbum, el listado de artistas, el menú de rol con el control de tema y el tema oscuro. Las pantallas se compararon con el prototipo. En un Galaxy A10 y un Galaxy S24 físicos de Firebase Test Lab corrieron las 54 pruebas E2E.

<details>
<summary>Android 5.0 (API 21) · Nexus 6 · 1440 × 2560</summary>

<img width="947" height="741" alt="Pruebas manuales en Android 5.0 (API 21) · Nexus 6 · 1440 × 2560" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api21.png" />

</details>
<details>
<summary>Android 7.0 (API 24) · Nexus 5 · 1080 × 1920</summary>

<img width="947" height="741" alt="Pruebas manuales en Android 7.0 (API 24) · Nexus 5 · 1080 × 1920" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api24.png" />

</details>
<details>
<summary>Android 8.0 (API 26) · Nexus 4 · 768 × 1280</summary>

<img width="947" height="701" alt="Pruebas manuales en Android 8.0 (API 26) · Nexus 4 · 768 × 1280" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api26.png" />

</details>
<details>
<summary>Android 9 (API 28) · 1080 × 2340</summary>

<img width="947" height="881" alt="Pruebas manuales en Android 9 (API 28) · 1080 × 2340" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api28.png" />

</details>
<details>
<summary>Android 11 (API 30) · Pixel 3a · 1080 × 2220 · fuente al 130 %</summary>

<img width="947" height="841" alt="Pruebas manuales en Android 11 (API 30) · Pixel 3a · 1080 × 2220 · fuente al 130 %" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api30.png" />

</details>
<details>
<summary>Android 13 (API 33) · Galaxy A · 720 × 1600</summary>

<img width="947" height="901" alt="Pruebas manuales en Android 13 (API 33) · Galaxy A · 720 × 1600" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api33.png" />

</details>
<details>
<summary>Android 17 (API 37) · Medium Phone · 1080 × 2400</summary>

<img width="947" height="901" alt="Pruebas manuales en Android 17 (API 37) · Medium Phone · 1080 × 2400" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api37.png" />

</details>
<details>
<summary>Android 15 (API 35) · tableta horizontal · 2560 × 1600</summary>

<img width="947" height="704" alt="Pruebas manuales en Android 15 (API 35) · tableta horizontal · 2560 × 1600" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-manuales-api35-tableta.png" />

</details>

<details>
<summary>Samsung Galaxy A10 · Android 10 (API 29) · Firebase Test Lab</summary>

Cuadros del video que grabó Test Lab mientras corrían las 54 pruebas E2E.

<img width="947" height="861" alt="Pruebas E2E en Samsung Galaxy A10 · Android 10 (API 29) · Firebase Test Lab" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-samsung-a10.png" />

Resumen de la ejecución en la consola de Test Lab.

<img width="947" alt="Resumen de Test Lab en Samsung Galaxy A10 · Android 10 (API 29) · Firebase Test Lab" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-resumen-samsung-a10.png" />

</details>

<details>
<summary>Samsung Galaxy S24 · Android 14 (API 34) · Firebase Test Lab</summary>

Cuadros del video que grabó Test Lab mientras corrían las 54 pruebas E2E.

<img width="947" height="881" alt="Pruebas E2E en Samsung Galaxy S24 · Android 14 (API 34) · Firebase Test Lab" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-pruebas-samsung-s24.png" />

Resumen de la ejecución en la consola de Test Lab.

<img width="947" alt="Resumen de Test Lab en Samsung Galaxy S24 · Android 14 (API 34) · Firebase Test Lab" src="https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-resumen-samsung-s24.png" />

</details>

## 5. Defectos registrados

| Issue | Historia | Defecto | Estado |
|---|---|---|---|
| [#78](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/78) | HU07 | La X para cerrar el aviso no se ve en Android 5.0 | Corregido |
| [#79](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/79) | HU07 | La X del aviso queda arriba cuando el texto ocupa varias líneas | Corregido |
| [#80](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/80) | HU07 | El texto del aviso se corta con la fuente al máximo | Corregido |
| [#81](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/81) | HU07 | En modo oscuro los bordes de los campos de Crear álbum casi no se ven | Corregido |
| [#86](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/86) | HU01 | Algunas portadas no cargan en Android 5 a 7.0 por el certificado HTTPS | Corregido |

Todos los defectos se volvieron a probar después de su corrección en la ejecución de regresión de la sección 2.

## 6. Cumplimiento de los objetivos

| Objetivo | Resultado |
|---|---|
| OBJ01 | Se verificaron los escenarios de las cuatro historias del Sprint 1, de forma automatizada y manual. |
| OBJ02 | El 100 % de los casos de catálogo, detalle, artistas y creación de álbum dan el resultado esperado en todas las versiones, por encima de la meta del 95 %. |
| OBJ03 | Los casos de integración con la API, incluido el manejo de errores de conexión y del servidor, dan el resultado esperado. |
| OBJ04 | Se ejecutó el 100 % de los escenarios automatizados con Espresso, y sus resultados quedan en esta página, en los registros de cada versión y en los logs de GitHub Actions. |
| OBJ05 | Los defectos de la tabla 5 se registraron como issues con su descripción, pasos y evidencia. |
