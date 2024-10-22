# Ceremonias de Scrum 

## Sprint 0

### Planning

**_Fecha_**: 20/08/2024

**_Participa el total de los integrantes_**

- Definición del Alcance y Visión del Proyecto: Se define el alcance del proyecto y se establece la visión del producto, mediante la interconsulta con stakeholders clave en el dominio del producto. Esto asegura que se recopile información detallada sobre las necesidades y expectativas.

- Determinación de los Sprints: Los sprints se definen en función de las necesidades del proyecto y las capacidades del equipo, utilizando una matriz FODA. De acuerdo con las pautas establecidas, que definen el rol y las responsabilidades del Product Owner, se consideran factores como el tamaño y la complejidad del proyecto, la disponibilidad del equipo y las limitaciones de tiempo.

- Inicio del Product Backlog: Se crea el Product Backlog utilizando una hoja de plantilla para priorizar y gestionar el trabajo. Este proceso se adapta a las necesidades específicas del proyecto.

- Planificación del Proyecto: El Scrum Master coordina al equipo y acuerda la distribución de tareas. Se realiza la planificación para cumplir con los objetivos del sprint de manera eficiente y efectiva. 

- Calendarización y Plazos: Se establece un calendario para cada sprint, considerando que los plazos pueden ajustarse a medida que el proyecto progresa. Se emplean herramientas de gestión de proyectos (Trello) para establecer y monitorear los plazos de cada sprint.

- Establecimiento del Sprint Backlog: El equipo Scrum define el trabajo específico que se llevará a cabo durante cada sprint y se establece el sprint backlog correspondiente, después de sesiones de refinamiento de las historias de usuario seleccionadas.

- Gestión del Avance del Sprint: Se completa el tablero de tareas, lo que permite visualizar el progreso del sprint y las tareas pendientes. Este tablero se actualiza constantemente para mantener al equipo alineado con el progreso y para identificar posibles problemas de manera temprana. Se utiliza la gestión visual en GitHub para observar el avance del sprint y actualizar las tareas a medida que se completan.


***

### Review

**_Fecha_**: 27/08/2024

**_Participa el total de los integrantes_**

- Cada miembro del equipo contribuye a la actualización del repositorio (wiki, documentación, incidencias, etc.).
- Comprobamos que se haya alcanzado el objetivo del sprint.
- Verificamos el cumplimiento total del hito correspondiente al sprint 0.
- Se abre un espacio para preguntas y respuestas sobre lo realizado y las directrices para el próximo sprint.
- Revisamos y ajustamos el product backlog.


***

### Retrospective

**_Fecha_**: 29/08/2024

**_Participa el total de los integrantes_**

- Evaluamos el rendimiento del equipo durante el sprint, identificando los aspectos que funcionaron correctamente y aquellos que pueden mejorarse. Se comentó que el equipo distribuyó adecuadamente las tareas. 
- Discutimos posibles mejoras en la comunicación para la asignación de tareas.

*******

## Sprint 1

### Planning

**_Fecha_**: 30/08/2024

**_Participa el total de los integrantes_**

**_Revisión de los Requerimientos_**

- Definición de Sprint Backlog: En función a las prioridades establecidas en las historias de usuarios y los tiempos pautados para la entrega del incremento, se conforma el Sprint Backlog

- Diseño de Activities: En función a las Historias de Usuarios, se definen las Activities que se deberán diseñar.

- Navegabilidad: El equipo acuerda las secuencias de navegación ente las Activities para una óptima experiencia de usuario.
 
**_Testing de aplicación_**

- Casos de Prueba: Cada integrante del equipo planifica dos casos de prueba que se documentarán utilizando la plantilla Test Case, siguiendo los criterios de aceptación de las historias de usuario.

- Registro de Testing: Se creará una nueva columna en Kanban denominada "Testing", donde se registrarán los Bugs, casos de prueba, y soluciones.
 
**_Ciberseguridad_**

