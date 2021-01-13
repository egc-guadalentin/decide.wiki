## Resumen ejecutivo
Nuestro equipo usó como base para las propuestas de mejora el [documento publicado en el repositorio](https://github.com/EGCETSII/decide/blob/master/doc/issues.md#post-procesado) con las posibles tareas a desarrollar. En un principio se propusieron todos los cambios incluidos para nuestro módulo en el documento, pero una vez inmersos en el proceso de desarrollo nos dimos cuenta que estos cambios eran insuficientes para llegar a la métricas mínimas exigidas en la asignatura, por lo que añadimos nuevas funcionalidades. A continuación se detallan brevemente los incrementos introducidos.
* **Recuento de votaciones por orden de preferencia.**
* **Recuento de votaciones con múltiples preguntas.**
* **Recuento igualitario.**
* **Recuento Borda.**
* **Recuentos proporcionales de resto mayor.**
* **Recuentos proporcionales de promedio mayor.**
### Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| -------------------|:-----:|:-------:|:---:|:----:|:------:|------------|
| [García de la Poza, Raúl](https://github.com/raugarde) | 25* | [1](https://github.com/egc-guadalentin/decide/commits/develop?author=raugarde)* | 57* | 1* | 3 | Este miembro del equipo ha incluido el recuento de Hondt al módulo de postprocesado. Ha realizado el entorno de desarrollo de la documentación |
| [Fernández de la Rosa, José Ramón](https://github.com/josferde5) | 85 | [38](https://github.com/egc-guadalentin/decide/commits/develop?author=josferde5)* | 382* | 7 | 9 | Este miembro del equipo ha incluido el recuento Imperiali al módulo de postprocesado, ha dado soporte a recuento de votaciones con múltiples preguntas y ha incluido el atributo ``sexo`` en los usuarios. Ha realizado el resumen ejecutivo y la visión global del proceso de desarrollo de la documentación |
| [Raposo Díaz, Jorge](https://github.com/jorrapdia) | 67 | 15 | 569 | 10 | 8 | Este miembro del equipo ha incluido el recuento de igualdad y el recuento Droop al módulo de postprocesado, y ha realizado refactorización de código. Ha realizado la descripción del sistema y las conclusiones y trabajo futuro de la documentación |
| [Ruiz-Mateos Ruiz de Lacanal, José Manuel](https://github.com/Pruizma) | 45* | [1](https://github.com/egc-guadalentin/decide/commits/develop?author=pruizma)* | 46* | 1* | 4 | Este miembro del equipo ha incluido el recuento de Hare al módulo de postprocesado. Ha realizado el entorno de desarrollo de la documentación |
| [Sánchez Baleyrón, Daniel](https://github.com/danimilles) | 68 | [13](https://github.com/egc-guadalentin/decide/commits/develop?author=danimilles)* | 491 | 9 | 9 | Este miembro del equipo ha incluido el recuento Borda y el recuento Sainte-Laguë al módulo de postprocesado, y ha realizado refactorización de código. Ha realizado la gestión del código fuente y el ejercicio de propuesta de cambio de la documentación  |
| **TOTAL** | 290* | 64* | 1545* | 28 | 32 | |

#### Evidencias de las métricas

#### Herramientas usadas para la medición de las métricas

### Integración con otros equipos
Este grupo forma parte del proyecto decide-full-guadalentín, del cual forman parte otros cuatro equipos.  A continuación, se explicará la integración realizada con estos grupos:
* decide-full-guadalentín-cabina:
* decide-full-guadalentín-usabilidad:
* decide-full-guadalentín-visualización: Los cambios realizados en el JSON que nos envía el módulo de votaciones también afectan al módulo de visualización, ya que el JSON que nuestro módulo les manda tiene la misma estructura. Por tanto, el módulo de visualización ha tenido que cambiar parte de su documentación para poder hacer uso de los datos que les envía nuestro módulo. También hemos tenido que adaptar nuestro módulo para aportarles algunos datos que nos han pedido ([#146](https://github.com/egc-guadalentin/decide/issues/146)).
* decide-full-guadalentín-votaciones: Con este grupo se ha realizado la mayor parte de la integración. Esto es debido a que nuestro módulo es totalmente dependiente del módulo de votaciones:  por ejemplo, si ellos cambian el formato del JSON que se manda al postprocesado, nuestro grupo debe encargarse de adaptar el código para poder capturar todos los parámetros del mismo.
Concretamente, nos hemos puesto de acuerdo para soportar el recuento a múltiples preguntas ([#71](https://github.com/egc-guadalentin/decide/issues/71), [#118](https://github.com/egc-guadalentin/decide/issues/118) y [#120](https://github.com/egc-guadalentin/decide/issues/120)), para soportar el recuento de preguntas por orden de preferencia ([#74](https://github.com/egc-guadalentin/decide/issues/74)) y para soportar el recuento de preguntas con múltiple opción de respuesta. Además, el módulo de votaciones ha tenido que realizar modificaciones para soportar los diferentes algoritmos que recuento que hemos diseñado; en concreto, han diseñado una funcionalidad para seleccionar el algoritmo de recuento para cada pregunta, además de añadir un nuevo parámetro en la votación, correspondiente a los escaños que deben repartirse si el algoritmo de recuento es de tipo proporcional ([#74](https://github.com/egc-guadalentin/decide/issues/74)). Algunos nombres de parámetros del JSON no eran los que nosotros esperábamos, por lo que hemos tenido que modificarlos en varias ocasiones ([#268](https://github.com/egc-guadalentin/decide/issues/268)).