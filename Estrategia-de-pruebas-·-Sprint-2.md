Esta estrategia cubre lo que se prueba en el Sprint 2. La matriz de emuladores, la configuración de Espresso y la integración continua se definieron en la [estrategia de pruebas del Sprint 1](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1) y siguen vigentes.

## 1. Aplicación bajo pruebas

### 1.1. Nombre de la aplicación

Vinilos móvil

### 1.2. Versión

2.0

### 1.3. Descripción

Vinilos móvil es una aplicación para dispositivos Android que permite consultar información sobre álbumes musicales y artistas, así como explorar las colecciones de los usuarios registrados. La aplicación contempla dos roles, usuario visitante, orientado a la consulta del catálogo musical, y coleccionista, que además puede crear álbumes, asociarles tracks, agregar músicos a una banda, crear premios y asociar premios y álbumes a los artistas.

La versión 2.0 agrega el detalle de un artista, el listado de coleccionistas, la asociación de tracks a un álbum y la asociación de músicos a una banda. También incluye las optimizaciones de desempeño de las historias de las iteraciones 1 y 2.

### 1.4. Funcionalidades core

A continuación, se presenta el resumen de las funcionalidades principales de la aplicación Vinilos móvil. La columna Sprint indica cuándo se implementa cada una. En este sprint se prueban las del Sprint 2 y las del Sprint 1 se vuelven a probar como regresión.

| Funcionalidad | Sprint | Prioridad | Impacto |
|---|---|---|---|
| HU01 · Consultar catálogo de álbumes | 1 | Alta | Permite explorar los álbumes musicales disponibles en la aplicación. |
| HU02 · Consultar información detallada de un álbum | 1 | Alta | Permite consultar la información específica de un álbum seleccionado. |
| HU03 · Consultar el listado de artistas | 1 | Alta | Permite explorar los artistas registrados en la aplicación. |
| HU07 · Crear un álbum | 1 | Alta | Permite al coleccionista registrar nuevos álbumes en el catálogo. |
| HU04 · Consultar la información detallada de un artista | 2 | Media | Permite ampliar la información sobre un artista seleccionado. |
| HU05 · Consultar listado de coleccionistas | 2 | Media | Permite consultar los coleccionistas registrados en la aplicación. |
| HU08 · Asociar tracks con un álbum | 2 | Media | Permite agregar canciones a un álbum para actualizar su información. |
| HU12 · Agregar músicos a una banda | 2 | Media | Permite agregar músicos a una banda y actualizar su información. |
| HU06 · Consultar la información detallada de un coleccionista | 3 | Media | Permite conocer los gustos musicales y la información de un coleccionista. |
| HU13 · Crear premios | 3 | Media | Permite registrar premios nuevos para luego asociarlos a los artistas. |
| HU14 · Agregar un premio a un artista | 3 | Media | Permite registrar los premios que ha recibido un artista. |
| HU15 · Agregar un álbum a un artista | 3 | Media | Permite asociar un álbum a un artista para completar su información. |

### 1.5. Diagrama de arquitectura

La aplicación mantiene el patrón MVVM (Model-View-ViewModel) con Repository y Service Adapter del Sprint 1, con las mismas capas y responsabilidades. La última columna dice qué cambia en cada capa con este sprint.

| Capa | Responsabilidad | Qué cambia en el Sprint 2 |
|---|---|---|
| View | Presenta las pantallas y captura las acciones del usuario. | Pantallas nuevas del detalle de artista, el listado de coleccionistas, la hoja para agregar un track y la selección de un músico. |
| ViewModel | Coordina las acciones de la interfaz y administra el estado que se presenta, como carga, resultados y errores. | Un ViewModel por cada pantalla nueva. Al recargar, piden al repositorio que olvide lo que tenía guardado. |
| Model | Representa los datos que utiliza la aplicación, como álbumes, artistas y coleccionistas. | Se agregan los tracks, los integrantes de una banda, los premios de un artista y los datos de los coleccionistas. |
| Repository | Centraliza el acceso a los datos y desacopla el ViewModel de la fuente de información. | Se agrega el repositorio de coleccionistas. Los repositorios guardan en memoria lo que ya se consultó y hacen el trabajo de red y de conversión de datos fuera del hilo principal con corrutinas. |
| Service Adapter | Encapsula las solicitudes HTTP al backend REST y convierte las respuestas en modelos de la app. | Llamadas nuevas para consultar coleccionistas, crear un track y asociar un músico a una banda. Las portadas tienen caché en memoria y en disco según la memoria del teléfono. |
| Backend y base de datos | Procesan las solicitudes, aplican las reglas de negocio y almacenan la información. | Sin cambios. |