- Plan de Seguridad: El equipo diseñará un plan de seguridad que detalle las políticas a implementar, fundamentado en buenas prácticas. Cada política se debe justificar con base en las vulnerabilidades o ataques que previenen.

- Autenticación: Se evaluarán dos opciones para la autenticación (Auth0 o JWT) y se fundamentará la elección en función de las necesidades del proyecto.

**_Distribución de tareas_**

- Se distribuyen las tareas entre los integrantes del equipo y se comparte el conocimientos sobre lo aprendido a lo largo del proyecto.

### Review

**_Fecha_**: 17/09/2024

**_Participa el total de los integrantes_**

**_Revisión de los Requerimientos_**
- Sprint Backlog: Las tareas fueron asignadas según los tiempos estimados para cumplir con la entrega del incremento. Las actividades quedaron definidas, asegurando que se enfoque en los puntos críticos del proyecto.

- Diseño de Activities: El equipo analizó las Activities basadas en las historias de usuario. Se revisó el proyecto para que cada miembro entienda la estructura y el objetivo de cada pantalla, pero se propuso realizar revisiones durante el sprint para garantizar que el diseño cumple con las expectativas.

- Navegabilidad: Se logran las secuencias de navegación entre las Activities para asegurar una experiencia de usuario fluida y consistente. Sin embargo, se sugirió realizar pruebas de usabilidad a medida que se avance en el diseño.

**_Testing de la Aplicación_**
- Casos de Prueba: Cada miembro del equipo planificó dos casos de prueba basados en los criterios de aceptación de las historias de usuario. Estos se documentaron en la plantilla Test Case. Se resaltó la importancia de cubrir todos los aspectos funcionales clave de la aplicación.

Registro de Testing:
Se implementó la columna de Testing en el tablero de Kanban para registrar el progreso de los casos de prueba, bugs encontrados y las soluciones aplicadas. Este sistema ayuda a visualizar el avance y mantener la transparencia en el estado del testing.

**_Ciberseguridad_**
- Plan de Seguridad: El equipo desarrolló un plan de seguridad detallado, basado en buenas prácticas. Cada política de seguridad se fundamenta para justificar cómo prevenir ataques o vulnerabilidades específicas.

### Retrospective

**_Fecha_**: 20/09/2024

**_Participa el total de los integrantes_**

- **Lo que funcionó bien**:
  - La comunicación y colaboración del equipo mejoró en comparación con el Sprint anterior, con una distribución más efectiva de las tareas.
  - El tablero Kanban en GitHub nos permite una mejor gestión de los casos de prueba y el registro de bugs.
  - Se completó el plan de seguridad con una fundamentación clara de cada política de ciberseguridad.

- **Lo que no funcionó bien**:
  - Hubo dificultades el alcance de hasta donde poder testear, hasta que pudimos consultarlo en clase nos atrasó la entrega.
  - Por una mala definición del `.gitignore` trabajamos con distintas versiones de gradle, por lo que hasta que ajustamos eso tuvimos muchos mal funcionamientos.
  - Algunos integrantes del equipo tuvieron problemas personales y pudieron aportar a último momento su incremento en el producto, lo que atrasó al resto. 

- **Mejoras propuestas**:
  - Consulta en clase (aprovechando que los integrantes estamos en ambas comisiones) para despejar las dudas rápido.
  - Aprovechar que el siguiente sprint es más extenso y terminar lo más pronto posible el código
  - Mejorar la comunicación y pedir ayuda a los demás compañeros.

*******

## Sprint 2

### Planning

**Fecha**: 25/09/2024  
**Participantes**: Todo el equipo

1. **Revisión del incremento para este sprint**:
   - Se definió el Sprint Backlog enfocado en la finalización de la APP con conexión a la base de datos remota mediante la API REST en Django.
   - Todos los miembros del equipo seleccionamos tareas relacionadas con el desarrollo de funcionalidades CRUD para productos y usuarios, y se aseguró la implementación de validaciones en las solicitudes y respuestas de la API.

