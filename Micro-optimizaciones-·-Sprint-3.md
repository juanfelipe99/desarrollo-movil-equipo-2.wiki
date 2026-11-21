Optimizaciones y buenas prácticas de desempeño aplicadas en el Sprint 3. Cada una responde a lo que mostró el perfilamiento de la versión con las 12 historias. La forma en que se midió está en la sección 2.8 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3) y los resultados antes y después en [Perfilamiento · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-3). Llegan a develop con el [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135).

Las optimizaciones del Sprint 2, como las cachés en memoria de los repositorios, las corrutinas en Dispatchers.IO y la liberación de memoria cuando Android la pide, siguen vigentes y se describen en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2).

## Análisis con Lint

Lint de la versión debug queda sin avisos, salvo el que sugiere actualizar el plugin de Android para Gradle, que se deja como en el Sprint 2.

## Micro-optimizaciones

| Qué se cambió | Historias | Antes | Después |
|---|---|---|---|
| Agregar álbum usa el catálogo que la app ya tiene en memoria desde que se abrió el catálogo de álbumes | HU15 | Cada vez que se abría pedía otra vez los 65 álbumes, 3 peticiones y 69 KB en el recorrido | 2 peticiones y 3,4 KB. Solo pide el artista, para marcar los álbumes que ya tiene |
| El detalle del artista y Agregar premio comparten un solo catálogo de premios en memoria | HU04 y HU14 | Al abrir Agregar premio desde el detalle se pedían otra vez todos los premios, 5 peticiones en el recorrido | 4 peticiones |
| El listado de coleccionistas se marcó con tamaño fijo, como el catálogo y los artistas | HU05 | Un cambio en sus datos obligaba a medir otra vez la pantalla | La lista se acomoda sin medir la pantalla |

Para que lo guardado no muestre datos viejos, el catálogo de álbumes se olvida al recargarlo, al crear un álbum y al agregar un álbum a un artista, y el de premios al entregar o crear un premio y al recargar los artistas, porque cada premio trae sus entregas. Cada caso tiene su prueba unitaria.

Tamaño fijo también se probó en Agregar integrante y Agregar álbum y se quitó. En esas pantallas el pie con los botones aparece y cambia el alto de la lista, y con tamaño fijo la última fila quedaba debajo del pie. Lo encontraron las pruebas E2E en Android 5.0.

## Corrutinas y ANR

La versión debug activa StrictMode, que escribe en el registro cualquier lectura o escritura de disco y cualquier petición de red en el hilo principal, que son las causas típicas de un ANR, y también los recursos sin cerrar y las actividades que quedan en memoria. Solo avisa, no cierra la app, y no está en la versión que se entrega.

En la regresión de los siete emuladores StrictMode no encontró ningún acceso a disco ni a red desde el hilo principal de la app. Los avisos que aparecieron en Android 11 eran de la app de Google del emulador y de un recurso del sistema, sin ningún método de Vinilos. En el perfilamiento ninguna tarea del hilo principal pasó de 50 ms en las 12 historias, muy lejos de los 5 s con los que Android muestra un ANR.

## Consumo de memoria

- Los fragments usan el binding como variable local, así no retienen las vistas después de destruirlas.
- Los 24 volcados de memoria del perfilamiento, uno por historia antes y después de las optimizaciones, no tienen ninguna actividad ni fragment retenido.
- Lo único que StrictMode marcó de la app fue que había más de una MainActivity en memoria mientras las pruebas E2E abrían y cerraban la app muchas veces seguidas. Con los volcados del uso real se confirmó que no es una fuga.
- Los datos guardados de la API, ahora también el catálogo de premios, se sueltan cuando Android pide memoria.

## Lo que se revisó y se dejó igual

- El tema guardado se lee antes de la primera pantalla para no mostrar un instante el tema equivocado. Es la única lectura en el hilo principal, de un archivo de pocos bytes, y el arranque en frío sigue en 106 ms.
- Los MB de imágenes dependen del tamaño de las imágenes en el servidor, por ejemplo una portada de Agregar álbum pesa 2,1 MB. La app ya las muestra al tamaño de cada vista y las guarda en disco.
- Agregar integrante sigue pidiendo los músicos y las bandas al abrir, porque necesita saber al momento a qué banda pertenece cada músico.
- Las listas de los detalles van dentro de la pantalla que se desplaza y muestran todos sus elementos a la vez. Son pocos, como los tracks o los premios de un artista, y su tiempo de dibujo está dentro del criterio.
