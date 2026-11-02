El Sprint 1 fue del 19 de octubre al 1 de noviembre de 2026. Se planearon cuatro historias, que suman 16 puntos y 21 tareas.

| Historia | Responsable | Puntos | Tareas | Cerrada el |
|---|---|---:|---:|---|
| HU07 · Crear un álbum | Juan Pablo Vargas | 5 | 8 | 23 de octubre |
| HU03 · Consultar el listado de artistas | Juan Felipe Quiñonez | 3 | 3 | 23 de octubre |
| HU01 · Consultar catálogo de álbumes | Juan David Zea | 3 | 5 | 24 de octubre |
| HU02 · Consultar la información detallada de un álbum | Jesus Sebastian Gomez | 5 | 5 | 25 de octubre |
| Total | | 16 | 21 | |

Las gráficas se construyeron con la fecha en que se cerró cada issue en GitHub, en hora de Colombia. El valor de cada día es lo que quedaba pendiente al terminar ese día. La línea ideal baja de forma pareja desde el inicio hasta el último día del sprint.

## Gráfica de velocidad por puntos

![Burndown del Sprint 1 por puntos](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-burndown-puntos.png)

Los puntos solo bajan cuando se cierra una historia completa. Por eso la línea real se queda en 16 hasta el 22 de octubre y después baja en escalones, 8 puntos el 23 con HU07 y HU03, 3 el 24 con HU01 y los últimos 5 el 25 con HU02.

La velocidad del equipo en el Sprint 1 fue de 16 puntos, el 100 % de lo planeado, completados en 7 de los 14 días.

## Gráfica de velocidad por tareas

![Burndown del Sprint 1 por tareas](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint1-burndown-tareas.png)

| Día | Tareas cerradas | Pendientes al final del día |
|---|---|---:|
| 19 de octubre | HU07 T1, el proyecto con la capa de red y la estructura MVVM | 20 |
| 21 de octubre | HU07 T2, T3 y T4, la base visual, los componentes de estados y avisos y la selección de rol | 17 |
| 23 de octubre | HU07 T5 a T8, HU02 T1 y HU03 T1 a T3 | 9 |
| 24 de octubre | HU02 T2 y HU01 T1 a T5 | 3 |
| 25 de octubre | HU02 T3 a T5 | 0 |

Además se encontraron y corrigieron cinco defectos, cuatro de HU07 y uno de HU01, registrados como issues ([#78](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/78) a [#81](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/81) y [#86](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/86)). No se cuentan en la gráfica porque no eran tareas planeadas.

## Reflexión sobre la estimación

Lo planeado se cumplió completo y antes de tiempo. Las cuatro historias y sus 21 tareas quedaron cerradas el 25 de octubre, una semana antes del final del sprint. La estimación de alcance fue correcta, porque no quedó nada pendiente ni hubo que mover historias al Sprint 2. En cambio, la estimación de tiempo fue conservadora, porque el trabajo cupo en la mitad del sprint.

El comportamiento real no siguió la línea ideal. Los primeros días la línea casi no baja, porque las tareas iniciales de HU07 construían la base que usaban las demás historias, el proyecto, la capa de red, el tema, la navegación y los componentes de carga, error y avisos. Las otras tres historias se apoyaron en esa base y se cerraron casi juntas entre el 23 y el 25 de octubre. La caída fuerte de esos días también se explica porque los issues se cerraron cuando se integraba cada pull request, y no a medida que se terminaba cada tarea. Por eso la gráfica muestra más el momento de la integración que el avance diario.

La gráfica por tareas refleja mejor el avance que la de puntos, porque las tareas son más pequeñas. La de puntos solo cambia cuando se cierra una historia completa.

Para el Sprint 2 el equipo se compromete a

- Cerrar cada tarea cuando se integre su trabajo, con pull requests más pequeños, para que la gráfica muestre el avance real día a día.
- Mantener un alcance parecido. El Sprint 2 suma 14 puntos (HU04 5, HU05 2, HU08 2 y HU12 5), un poco menos que la velocidad del Sprint 1, porque esta iteración agrega trabajo que no está en los puntos de las historias, como las optimizaciones de desempeño y el perfilamiento en dispositivos físicos.
- Empezar las historias en paralelo desde el primer día, ahora que la base de la app ya existe y no hay que esperar a que esté lista.
