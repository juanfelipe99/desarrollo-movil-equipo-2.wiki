## 1. Aplicación bajo pruebas

### 1.1. Nombre de la aplicación

Vinilos móvil

### 1.2. Versión

1.0

### 1.3. Descripción

Vinilos móvil es una aplicación para dispositivos Android que permite consultar información sobre álbumes musicales y artistas, así como explorar las colecciones de los usuarios registrados. La aplicación contempla dos roles: usuario visitante, orientado a la consulta del catálogo musical, y coleccionista, que además puede crear álbumes, asociarles tracks, agregar músicos a una banda, crear premios y asociar premios y álbumes a los artistas.

### 1.4. Funcionalidades core

A continuación, se presenta el resumen de las funcionalidades principales de la aplicación Vinilos móvil.

| Funcionalidad | Prioridad | Impacto |
|---|---|---|
| HU01 · Consultar catálogo de álbumes | Alta | Permite explorar los álbumes musicales disponibles en la aplicación. |
| HU02 · Consultar información detallada de un álbum | Alta | Permite consultar la información específica de un álbum seleccionado. |
| HU03 · Consultar el listado de artistas | Alta | Permite explorar los artistas registrados en la aplicación. |
| HU04 · Consultar la información detallada de un artista | Media | Permite ampliar la información sobre un artista seleccionado. |
| HU05 · Consultar listado de coleccionistas | Media | Permite consultar los coleccionistas registrados en la aplicación. |
| HU06 · Consultar la información detallada de un coleccionista | Media | Permite conocer los gustos musicales y la información de un coleccionista. |
| HU07 · Crear un álbum | Alta | Permite al coleccionista registrar nuevos álbumes en el catálogo. |
| HU08 · Asociar tracks con un álbum | Media | Permite agregar canciones a un álbum para actualizar su información. |
| HU12 · Agregar músicos a una banda | Media | Permite agregar músicos a una banda y actualizar su información. |
| HU13 · Crear premios | Media | Permite registrar premios nuevos para luego asociarlos a los artistas. |
| HU14 · Agregar un premio a un artista | Media | Permite registrar los premios que ha recibido un artista. |
| HU15 · Agregar un álbum a un artista | Media | Permite asociar un álbum a un artista para completar su información. |

### 1.5. Diagrama de arquitectura

La aplicación sigue el patrón **MVVM (Model–View–ViewModel)** con Repository y Service Adapter, que separa la interfaz de usuario, la lógica de presentación y la representación de los datos. Esta separación facilita el mantenimiento de la aplicación Android y permite organizar las pruebas de interfaz y de integración.

- **View:** presenta las pantallas y captura las acciones del usuario.
- **ViewModel:** coordina las acciones de la interfaz y administra el estado que se presenta, como carga, resultados y errores.
- **Model:** representa los datos que utiliza la aplicación, como álbumes, artistas y coleccionistas.
- **Repository:** centraliza el acceso a los datos y desacopla el ViewModel de la fuente de información.
- **Service Adapter:** encapsula las solicitudes HTTP al backend REST y convierte las respuestas en modelos de la app.
- **Backend y base de datos:** procesan las solicitudes, aplican las reglas de negocio y almacenan la información.

<img width="720" height="900" alt="image" src="https://github.com/user-attachments/assets/d399f66a-953c-497a-af05-0cabfe5ef417" />


### 1.6. Diagrama de contexto
En el diagrama de contexto se puede visualizar la aplicación como un solo sistema (aplicación móvil y backend juntos) que interactúa con dos tipos diferentes de usuarios, Visitantes y Coleccionistas.  
 
Los coleccionistas pueden recibir la misma información que los visitantes, con la particularidad que además pueden realizar agregaciones entre álbumes, artistas y premios. 

<img width="800" height="720" alt="diagrama contexto moviles drawio" src="https://github.com/user-attachments/assets/93ff762f-b45a-45e5-a3e5-c69f7faf2df1" />