2. **Desarrollo**:
   - Cada integrante se encargará de desarrollar y probar una parte del CRUD de la aplicación. Se designaron responsables para asegurar que las operaciones Crear, Leer, Actualizar y Eliminar se implementen correctamente.
   - Se cambiarán algunas activities por fragments, aprovechándonos de la ventaja de usar los mismos.

3. **Testing**:
   - Se trabajará sobre los tests aplicando las correcciones que nos realizaron los profesores sobre lo realizado en el sprint 1.
   - Además de test funcionales, cada integrante realizará un test que aplique a la política de seguridad. 

4. **Ciberseguridad**:
   - Se repasó el método de autenticación, el cual estaba correctamente logrado con Knox y JSON Web Token desde el cuatrimestre pasado, el cual había quedado 100% funcional.
   - Se realizará el video con la demostración de la política de seguridad en lo que respecta a autenticación y autorización

5. **Distribución de Tareas**:
   - El equipo distribuyó las tareas de desarrollo, pruebas y documentación. Cada miembro asumió la responsabilidad de actualizar las evidencias en el apartado correspondiente en la wiki.

---

### Review

**Fecha**: 22/10/2024  
**Participantes**: Todo el equipo

1. **Desarrollo**:
   - La APP fue desarrollada e implementada con todas las funcionalidades CRUD necesarias para la interacción con la base de datos.
   - Se completó la implementación de medidas de seguridad y validaciones en las solicitudes y respuestas de la API, asegurando la integridad de los datos.

2. **Testing**:
   - Los casos de prueba planificados fueron ejecutados correctamente, documentándose las evidencias en la planilla compartida.
   - Se automatizaron pruebas con Appium para validar las interacciones en la versión móvil de la APP.

3. **Ciberseguridad**:
   - Se revisa la política, su documentación y se verifica ok el cumplimiento de la misma

4. **Documentación**:
   - El proyecto fue actualizado en GitHub, incluyendo el archivo .apk y la documentación completa. El equipo entregó una versión estable para su revisión final.
   - Se grabó un video grupal que muestra todas las funcionalidades de la aplicación y su funcionamiento.

---

### Retrospective

**Fecha**: 23/10/2024  
**Participantes**: Todo el equipo

- **Lo que funcionó bien**:
  - El equipo completó con éxito la integración del código mobile con la API rest del cuatrimestre pasado.
  - Las medidas de seguridad implementadas fueron eficaces y se respetaron las mejores prácticas en la validación de datos.
  - La automatización de pruebas permitió reducir errores manuales y aumentó la eficiencia en la validación de la APP.

- **Lo que no funcionó bien**:
  - Hubo retrasos en la parte final de testing debido a dificultades en la configuración de Appium para pruebas móviles.
  - En el medio del sprint, Android Studio recibió una actualización y la herramienta nos obligó a actualizar, de lo contrario no compilaba correctamente. Hasta que el 100% del equipo pudo hacerlo se generaron pequeñas demoras poco significativas.

- **Mejoras propuestas**:
  - **Mejor planificación de las pruebas**: Aumentar el tiempo asignado a la configuración de herramientas de testing como Appium al inicio del sprint, especialmente en las primeras pruebas de automatización, para evitar retrasos en la etapa final de validación.
  - **Reforzar la comunicación durante eventos inesperados**: Mejorar la comunicación inmediata dentro del equipo cuando surjan problemas técnicos o cambios inesperados en las herramientas, para asegurarse de que todos los miembros estén al tanto y puedan colaborar en soluciones rápidas.
  - **Mejora en la asignación de pruebas automatizadas**: Repartir las responsabilidades de configuración y ejecución de pruebas automatizadas entre más miembros del equipo para evitar la sobrecarga en algunos integrantes y garantizar que todos puedan familiarizarse con las herramientas utilizadas.