
# Actividades de costos de calidad:
Se desarrollaron actividades tal como habíamos planeado en  [costos de calidad ciclo 4](https://github.com/MISO4203-201610/HomeServices-Front/wiki/COSTOS-DE-CALIDAD)


## A. Costos de prevención:

### Capacitación: 
Se invirtió 6 horas de esfuerzo en capacitar a los nuevos miembros del equipo haciendo 

#### 2 horas con el lider
- Introducción al proyecto
- Inducción explicativa del funcionamiento
- Explicación de los requerimientos iniciales y ciclos de desarrollo anteriores
- Estado actual interno del proyecto y familiarización con el código fuente
- Análisis 

#### 4 horas con todo el equipo analizando deuda técnica
- Búsqueda de la deuda técnica
- Estrategias para solucionarla

La capacitación fue muy exitosa, dado que los nuevos miembros del equipo apoyaron en el desarrollo de requerimientos y ayudaron a bajar la deuda técnica y aumentaron las métricas de cubrimiento.

Los nuevos desarrolladores respetaron las normas del grupo respecto a cumplimiento, deuda técnica y cubrimiento. De hecho superaron las expectativas en el trabajo en grupo, solucionando la mayoría de la deuda técnica y soportaron muy bien en los procesos documentales, ahorrando un estimado de 12 horas de retrabajo.

### Revisión y análisis de requerimientos
Se hizo reunión de 2 horas (todo el equipo, en total un esfuerzo de 10 horas) para definir los requerimientos, su alcance, precedencias y estimar su tamaño. El diseño incluyó los criterios de aceptación y mocks visuales para prediseñar la tarea.
La reunión permitió dejar en claro el alcance y sirvió para generar alarmar de tiempo insuficiente (redundado en una negociación de alcance con el cliente).

### Análisis y elaboración del diseño de la solución
Se hizo un diseño final entre el desarrollador de frontend y el (los) de backend, antes de iniciar cada desarrollo.
Dicho diseño tomó 4 horas de esfuerzo, consistió en generar el contrato exacto de cada servicio a usar y puntualizar viabilidad de algunos detalles pendientes.

En total la estrategia llevó un esfuerzo de 6 horas en inducción y 13 horas en análisis y diseño.

Las reuniones iniciales de cada requerimiento evitaron desviaciones del proceso, ahorrando un estimado de 24 horas de trabajo (aproximadamente lo que teníamos en deuda técnica)

## B. Costos de detección

### Pruebas unitarias y automáticas
En esta estrategia se invirtió 46 horas de esfuerzo, permitiendo aumentar el cubrimiento de las pruebas a los niveles requeridos (sobre 70%), permitiendo hacer test de regresión ante cualquier cambio, para evidenciar si cada commit afectaba otros requerimientos preexistentes.
En caso de no existir, el costo de depurar un código que probablemente no fue hecho por el mismo desarrollador (o que ha olvidado como funciona) se traduce en un esfuerzo mayor (se estima al menos 60 horas en el ciclo 4, pero serían mas en ciclos futuros o cuando rote el personal).

### Verificación de la funcionalidad integrada (Pruebas de usuario)
En el anterior ciclo se evidenció que aunque los desarrolladores finalizaban sus asignaciones no se preocupaban por cómo estas interactuaban con otras, existiendo algunas veces funcionalidades que no tenían acceso si no se insertaban datos específicos en la base de datos (condiciones provenientes de otros módulos). Dado esto y para medir los costos de calidad y no conformidad se decidió que toda funcionalidad sería probada por otro(s) miembros del equipo que no la hubieran desarrollado. Para tal fin se destinó un 20% del tiempo estimado de desarrollo, finalmente fueron 9 horas de esfuerzo.

#### Resultado pruebas de calidad:
- Detección de errores en R11 (relacionados con frontend y logic)
- Detección de error en R12 (relacionado con frontend)
- Discusión de algunos escenarios que debieron ser explicados al probador (inicialmente parecían errores, pero no lo fueron)

En la resolución de estos bugs se gastó un esfuerzo de 6 horas. Si el error hubiera llegado a un entorno de producción se hubiera requerido al menos 12 horas de esfuerzo para ser solventados.
Adicionalmente se invirtió otras 40 horas de esfuerzo en aumentar el cubrimiento y disminuir deuda técnica (dicho tiempo hubiera sido menor si se hubiese ejecutado antes, especialmente antes de la salida de 2 miembros del equipo)

# No conformidad
Dado que no hay retribución monetaria en el proyecto ya que es eminentemente académico, los costos de no conformidad como defectos detectados por el cliente final se pueden estimar (mas no medir monetariamente)
Los costos de conformidad igualmente se medirán como un esfuerzo (que se podría traducir a dinero fácilmente)

## Comparativo

|Estrategia| Costo calidad invertido (horas)| Costo de no conformidad prevenido (horas)|
|--------|------------|-----------|
|Capacitación| 6 | 12 |
|Reniones de análisis y diseño| 13 | 24 |
|Pruebas automáticas| 46 | 60 |
|Verificación de la funcionalidad integrada| 9 | 12 |
|Total| 74 | 108 |
![Costos de calidad y de no conformidad](https://docs.google.com/spreadsheets/d/15iCVFsbHondfiwZkQRZxwedPCKYVgyMdAXsq8ILGL4E/pubchart?oid=1494536022&format=image)

## Estrategias adicionales
Queda claro que es mejor invertir preventivamente en calidad y no esperar el costo de la no conformidad.

Para prevenir los errores que aún son detectados, se debería llegar a aplicar revisiones por pares e inspecciones de código.
