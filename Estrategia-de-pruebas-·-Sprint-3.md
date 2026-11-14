Esta estrategia cubre lo que se prueba en el Sprint 3, el último del MVP. La matriz de emuladores, la configuración de Espresso y la integración continua se definieron en la [estrategia de pruebas del Sprint 1](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-1) y siguen vigentes. El método de perfilamiento viene de la [estrategia del Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-2) y se extiende a todas las historias.

## 1. Aplicación bajo pruebas

### 1.1. Nombre de la aplicación

Vinilos móvil

### 1.2. Versión

3.0

### 1.3. Descripción

Vinilos móvil es una aplicación para dispositivos Android que permite consultar información sobre álbumes musicales y artistas, así como explorar las colecciones de los usuarios registrados. La aplicación contempla dos roles, usuario visitante, orientado a la consulta del catálogo musical, y coleccionista, que además puede crear álbumes, asociarles tracks, agregar músicos a una banda, crear premios y asociar premios y álbumes a los artistas.

La versión 3.0 completa el MVP con el detalle de un coleccionista, la creación de premios, la asociación de un premio a un artista y la asociación de un álbum a un artista. También incluye las mejoras de accesibilidad y las buenas prácticas de memoria y de ANR de este sprint.

### 1.4. Funcionalidades core

A continuación, se presenta el resumen de las funcionalidades principales de la aplicación Vinilos móvil. La columna Sprint indica cuándo se implementa cada una. En este sprint se prueban las del Sprint 3 y las de los sprints 1 y 2 se vuelven a probar como regresión.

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

La aplicación mantiene el patrón MVVM (Model-View-ViewModel) con Repository y Service Adapter de los sprints anteriores, con las mismas capas y responsabilidades. La última columna dice qué cambia en cada capa con este sprint.

| Capa | Responsabilidad | Qué cambia en el Sprint 3 |
|---|---|---|
| View | Presenta las pantallas y captura las acciones del usuario. | Pantallas nuevas del detalle de coleccionista, Agregar premio, Crear premio y Agregar álbum. Las pantallas existentes reciben las mejoras de accesibilidad, como descripciones de contenido, áreas táctiles y contraste. |
| ViewModel | Coordina las acciones de la interfaz y administra el estado que se presenta, como carga, resultados y errores. | Un ViewModel por cada pantalla nueva. Lo que el usuario elige o escribe se conserva al girar la pantalla y al volver de otra pantalla. |
| Model | Representa los datos que utiliza la aplicación, como álbumes, artistas y coleccionistas. | Se agregan los premios con su organización y descripción, la fecha en que un artista recibe un premio y el detalle del coleccionista con sus artistas favoritos, sus álbumes con precio y estado y sus comentarios. |
| Repository | Centraliza el acceso a los datos y desacopla el ViewModel de la fuente de información. | Se agregan las operaciones para crear un premio, asociarlo a un artista y asociar un álbum a un artista, y la consulta del detalle de un coleccionista. Al guardar, se olvida lo que estaba en memoria del artista afectado para que el detalle muestre el cambio. |
| Service Adapter | Encapsula las solicitudes HTTP al backend REST y convierte las respuestas en modelos de la app. | Llamadas nuevas para consultar el detalle de un coleccionista, consultar y crear premios, asociar un premio a un músico o a una banda y asociar un álbum a un músico o a una banda. |
| Backend y base de datos | Procesan las solicitudes, aplican las reglas de negocio y almacenan la información. | Sin cambios. |

