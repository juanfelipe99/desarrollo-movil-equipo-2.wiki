Prácticas de accesibilidad que se aplicaron en el código de Vinilos durante el Sprint 3, a partir de la revisión descrita en [Análisis de accesibilidad · Sprint 3](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Análisis-de-accesibilidad-·-Sprint-3) y de los criterios de la sección 2.7 de la [estrategia de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Estrategia-de-pruebas-·-Sprint-3). Todas funcionan desde Android 5.0, la versión mínima de la app, y llegan a develop con el [PR #135](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/135).

## Lector de pantalla

| Práctica | Dónde | Cómo |
|---|---|---|
| Cada dato se lee en un solo paso con su etiqueta, como «Fecha de lanzamiento, 1 de agosto de 1984» | Detalles de álbum, artista y coleccionista | La fila del dato se marca como un solo elemento para el lector (ViewCompat.setScreenReaderFocusable de AndroidX, que en Android 9 y posteriores usa el atributo del sistema) |
| Cada track y cada premio se leen en un solo paso, y la duración se dice en palabras, «5 minutos y 5 segundos» y no «5:05» | Detalle de álbum y de artista | La fila completa es un elemento, y la duración tiene una descripción armada con plurales de recursos |
| Los títulos de sección son encabezados, así se puede saltar de una sección a otra con la navegación por encabezados de TalkBack | Descripción, Tracks, Comentarios, Integrantes, Álbumes, Premios, Artistas favoritos y Colección | ViewCompat.setAccessibilityHeading, y el contador de la sección se lee junto al título, sin el punto que lo separa en pantalla |
| El teléfono se lee dígito por dígito | Detalle de coleccionista | El número va con un TtsSpan de teléfono |
| Las descripciones dicen qué es el elemento, y la acción va aparte como etiqueta del toque, que TalkBack lee como «toca dos veces para ver su detalle» | Intérprete del álbum, banda del músico, álbum comentado y botón de tema | Se quitó «Toca para…» de la descripción y se agregó la etiqueta con ViewCompat.replaceAccessibilityAction |
| Un contenedor con desplazamiento no se lee como un elemento más mientras todo cabe en la pantalla, así el texto no se oye dos veces | Hoja Agregar track y Crear premio | El contenedor sale del árbol de accesibilidad cuando no se puede desplazar y vuelve cuando sí, por ejemplo con la letra al 200 % |
| Un ícono que abre un selector no se anuncia como casilla | Calendario de Crear álbum y de Agregar premio | Material lo dibuja como botón marcable, y se desactiva con isEndIconCheckable |
| Los íconos que se pueden tocar dicen qué hacen, sin repetirse | Desplegables de Crear álbum | «Ver los géneros» y «Ver los sellos discográficos», en lugar de la descripción por defecto de Material |
| Los avisos de éxito y de error se anuncian sin mover el foco | Avisos de guardado, errores de los campos, conteo de resultados de los buscadores y mensajes de error y vacío | Los textos son regiones vivas. El mensaje de error o de vacío se vuelve a escribir cuando ya se ve, porque Android no anuncia los cambios de una vista oculta |
| Las imágenes decorativas y las iniciales que quedan detrás de una foto no se leen | Listados y detalles | importantForAccessibility en no, y las fotos con su descripción, como «Foto de Queen» |

## Texto ampliado y pantallas angostas

| Práctica | Dónde | Cómo |
|---|---|---|
| Los botones de una barra nunca parten la palabra. Van uno al lado del otro y se apilan cuando el texto de alguno no cabe en una línea | Crear álbum, Agregar premio, Crear premio, Agregar integrante y Agregar álbum | Un contenedor propio, ButtonBar, que mide el texto de cada botón |
| El texto de ejemplo de un campo de una línea no pasa a una segunda línea encima de la etiqueta | Todos los formularios | El texto de ejemplo de Material queda en una línea con «…» |
| Una palabra que no cabe se parte con guion por sílabas, «Desapari-ciones», y no en cualquier letra | Catálogo, selección de rol, tracks, colección y listado de artistas | Un estilo con hyphenationFrequency en normal, que en Android 5 no existe y se ignora |
| Lo que va en la misma línea baja a la siguiente si no cabe | Tipo y año en el listado de artistas | Flow de ConstraintLayout en modo de ajuste |
| Nada queda debajo de la barra inferior al terminar de desplazar | Listas y mensajes de error | El contenido deja abajo el alto de la barra |
| Las áreas que se pueden tocar miden al menos 48 × 48 dp, también con un texto corto | Enlace del álbum comentado | Alto y ancho mínimos de 48 dp |
| Los tamaños de letra están en sp y los demás en dp, así todo crece con la letra del sistema | Toda la app | Reglas SpUsage y SmallSp de Lint como errores que detienen la compilación |

## Contraste y color

| Práctica | Dónde | Cómo |
|---|---|---|
| El texto de ayuda de los buscadores usa el color de texto de apoyo del tema, con contraste 7,2 en claro y 8,6 en oscuro | Agregar álbum y Agregar integrante | onSurfaceVariant de Material 3, que es además el color del prototipo |
| Ninguna información depende solo del color | Estado Activo o Inactivo de la colección, marca Nuevo, filtros elegidos | Cada estado tiene su ícono y su texto, y los filtros dicen «seleccionado» |

## Herramientas que lo vigilan

- Lint con las reglas de accesibilidad como errores (ContentDescription, HardcodedText, LabelFor, SpUsage, SmallSp, ClickableViewAccessibility y KeyboardInaccessibleWidget), en cada compilación y en GitHub Actions.
- AccessibilityAuditTest y AccessibilityStatesAuditTest, que corren las revisiones de Accessibility Scanner sobre 43 pantallas y estados en tema claro y oscuro y guardan una captura de cada una. Solo corren con el argumento auditoria=si, así no cambian la suite E2E.
- Una app de pruebas propia, gestos-talkback, que maneja TalkBack con gestos como lo haría una persona y registra lo que enfoca y lo que anuncia.