### 1.7. Modelo de datos
El modelo de Vinilos gira en torno a los artistas (performer), que pueden ser solistas (Musician) o bandas (Band). Ambos se guardan en una sola tabla y una columna type dice cuál es cada uno. Un músico puede pertenecer a una banda a través de bandId. Los artistas y los álbumes tienen una relación de muchos a muchos. Cada álbum tiene sus canciones (track), su género y su sello discográfico. Los artistas también reciben premios: prize es el catálogo de premios y performer_prize guarda cada entrega con su fecha. 

 

Del otro lado están los coleccionistas (collector). Pueden tener álbumes en su colección con precio y estado (collector_album), dejar comentarios con calificación sobre los álbumes (comment) y marcar artistas como favoritos. Así el modelo une el catálogo musical con la actividad de los coleccionistas que lo usan. 

<img width="720" height="720" alt="diagrama-modelo-datos" src="https://github.com/user-attachments/assets/97321d49-e95a-4742-93e0-d744e8f136b9" />


### 1.8. Modelo de GUI

El modelo de navegación GUI de Vinilos móvil se puede encontrar en el siguiente enlace: [Modelo de GUI](https://vinilos-pantallas-orden-por-sprints.vercel.app/?_vercel_share=mxNVzCzhtOZE1aNi0NUqRrZuiafjjVa1)

## 2. Contexto de la estrategia de pruebas

La estrategia de pruebas de Vinilos móvil busca verificar el correcto funcionamiento de la aplicación Android mediante pruebas manuales end-to-end (E2E), pruebas automatizadas con Espresso y validaciones de integración con la API REST. Se priorizarán las historias seleccionadas para el Sprint 1, verificando sus criterios de aceptación, la navegación, la integración con el backend y el manejo de errores. Los resultados se documentarán en el repositorio y los defectos identificados se registrarán como issues.

### 2.1. Objetivos

| ID | Objetivo |
|---|---|
| OBJ01 | Verificar durante el Sprint 1 el 100 % de los escenarios de prueba definidos para las historias de usuario seleccionadas, comprobando que las funcionalidades implementadas cumplan sus criterios de aceptación. |
| OBJ02 | Comprobar antes de finalizar el Sprint 1 que al menos el 95 % de los casos ejecutados para consultar el catálogo, consultar el detalle de álbumes, consultar artistas y crear un álbum presenten los resultados esperados. |
| OBJ03 | Validar durante la ejecución de las pruebas que al menos el 95 % de los casos de integración con la API REST respondan de acuerdo con el resultado esperado, incluyendo el manejo de errores. |
| OBJ04 | Ejecutar antes del cierre del Sprint 1 el 100 % de los escenarios automatizados definidos para las historias seleccionadas, utilizando Espresso y documentando sus resultados. |
| OBJ05 | Registrar durante el Sprint 1 el 100 % de los defectos identificados en las pruebas como issues del repositorio, incluyendo su descripción, los pasos para reproducirlos y la evidencia disponible. |

Los porcentajes anteriores son metas de la estrategia y no resultados ya obtenidos. El alcance de los objetivos debe limitarse a las historias seleccionadas para el Sprint 1.

### 2.2. Duración de la iteración de pruebas

La estrategia se organiza en etapas que se desarrollan a lo largo de dos semanas. Algunas actividades se solapan para aprovechar el tiempo disponible.

#### 2.2.1. Descubrimiento y planeación

Durante esta etapa se revisan las historias de usuario seleccionadas, sus criterios de aceptación y los principales riesgos funcionales. Se identifican los flujos que requieren validación manual y automatizada.

**Duración:** días 1–2.  
**Esfuerzo estimado:** 14 horas/hombre.

#### 2.2.2. Diseño del plan de pruebas

Se definen los escenarios y casos de prueba para las historias seleccionadas. Los casos se relacionan con sus respectivas historias de usuario y criterios de aceptación, e incluyen condiciones exitosas, datos límite y respuestas de error.

**Duración:** días 3–5.  
**Esfuerzo estimado:** 24 horas/hombre.

#### 2.2.3. Preparación de datos

Se preparan los datos necesarios para ejecutar los escenarios, incluyendo información que permita validar resultados exitosos, listas vacías, valores límite y respuestas de error. También se verifica la disponibilidad del entorno y la configuración necesaria para ejecutar las pruebas.

**Duración:** días 4–5.  
**Esfuerzo estimado:** 10 horas/hombre.

#### 2.2.4. Ejecución de pruebas

Se ejecutan los escenarios manuales E2E y las pruebas automatizadas con Espresso. Se verifica la navegación, la presentación de datos, la integración con la API REST y el comportamiento ante errores de conectividad. Los defectos encontrados se registran como issues con evidencia suficiente para reproducirlos.

**Duración:** días 6–12.  
**Esfuerzo estimado:** 38 horas/hombre.

#### 2.2.5. Regresión y cierre

Se vuelven a ejecutar las pruebas relevantes después de corregir defectos, se comprueba que las correcciones no hayan afectado los flujos existentes y se documentan los resultados finales de la iteración.

**Duración:** días 13–14.  
**Esfuerzo estimado:** 10 horas/hombre.

#### 2.2.6. Resumen de la estrategia y esfuerzo

| Etapa | Duración | Esfuerzo (horas/hombre) |
|---|---:|---:|
| Descubrimiento y planeación | Días 1–2 | 14 |
| Diseño del plan y casos de prueba | Días 3–5 | 24 |
| Preparación de datos | Días 4–5 | 10 |
| Ejecución de pruebas (manuales y Espresso) | Días 6–12 | 38 |
| Regresión y cierre | Días 13–14 | 10 |
| **Total** | **2 semanas (14 días)** | **96** |

### 2.3. Presupuesto de pruebas

Los valores de esta sección corresponden a estimaciones presupuestales del documento y deben entenderse como supuestos de planificación, no como gastos efectivamente incurridos.

#### 2.3.1. Recursos humanos

| Rol | Cantidad | Capacidad (horas por semana) | Total de horas en 2 semanas |
|---|---:|---:|---:|
| QA Lead / Coordinador de pruebas | 1 | 12 | 24 |
| QA Automation Engineer (Espresso) | 2 | 24 en total (12 por persona) | 48 |
| QA Manual / Functional Tester | 1 | 12 | 24 |
| **Total** | **4** | **48** | **96** |

Estimación del costo de recursos humanos:

| Recurso | Cantidad | Precio por hora (USD) | Horas por semana | Horas totales | Costo total (USD) |
|---|---:|---:|---:|---:|---:|
| Ingeniería de software / QA | 4 | $55,00 | 48 | 96 | $5.280,00 |

#### 2.3.2. Recursos computacionales

Esta estimación incluye recursos tecnológicos necesarios para ejecutar las pruebas, como infraestructura de pruebas y computadores.

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Infraestructura cloud (servidor de pruebas) | Mes | $50,00 | 1 mes | $50,00 |
| Computador personal | Hora | $2,00 | 96 horas | $192,00 |
| Firebase Test Lab, dispositivos físicos Samsung (plan gratuito) | Ejecución por dispositivo | $0,00 | 2 dispositivos por regresión | $0,00 |
| **Total** |  |  |  | **$242,00** |

#### 2.3.3. Recursos económicos para la contratación de servicios o personal

Se contempla como supuesto la contratación de un servicio externo de pruebas exploratorias para obtener una perspectiva independiente e identificar defectos que no hayan sido detectados durante la ejecución interna. Se propone un tester externo de Tech Mahindra Colombia. La contratación y el precio deben confirmarse antes de tratarse como recursos comprometidos.

| Recurso | Unidad | Costo por unidad (USD) | Uso estimado | Costo total (USD) |
|---|---|---:|---|---:|
| Tester externo (Tech Mahindra) | Día | $440,00 | 1 día | $440,00 |
| **Total** |  |  |  | **$440,00** |

#### 2.3.4. Consolidado de costos

Los valores en COP usan la tasa representativa del mercado (TRM) del 15/04/2026, de 4.000 COP por dólar.

| Tipo de recurso | Costo total (USD) | Costo total (COP) |
|---|---:|---:|
| Recursos humanos | $5.280,00 | $21.120.000 |
| Recursos computacionales | $242,00 | $968.000 |
| Outsourcing | $440,00 | $1.760.000 |
| **Total** | **$5.962,00** | **$23.848.000** |

<img width="820" height="442" alt="image" src="https://github.com/user-attachments/assets/1221a5a7-e2f8-41a0-9c3b-f47489df776a" />


### 2.4. TNT (técnicas, niveles y tipos de pruebas)

A continuación, se definen los niveles, tipos y técnicas que se utilizarán durante la estrategia. La selección busca mantener coherencia con los objetivos y validar el comportamiento funcional de la aplicación.

| Fase de la estrategia | Nivel | Tipo | Técnica | Objetivo |
|---|---|---|---|---|
| Descubrimiento y planificación | Sistema | Funcional | Exploración manual guiada de la interfaz Android para identificar los flujos críticos: catálogo de álbumes, detalle de álbum, consulta de artistas y creación de álbum. | OBJ01 |
| Diseño de pruebas | Sistema | Funcional | Partición de equivalencia y valores límite para listas vacías, uno o varios elementos, campos vacíos, textos largos, respuestas exitosas, errores de la API y ausencia de conexión. | OBJ01, OBJ03 |
| Diseño de pruebas | Sistema | Funcional | Diseño de escenarios E2E a partir de los casos de uso de Visitante y Coleccionista. Cada escenario se relaciona con su historia de usuario y criterio de aceptación. | OBJ01, OBJ04 |
| Ejecución de pruebas | Sistema | Funcional | Pruebas E2E manuales en un emulador con API 21 y en emuladores con versiones recientes de Android, en teléfono y en tableta. Se verifican navegación, renderizado, rotación de pantalla y manejo de errores, como backend no disponible o ausencia de red. Los defectos se registran como issues. | OBJ01, OBJ02, OBJ03, OBJ05 |
| Ejecución de pruebas | Sistema | Funcional | Pruebas E2E automatizadas con Espresso para los flujos seleccionados, incluyendo listas, navegación al detalle y aserciones sobre la interfaz, integradas con la API REST. Los fallos se registran como issues. | OBJ02, OBJ03, OBJ04, OBJ05 |
| Ejecución de pruebas | Sistema | Compatibilidad | Ejecución de la suite Espresso en dispositivos Samsung físicos con Firebase Test Lab, un Galaxy A10 de gama baja con Android 10 y un Galaxy S24 de gama alta con Android 14, ambos con la capa One UI de Samsung. Test Lab entrega el resultado de cada prueba, el video y el registro de cada dispositivo. | OBJ02, OBJ04 |
| Regresión y cierre | Sistema | Regresión | Reejecución de la suite Espresso (`connectedAndroidTest`) en los emuladores definidos después de las correcciones y antes de integrar o liberar la versión. Se comprueba la corrección de los defectos y se actualizan los issues. | OBJ02, OBJ04 |

La estrategia combina pruebas manuales y automatizadas. La exploración manual guiada y el diseño de escenarios E2E, basados en los casos de uso de Visitante y Coleccionista, aseguran la trazabilidad con los criterios de aceptación. La partición de equivalencia y los valores límite se aplican a los datos que presentan las vistas —listas vacías, un elemento, muchos elementos y textos largos— y a los fallos de conectividad. La ejecución manual cubre aspectos que un script no siempre detecta, como el renderizado, la rotación de pantalla y los mensajes de error.

Para mitigar problemas de compatibilidad entre versiones de Android, se propone una matriz de tres entornos:

- Un emulador con Android 5.0 Lollipop (API 21), la versión mínima indicada para la aplicación.
- Emuladores con versiones recientes de Android, Android 14 (API 34) en GitHub Actions y Android 17 (API 37) en local.
- Dispositivos físicos Samsung en Firebase Test Lab, un Galaxy A10 de gama baja con Android 10 (API 29) y un Galaxy S24 de gama alta con Android 14 (API 34), para validar el comportamiento en hardware real con One UI, la capa de Samsung que los emuladores no tienen.

La automatización se realiza con Espresso. Las pruebas registran un IdlingResource que observa las llamadas en curso a la API, así esperan a que terminen antes de comprobar la pantalla, sin esperas fijas como Thread.sleep y sin fallos por diferencias en la velocidad de la red o del dispositivo.

Para los dispositivos Samsung se crea en Firebase Test Lab una prueba de tipo Instrumentation, se suben el APK de la app y el APK de pruebas que genera Gradle, y se eligen los dos teléfonos. Test Lab instala la app en los dispositivos reales, ejecuta las mismas pruebas de Espresso y devuelve el resultado JUnit de cada prueba, el video de la ejecución y el registro del dispositivo. Se ejecuta antes de cada entrega, como parte de la regresión, y el plan gratuito alcanza para esos dos dispositivos.

### 2.5. Distribución del esfuerzo

El Sprint 1 tiene una duración de dos semanas. La distribución propuesta solapa algunas actividades: la primera semana se concentra en descubrimiento, diseño, preparación de datos y configuración de la automatización; la segunda se dedica principalmente a ejecutar pruebas manuales y automatizadas, corregir defectos y realizar regresión.

**Distribución por semanas**

<img width="851" height="202" alt="image" src="https://github.com/user-attachments/assets/fadc729f-4312-4509-a37c-cbbf1fd415a6" />

Detalle de la distribución de esfuerzo:

| Semana | Actividad principal | Fase | TNT relacionado | Recursos asignados | Horas estimadas | Costo de recursos humanos (USD) | Costo de outsourcing (USD) | Costo total semanal (USD) |
|---|---|---|---|---|---:|---:|---:|---:|
| 1 | Exploración manual; diseño de escenarios E2E para catálogo, detalle, artistas y creación de álbum; preparación de datos y configuración del entorno de Espresso. | Planificación, diseño y preparación de datos | Exploración guiada, particiones de equivalencia y diseño E2E | 4 integrantes de QA | 48 | $2.640,00 | $0,00 | $2.640,00 |
| 2 | Ejecución de escenarios manuales en dispositivos y emuladores, codificación y ejecución de pruebas automatizadas, sesión exploratoria externa y regresión final. | Ejecución, regresión y cierre | E2E manual, E2E con Espresso y regresión | 4 integrantes de QA y un tester externo por un día | 48 | $2.640,00 | $440,00 | $3.080,00 |
| **Total** |  |  |  |  | **96** | **$5.280,00** | **$440,00** | **$5.720,00** |

**Nota:** La capacidad estimada del equipo interno se mantiene en 48 horas/hombre por semana. El costo semanal anterior incluye recursos humanos y outsourcing; no incluye los $242 USD de recursos computacionales. Por ello, el total de $5.720 USD de esta tabla no equivale al consolidado general de $5.962 USD.

Distribución estimada del esfuerzo por fases:

| Tipo de esfuerzo | Porcentaje |
|---|---:|
| Reconocimiento y diseño | 40 % |
| Ejecución | 40 % |
| Regresión y cierre | 20 % |

Distribución estimada por modalidad:

| Modalidad | Porcentaje estimado |
|---|---:|
| Automatizadas | 60 % |
| Manuales | 40 % |

En conjunto, la estrategia de pruebas para Vinilos móvil busca garantizar la calidad funcional mediante la combinación de pruebas E2E manuales y automatizadas con Espresso. Al concentrarse en las historias seleccionadas para el Sprint 1 —consulta del catálogo, detalle de álbum, consulta de artistas y creación de álbum— durante un periodo de dos semanas, la estrategia permite detectar inconsistencias visuales mediante validación manual y aporta repetibilidad para las pruebas de regresión. Los resultados y defectos deberán quedar documentados en el repositorio para facilitar el seguimiento de la calidad de la entrega.

## 3. Resultados de las pruebas · Sprint 1

Resultados de la [versión 1.0.0](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/releases/tag/v1.0.0) del 25 de octubre de 2026, con la API de BackVynils publicada en Replit.

### 3.1. Pruebas E2E automatizadas con Espresso

Están en [app/src/androidTest](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/tree/main/app/src/androidTest/java/com/equipo2/vinilos) del repositorio, con una carpeta por historia de usuario. Usan la API real, y algunas reemplazan el repositorio por uno en memoria para provocar estados que la API no permite, como la carga, la lista vacía o el error de conexión.

| Historia | Qué cubren | Pruebas |
|---|---|---:|
| HU01 · Consultar catálogo de álbumes | Catálogo de la API, estados de carga, vacío y error con reintento, álbum nuevo con su distintivo, giro de pantalla, doble toque, portadas que no cargan y certificados en Android 5 a 7.0 | 17 |
| HU02 · Consultar detalle de un álbum | Detalle desde el catálogo, Ver más, tracks y comentarios, volver al catálogo y error con reintento | 6 |
| HU03 · Consultar listado de artistas | Músicos y bandas de la API, filtros, contador, estados de carga, vacío y error, y navegación al detalle | 12 |
| HU07 · Crear un álbum | Selección y menú de rol, control de tema, formulario con sus validaciones, selector de fecha, vista previa de la portada, creación en la API y error al guardar | 19 |
| Total | | 54 |

### 3.2. Ejecución por versión de Android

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

### 3.3. Pruebas unitarias

Las 89 pruebas unitarias pasan. Cubren la capa de datos (conversión de la API, repositorios contra un servidor local, traducción de errores y fechas), el formulario de Crear álbum, los ViewModel del catálogo, del detalle de álbum, de artistas, del rol y del tema, y el cliente de imágenes. Se ejecutan en cada pull request en el workflow de CI, que muestra en el log cada prueba y los totales, como en el [log del PR #89](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions/runs/40251707187/job/121344831365).

### 3.4. Pruebas manuales e integración con la API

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

Contra la API publicada se comprobaron las rutas que usa la app. Los GET de álbumes, de un álbum, de músicos, de bandas y de coleccionistas responden 200, un álbum que no existe responde 404, y crear y borrar un álbum de prueba funciona como se espera.

### 3.5. Defectos registrados

| Issue | Historia | Defecto | Estado |
|---|---|---|---|
| [#78](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/78) | HU07 | La X para cerrar el aviso no se ve en Android 5.0 | Corregido |
| [#79](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/79) | HU07 | La X del aviso queda arriba cuando el texto ocupa varias líneas | Corregido |
| [#80](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/80) | HU07 | El texto del aviso se corta con la fuente al máximo | Corregido |
| [#81](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/81) | HU07 | En modo oscuro los bordes de los campos de Crear álbum casi no se ven | Corregido |
| [#86](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/86) | HU01 | Algunas portadas no cargan en Android 5 a 7.0 por el certificado HTTPS | Corregido |

Todos los defectos se volvieron a probar después de su corrección en la ejecución de regresión de la sección 3.2.

### 3.6. Cumplimiento de los objetivos

| Objetivo | Resultado |
|---|---|
| OBJ01 | Se verificaron los escenarios de las cuatro historias del Sprint 1, de forma automatizada y manual. |
| OBJ02 | El 100 % de los casos de catálogo, detalle, artistas y creación de álbum dan el resultado esperado en todas las versiones, por encima de la meta del 95 %. |
| OBJ03 | Los casos de integración con la API, incluido el manejo de errores de conexión y del servidor, dan el resultado esperado. |
| OBJ04 | Se ejecutó el 100 % de los escenarios automatizados con Espresso, y sus resultados quedan en esta sección, en los registros de cada versión y en los logs de GitHub Actions. |
| OBJ05 | Los defectos de la tabla 3.5 se registraron como issues con su descripción, pasos y evidencia. |

- [Ejecuciones de los workflows](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/actions?query=workflow%3ACI+workflow%3AE2E) de CI y E2E.