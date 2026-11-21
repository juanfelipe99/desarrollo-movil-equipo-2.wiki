Optimizaciones y buenas prácticas de desempeño aplicadas en el Sprint 3. Cada una responde a lo que mostró el perfilamiento de la versión con las 12 historias. La forma en que se midió está en la sección 2.8 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3) y los resultados antes y después en [Perfilamiento · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-3). Llegan a develop con el [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135).

Las optimizaciones del Sprint 2, como las cachés en memoria de los repositorios, las corrutinas en Dispatchers.IO y la liberación de memoria cuando Android la pide, siguen vigentes y se describen en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2).

## Análisis con Lint

Lint de la versión debug queda sin avisos, salvo el que sugiere actualizar el plugin de Android para Gradle, que se deja como en el Sprint 2.

## Micro-optimizaciones

| Qué se cambió | Historias | Antes | Después |
|---|---|---|---|
| Las imágenes de Wikimedia se piden del ancho en que se muestran. Un interceptor de Coil, que conoce el tamaño de cada vista, pide la miniatura permitida más cercana (120, 250, 330, 500 o 960 px) y vuelve a la imagen de la API si la miniatura no existe | HU01, HU02, HU03, HU04, HU12, HU15 | La API guarda fotos de artistas de 960 px para avatares de 56 dp y fotos de Commons de varios MB. Artistas descargaba 8,1 MB y el catálogo 7,1 MB | Artistas 1,0 MB y 12 MB menos de memoria al final, el catálogo 4,5 MB |
| Ante un 429 de Wikimedia, la imagen espera los segundos que pide el servidor y se intenta una vez más, en el hilo de la descarga | HU01 | Al desplazar rápido el catálogo Wikimedia rechazaba la ráfaga de peticiones y 13 portadas quedaban sin imagen | El reintento recuperó las 5 respuestas 429 del después. The Dark Side of the Moon sigue sin portada, issue [#138](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/138) |
| Agregar álbum usa el catálogo que la app ya tiene en memoria desde que se abrió el catálogo, y los álbumes del artista que trae su detalle | HU15 | Cada vez que se abría pedía otra vez los 65 álbumes y el artista, 3 peticiones y 69 KB en el recorrido | 1 petición y 1,1 KB, la del álbum agregado |
| El detalle del artista y Agregar premio comparten un solo catálogo de premios en memoria, y Agregar premio toma del detalle las entregas que ya recibió el artista | HU04 y HU14 | Al abrir Agregar premio se pedían otra vez todos los premios y el artista, 5 peticiones y 14 KB en el recorrido | 3 peticiones y 7,4 KB |
| El detalle de coleccionista saca el álbum de cada comentario del catálogo en memoria | HU06 | Pedía la lista completa de álbumes para nombrar los álbumes comentados, 3 peticiones y 66 KB | 2 peticiones y 1,6 KB |
| El listado de coleccionistas se marcó con tamaño fijo, como el catálogo y los artistas | HU05 | Un cambio en sus datos obligaba a medir otra vez la pantalla | La lista se acomoda sin medir la pantalla |

Para que lo guardado no muestre datos viejos, el catálogo de álbumes se olvida al recargarlo, al crear un álbum y al agregar un álbum a un artista, el de premios al entregar o crear un premio y al recargar los artistas, porque cada premio trae sus entregas, y el detalle del artista al agregarle un premio, un álbum o un integrante. Cada caso tiene su prueba unitaria, y la elección del tamaño de las miniaturas también.

Con las miniaturas hubo que probar dos veces. La primera regla pedía el siguiente ancho permitido, 960 px para una celda de 540, y el catálogo terminó descargando más que antes, 9,2 MB. Ahora se elige el ancho más cercano, una miniatura nunca se agranda (podría superar al original, y Wikimedia la rechaza), y las portadas originales de la Wikipedia en inglés y los PNG no se cambian, porque ya son pequeñas y su miniatura pesa más.

Tamaño fijo también se probó en Agregar integrante y Agregar álbum y se quitó. En esas pantallas el pie con los botones aparece y cambia el alto de la lista, y con tamaño fijo la última fila quedaba debajo del pie. Lo encontraron las pruebas E2E en Android 5.0.

## Corrutinas y ANR

La versión debug activa StrictMode, que escribe en el registro cualquier lectura o escritura de disco y cualquier petición de red en el hilo principal, que son las causas típicas de un ANR, y también los recursos sin cerrar y las actividades que quedan en memoria. Solo avisa, no cierra la app, y no está en la versión que se entrega.

En la regresión de los siete emuladores StrictMode no encontró ningún acceso a disco ni a red desde el hilo principal de la app. Los avisos que aparecieron en Android 11 eran de la app de Google del emulador y de un recurso del sistema, sin ningún método de Vinilos. En el perfilamiento ninguna tarea del hilo principal pasó de 50 ms en las 12 historias, muy lejos de los 5 s con los que Android muestra un ANR.

## Consumo de memoria

- Los fragments usan el binding como variable local, así no retienen las vistas después de destruirlas.
- Los 24 volcados de memoria del perfilamiento, uno por historia antes y después de las optimizaciones, no tienen ninguna actividad ni fragment retenido.
- Lo único que StrictMode marcó de la app fue que había más de una MainActivity en memoria mientras las pruebas E2E abrían y cerraban la app muchas veces seguidas. Con los volcados del uso real se confirmó que no es una fuga.
- Los datos guardados de la API, ahora también el catálogo de premios, se sueltan cuando Android pide memoria.
- Con las miniaturas, la memoria al final del listado de artistas baja de 121 a 109 MB, porque se decodifican imágenes mucho más pequeñas.

## Lo que se revisó y se dejó igual

- El tema guardado se lee antes de la primera pantalla para no mostrar un instante el tema equivocado. Es la única lectura en el hilo principal, de un archivo de pocos bytes, y el arranque en frío queda en 98,5 ms.
- Las portadas originales de la Wikipedia en inglés se siguen descargando como vienen. Ya miden unos 300 px y su miniatura de Wikimedia pesa más que el original.
- Agregar integrante sigue pidiendo los músicos y las bandas al abrir, porque necesita saber al momento a qué banda pertenece cada músico.
- Las listas de los detalles van dentro de la pantalla que se desplaza y muestran todos sus elementos a la vez. Son pocos, como los tracks o los premios de un artista, y su tiempo de dibujo está dentro del criterio.
