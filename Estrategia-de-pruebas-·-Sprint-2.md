## 1. Aplicación bajo pruebas

### 1.1. Nombre de la aplicación

Vinilos móvil

### 1.2. Versión

2.0

### 1.3. Descripción

Vinilos móvil es una aplicación para dispositivos Android que permite consultar información sobre álbumes musicales y artistas, así como explorar las colecciones de los usuarios registrados. La aplicación contempla dos roles, usuario visitante, orientado a la consulta del catálogo musical, y coleccionista, que además puede crear álbumes, asociarles tracks, agregar músicos a una banda, crear premios y asociar premios y álbumes a los artistas.

La versión 2.0 agrega las historias del Sprint 2 a las del Sprint 1. Con ellas la app cubre ocho historias, cuatro de cada iteración.

### 1.4. Funcionalidades core

A continuación, se presenta el resumen de las funcionalidades principales de la aplicación Vinilos móvil y el sprint en el que se implementa cada una.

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

Esta estrategia cubre las historias de los sprints 1 y 2. Las del Sprint 3 se incluirán en la estrategia de esa iteración.

### 1.5. Diagrama de arquitectura

La aplicación sigue el patrón MVVM (Model-View-ViewModel) con Repository y Service Adapter, que separa la interfaz de usuario, la lógica de presentación y la representación de los datos. Esta separación facilita el mantenimiento de la aplicación Android y permite organizar las pruebas de interfaz, de integración y de desempeño por capa.

| Capa | Responsabilidad |
|---|---|
| View | Presenta las pantallas y captura las acciones del usuario. |
| ViewModel | Coordina las acciones de la interfaz y administra el estado que se presenta, como carga, resultados y errores. Lanza el trabajo con corrutinas para no bloquear el hilo principal. |
| Model | Representa los datos que utiliza la aplicación, como álbumes, artistas y coleccionistas. |
| Repository | Centraliza el acceso a los datos, desacopla el ViewModel de la fuente de información y guarda en memoria lo que ya se consultó para no repetir peticiones. |
| Service Adapter | Encapsula las solicitudes HTTP al backend REST y convierte las respuestas en modelos de la app. |
| Backend y base de datos | Procesan las solicitudes, aplican las reglas de negocio y almacenan la información. |