![Diagrama de arquitectura](https://github.com/user-attachments/assets/d399f66a-953c-497a-af05-0cabfe5ef417)

El diagrama general sigue siendo válido. Los cambios de la capa de datos son los que más afectan las pruebas, porque también tocan las historias del Sprint 1, y por eso esas historias se vuelven a probar. El detalle de las clases, paquetes y componentes de esta iteración está en [Diseño arquitectónico · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Diseño-arquitectónico-·-Sprint-2).

### 1.6. Diagrama de contexto

El diagrama de contexto se mantiene igual. La aplicación se ve como un solo sistema (aplicación móvil y backend juntos) que interactúa con dos tipos de usuarios, Visitantes y Coleccionistas. Los coleccionistas reciben la misma información que los visitantes y además pueden realizar agregaciones entre álbumes, artistas y premios.

En este sprint se prueban por primera vez dos de esas agregaciones, asociar un track a un álbum y asociar un músico a una banda.

![Diagrama de contexto](https://github.com/user-attachments/assets/93ff762f-b45a-45e5-a3e5-c69f7faf2df1)

### 1.7. Modelo de datos

El modelo de datos se mantiene igual, porque la API REST no cambia. Gira en torno a los artistas (performer), que pueden ser solistas (Musician) o bandas (Band). Un músico puede pertenecer a una banda a través de bandId. Los artistas y los álbumes tienen una relación de muchos a muchos, cada álbum tiene sus canciones (track) y los artistas reciben premios (prize y performer_prize). Los coleccionistas (collector) tienen álbumes en su colección, comentarios y artistas favoritos.

Lo nuevo en este sprint son las partes del modelo que tocan las pruebas.

| Historia | Partes del modelo que se prueban |
|---|---|
| HU04 | performer con sus álbumes, sus premios (performer_prize) y, según el tipo, su banda o sus integrantes |
| HU05 | collector y la cantidad de álbumes de su colección (collector_album) |
| HU08 | track, que se crea asociado a un álbum |
| HU12 | bandId de un músico, que cambia al asociarlo a una banda y puede sacarlo de la anterior |

![Modelo de datos](https://github.com/user-attachments/assets/97321d49-e95a-4742-93e0-d744e8f136b9)

### 1.8. Modelo de GUI

El mapa de navegación se mantiene igual, porque desde el inicio incluye las pantallas de todas las historias. En este sprint se implementan y se prueban estas rutas

- Del listado de artistas al detalle de un artista, y entre un músico y su banda (HU04).
- La sección Coleccionistas de la barra inferior (HU05). La ruta del listado a su detalle llega con HU06 en el Sprint 3.
- La hoja Agregar track sobre el detalle de álbum (HU08).
- Agregar integrante desde el detalle de una banda (HU12).

![Mapa de navegación](https://github.com/user-attachments/assets/e74061e9-5ba8-4332-8fa5-6760b6c5c0e5)

Las pantallas de cada historia están en los [mockups](https://vinilos-pantallas-orden-por-sprints.vercel.app?_vercel_share=mxNVzCzhtOZE1aNi0NUqRrZuiafjjVa1) y se pueden recorrer en el [prototipo navegable](https://vinilos-prototipo-navegable-versi-n.vercel.app?_vercel_share=1tji0A4sWH3YxNMTlM9zElhFWY79P4nO).

## 2. Contexto de la estrategia de pruebas

En el Sprint 2 la estrategia tiene tres propósitos. El primero es verificar las funcionalidades nuevas, HU04, HU05, HU08 y HU12, con pruebas manuales end-to-end (E2E), pruebas automatizadas con Espresso y validaciones de integración con la API REST. El segundo es asegurar que no se inyectan daños colaterales en las historias del Sprint 1 volviendo a ejecutar sus pruebas como regresión. El tercero es perfilar el desempeño de la aplicación en tres dispositivos físicos diferentes, antes y después de las optimizaciones de memoria, de hilos y de micro-optimizaciones, para conocer su consumo de recursos.

Los resultados se documentarán en la wiki de la iteración y los defectos identificados, incluidos los problemas de desempeño, se registrarán como issues.

### 2.1. Objetivos

| ID | Objetivo |
|---|---|
| OBJ01 | Verificar durante el Sprint 2 el 100 % de los escenarios de prueba definidos para HU04, HU05, HU08 y HU12, comprobando que cumplan sus criterios de aceptación. |
| OBJ02 | Comprobar antes de finalizar el Sprint 2 que al menos el 95 % de los casos ejecutados para consultar el detalle de un artista, consultar coleccionistas, asociar tracks y agregar músicos a una banda presenten los resultados esperados. |
| OBJ03 | Ejecutar como regresión el 100 % de las pruebas E2E automatizadas de las historias del Sprint 1 y confirmar que siguen pasando después de integrar las historias y las optimizaciones del Sprint 2. |
| OBJ04 | Validar que al menos el 95 % de los casos de integración con la API REST de las operaciones nuevas, asociar un track y asociar un músico, respondan de acuerdo con el resultado esperado, incluyendo el manejo de errores. |
| OBJ05 | Perfilar antes del cierre del Sprint 2 el consumo de CPU, memoria, red y el tiempo de arranque y de dibujo de las historias de las iteraciones 1 y 2 en tres dispositivos físicos, comparar la versión anterior y la posterior a las optimizaciones y documentar el análisis. |
| OBJ06 | Registrar durante el Sprint 2 el 100 % de los defectos identificados en las pruebas funcionales, de regresión y de desempeño como issues del repositorio, con su descripción, los pasos para reproducirlos y la evidencia disponible. |

Los porcentajes anteriores son metas de la estrategia y no resultados ya obtenidos.

### 2.2. Duración de la iteración de pruebas

La estrategia se organiza en etapas que se desarrollan a lo largo de las dos semanas del Sprint 2, del 2 al 15 de noviembre de 2026. Algunas actividades se solapan para aprovechar el tiempo disponible.

Los días y las horas de esta sección son una planeación y no corresponden necesariamente a la ejecución real. Si una historia se termina antes, sus pruebas pueden adelantarse y las etapas pueden acortarse o solaparse más de lo indicado. Las fechas reales de cada ejecución quedan en los resultados de pruebas del sprint.

#### 2.2.1. Descubrimiento y planeación

Se revisan las historias del Sprint 2, sus criterios de aceptación y los riesgos funcionales, sobre todo los de las operaciones que modifican información, como asociar un track o cambiar a un músico de banda. También se identifican las pantallas con más riesgo de desempeño, como las listas con imágenes, los detalles que hacen varias peticiones y el arranque de la app.

Se realiza entre los días 1 y 2, con un esfuerzo estimado de 10 horas/hombre.

#### 2.2.2. Diseño del plan de pruebas

Se definen los escenarios y casos de prueba de las historias nuevas, relacionados con sus criterios de aceptación, con condiciones exitosas, datos límite y respuestas de error. Se define el recorrido que se va a perfilar en cada historia, las métricas que se van a medir y el criterio de aceptación de cada métrica.

Se realiza entre los días 2 y 4, con un esfuerzo estimado de 20 horas/hombre.

#### 2.2.3. Preparación de datos y entornos

Se preparan los datos de los escenarios nuevos, como álbumes sin tracks, bandas sin integrantes, músicos sin banda o de otra banda, artistas sin álbumes ni premios y coleccionistas con y sin álbumes. Se configuran los dispositivos físicos con la depuración por USB y una versión de la app que se pueda perfilar con el Profiler de Android Studio.

Se realiza entre los días 3 y 5, con un esfuerzo estimado de 8 horas/hombre.

#### 2.2.4. Ejecución de pruebas funcionales

Se ejecutan los escenarios manuales E2E y las pruebas automatizadas con Espresso de las historias nuevas, y las pruebas de reconocimiento con Monkey sobre toda la app. Los defectos encontrados se registran como issues con evidencia suficiente para reproducirlos.

Se realiza entre los días 5 y 11, con un esfuerzo estimado de 30 horas/hombre.

#### 2.2.5. Perfilamiento y análisis de desempeño

Se mide el consumo de recursos de cada historia en los tres dispositivos físicos. Primero se toma una línea base con la versión anterior a las optimizaciones y después se repite la misma medición con la versión optimizada. Con las dos mediciones se analiza qué cambió, qué no y por qué. El método se describe en la sección 2.6.

Se realiza entre los días 6 y 12, con un esfuerzo estimado de 18 horas/hombre.

#### 2.2.6. Regresión y cierre

Se vuelven a ejecutar las pruebas de las historias de las iteraciones 1 y 2 después de corregir defectos y de integrar las optimizaciones, y se documentan los resultados finales de la iteración.

Se realiza entre los días 13 y 14, con un esfuerzo estimado de 10 horas/hombre.

#### 2.2.7. Resumen de la estrategia y esfuerzo

| Etapa | Duración | Esfuerzo (horas/hombre) |
|---|---:|---:|
| Descubrimiento y planeación | Días 1 a 2 | 10 |
| Diseño del plan y casos de prueba | Días 2 a 4 | 20 |
| Preparación de datos y entornos | Días 3 a 5 | 8 |
| Ejecución de pruebas funcionales (manuales, Espresso y Monkey) | Días 5 a 11 | 30 |
| Perfilamiento y análisis de desempeño | Días 6 a 12 | 18 |
| Regresión y cierre | Días 13 a 14 | 10 |
| Total | 2 semanas (14 días) | 96 |

### 2.3. Presupuesto de pruebas

Los valores de esta sección corresponden a estimaciones presupuestales del documento y deben entenderse como supuestos de planificación, no como gastos efectivamente incurridos.

#### 2.3.1. Recursos humanos

| Rol | Cantidad | Capacidad (horas por semana) | Total de horas en 2 semanas |
|---|---:|---:|---:|
| QA Lead / Coordinador de pruebas | 1 | 12 | 24 |
| QA Automation Engineer (Espresso) | 2 | 24 en total (12 por persona) | 48 |
| QA Performance / Functional Tester | 1 | 12 | 24 |
| Total | 4 | 48 | 96 |

En este sprint el cuarto rol combina las pruebas manuales con el perfilamiento en los dispositivos físicos.

| Recurso | Cantidad | Precio por hora (USD) | Horas por semana | Horas totales | Costo total (USD) |
|---|---:|---:|---:|---:|---:|
| Ingeniería de software / QA | 4 | $55,00 | 48 | 96 | $5.280,00 |

#### 2.3.2. Recursos computacionales

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Infraestructura cloud (API de BackVynils en Replit y ejecución de pruebas en GitHub Actions) | Mes | $50,00 | 1 mes | $50,00 |
| Computador personal | Hora | $2,00 | 96 horas | $192,00 |
| Firebase Test Lab, dispositivos físicos Samsung (plan gratuito) | Ejecución por dispositivo | $0,00 | 2 dispositivos por regresión | $0,00 |
| Teléfonos físicos del equipo para el Profiler (POCO F8 Pro, Samsung Galaxy S23 Ultra y Redmi Note 9S) | Dispositivo | $0,00 | 3 dispositivos, mediciones de antes y después | $0,00 |
| Total |  |  |  | $242,00 |

#### 2.3.3. Recursos económicos para la contratación de servicios o personal

Se contempla como supuesto la contratación de un servicio externo de pruebas exploratorias para obtener una perspectiva independiente sobre las historias nuevas y sobre la fluidez de la app en uso real. Se propone un tester externo de Tech Mahindra Colombia. La contratación y el precio deben confirmarse antes de tratarse como recursos comprometidos.

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Tester externo (Tech Mahindra) | Día | $440,00 | 1 día | $440,00 |
| Total |  |  |  | $440,00 |

#### 2.3.4. Consolidado de costos

Los valores en COP usan la misma tasa del Sprint 1, de 4.000 COP por dólar.

| Tipo de recurso | Costo total (USD) | Costo total (COP) |
|---|---:|---:|
| Recursos humanos | $5.280,00 | $21.120.000 |
| Recursos computacionales | $242,00 | $968.000 |
| Outsourcing | $440,00 | $1.760.000 |
| Total | $5.962,00 | $23.848.000 |

![Distribución de gastos en porcentaje](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-distribucion-gastos.png)

### 2.4. TNT (técnicas, niveles y tipos de pruebas)

| Fase de la estrategia | Nivel | Tipo | Técnica | Objetivo |
|---|---|---|---|---|
| Descubrimiento y planificación | Sistema | Funcional | Exploración manual guiada de las pantallas nuevas, detalle de artista, listado de coleccionistas, agregar track y agregar integrante. | OBJ01 |
| Descubrimiento y planificación | Sistema | Desempeño | Exploración con el Profiler de Android Studio para ubicar las pantallas que más consumen CPU, memoria o red y elegir el recorrido que se va a medir en cada historia. | OBJ05 |
| Diseño de pruebas | Sistema | Funcional | Partición de equivalencia y valores límite para bandas sin integrantes, artistas sin álbumes ni premios, listas vacías, campos vacíos, duraciones con formato inválido, músicos de otra banda, errores de la API y ausencia de conexión. | OBJ01, OBJ04 |
| Ejecución de pruebas | Sistema | Funcional | Pruebas E2E manuales y automatizadas con Espresso de las historias nuevas (sección 2.5), con aserciones sobre la interfaz y sobre lo que queda guardado en la API, por ejemplo que el track o el integrante agregado aparezca al volver a consultar. | OBJ01, OBJ02, OBJ04, OBJ06 |
| Ejecución de pruebas | Sistema | Robustez | Pruebas de reconocimiento con Monkey por ADB, con eventos aleatorios y una semilla fija para poder repetir la secuencia, y con Robo de Firebase Test Lab en los dispositivos Samsung. Buscan cierres inesperados, excepciones y errores ANR. | OBJ02, OBJ06 |
| Ejecución de pruebas | Código | Estático | Análisis con Lint de Android para encontrar problemas de desempeño, como sobredibujado, layouts anidados, recursos sin usar o trabajo repetido en listas, y aplicar las micro-optimizaciones correspondientes. | OBJ05 |
| Perfilamiento y análisis | Sistema | Desempeño | Perfilamiento con el Profiler de Android Studio (CPU, memoria, red y fluidez) en tres dispositivos físicos conectados por USB, antes y después de las optimizaciones (sección 2.6). | OBJ05, OBJ06 |
| Regresión y cierre | Sistema | Regresión | Reejecución de la suite Espresso completa, la del Sprint 1 y la nueva, en los emuladores, en GitHub Actions y en Firebase Test Lab después de las correcciones y de las optimizaciones, antes de integrar o liberar la versión. | OBJ03 |

Las pruebas se ejecutan en los mismos emuladores y dispositivos Samsung de Firebase Test Lab definidos en el Sprint 1. Para el perfilamiento se suman tres teléfonos físicos del equipo conectados por USB. Las pruebas nuevas que crean información en la API, como tracks o integrantes, usan datos propios y los borran al terminar para que una ejecución no afecte a la siguiente.

### 2.5. Pruebas E2E

Las pruebas nuevas van en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/main/app/src/androidTest/java/com/equipo2/vinilos), en una carpeta por historia, como las del Sprint 1.

| Historia | Escenarios E2E | Responsable |
|---|---|---|
| HU04 · Consultar detalle de un artista | Detalle de un músico con su fecha de nacimiento y su banda, detalle de una banda con su fecha de creación e integrantes, navegación entre músico y banda, secciones de álbumes y premios con su cantidad, mensajes cuando no hay integrantes, álbumes o premios, Ver más de la descripción, carga, error con reintento y regreso con la flecha | Juan Felipe Quiñonez |
| HU05 · Consultar listado de coleccionistas | Listado de la API con su cantidad, nombre, correo y cantidad de álbumes de cada coleccionista, carga, lista vacía, error con reintento y navegación entre las secciones de la barra inferior | Jesus Sebastian Gomez |
| HU08 · Asociar tracks con un álbum | Botón Agregar track solo para el coleccionista, mensaje del álbum sin tracks, Cancelar, errores de los campos vacíos y del formato de la duración, track agregado al final de la lista como nuevo con su aviso y guardado en la API, track agregado después de girar la pantalla y error al guardar con la hoja abierta y lo escrito conservado | Juan Pablo Vargas |
| HU12 · Agregar músicos a una banda | Botón Agregar integrante solo para el coleccionista, listado de músicos con su estado, integrantes actuales deshabilitados, buscador por nombre, mensaje Elige un músico, confirmación al cambiar a un músico de banda, envío sin duplicados, integrante nuevo marcado con su aviso, sin músicos disponibles, error con reintento conservando la selección y banda o músico que ya no existe | Juan David Zea |
| HU01, HU02, HU03 y HU07 (regresión) | Se vuelven a ejecutar sin cambios las pruebas E2E del Sprint 1, descritas en sus [resultados](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-1). Si una optimización cambia lo que una prueba espera, se ajusta la prueba y se explica en los resultados | Responsable de cada historia |

Además de las pruebas automatizadas, cada escenario nuevo se recorre a mano en el emulador de API 21 y en uno reciente, en vertical y en horizontal, y en modo claro y oscuro.

### 2.6. Análisis de desempeño

El análisis de desempeño busca conocer cuántos recursos consume cada historia en dispositivos reales y comprobar el efecto de las optimizaciones del sprint, que son el uso de corrutinas para que el trabajo de red y de datos no ocupe el hilo principal, la caché de datos y de imágenes para reducir peticiones y memoria, y las micro-optimizaciones que señala Lint.

#### 2.6.1. Dispositivos

Se usan tres teléfonos físicos del equipo, de gamas y versiones de Android diferentes, conectados por USB. Los recorridos se ejecutan por ADB, las trazas se graban con Perfetto y las trazas y los volcados de memoria se abren en el Profiler de Android Studio.

| Dispositivo | Gama | Android | Herramienta |
|---|---|---|---|
| POCO F8 Pro | Alta | 16 (API 36) | ADB y Perfetto por USB, trazas abiertas en el Profiler de Android Studio |
| Samsung Galaxy S23 Ultra | Alta | 16 (API 36) | ADB y Perfetto por USB, trazas abiertas en el Profiler de Android Studio |
| Redmi Note 9S | Media | 11 (API 30) | ADB y Perfetto por USB, trazas abiertas en el Profiler de Android Studio |

Los emuladores se usan solo como apoyo para repetir una medición rápida. Las conclusiones se sacan de los dispositivos físicos.

#### 2.6.2. Métricas y criterios

| Métrica | Herramienta | Criterio de aceptación |
|---|---|---|
| Tiempo de arranque en frío y en caliente | am start de ADB, 10 repeticiones | Arranque en frío menor a 5 s y en caliente menor a 1,5 s, los umbrales de [Android vitals](https://developer.android.com/topic/performance/vitals/launch-time). En caliente la app vuelve al frente con su proceso y su actividad todavía vivos |
| Uso de CPU y trabajo del hilo principal | Traza del sistema con Perfetto, abierta en el Profiler, y tiempo de CPU del hilo principal | Ninguna tarea del hilo principal llega a 5 s, el tiempo con el que Android muestra un ANR. Los cuadros que tardan mucho se revisan en el criterio de fluidez |
| Memoria (montón de Java y Kotlin, nativa y total) | dumpsys meminfo de ADB y volcado del montón abierto en el Profiler | El volcado al final del recorrido no muestra fugas, es decir actividades ni fragments retenidos |
| Red (peticiones y datos descargados) | Registro de cada petición y de cada imagen en la versión de depuración | Volver a una pantalla ya consultada no repite la petición, salvo al recargar |
| Fluidez de las pantallas durante el recorrido | gfxinfo de ADB, que cuenta los cuadros que no llegan a tiempo al refresco de la pantalla, incluido el trabajo de la GPU | Menos del 10 % de cuadros lentos (los que no llegan a tiempo al refresco de la pantalla, 8,3 ms a 120 Hz y 16,7 ms a 60 Hz) y ningún cuadro congelado (más de 700 ms, el umbral de Android vitals). Android no define un porcentaje de cuadros lentos aceptable para las apps que no son juegos, así que el 10 % es un umbral del equipo, más exigente que el 50 % con el que [Google Play](https://support.google.com/googleplay/android-developer/answer/9844486) marca un exceso de cuadros lentos |

#### 2.6.3. Recorrido de cada historia

Se perfilan las historias de las iteraciones 1 y 2, porque las optimizaciones del sprint se aplican a todas.

| Historia | Recorrido que se perfila |
|---|---|
| HU01 | Abrir la app, cargar el catálogo y desplazarlo hasta el final y de vuelta |
| HU02 | Abrir un álbum desde el catálogo, ver sus tracks y comentarios, volver y abrirlo otra vez |
| HU03 | Abrir Artistas, cambiar entre los filtros y desplazar la lista |
| HU04 | Abrir el detalle de una banda, pasar a uno de sus integrantes y volver |
| HU05 | Abrir Coleccionistas y desplazar la lista |
| HU07 | Entrar como coleccionista, llenar el formulario de Crear álbum y guardarlo |
| HU08 | Abrir un álbum, agregar un track y verlo en la lista |
| HU12 | Abrir una banda, buscar un músico, agregarlo y verlo entre los integrantes |

#### 2.6.4. Método

- Se mide la versión release de la app, con R8 activado como la que se entrega, marcada como perfilable para que el Profiler pueda conectarse sin modo de depuración. Las peticiones de red y el volcado de memoria se toman en un recorrido aparte con la versión de depuración, que es la que permite registrarlos.
- Los recorridos se ejecutan automáticamente por ADB, con los mismos toques y desplazamientos en cada repetición, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados. Cada historia se repite tres veces y se reporta la mediana.
- Cada recorrido se mide con la misma versión de la API y los mismos datos (65 álbumes, 57 artistas y 57 coleccionistas), con la pantalla encendida y sin otras apps abiertas. Lo que crean HU07, HU08 y HU12 se borra después de cada repetición.
- Primero se mide la versión anterior a las optimizaciones, que es la línea base, y después la optimizada, en el mismo dispositivo y con el mismo recorrido. Las dos versiones se instalan con identificadores distintos, así conviven en el teléfono.
- Cada métrica se compara entre el antes y el después del mismo teléfono, no entre teléfonos. Deslizar hacia abajo con la lista arriba recarga los datos desde la API, y esas recargas no son parte de ningún recorrido ni se cuentan como peticiones.
- De cada medición se guardan las capturas del Profiler, las trazas del sistema, los volcados de memoria, el video del recorrido y los registros de ADB.

#### 2.6.5. Reporte

Los resultados se presentan en [Perfilamiento · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-2), con una tabla de antes y después por historia y por dispositivo, las capturas del Profiler y la interpretación de cada diferencia. Las optimizaciones aplicadas y lo que señaló Lint se detallan en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2). Si una métrica no cumple su criterio, se registra como issue con la etiqueta bug y la historia correspondiente.

### 2.7. Distribución del esfuerzo

La primera semana se concentra en descubrimiento, diseño, preparación de datos y entornos, las primeras ejecuciones de las historias terminadas y la línea base de desempeño. La segunda se dedica a las pruebas de las historias restantes, la regresión del Sprint 1, las pruebas de reconocimiento y la medición después de las optimizaciones.

![Distribución por semanas](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-distribucion-semanas.png)

Como en la sección 2.2, la distribución es planeada y puede acelerarse según el avance real de las historias.

| Semana | Actividad principal | Fase | TNT relacionado | Recursos asignados | Horas estimadas | Costo de recursos humanos (USD) | Costo de outsourcing (USD) | Costo total semanal (USD) |
|---|---|---|---|---|---:|---:|---:|---:|
| 1 (2 al 8 de noviembre) | Exploración manual, diseño de escenarios E2E de HU04, HU05, HU08 y HU12, preparación de datos, configuración de los dispositivos físicos, primeras ejecuciones automatizadas y línea base de desempeño. | Planificación, diseño, preparación, ejecución y perfilamiento | Exploración guiada, particiones de equivalencia, Espresso y Profiler | 4 integrantes de QA | 48 | $2.640,00 | $0,00 | $2.640,00 |
| 2 (9 al 15 de noviembre) | Ejecución manual y automatizada de las historias restantes, regresión del Sprint 1, pruebas con Monkey y Robo, medición después de las optimizaciones, sesión exploratoria externa y cierre. | Ejecución, perfilamiento, regresión y cierre | E2E manual, Espresso, reconocimiento, Profiler y regresión | 4 integrantes de QA y un tester externo por un día | 48 | $2.640,00 | $440,00 | $3.080,00 |
| Total |  |  |  |  | 96 | $5.280,00 | $440,00 | $5.720,00 |

El costo semanal anterior incluye recursos humanos y outsourcing, pero no los $242 USD de recursos computacionales. Por ello, el total de $5.720 USD de esta tabla no equivale al consolidado general de $5.962 USD.

| Tipo de esfuerzo | Horas | Porcentaje |
|---|---:|---:|
| Reconocimiento, diseño y preparación | 38 | 40 % |
| Ejecución funcional | 30 | 31 % |
| Perfilamiento y análisis de desempeño | 18 | 19 % |
| Regresión y cierre | 10 | 10 % |

| Modalidad | Porcentaje estimado |
|---|---:|
| Automatizadas | 60 % |
| Manuales | 40 % |

Los resultados de la ejecución del Sprint 2, con sus evidencias, estarán en [Resultados de pruebas · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-2).
