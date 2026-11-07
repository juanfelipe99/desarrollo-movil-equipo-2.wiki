Detalle de las optimizaciones aplicadas en las historias de las iteraciones 1 y 2. La forma en que se midió su efecto está en la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2) y los resultados en [Perfilamiento · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-2).

Todas las optimizaciones están en la rama [feature/optimizaciones](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/feature/optimizaciones). Cada una responde a un hallazgo del perfilamiento de la versión anterior en el POCO F8 Pro.

## Análisis con Lint

Lint de la versión debug queda sin avisos, salvo el que sugiere actualizar el plugin de Android para Gradle, que se deja para no cambiar la configuración del proyecto a mitad del sprint.

| Aviso | Dónde | Qué se hizo |
|---|---|---|
| Overdraw | Fila del listado de artistas | Su fondo es solo el efecto al tocar, transparente en reposo, así que no hay sobredibujado real. Se marcó como falso positivo con una nota en el layout |

## Micro-optimizaciones

Cachés en memoria en los repositorios, para que volver a una pantalla no repita sus peticiones.

| Qué se guarda | Historias | Antes | Después |
|---|---|---|---|
| El catálogo y los últimos 20 álbumes abiertos | HU01, HU02 | Volver a un álbum lo pedía otra vez | Sale de memoria |
| Los autores de los comentarios, que son la lista completa de coleccionistas | HU02 | Se pedían en cada álbum (25 KB) | Se piden una vez para todos los álbumes |
| El listado de artistas y los últimos 20 detalles | HU03, HU04 | Volver a un artista lo pedía otra vez | Sale de memoria |
| Los premios, y las bandas que ya trajo el listado | HU04, HU12 | Cada detalle pedía todas las bandas y todos los premios | Se reutilizan entre detalles |
| El listado de coleccionistas | HU05 | Volver a la pestaña lo pedía otra vez | Sale de memoria |

Para que lo guardado no muestre datos viejos, deslizar para recargar siempre va a la API, crear un álbum o agregar un track actualizan lo guardado, agregar un integrante a una banda borra lo guardado de los artistas, y una respuesta con error nunca se guarda. Cada caché tiene pruebas unitarias.

En el POCO F8 Pro, HU02 pasó de 4 a 2 peticiones y HU04 de 5 a 3 peticiones y de 33 a 7 KB.

Además, el catálogo y el listado de artistas ocupan toda la pantalla y se marcaron con tamaño fijo (setHasFixedSize), así un cambio en sus datos no obliga a medir de nuevo toda la pantalla.

## Corrutinas para evitar ANR

Todas las llamadas a la API y la conversión de sus respuestas corren en Dispatchers.IO, desde la función común de los repositorios, así ninguna pantalla puede hacer trabajo de red en el hilo principal aunque se olvide de cambiar de hilo. Las peticiones que una pantalla necesita a la vez, como el álbum y los autores de sus comentarios o los músicos y las bandas, se lanzan en paralelo con async. Las corrutinas de cada pantalla viven en el viewModelScope y se cancelan al cerrarla.

En el perfilamiento ningún trabajo del hilo principal pasó de 52 ms antes ni de 44 ms después, lejos de los 5 s de un ANR.

## Consumo de memoria

1. Fuga de HU12. El volcado de memoria mostraba la pantalla de agregar integrante retenida después de cerrarla. Con un servicio de accesibilidad activo, Android se queda con el texto del último campo consultado, y ese texto apuntaba al campo, el campo a sus vistas padre y la vista raíz a la pantalla. Ahora, al destruirse la vista, cada campo suelta los spans y filtros de su texto, en la pantalla de HU12 y también en las de HU07 y HU08, que tenían el mismo riesgo. Después del cambio ningún volcado muestra instancias retenidas.
2. Portadas. Se guardan en disco hasta 50 MB, así volver a verlas no las descarga otra vez, y en memoria hasta el 25 % de la memoria de la app, o el 15 % en teléfonos con poca RAM, donde además se usan con la mitad de colores por píxel.
3. Si Android pide memoria a la app, se sueltan los datos guardados de la API. Coil suelta solo sus imágenes. Al pasar a segundo plano no se sueltan, para no repetir peticiones al volver.

## Lo que se revisó y se dejó igual

- Se probó bajar la caché de portadas en memoria al 15 % y se revirtió. La memoria del catálogo no bajó, porque la mayor parte es memoria gráfica del sistema y no de la caché.
- Los MB de imágenes descargadas dependen del tamaño de las imágenes en el servidor. La app ya las muestra al tamaño de cada celda y las guarda en disco.
- HU12 sigue pidiendo los músicos y las bandas al abrir la pantalla de agregar integrante, porque necesita saber al momento a qué banda pertenece cada músico.
- El cuadro de 52 ms de HU08 sale al abrir la hoja de agregar track por primera vez, cuando la GPU compila los shaders de sus formas. Android los guarda, así que solo pasa la primera vez después de instalar.
- El arranque en frío ya tardaba 111 ms, muy lejos de los 5 s del criterio, así que no se tocó.
