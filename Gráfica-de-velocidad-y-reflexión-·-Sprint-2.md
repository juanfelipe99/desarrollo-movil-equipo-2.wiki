El Sprint 2 fue del 2 al 15 de noviembre de 2026. Se planearon cuatro historias, que suman 14 puntos y 19 tareas.

| Historia | Responsable | Puntos | Tareas | Cerrada el |
|---|---|---:|---:|---|
| HU08 · Asociar tracks con un álbum | Juan Pablo Vargas | 2 | 4 | 3 de noviembre |
| HU04 · Consultar la información detallada de un artista | Juan Felipe Quiñonez | 5 | 3 | 6 de noviembre |
| HU12 · Agregar músicos a una banda | Juan David Zea | 5 | 7 | 6 de noviembre |
| HU05 · Consultar listado de coleccionistas | Jesus Sebastian Gomez | 2 | 5 | 7 de noviembre |
| Total | | 14 | 19 | |

Las gráficas se construyeron igual que las del Sprint 1, con la fecha en que se cerró cada issue en GitHub, en hora de Colombia. El valor de cada día es lo que quedaba pendiente al terminar ese día. La línea ideal baja de forma pareja desde el inicio hasta el último día del sprint.

Las tareas T5 y T7 de HU12 ([#62](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/62) y [#64](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/64)) quedaron por error con el milestone del Sprint 1, pero se hicieron en este sprint y se cuentan aquí.

## Gráfica de velocidad por puntos

![Burndown del Sprint 2 por puntos](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-burndown-puntos.png)

Los puntos solo bajan cuando se cierra una historia completa. La línea real baja 2 puntos el 3 de noviembre con HU08, se queda en 12 hasta el 5, baja 10 puntos el 6 con HU04 y HU12 y llega a 0 el 7 con HU05.

La velocidad del equipo en el Sprint 2 fue de 14 puntos, el 100 % de lo planeado, completados en 6 de los 14 días. En el Sprint 1 fue de 16 puntos.

## Gráfica de velocidad por tareas

![Burndown del Sprint 2 por tareas](https://raw.githubusercontent.com/wiki/juanfelipe99/desarrollo-movil-equipo-2/imagenes/Sprint2-burndown-tareas.png)

| Día | Tareas cerradas | Pendientes al final del día |
|---|---|---:|
| 3 de noviembre | HU08 T1 a T4 | 15 |
| 6 de noviembre | HU04 T1 a T3 y HU12 T1 a T4 y T6 | 7 |
| 7 de noviembre | HU05 T1 a T5 y HU12 T5 y T7 | 0 |

Además se encontraron y corrigieron seis defectos, tres de HU08 y tres de HU12, registrados como issues ([#90](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/90) a [#92](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/92) y [#97](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/97) a [#99](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/issues/99)). No se cuentan en la gráfica porque no eran tareas planeadas.

## Reflexión sobre la estimación

Lo planeado se cumplió completo y otra vez antes de tiempo. Las cuatro historias y sus 19 tareas quedaron cerradas el 7 de noviembre, en la primera semana del sprint. La estimación de alcance fue correcta, porque no quedó nada pendiente ni hubo que mover historias al Sprint 3.

Los puntos no muestran todo el trabajo del sprint. Como se anticipó al cerrar el Sprint 1, esta iteración tenía trabajo que no está en las historias, y ocupó la segunda semana. El 7 y el 8 de noviembre se integraron la revisión general del código ([#100](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/100)) y las optimizaciones de desempeño ([#101](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/pull/101)), y el 8 se publicó la [versión 2.0.0](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/releases/tag/v2.0.0). Entre el 8 y el 9 se perfilaron las 8 historias en tres teléfonos físicos, antes y después de las optimizaciones, y se documentaron el [perfilamiento](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Perfilamiento-·-Sprint-2), las [micro-optimizaciones](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Micro-optimizaciones-·-Sprint-2) y los [resultados de pruebas](https://github.com/juanfelipe99/desarrollo-movil-equipo-2/wiki/Resultados-de-pruebas-·-Sprint-2). Bajar el alcance de 16 a 14 puntos dejó ese espacio, así que la decisión fue acertada.

De los dos compromisos del Sprint 1, el primero se cumplió, porque el alcance fue parecido y se terminó completo. El segundo se cumplió solo en parte. HU08 se adelantó desde el final del Sprint 1 y se cerró el segundo día, pero las otras tres historias se integraron casi juntas el 6 y el 7 de noviembre. Por eso la gráfica vuelve a tener una meseta y después una caída fuerte, y no sigue la línea ideal.

Igual que en el Sprint 1, los issues se cerraron al integrar cada pull request y no a medida que se terminaba cada tarea. La gráfica muestra el momento de la integración más que el avance diario, y eso hace que las tareas de una misma historia caigan el mismo día.

Para el Sprint 3 el equipo se compromete a

- Reducir un poco el alcance. El Sprint 3 suma 11 puntos (HU06 3, HU13 2, HU14 3 y HU15 3), porque además de las historias incluye la revisión de accesibilidad, las pruebas de reconocimiento con Monkey y Robo y el perfilamiento de las 12 historias.
- Cerrar cada tarea cuando se termina y no al integrar la historia completa, para que la gráfica muestre el avance real.
- Integrar las historias durante la primera semana, para dejar la segunda a las correcciones de accesibilidad, la regresión y el perfilamiento.
- Revisar el milestone de cada issue al crearlo, para que no se repita lo de #62 y #64.