![Diagrama de arquitectura](https://github.com/user-attachments/assets/d399f66a-953c-497a-af05-0cabfe5ef417)

El diagrama general sigue siendo válido. Las historias nuevas de premios y álbumes modifican el detalle de artista de HU04, y por eso esa historia es la que más se vigila en la regresión. El detalle de las clases, paquetes y componentes de esta iteración está en [Diseño arquitectónico · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Diseño-arquitectónico-·-Sprint-3).

### 1.6. Diagrama de contexto

El diagrama de contexto se mantiene igual. La aplicación se ve como un solo sistema (aplicación móvil y backend juntos) que interactúa con dos tipos de usuarios, Visitantes y Coleccionistas. Los coleccionistas reciben la misma información que los visitantes y además pueden realizar agregaciones entre álbumes, artistas y premios.

En este sprint se prueban las agregaciones que faltaban, crear un premio, asociar un premio a un artista y asociar un álbum a un artista. Con ellas quedan cubiertas todas las agregaciones del diagrama.

![Diagrama de contexto](https://github.com/user-attachments/assets/93ff762f-b45a-45e5-a3e5-c69f7faf2df1)

### 1.7. Modelo de datos

El modelo de datos se mantiene igual, porque la API REST no cambia. Gira en torno a los artistas (performer), que pueden ser solistas (Musician) o bandas (Band). Un músico puede pertenecer a una banda a través de bandId. Los artistas y los álbumes tienen una relación de muchos a muchos, cada álbum tiene sus canciones (track) y los artistas reciben premios (prize y performer_prize). Los coleccionistas (collector) tienen álbumes en su colección, comentarios y artistas favoritos.

Lo nuevo en este sprint son las partes del modelo que tocan las pruebas.

| Historia | Partes del modelo que se prueban |
|---|---|
| HU06 | collector con sus artistas favoritos (performer), su colección (collector_album, con precio y estado) y sus comentarios (comment, con su calificación y el álbum comentado) |
| HU13 | prize, que se crea con su nombre, su organización y su descripción |
| HU14 | performer_prize, que une un premio con un músico o una banda en una fecha. Un artista puede recibir el mismo premio en fechas distintas |
| HU15 | la relación entre performer y album, que se crea desde el artista. Si el artista es una banda, reemplaza a los intérpretes que tenía el álbum |

![Modelo de datos](https://github.com/user-attachments/assets/97321d49-e95a-4742-93e0-d744e8f136b9)

### 1.8. Modelo de GUI

El mapa de navegación se mantiene igual, porque desde el inicio incluye las pantallas de todas las historias. En este sprint se implementan y se prueban estas rutas

- Del listado de coleccionistas a su detalle, y del comentario de un coleccionista al detalle del álbum comentado (HU06).
- Agregar premio desde el detalle de un músico o de una banda (HU14).
- Crear premio nuevo desde Agregar premio, y el regreso con el premio creado listo para elegirlo (HU13).
- Agregar álbum desde el detalle de un músico o de una banda (HU15).

![Mapa de navegación](https://github.com/user-attachments/assets/e74061e9-5ba8-4332-8fa5-6760b6c5c0e5)

Las pantallas de cada historia están en los [mockups](https://vinilos-pantallas-orden-por-sprints.vercel.app?_vercel_share=mxNVzCzhtOZE1aNi0NUqRrZuiafjjVa1) y se pueden recorrer en el [prototipo navegable](https://vinilos-prototipo-navegable-versi-n.vercel.app?_vercel_share=1tji0A4sWH3YxNMTlM9zElhFWY79P4nO).

## 2. Contexto de la estrategia de pruebas

En el Sprint 3 la estrategia tiene cinco propósitos. El primero es verificar las funcionalidades nuevas, HU06, HU13, HU14 y HU15, con pruebas manuales end-to-end (E2E), pruebas automatizadas con Espresso y validaciones de integración con la API REST. El segundo es asegurar que no se inyectan daños colaterales en las historias de los sprints 1 y 2 volviendo a ejecutar sus pruebas como regresión. El tercero es buscar fallos que los escenarios planeados no cubren con pruebas de reconocimiento, aleatorias con Monkey y de exploración sistemática con Robo de Firebase Test Lab. El cuarto es revisar la accesibilidad de todas las pantallas con Accessibility Scanner, TalkBack y Lint. El quinto es perfilar el desempeño de las 12 historias en tres dispositivos físicos diferentes.

Los resultados se documentarán en la wiki de la iteración y los defectos identificados, incluidos los de accesibilidad y de desempeño, se registrarán como issues.

### 2.1. Objetivos

| ID | Objetivo |
|---|---|
| OBJ01 | Verificar durante el Sprint 3 el 100 % de los escenarios de prueba definidos para HU06, HU13, HU14 y HU15, comprobando que cumplan sus criterios de aceptación. |
| OBJ02 | Comprobar antes de finalizar el Sprint 3 que al menos el 95 % de los casos ejecutados para consultar el detalle de un coleccionista, crear premios, agregar un premio a un artista y agregar un álbum a un artista presenten los resultados esperados. |
| OBJ03 | Ejecutar como regresión el 100 % de las pruebas E2E automatizadas de las historias de los sprints 1 y 2 y confirmar que siguen pasando después de integrar las historias y las mejoras del Sprint 3. |
| OBJ04 | Validar que al menos el 95 % de los casos de integración con la API REST de las operaciones nuevas, crear un premio, asociar un premio a un artista y asociar un álbum a un artista, respondan de acuerdo con el resultado esperado, incluyendo el manejo de errores. |
| OBJ05 | Ejecutar pruebas de reconocimiento aleatorias con Monkey y de exploración sistemática con Robo, y terminar el sprint sin cierres inesperados ni ANR sin corregir. |
| OBJ06 | Revisar con Accessibility Scanner, TalkBack y Lint el 100 % de las pantallas de las 12 historias, en los dos roles, y corregir antes del cierre los hallazgos que impiden usar una función. |
| OBJ07 | Perfilar antes del cierre del Sprint 3 el consumo de CPU, memoria, red y el tiempo de arranque y de dibujo de las 12 historias en tres dispositivos físicos y documentar el análisis. |
| OBJ08 | Registrar durante el Sprint 3 el 100 % de los defectos identificados en las pruebas funcionales, de regresión, de reconocimiento, de accesibilidad y de desempeño como issues del repositorio, con su descripción, los pasos para reproducirlos y la evidencia disponible. |

Los porcentajes anteriores son metas de la estrategia y no resultados ya obtenidos.

### 2.2. Duración de la iteración de pruebas

La estrategia se organiza en etapas que se desarrollan a lo largo de las dos semanas del Sprint 3, del 16 al 29 de noviembre de 2026. Algunas actividades se solapan para aprovechar el tiempo disponible.

Los días y las horas de esta sección son una planeación y no corresponden necesariamente a la ejecución real. Si una historia se termina antes, sus pruebas pueden adelantarse y las etapas pueden acortarse o solaparse más de lo indicado. Las fechas reales de cada ejecución quedan en los resultados de pruebas del sprint.

#### 2.2.1. Descubrimiento y planeación

Se revisan las historias del Sprint 3, sus criterios de aceptación y los riesgos funcionales, sobre todo los de las operaciones que modifican información, como asociar un premio en una fecha o asociar un álbum a una banda, que reemplaza a sus intérpretes. También se identifican las pantallas con más riesgo de accesibilidad, como los formularios, los selectores de fecha y las listas con imágenes.

Se realiza entre los días 1 y 2, con un esfuerzo estimado de 10 horas/hombre.

#### 2.2.2. Diseño del plan de pruebas

Se definen los escenarios y casos de prueba de las historias nuevas, relacionados con sus criterios de aceptación, con condiciones exitosas, datos límite y respuestas de error. Se definen los parámetros de Monkey y de Robo, la lista de revisión de accesibilidad y el recorrido que se va a perfilar en cada historia nueva.

Se realiza entre los días 2 y 4, con un esfuerzo estimado de 18 horas/hombre.

#### 2.2.3. Preparación de datos y entornos

Se preparan los datos de los escenarios nuevos, como coleccionistas con y sin favoritos, álbumes o comentarios, artistas sin premios ni álbumes, premios ya recibidos por un artista y álbumes con y sin intérpretes. Se instalan Accessibility Scanner y TalkBack en el emulador Medium Phone y en el POCO F8 Pro, se prepara el proyecto de Firebase Test Lab para Robo y se configuran los dispositivos para el perfilamiento.

Se realiza entre los días 3 y 5, con un esfuerzo estimado de 8 horas/hombre.

#### 2.2.4. Ejecución de pruebas funcionales

Se ejecutan los escenarios manuales E2E y las pruebas automatizadas con Espresso de las historias nuevas. Los defectos encontrados se registran como issues con evidencia suficiente para reproducirlos.

Se realiza entre los días 5 y 11, con un esfuerzo estimado de 28 horas/hombre.

#### 2.2.5. Revisión de accesibilidad

Se revisa cada pantalla de las 12 historias con Accessibility Scanner, se recorren los flujos principales con TalkBack y se ejecuta Lint con sus reglas de accesibilidad. Lo que se corrige se vuelve a revisar. El método se describe en la sección 2.7.

Se realiza entre los días 6 y 12, con un esfuerzo estimado de 12 horas/hombre.

#### 2.2.6. Pruebas de reconocimiento

Se ejecuta primero Monkey en los siete emuladores de las pruebas E2E, y después Robo en los dispositivos de Firebase Test Lab, cuando las historias nuevas ya están integradas en develop. El método se describe en la sección 2.6.

Se realiza entre los días 8 y 12, con un esfuerzo estimado de 10 horas/hombre.

#### 2.2.7. Perfilamiento y análisis de desempeño

Se mide el consumo de recursos de cada historia en los tres dispositivos físicos con la versión que se va a entregar. El método se describe en la sección 2.8.

Se realiza entre los días 9 y 12, con un esfuerzo estimado de 14 horas/hombre.

#### 2.2.8. Regresión y cierre

Se vuelven a ejecutar las pruebas de las 12 historias después de corregir los defectos funcionales, de reconocimiento y de accesibilidad, y se documentan los resultados finales de la iteración.

Se realiza entre los días 13 y 14, con un esfuerzo estimado de 12 horas/hombre.

#### 2.2.9. Resumen de la estrategia y esfuerzo

| Etapa | Duración | Esfuerzo (horas/hombre) |
|---|---|---:|
| Descubrimiento y planeación | Días 1 a 2 | 10 |
| Diseño del plan y casos de prueba | Días 2 a 4 | 18 |
| Preparación de datos y entornos | Días 3 a 5 | 8 |
| Ejecución de pruebas funcionales (manuales y Espresso) | Días 5 a 11 | 28 |
| Revisión de accesibilidad | Días 6 a 12 | 12 |
| Pruebas de reconocimiento | Días 8 a 12 | 10 |
| Perfilamiento y análisis de desempeño | Días 9 a 12 | 14 |
| Regresión y cierre | Días 13 a 14 | 12 |
| Total | 2 semanas (14 días) | 112 |

### 2.3. Presupuesto de pruebas

Los valores de esta sección corresponden a estimaciones presupuestales del documento y deben entenderse como supuestos de planificación, no como gastos efectivamente incurridos.

#### 2.3.1. Recursos humanos

| Rol | Cantidad | Capacidad (horas por semana) | Total de horas en 2 semanas |
|---|---:|---:|---:|
| QA Lead / Coordinador de pruebas | 1 | 14 | 28 |
| QA Automation Engineer (Espresso) | 2 | 28 en total (14 por persona) | 56 |
| QA Accessibility y Performance Tester | 1 | 14 | 28 |
| Total | 4 | 56 | 112 |

En este sprint el cuarto rol combina la revisión de accesibilidad, las pruebas de reconocimiento y el perfilamiento en los dispositivos físicos. La capacidad sube de 12 a 14 horas por persona a la semana por las dos actividades nuevas.

| Recurso | Cantidad | Precio por hora (USD) | Horas por semana | Horas totales | Costo total (USD) |
|---|---:|---:|---:|---:|---:|
| Ingeniería de software / QA | 4 | $55,00 | 56 | 112 | $6.160,00 |

#### 2.3.2. Recursos computacionales

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Infraestructura cloud (API de BackVynils en Replit y ejecución de pruebas en GitHub Actions) | Mes | $50,00 | 1 mes | $50,00 |
| Computador personal | Hora | $2,00 | 112 horas | $224,00 |
| Firebase Test Lab, dispositivos físicos (plan gratuito) | Ejecución por dispositivo | $0,00 | 2 dispositivos Samsung para la regresión y 5 dispositivos para Robo | $0,00 |
| Teléfonos físicos del equipo (POCO F8 Pro, Samsung Galaxy S23 Ultra y Redmi Note 9S) | Dispositivo | $0,00 | 3 dispositivos para el perfilamiento, y el POCO F8 Pro también para la accesibilidad | $0,00 |
| Accessibility Scanner y TalkBack | Licencia | $0,00 | Aplicaciones gratuitas de Google | $0,00 |
| Total |  |  |  | $274,00 |

#### 2.3.3. Recursos económicos para la contratación de servicios o personal

Se contempla como supuesto la contratación de un servicio externo de pruebas de accesibilidad, para que una persona que usa TalkBack a diario recorra la app y dé una perspectiva que el equipo no tiene. Se propone un tester externo de Tech Mahindra Colombia. La contratación y el precio deben confirmarse antes de tratarse como recursos comprometidos.

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Tester externo de accesibilidad (Tech Mahindra) | Día | $440,00 | 1 día | $440,00 |
| Total |  |  |  | $440,00 |

#### 2.3.4. Consolidado de costos

Los valores en COP usan la misma tasa de los sprints anteriores, de 4.000 COP por dólar.

| Tipo de recurso | Costo total (USD) | Costo total (COP) |
|---|---:|---:|
| Recursos humanos | $6.160,00 | $24.640.000 |
| Recursos computacionales | $274,00 | $1.096.000 |
| Outsourcing | $440,00 | $1.760.000 |
| Total | $6.874,00 | $27.496.000 |

![Distribución de gastos en porcentaje](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-distribucion-gastos.png)

### 2.4. TNT (técnicas, niveles y tipos de pruebas)

| Fase de la estrategia | Nivel | Tipo | Técnica | Objetivo |
|---|---|---|---|---|
| Descubrimiento y planificación | Sistema | Funcional | Exploración manual guiada de las pantallas nuevas, detalle de coleccionista, Agregar premio, Crear premio y Agregar álbum. | OBJ01 |
| Diseño de pruebas | Sistema | Funcional | Partición de equivalencia y valores límite para coleccionistas sin favoritos, álbumes ni comentarios, artistas sin premios ni álbumes, premios ya recibidos, campos vacíos o muy largos, fechas límite, bandas con álbumes de otros intérpretes, errores de la API y ausencia de conexión. | OBJ01, OBJ04 |
| Ejecución de pruebas | Sistema | Funcional | Pruebas E2E manuales y automatizadas con Espresso de las historias nuevas (sección 2.5), con aserciones sobre la interfaz y sobre lo que queda guardado en la API, por ejemplo que el premio o el álbum agregado aparezca al volver a consultar el artista. | OBJ01, OBJ02, OBJ04, OBJ08 |
| Ejecución de pruebas | Sistema | Reconocimiento aleatorio | Monkey por ADB con semilla fija sobre la app instalada, en los siete emuladores de las pruebas E2E (sección 2.6). | OBJ05, OBJ08 |
| Ejecución de pruebas | Sistema | Reconocimiento sistemático | Robo de Firebase Test Lab en cinco dispositivos físicos, una vez por rol (sección 2.6). | OBJ05, OBJ08 |
| Ejecución de pruebas | Sistema | Accesibilidad | Accessibility Scanner en cada pantalla, recorridos con TalkBack, texto al 200 % y modo oscuro (sección 2.7). | OBJ06, OBJ08 |
| Ejecución de pruebas | Código | Estático | Lint de Android con las reglas de accesibilidad, como imágenes sin descripción, campos sin etiqueta y vistas táctiles sin acción accesible, además de las de desempeño. | OBJ06, OBJ07 |
| Perfilamiento y análisis | Sistema | Desempeño | Perfilamiento con el Profiler de Android Studio (CPU, memoria, red y fluidez) en tres dispositivos físicos conectados por USB (sección 2.8). | OBJ07, OBJ08 |
| Regresión y cierre | Sistema | Regresión | Reejecución de la suite Espresso completa de las 12 historias en los emuladores, en GitHub Actions y en Firebase Test Lab después de las correcciones, antes de integrar o liberar la versión. | OBJ03 |

Las pruebas se ejecutan en los mismos emuladores y dispositivos Samsung de Firebase Test Lab definidos en el Sprint 1, y Robo usa además otros tres dispositivos físicos de Test Lab. Para el perfilamiento se suman tres teléfonos físicos del equipo conectados por USB, y uno de ellos, el POCO F8 Pro, también se usa en la revisión de accesibilidad. Las pruebas que crean información en la API, como premios, entregas de premios o álbumes asociados, usan datos propios y los borran al terminar para que una ejecución no afecte a la siguiente.

### 2.5. Pruebas E2E

Las pruebas van en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/main/app/src/androidTest/java/com/equipo2/vinilos), en una carpeta por historia, como las de los sprints anteriores.

#### 2.5.1. Historias nuevas

| Historia | Escenarios E2E | Responsable |
|---|---|---|
| HU06 · Consultar detalle de un coleccionista | Detalle desde el listado con sus iniciales, su nombre y la cantidad de álbumes, teléfono y correo, artistas favoritos con su imagen o sus iniciales, colección con el precio y el estado de cada álbum, comentarios con su calificación, navegación del comentario al detalle del álbum, mensajes cuando no hay favoritos, álbumes o comentarios, carga, error con reintento y regreso con la flecha y con la barra inferior | Juan Felipe Quiñonez |
| HU13 · Crear premios | Opción Crear premio nuevo desde Agregar premio, formulario con nombre, organización y descripción, campos obligatorios marcados, errores de los campos vacíos o inválidos, progreso al guardar sin envíos duplicados, regreso a Agregar premio con el premio nuevo listo para elegirlo y guardado en la API, error al guardar conservando lo escrito y Cancelar sin guardar | Jesus Sebastian Gomez |
| HU14 · Agregar un premio a un artista | Botón Agregar premio solo para el coleccionista, listado de premios con su organización, premios ya recibidos con sus fechas y que se pueden agregar otra vez, errores al guardar sin premio ni fecha, selector de fecha, premio agregado primero en el detalle marcado como nuevo con su aviso y guardado en la API, a un músico y a una banda, Cancelar y Atrás sin agregar, giro de pantalla conservando lo elegido, descripción del artista que sigue expandida al volver, carga, sin premios, error con reintento, guardando sin envíos duplicados, sin conexión o error del servidor al guardar conservando lo elegido y artista o premio que ya no existe | Juan Pablo Vargas |
| HU15 · Agregar un álbum a un artista | Botón Agregar álbum solo para el coleccionista, listado de álbumes con su portada, año, género e intérpretes, álbumes ya asociados deshabilitados al final, buscador por álbum o intérprete con su cantidad de resultados y sin coincidencias, aviso y confirmación de reemplazo cuando el artista es una banda, mensaje Elige un álbum, guardando sin envíos duplicados, álbum agregado primero en el carrusel marcado como nuevo con su aviso y guardado en la API, sin álbumes disponibles, error con reintento conservando la selección y Cancelar sin guardar | Juan David Zea |

#### 2.5.2. Regresión

Se vuelven a ejecutar sin cambios las pruebas E2E de los sprints 1 y 2, descritas en sus resultados ([Sprint 1](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-1) y [Sprint 2](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-2)). Si una mejora de accesibilidad cambia lo que una prueba espera, por ejemplo un texto o una descripción de contenido, se ajusta la prueba y se explica en los resultados.

| Historia | Lo que cubren sus pruebas | Responsable |
|---|---|---|
| HU01 · Consultar catálogo de álbumes | Catálogo con portada, nombre e intérpretes, cantidad de álbumes, carga, lista vacía, error con reintento y apertura del detalle | Juan David Zea |
| HU02 · Consultar detalle de un álbum | Datos del álbum, tracks, intérpretes y comentarios, Ver más de la descripción, carga, error con reintento y regreso | Jesus Sebastian Gomez |
| HU03 · Consultar listado de artistas | Listado con los filtros Todos, Músicos y Bandas, carga, lista vacía, error con reintento y apertura del detalle | Juan Felipe Quiñonez |
| HU07 · Crear un álbum | Botón solo para el coleccionista, formulario con sus validaciones, selector de fecha, álbum guardado con su aviso y en la API, error al guardar conservando lo escrito y Cancelar | Juan Pablo Vargas |
| HU04 · Consultar detalle de un artista | Detalle de un músico y de una banda, navegación entre músico y banda, álbumes y premios con su cantidad, mensajes sin datos, Ver más, carga, error con reintento y regreso. Es la historia más expuesta, porque HU14 y HU15 agregan elementos a su pantalla | Juan Felipe Quiñonez |
| HU05 · Consultar listado de coleccionistas | Listado con su cantidad, nombre, correo y cantidad de álbumes, carga, lista vacía, error con reintento y navegación entre las secciones. Con HU06 se agrega la apertura del detalle | Jesus Sebastian Gomez |
| HU08 · Asociar tracks con un álbum | Botón solo para el coleccionista, errores de los campos, track agregado al final como nuevo con su aviso y en la API, giro de pantalla y error al guardar conservando lo escrito | Juan Pablo Vargas |
| HU12 · Agregar músicos a una banda | Botón solo para el coleccionista, listado de músicos con su estado, buscador, confirmación al cambiar de banda, integrante nuevo marcado con su aviso y error con reintento conservando la selección | Juan David Zea |

Además de las pruebas automatizadas, cada escenario nuevo se recorre a mano en el emulador de API 21 y en uno reciente, en vertical y en horizontal, y en modo claro y oscuro.

### 2.6. Pruebas de reconocimiento

Las pruebas de reconocimiento buscan cierres inesperados, ANR y pantallas que se rompen en caminos que nadie planeó. Se hacen de dos formas, aleatorias con Monkey y de exploración sistemática con Robo. Monkey se ejecuta primero, en los emuladores, y los fallos que encuentre se corrigen antes de usar las ejecuciones de Robo, que son limitadas.

#### 2.6.1. Aleatorias con Monkey

Monkey se ejecuta por ADB sobre la app instalada en modo release, limitado al paquete de la app, con los porcentajes de eventos por defecto, 5.000 eventos y 150 ms entre eventos para que la app alcance a responder. Cada ejecución usa una semilla fija, así un fallo se puede repetir con la misma secuencia de eventos. Se usan los mismos siete emuladores de las pruebas E2E, desde Android 5.0 hasta Android 17, con pantallas de distintos tamaños y uno con la fuente al 130 %.

| Emulador | Android | Pantalla | Semillas | Eventos por semilla |
|---|---|---|---|---:|
| Emulador Nexus 6 | 5.0 (API 21) | 1440 × 2560 | 2026 y 3001 | 5.000 |
| Emulador Nexus 5 | 7.0 (API 24) | 1080 × 1920 | 2026 y 3001 | 5.000 |
| Emulador Nexus 4 | 8.0 (API 26) | 768 × 1280 | 2026 y 3001 | 5.000 |
| Emulador | 9 (API 28) | 1080 × 2340 | 2026 y 3001 | 5.000 |
| Emulador Pixel 3a con fuente al 130 % | 11 (API 30) | 1080 × 2220 | 2026 y 3001 | 5.000 |
| Emulador Galaxy A | 13 (API 33) | 720 × 1600 | 2026 y 3001 | 5.000 |
| Emulador Medium Phone | 17 (API 37) | 1080 × 2400 | 2026 y 3001 | 5.000 |

Monkey empieza en la selección de rol, así que puede terminar en cualquiera de los dos. Monkey se detiene si la app se cierra o deja de responder, y en ese caso se guarda la semilla, el número del evento y el registro del sistema para reproducirlo. Al terminar se revisa el registro buscando FATAL EXCEPTION y ANR, y se compara la API antes y después, porque Monkey puede crear álbumes, tracks o premios al tocar los botones de guardar. Lo que haya creado se borra.

#### 2.6.2. Exploración sistemática con Robo

Robo de Firebase Test Lab recorre la interfaz de forma metódica, toca cada elemento que encuentra, llena los campos y arma un grafo con las pantallas y las acciones que exploró. Se ejecuta en cinco dispositivos físicos de Test Lab, los dos Samsung de los sprints anteriores y tres más elegidos para cubrir otras versiones de Android, otros fabricantes y una pantalla grande.

| Dispositivo | Tipo | Android |
|---|---|---|
| Samsung Galaxy A10 | Teléfono de gama baja | 10 (API 29) |
| Samsung Galaxy S24 | Teléfono de gama alta | 14 (API 34) |
| Motorola moto e20 | Teléfono de gama baja de otro fabricante | 11 (API 30) |
| Google Pixel 11 | Teléfono con la versión más reciente | 17 (API 37) |
| Lenovo Tab M11 | Tableta | 15 (API 35) |

En cada dispositivo se hacen dos ejecuciones de 5 minutos, una por rol, sin credenciales ni vínculos directos, porque la app no los tiene. El rol se elige con directivas de Robo, que le dicen qué hacer con un elemento de la pantalla. Así llega a las pantallas del coleccionista, como Crear álbum, Agregar premio o Agregar álbum, que con el rol de visitante no aparecen.

| Ejecución | Directiva | Elemento |
|---|---|---|
| Rol coleccionista | Hacer clic | collectorButton, el botón para entrar como coleccionista |
| Rol coleccionista | Omitir | roleChip, el menú para cambiar de rol |
| Rol visitante | Hacer clic | visitorButton, el botón para entrar como visitante |
| Rol visitante | Omitir | roleChip, el menú para cambiar de rol |

Cada ejecución empieza con la app recién instalada, así que la selección de rol siempre es la primera pantalla. Omitir el menú de rol evita que Robo cambie de rol en medio de la ejecución y mezcle las dos exploraciones. Ese menú lo cubre Monkey. Los campos de los formularios los llena Robo con sus propios valores.

El plan gratuito de Test Lab permite cinco pruebas al día en dispositivos físicos, así que las ejecuciones se reparten en dos días, el primero con el rol de coleccionista en los cinco dispositivos y el segundo con el de visitante. La regresión de Espresso en los dispositivos Samsung se hace en otro día. Como Robo llena formularios y toca Guardar, después de cada día se compara la API con su estado anterior y se borra lo que haya creado.

De cada ejecución se guardan el grafo de pantallas, el video, el registro del sistema y las pestañas de rendimiento y de accesibilidad que entrega Test Lab. Lo que encuentre la pestaña de accesibilidad se suma a la revisión de la sección 2.7.

### 2.7. Revisión de accesibilidad

La revisión busca que cualquier persona pueda usar la app, también quien no ve bien la pantalla, usa un lector de pantalla o tiene dificultad para tocar elementos pequeños. Se apoya en las pautas WCAG 2.2 y en las recomendaciones de accesibilidad de Android.

#### 2.7.1. Herramientas

| Herramienta | Qué se revisa | Dónde |
|---|---|---|
| Accessibility Scanner | Cada pantalla de las 12 historias en sus estados de datos, vacío y error, en los dos roles y en modo claro y oscuro. Los formularios se revisan grabando el flujo completo | Emulador Medium_Phone_API_37.0 y POCO F8 Pro |
| TalkBack | El flujo principal de cada historia, de principio a fin, solo con gestos de TalkBack | Emulador Medium_Phone_API_37.0 y POCO F8 Pro |
| Lint de Android | Las reglas de accesibilidad sobre los layouts y el código | Android Studio y GitHub Actions |
| Ajustes del sistema | Fuente al 200 %, tamaño de pantalla al máximo y modo oscuro | Emulador Medium_Phone_API_37.0 y emulador de 360 dp |
| Robo de Firebase Test Lab | Pestaña de accesibilidad de cada ejecución (sección 2.6.2) | Los cinco dispositivos de Robo |

#### 2.7.2. Criterios

| Aspecto | Criterio de aceptación |
|---|---|
| Contraste | Al menos 4,5 a 1 entre el texto y su fondo, y 3 a 1 para el texto grande y para los íconos y bordes de los controles (WCAG 1.4.3 y 1.4.11), en modo claro y oscuro |
| Tamaño de las áreas táctiles | Al menos 48 × 48 dp en todo lo que se puede tocar, como recomienda Android, con espacio suficiente entre controles vecinos |
| Descripción de los elementos | Cada imagen e ícono que transmite información o se puede tocar tiene una descripción, y las imágenes decorativas se ignoran |
| Etiquetas de los campos | Cada campo de los formularios anuncia su nombre, si es obligatorio y su mensaje de error |
| Lectura con TalkBack | El orden de lectura sigue el orden visual, cada elemento de una lista se lee como una sola unidad y los avisos de éxito o error se anuncian sin mover el foco |
| Texto ampliado | Con la fuente al 200 % no hay texto cortado ni encimado y se puede llegar a todos los botones (WCAG 1.4.4) |
| Uso del color | Ninguna información depende solo del color, como el estado Activo o Inactivo de un álbum o la marca de nuevo (WCAG 1.4.1) |

Cada hallazgo se clasifica como alto si impide usar una función, medio si la dificulta y bajo si es una mejora. Los altos se corrigen dentro del sprint y todos se registran como issues con la captura de Accessibility Scanner.

#### 2.7.3. Reporte

Los resultados se presentan en [Análisis de accesibilidad · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Análisis-de-accesibilidad-·-Sprint-3), por pantalla, con las capturas de Accessibility Scanner antes y después de corregir. Las prácticas que se aplicaron en el código se describen en [Buenas prácticas · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Buenas-prácticas-·-Sprint-3).

### 2.8. Análisis de desempeño

El análisis de desempeño busca conocer cuántos recursos consume cada una de las 12 historias en dispositivos reales con la versión que se entrega, y confirmar que las historias nuevas y los cambios del sprint no empeoran lo que se logró con las optimizaciones del Sprint 2.

#### 2.8.1. Dispositivos

Se usan los mismos tres teléfonos físicos del Sprint 2, de gamas y versiones de Android diferentes, conectados por USB. Los recorridos se ejecutan por ADB, las trazas se graban con Perfetto y las trazas y los volcados de memoria se abren en el Profiler de Android Studio.

| Dispositivo | Gama | Android | Herramienta |
|---|---|---|---|
| POCO F8 Pro | Alta | 16 (API 36) | ADB y Perfetto por USB, trazas abiertas en el Profiler de Android Studio |
| Samsung Galaxy S23 Ultra | Alta | 16 (API 36) | ADB y Perfetto por USB, trazas abiertas en el Profiler de Android Studio |
| Redmi Note 9S | Media | 11 (API 30) | ADB y Perfetto por USB, trazas abiertas en el Profiler de Android Studio |

Los emuladores se usan solo como apoyo para repetir una medición rápida. Las conclusiones se sacan de los dispositivos físicos.

#### 2.8.2. Métricas y criterios

Las métricas y los criterios son los mismos del Sprint 2.

| Métrica | Herramienta | Criterio de aceptación |
|---|---|---|
| Tiempo de arranque en frío y en caliente | am start de ADB, 10 repeticiones | Arranque en frío menor a 5 s y en caliente menor a 1,5 s, los umbrales de [Android vitals](https://developer.android.com/topic/performance/vitals/launch-time) |
| Uso de CPU y trabajo del hilo principal | Traza del sistema con Perfetto, abierta en el Profiler, y tiempo de CPU del hilo principal | Ninguna tarea del hilo principal llega a 5 s, el tiempo con el que Android muestra un ANR |
| Memoria (montón de Java y Kotlin, nativa y total) | dumpsys meminfo de ADB y volcado del montón abierto en el Profiler | El volcado al final del recorrido no muestra fugas, es decir actividades ni fragments retenidos |
| Red (peticiones y datos descargados) | Registro de cada petición y de cada imagen en la versión de depuración | Volver a una pantalla ya consultada no repite la petición, salvo al recargar o después de guardar un cambio que la afecta |
| Fluidez de las pantallas durante el recorrido | gfxinfo de ADB, que cuenta los cuadros que no llegan a tiempo al refresco de la pantalla | Menos del 10 % de cuadros lentos (8,3 ms a 120 Hz y 16,7 ms a 60 Hz) y ningún cuadro congelado (más de 700 ms, el umbral de Android vitals) |

#### 2.8.3. Recorrido de cada historia

Las historias de los sprints 1 y 2 conservan el recorrido del Sprint 2, así sus resultados se pueden comparar. Las del Sprint 3 tienen un recorrido nuevo.

| Historia | Sprint | Recorrido que se perfila |
|---|---|---|
| HU01 | 1 | Abrir la app, cargar el catálogo y desplazarlo hasta el final y de vuelta |
| HU02 | 1 | Abrir un álbum desde el catálogo, ver sus tracks y comentarios, volver y abrirlo otra vez |
| HU03 | 1 | Abrir Artistas, cambiar entre los filtros y desplazar la lista |
| HU07 | 1 | Entrar como coleccionista, llenar el formulario de Crear álbum y guardarlo |
| HU04 | 2 | Abrir el detalle de una banda, pasar a uno de sus integrantes y volver |
| HU05 | 2 | Abrir Coleccionistas y desplazar la lista |
| HU08 | 2 | Abrir un álbum, agregar un track y verlo en la lista |
| HU12 | 2 | Abrir una banda, buscar un músico, agregarlo y verlo entre los integrantes |
| HU06 | 3 | Abrir un coleccionista con favoritos, álbumes y comentarios, desplazar su detalle, abrir el álbum de un comentario y volver |
| HU13 | 3 | Entrar como coleccionista, abrir Agregar premio desde un músico, crear un premio nuevo y verlo listo para elegirlo |
| HU14 | 3 | Abrir un músico, elegir un premio y la fecha de hoy, guardar y verlo primero entre sus premios |
| HU15 | 3 | Abrir un músico, buscar un álbum, agregarlo y verlo primero en su carrusel de álbumes |

#### 2.8.4. Método

- Se mide la versión release de la app, con R8 activado como la que se entrega, marcada como perfilable para que el Profiler pueda conectarse sin modo de depuración. Las peticiones de red y el volcado de memoria se toman en un recorrido aparte con la versión de depuración, que es la que permite registrarlos.
- Los recorridos se ejecutan automáticamente por ADB, con los mismos toques y desplazamientos en cada repetición, y cada repetición empieza con la app recién instalada, sin datos ni caché guardados. Cada historia se repite tres veces y se reporta la mediana.
- Al terminar cada recorrido se comprueba que quedó donde debía, en la pantalla y en la API, y que no se volvió a pedir un listado que ya estaba cargado, para descartar las mediciones de un recorrido que se desvió.
- Cada recorrido se mide con la misma versión de la API y los mismos datos, con la pantalla encendida y sin otras apps abiertas. Lo que crean HU07, HU08, HU12, HU13, HU14 y HU15 se borra después de cada repetición. Los premios y los álbumes que usan HU14 y HU15 los crea la preparación del recorrido, así nunca se tocan los datos reales de los artistas.
- Las historias de los sprints 1 y 2 se comparan con la medición de la versión optimizada del Sprint 2 en el mismo teléfono. Las del Sprint 3 se comparan con los criterios de la sección 2.8.2.
- De cada medición se guardan las capturas del Profiler, las trazas del sistema, los volcados de memoria, el video del recorrido y los registros de ADB.

#### 2.8.5. Reporte

Los resultados se presentan en [Perfilamiento · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-3), con una tabla por historia y por dispositivo, las capturas del Profiler y la interpretación de cada resultado. Las micro-optimizaciones del sprint se detallan en [Micro-optimizaciones · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-3). Si una métrica no cumple su criterio, se registra como issue con la etiqueta bug y la historia correspondiente.

### 2.9. Distribución del esfuerzo

La primera semana se concentra en descubrimiento, diseño, preparación de datos y entornos, las primeras ejecuciones de las historias terminadas y el inicio de la revisión de accesibilidad. La segunda se dedica a las pruebas de las historias restantes, las pruebas de reconocimiento, el perfilamiento y la regresión de las 12 historias.

![Distribución por semanas](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint3-distribucion-semanas.png)

Como en la sección 2.2, la distribución es planeada y puede acelerarse según el avance real de las historias.

| Semana | Actividad principal | Fase | TNT relacionado | Recursos asignados | Horas estimadas | Costo de recursos humanos (USD) | Costo de outsourcing (USD) | Costo total semanal (USD) |
|---|---|---|---|---|---:|---:|---:|---:|
| 1 (16 al 22 de noviembre) | Exploración manual, diseño de escenarios E2E de HU06, HU13, HU14 y HU15, preparación de datos y dispositivos, primeras ejecuciones automatizadas y primeras revisiones de accesibilidad. | Planificación, diseño, preparación, ejecución y accesibilidad | Exploración guiada, particiones de equivalencia, Espresso y Accessibility Scanner | 4 integrantes de QA | 56 | $3.080,00 | $0,00 | $3.080,00 |
| 2 (23 al 29 de noviembre) | Ejecución de las historias restantes, Monkey y Robo, recorridos con TalkBack, perfilamiento de las 12 historias, sesión de accesibilidad externa, regresión y cierre. | Ejecución, reconocimiento, accesibilidad, perfilamiento, regresión y cierre | E2E manual, Espresso, Monkey, Robo, TalkBack, Profiler y regresión | 4 integrantes de QA y un tester externo por un día | 56 | $3.080,00 | $440,00 | $3.520,00 |
| Total |  |  |  |  | 112 | $6.160,00 | $440,00 | $6.600,00 |

El costo semanal anterior incluye recursos humanos y outsourcing, pero no los $274 USD de recursos computacionales. Por ello, el total de $6.600 USD de esta tabla no equivale al consolidado general de $6.874 USD.

| Tipo de esfuerzo | Horas | Porcentaje |
|---|---:|---:|
| Descubrimiento, diseño y preparación | 36 | 32 % |
| Ejecución funcional | 28 | 25 % |
| Revisión de accesibilidad | 12 | 11 % |
| Pruebas de reconocimiento | 10 | 9 % |
| Perfilamiento y análisis de desempeño | 14 | 12 % |
| Regresión y cierre | 12 | 11 % |

| Modalidad | Porcentaje estimado |
|---|---:|
| Automatizadas | 55 % |
| Manuales | 45 % |

La parte manual sube respecto al Sprint 2 por la revisión de accesibilidad con TalkBack y con Accessibility Scanner.

Los resultados de la ejecución del Sprint 3, con sus evidencias, estarán en [Resultados de pruebas · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-3).