![Diagrama de arquitectura](https://github.com/user-attachments/assets/d399f66a-953c-497a-af05-0cabfe5ef417)

El detalle de las clases, paquetes y componentes de esta iteración está en [Diseño arquitectónico · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Diseño-arquitectónico-·-Sprint-2).

### 1.6. Diagrama de contexto

En el diagrama de contexto se puede visualizar la aplicación como un solo sistema (aplicación móvil y backend juntos) que interactúa con dos tipos diferentes de usuarios, Visitantes y Coleccionistas.

Los coleccionistas pueden recibir la misma información que los visitantes, con la particularidad de que además pueden realizar agregaciones entre álbumes, artistas y premios.

![Diagrama de contexto](https://github.com/user-attachments/assets/93ff762f-b45a-45e5-a3e5-c69f7faf2df1)

### 1.7. Modelo de datos

El modelo de Vinilos gira en torno a los artistas (performer), que pueden ser solistas (Musician) o bandas (Band). Ambos se guardan en una sola tabla y una columna type dice cuál es cada uno. Un músico puede pertenecer a una banda a través de bandId. Los artistas y los álbumes tienen una relación de muchos a muchos. Cada álbum tiene sus canciones (track), su género y su sello discográfico. Los artistas también reciben premios. prize es el catálogo de premios y performer_prize guarda cada entrega con su fecha.

Del otro lado están los coleccionistas (collector). Pueden tener álbumes en su colección con precio y estado (collector_album), dejar comentarios con calificación sobre los álbumes (comment) y marcar artistas como favoritos. Así el modelo une el catálogo musical con la actividad de los coleccionistas que lo usan.

En este sprint las pruebas tocan por primera vez las relaciones entre álbum y track (HU08), entre banda y músico (HU12), y los datos de los artistas y los coleccionistas que se muestran en HU04 y HU05.

![Modelo de datos](https://github.com/user-attachments/assets/97321d49-e95a-4742-93e0-d744e8f136b9)

### 1.8. Modelo de GUI

El mapa de navegación muestra las pantallas de Vinilos móvil y cómo se pasa de una a otra.

![Mapa de navegación](https://github.com/user-attachments/assets/e74061e9-5ba8-4332-8fa5-6760b6c5c0e5)

Las pantallas de cada historia están en los [mockups](https://vinilos-pantallas-orden-por-sprints.vercel.app?_vercel_share=mxNVzCzhtOZE1aNi0NUqRrZuiafjjVa1) y se pueden recorrer en el [prototipo navegable](https://vinilos-prototipo-navegable-versi-n.vercel.app?_vercel_share=1tji0A4sWH3YxNMTlM9zElhFWY79P4nO).

## 2. Contexto de la estrategia de pruebas

En el Sprint 2 la estrategia tiene tres propósitos. El primero es verificar las funcionalidades nuevas, HU04, HU05, HU08 y HU12, con pruebas manuales end-to-end (E2E), pruebas automatizadas con Espresso y validaciones de integración con la API REST. El segundo es asegurar que no se inyectan daños colaterales en las historias del Sprint 1, HU01, HU02, HU03 y HU07, volviendo a ejecutar sus pruebas como regresión. El tercero es perfilar el desempeño de la aplicación en tres dispositivos físicos diferentes, antes y después de las optimizaciones de memoria, de hilos y de micro-optimizaciones, para conocer su consumo de recursos.

Los resultados se documentarán en la wiki de la iteración y los defectos identificados, incluidos los problemas de desempeño, se registrarán como issues.

### 2.1. Objetivos

| ID | Objetivo |
|---|---|
| OBJ01 | Verificar durante el Sprint 2 el 100 % de los escenarios de prueba definidos para HU04, HU05, HU08 y HU12, comprobando que cumplan sus criterios de aceptación. |
| OBJ02 | Comprobar antes de finalizar el Sprint 2 que al menos el 95 % de los casos ejecutados para consultar el detalle de un artista, consultar coleccionistas, asociar tracks y agregar músicos a una banda presenten los resultados esperados. |
| OBJ03 | Ejecutar como regresión el 100 % de las pruebas E2E automatizadas de las historias del Sprint 1 y confirmar que siguen pasando después de integrar las historias y las optimizaciones del Sprint 2. |
| OBJ04 | Validar durante la ejecución de las pruebas que al menos el 95 % de los casos de integración con la API REST respondan de acuerdo con el resultado esperado, incluyendo el manejo de errores y las operaciones que crean o asocian información. |
| OBJ05 | Ejecutar antes del cierre del Sprint 2 el 100 % de los escenarios automatizados con Espresso de las ocho historias de las iteraciones 1 y 2, en Android 5.0 (API 21) y en versiones recientes, y documentar sus resultados. |
| OBJ06 | Perfilar antes del cierre del Sprint 2 el consumo de CPU, memoria, red y el tiempo de arranque y de dibujo de las ocho historias en tres dispositivos físicos, comparar la versión anterior y la posterior a las optimizaciones y documentar el análisis. |
| OBJ07 | Registrar durante el Sprint 2 el 100 % de los defectos identificados en las pruebas funcionales, de regresión y de desempeño como issues del repositorio, con su descripción, los pasos para reproducirlos y la evidencia disponible. |

Los porcentajes anteriores son metas de la estrategia y no resultados ya obtenidos. El alcance de los objetivos se limita a las historias de las iteraciones 1 y 2.

### 2.2. Duración de la iteración de pruebas

La estrategia se organiza en etapas que se desarrollan a lo largo de las dos semanas del Sprint 2, del 2 al 15 de noviembre de 2026. Algunas actividades se solapan para aprovechar el tiempo disponible. Frente al Sprint 1 se agrega una etapa de perfilamiento y análisis de desempeño, y la regresión incluye las historias ya entregadas.

#### 2.2.1. Descubrimiento y planeación

Se revisan las historias del Sprint 2, sus criterios de aceptación y los riesgos funcionales, sobre todo los de las operaciones que modifican información, como asociar un track o cambiar a un músico de banda. También se identifican las pantallas y los flujos con más riesgo de desempeño, como las listas con imágenes, los detalles que hacen varias peticiones y el arranque de la app.

Se realiza entre los días 1 y 2, con un esfuerzo estimado de 10 horas/hombre.

#### 2.2.2. Diseño del plan de pruebas

Se definen los escenarios y casos de prueba de las historias nuevas, relacionados con sus criterios de aceptación, e incluyen condiciones exitosas, datos límite y respuestas de error. Se define el recorrido que se va a perfilar en cada historia, las métricas que se van a medir y el criterio de aceptación de cada métrica.

Se realiza entre los días 2 y 4, con un esfuerzo estimado de 20 horas/hombre.

#### 2.2.3. Preparación de datos y entornos

Se preparan los datos necesarios para los escenarios, como álbumes sin tracks, bandas sin integrantes, músicos sin banda o de otra banda, artistas sin álbumes ni premios y coleccionistas con y sin álbumes. Se configuran los emuladores, los dispositivos físicos con la depuración por USB y una versión de la app que se pueda perfilar con el Profiler de Android Studio.

Se realiza entre los días 3 y 5, con un esfuerzo estimado de 8 horas/hombre.

#### 2.2.4. Ejecución de pruebas funcionales

Se ejecutan los escenarios manuales E2E, las pruebas automatizadas con Espresso y las pruebas de reconocimiento con Monkey. Se verifica la navegación, la presentación de datos, la integración con la API REST y el comportamiento ante errores de conectividad. Los defectos encontrados se registran como issues con evidencia suficiente para reproducirlos.

Se realiza entre los días 5 y 11, con un esfuerzo estimado de 30 horas/hombre.

#### 2.2.5. Perfilamiento y análisis de desempeño

Se mide el consumo de recursos de cada historia en los tres dispositivos físicos. Primero se toma una línea base con la versión anterior a las optimizaciones y después se repite la misma medición con la versión optimizada. Con las dos mediciones se analiza qué cambió, qué no y por qué. El método se describe en la sección 2.6.

Se realiza entre los días 6 y 12, con un esfuerzo estimado de 18 horas/hombre.

#### 2.2.6. Regresión y cierre

Se vuelven a ejecutar las pruebas de las ocho historias después de corregir defectos y de integrar las optimizaciones, se comprueba que las correcciones no hayan afectado los flujos existentes y se documentan los resultados finales de la iteración.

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

Esta estimación incluye los recursos tecnológicos necesarios para ejecutar las pruebas, como infraestructura de pruebas, computadores y dispositivos físicos.

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Infraestructura cloud (API de BackVynils en Replit y ejecución de pruebas en GitHub Actions) | Mes | $50,00 | 1 mes | $50,00 |
| Computador personal | Hora | $2,00 | 96 horas | $192,00 |
| Firebase Test Lab, dispositivos físicos Samsung (plan gratuito) | Ejecución por dispositivo | $0,00 | 2 dispositivos por regresión y por medición | $0,00 |
| Teléfono físico del equipo para el Profiler (POCO F8 Pro) | Dispositivo | $0,00 | Mediciones de antes y después | $0,00 |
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

### 2.4. TNT (técnicas, niveles y tipos de pruebas)

A continuación, se definen los niveles, tipos y técnicas que se utilizarán durante la estrategia. Frente al Sprint 1 se agregan las pruebas de regresión de las historias ya entregadas, las pruebas de reconocimiento y las pruebas de desempeño.

| Fase de la estrategia | Nivel | Tipo | Técnica | Objetivo |
|---|---|---|---|---|
| Descubrimiento y planificación | Sistema | Funcional | Exploración manual guiada de la interfaz Android para identificar los flujos críticos de las historias nuevas, detalle de artista, listado de coleccionistas, agregar track y agregar integrante. | OBJ01 |
| Descubrimiento y planificación | Sistema | Desempeño | Exploración con el Profiler de Android Studio para ubicar las pantallas que más consumen CPU, memoria o red y elegir el recorrido que se va a medir en cada historia. | OBJ06 |
| Diseño de pruebas | Sistema | Funcional | Partición de equivalencia y valores límite para listas vacías, uno o varios elementos, campos vacíos, formatos inválidos, textos largos, respuestas exitosas, errores de la API y ausencia de conexión. | OBJ01, OBJ04 |
| Diseño de pruebas | Sistema | Funcional | Diseño de escenarios E2E a partir de los casos de uso de Visitante y Coleccionista. Cada escenario se relaciona con su historia de usuario y criterio de aceptación (sección 2.5). | OBJ01, OBJ05 |
| Ejecución de pruebas | Sistema | Funcional | Pruebas E2E manuales en un emulador con API 21 y en emuladores con versiones recientes de Android, en teléfono y en tableta. Se verifican navegación, renderizado, rotación de pantalla y manejo de errores, como backend no disponible o ausencia de red. Los defectos se registran como issues. | OBJ01, OBJ02, OBJ04, OBJ07 |
| Ejecución de pruebas | Sistema | Funcional | Pruebas E2E automatizadas con Espresso para las historias nuevas, con aserciones sobre la interfaz y sobre lo que queda guardado en la API REST, por ejemplo que el track o el integrante agregado aparezca al volver a consultar. Los fallos se registran como issues. | OBJ02, OBJ04, OBJ05, OBJ07 |
| Ejecución de pruebas | Sistema | Robustez | Pruebas de reconocimiento con Monkey por ADB, con eventos aleatorios y una semilla fija para poder repetir la secuencia, y con Robo de Firebase Test Lab en los dispositivos Samsung. Buscan cierres inesperados, excepciones y errores ANR. | OBJ02, OBJ07 |
| Ejecución de pruebas | Sistema | Compatibilidad | Ejecución de la suite Espresso en dispositivos Samsung físicos con Firebase Test Lab, un Galaxy A10 de gama baja con Android 10 y un Galaxy S24 de gama alta con Android 14, ambos con la capa One UI de Samsung. | OBJ05 |
| Ejecución de pruebas | Unidad | Funcional | Pruebas unitarias de los ViewModel, los formularios, la conversión de la API, la traducción de errores y los repositorios contra un servidor local, incluida la caché en memoria de los repositorios. | OBJ02, OBJ04 |
| Ejecución de pruebas | Código | Estático | Análisis con Lint de Android para encontrar problemas de desempeño, como sobredibujado, layouts anidados, recursos sin usar o trabajo repetido en listas, y aplicar las micro-optimizaciones correspondientes. | OBJ06 |
| Perfilamiento y análisis | Sistema | Desempeño | Perfilamiento de las ocho historias con el Profiler de Android Studio (CPU, memoria, red y energía) y con las métricas de rendimiento de Firebase Test Lab, en tres dispositivos físicos, antes y después de las optimizaciones (sección 2.6). | OBJ06, OBJ07 |
| Regresión y cierre | Sistema y unidad | Regresión | Integración continua en GitHub Actions. En cada pull request se compilan la app y las pruebas, se corren las pruebas unitarias y Lint ([CI](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/workflows/ci.yml)) y la suite Espresso de las ocho historias en emuladores con Android 5.0 (API 21) y 14 (API 34) ([E2E](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/workflows/e2e.yml)). | OBJ03, OBJ05 |
| Regresión y cierre | Sistema | Regresión | Reejecución de la suite Espresso completa en los emuladores definidos y en Firebase Test Lab después de las correcciones y de las optimizaciones, antes de integrar o liberar la versión. Se comprueba que las historias del Sprint 1 siguen funcionando y se actualizan los issues. | OBJ03, OBJ05 |

La estrategia combina pruebas manuales y automatizadas. La exploración manual guiada y el diseño de escenarios E2E, basados en los casos de uso de Visitante y Coleccionista, aseguran la trazabilidad con los criterios de aceptación. La partición de equivalencia y los valores límite se aplican a los datos que presentan las vistas y a los formularios, como listas vacías, de un elemento o de muchos elementos, textos largos y duraciones con formato inválido, y a los fallos de conectividad. La ejecución manual cubre aspectos que un script no siempre detecta, como el renderizado, la rotación de pantalla y los mensajes de error.

Para mitigar problemas de compatibilidad entre versiones de Android, la matriz de entornos incluye

- Un emulador con Android 5.0 Lollipop (API 21), la versión mínima indicada para la aplicación.
- Emuladores con las versiones intermedias y recientes, Android 7.0, 8.0, 9, 11, 13 y 17 en local, en pantallas de distintos tamaños y uno con la fuente al 130 %, más Android 14 (API 34) en GitHub Actions.
- Un emulador de tableta con Android 15 en horizontal, para las pruebas manuales.
- Dispositivos físicos Samsung en Firebase Test Lab, un Galaxy A10 de gama baja con Android 10 (API 29) y un Galaxy S24 de gama alta con Android 14 (API 34), para validar el comportamiento en hardware real con One UI, la capa de Samsung que los emuladores no tienen.
- Un teléfono físico del equipo, un POCO F8 Pro con Android 16, conectado por USB para el perfilamiento con el Profiler de Android Studio.

La automatización se realiza con Espresso. Las pruebas registran un IdlingResource que observa las llamadas en curso a la API, así esperan a que terminen antes de comprobar la pantalla, sin esperas fijas como Thread.sleep y sin fallos por diferencias en la velocidad de la red o del dispositivo. Las pruebas que crean información en la API, como álbumes, tracks o integrantes, usan datos propios y los borran al terminar para que una ejecución no afecte a la siguiente.

### 2.5. Pruebas E2E de las historias de las iteraciones 1 y 2

Cada historia tiene su carpeta de pruebas Espresso en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/main/app/src/androidTest/java/com/equipo2/vinilos). Las pruebas usan la API real, y algunas reemplazan el repositorio por uno en memoria para provocar estados que la API no permite, como la carga, la lista vacía o el error de conexión. Las del Sprint 1 se mantienen y se ejecutan como regresión.

| Historia | Sprint | Escenarios E2E | Responsable |
|---|---|---|---|
| HU01 · Consultar catálogo de álbumes | 1 (regresión) | Catálogo de la API, estados de carga, vacío y error con reintento, álbum nuevo con su distintivo, giro de pantalla, doble toque, portadas que no cargan y certificados en Android 5 a 7.0 | Juan David Zea |
| HU02 · Consultar detalle de un álbum | 1 (regresión) | Detalle desde el catálogo, Ver más, tracks y comentarios, volver al catálogo y error con reintento | Jesus Sebastian Gomez |
| HU03 · Consultar listado de artistas | 1 (regresión) | Músicos y bandas de la API, filtros, contador, estados de carga, vacío y error, y navegación al detalle | Juan Felipe Quiñonez |
| HU07 · Crear un álbum | 1 (regresión) | Selección y menú de rol, control de tema, formulario con sus validaciones, selector de fecha, vista previa de la portada, creación en la API y error al guardar | Juan Pablo Vargas |
| HU04 · Consultar detalle de un artista | 2 | Detalle de un músico con su fecha de nacimiento y su banda, detalle de una banda con su fecha de creación e integrantes, navegación entre músico y banda, secciones de álbumes y premios con su cantidad, mensajes cuando no hay integrantes, álbumes o premios, Ver más de la descripción, carga, error con reintento y regreso con la flecha | Juan Felipe Quiñonez |
| HU05 · Consultar listado de coleccionistas | 2 | Listado de la API con su cantidad, nombre, correo y cantidad de álbumes de cada coleccionista, carga, lista vacía, error con reintento y navegación entre las secciones de la barra inferior | Jesus Sebastian Gomez |
| HU08 · Asociar tracks con un álbum | 2 | Botón Agregar track solo para el coleccionista, mensaje del álbum sin tracks, Cancelar, errores de los campos vacíos y del formato de la duración, track agregado al final de la lista como nuevo con su aviso y guardado en la API, track agregado después de girar la pantalla y error al guardar con la hoja abierta y lo escrito conservado | Juan Pablo Vargas |
| HU12 · Agregar músicos a una banda | 2 | Botón Agregar integrante solo para el coleccionista, listado de músicos con su estado, integrantes actuales deshabilitados, buscador por nombre, mensaje Elige un músico, confirmación al cambiar a un músico de banda, envío sin duplicados, integrante nuevo marcado con su aviso, sin músicos disponibles, error con reintento conservando la selección y banda o músico que ya no existe | Juan David Zea |

Además de las pruebas automatizadas, cada escenario se recorre a mano en el emulador de API 21 y en uno reciente, en vertical y en horizontal, y en modo claro y oscuro.

### 2.6. Análisis de desempeño

El análisis de desempeño busca conocer cuántos recursos consume cada historia en dispositivos reales y comprobar el efecto de las optimizaciones del sprint, que son el uso de corrutinas para que el trabajo de red y de datos no ocupe el hilo principal, la caché de datos y de imágenes para reducir peticiones y memoria, y las micro-optimizaciones que señala Lint.

#### 2.6.1. Dispositivos

Se usan tres dispositivos físicos de gamas y versiones de Android diferentes.

| Dispositivo | Gama | Android | Herramienta |
|---|---|---|---|
| Samsung Galaxy A10 | Baja | 10 (API 29) | Métricas de rendimiento de Firebase Test Lab |
| Samsung Galaxy S24 | Alta | 14 (API 34) | Métricas de rendimiento de Firebase Test Lab |
| POCO F8 Pro | Alta | 16 (API 36) | Profiler de Android Studio por USB |

Los emuladores se usan solo como apoyo para repetir una medición rápida. Las conclusiones se sacan de los dispositivos físicos.

#### 2.6.2. Métricas y criterios

| Métrica | Herramienta | Criterio de aceptación |
|---|---|---|
| Tiempo de arranque en frío y en caliente | Profiler y am start de ADB, 10 repeticiones | Arranque en frío menor a 5 s y en caliente menor a 2 s, los umbrales de Android vitals |
| Uso de CPU y trabajo del hilo principal | Profiler, vista de CPU y System Trace | Ninguna tarea bloquea el hilo principal durante las peticiones a la API, y ningún bloqueo llega a 5 s, el tiempo con el que Android muestra un ANR |
| Memoria (montón de Java y Kotlin, nativa y total) | Profiler, vista de memoria, asignaciones y volcado del montón | La memoria vuelve a un nivel estable al salir de cada pantalla y el volcado no muestra actividades ni fragments retenidos después de navegar y girar |
| Red (peticiones y datos descargados) | Profiler, inspector de red de App Inspection | Volver a una pantalla ya consultada no repite la petición, salvo al recargar |
| Fluidez al desplazar las listas | Profiler y gfxinfo de ADB, métricas de FPS de Test Lab | Menos del 5 % de cuadros lentos (más de 16 ms) y ningún cuadro congelado (más de 700 ms) |
| Energía | Profiler, vista de energía | Sin consumo de CPU ni de red mientras la app está en segundo plano |

#### 2.6.3. Recorrido de cada historia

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

- Se mide la versión release de la app, con R8 activado como la que se entrega, marcada como perfilable para que el Profiler pueda conectarse sin modo de depuración.
- Cada recorrido se mide con la misma versión de la API y los mismos datos, con la pantalla encendida y sin otras apps abiertas.
- Primero se mide la versión anterior a las optimizaciones, que es la línea base, y después la optimizada, en el mismo dispositivo y con el mismo recorrido. Los arranques de las dos versiones se alternan para que el estado del teléfono no favorezca a ninguna.
- De cada medición se guardan las capturas del Profiler, las trazas del sistema, los volcados de memoria y los registros de ADB.

#### 2.6.5. Reporte

Los resultados se presentan en [Perfilamiento · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-2), con una tabla de antes y después por historia y por dispositivo, las capturas del Profiler y la interpretación de cada diferencia. Las optimizaciones aplicadas y lo que señaló Lint se detallan en [Micro-optimizaciones · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2). Si una métrica no cumple su criterio, se registra como issue con la etiqueta bug y la historia correspondiente.

### 2.7. Distribución del esfuerzo

El Sprint 2 tiene una duración de dos semanas. La primera semana se concentra en descubrimiento, diseño, preparación de datos y entornos, las primeras ejecuciones de las historias terminadas y la línea base de desempeño. La segunda se dedica a ejecutar las pruebas de las historias restantes, la regresión del Sprint 1, las pruebas de reconocimiento y la medición después de las optimizaciones.

| Semana | Actividad principal | Fase | TNT relacionado | Recursos asignados | Horas estimadas | Costo de recursos humanos (USD) | Costo de outsourcing (USD) | Costo total semanal (USD) |
|---|---|---|---|---|---:|---:|---:|---:|
| 1 (2 al 8 de noviembre) | Exploración manual, diseño de escenarios E2E de HU04, HU05, HU08 y HU12, preparación de datos, configuración de los dispositivos físicos, primeras ejecuciones automatizadas y línea base de desempeño. | Planificación, diseño, preparación, ejecución y perfilamiento | Exploración guiada, particiones de equivalencia, diseño E2E, Espresso y Profiler | 4 integrantes de QA | 48 | $2.640,00 | $0,00 | $2.640,00 |
| 2 (9 al 15 de noviembre) | Ejecución manual y automatizada de las historias restantes, regresión del Sprint 1, pruebas con Monkey y Robo, medición después de las optimizaciones, sesión exploratoria externa y cierre. | Ejecución, perfilamiento, regresión y cierre | E2E manual, Espresso, reconocimiento, Profiler y regresión | 4 integrantes de QA y un tester externo por un día | 48 | $2.640,00 | $440,00 | $3.080,00 |
| Total |  |  |  |  | 96 | $5.280,00 | $440,00 | $5.720,00 |

La capacidad estimada del equipo interno se mantiene en 48 horas/hombre por semana. El costo semanal anterior incluye recursos humanos y outsourcing, pero no los $242 USD de recursos computacionales. Por ello, el total de $5.720 USD de esta tabla no equivale al consolidado general de $5.962 USD.

Distribución estimada del esfuerzo por fases

| Tipo de esfuerzo | Horas | Porcentaje |
|---|---:|---:|
| Reconocimiento, diseño y preparación | 38 | 40 % |
| Ejecución funcional | 30 | 31 % |
| Perfilamiento y análisis de desempeño | 18 | 19 % |
| Regresión y cierre | 10 | 10 % |

Distribución estimada por modalidad

| Modalidad | Porcentaje estimado |
|---|---:|
| Automatizadas | 60 % |
| Manuales | 40 % |

Los resultados de la ejecución del Sprint 2, con sus evidencias, estarán en [Resultados de pruebas · Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-2).
