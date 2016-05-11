## Reporte de Desarrollo y cubrimiento de pruebas

### Pruebas automáticas Frontend
Al finalizar el desarrollo se logró un cubrimiento del 83.8% de las líneas de código y un 63% de cubrimiento en condicionales (http://157.253.238.75:9000/dashboard/index/33821).
Esta tarea se delegó en un único desarrollador (Jair) especializado en todo la parte de frontend.
Para lograr este cubrimiento tuvo que desarrollar varias tareas:
- Solucionar problemas heredados de pruebas automáticas (algunas pruebas autogeneradas estaban fallando en algunos casos por errores de URL.
- Mejorar script de pruebas e2e para poder correr solo una prueba.
- Depurar y solucionar error de iteración de pruebas, dado que protractor mantiene el estado de módulos Mock agregados entre las diferentes pruebas (https://github.com/angular/protractor/issues/567)
- Usar ServiceMock de angular para capturar peticiones que no cumplen con los requisitos del NgCrudMock
- Desarrollar un total de 428 líneas de código para pruebas.

### Deuda técnica Frontend
La deuda técnoca final fue de 1 hora quedando un solo hallazgo por resolver. Al inicio del ciclo era de 1h 30m (reducción de 33%)
El hallazgo corresponde al controlador contractorsByServiceRequestCtrl.js (http://157.253.238.75:9000/issues/search#issues=AVSbOTRUA6WFuvT6iB6b) que tiene una complejidad ciclomática de 12 siendo 10 el máximo permitido. Dicha medida parece incorrecta dado que pese a que el controlador Angular es definido en una función javascript, no se ejecuta de forma lineal. 
La tarea se pospone porque aunque sería mejor tratar de dividir el controlador para que sea mas fácil de entender, el tiempo para arreglarlo podría ser mayor a 1 hora.

### Pruebas automáticas Backend
Al finalizar el desarrollo se logró un cubrimiento del 77.7% de las líneas de código y un 74.3% de cubrimiento en condicionales (http://157.253.238.75:9000/dashboard/index/33873).
Las pruebas fueron desarrolladas por cada desarrollador, los nuevos miembros del equipo colaboraron fuertemente en hacer pruebas automáticas de las partes heredadas a las que les hacía falta.
En total se desarrollarón 1773 LOC de pruebas en Services (servicios y convertidores) y 1179 LOC en Logic (Ejb y persistence). El cubrimiento es mayor en la capa services (79%) que en la capa logic (67.5%).
### Deuda técnica Backend
Al finalizar el ciclo la deuda técnica es de 4h 4m, al iniciar el cíclo era de 3d 5h (reducción aproximada de 85%).
Los nuevos miembros del equipo participaron activamente en la tarea de reducir la deuda técnica, los hallazgos que Sonar detecta el autor, son solucionados por él mismo.
Quedan por solucionar 16 hallazgos, 14 mayores y 2 menores.
Mayores:
- 9 son de malas prácticas, principalmente por servicios que no tienen cubrimiento total de pruebas.
- 2 por uso genérico de excepciones (throws Exception), pudiendo usar tipos mas específicos.
- 2 por constructores vacíos (generados por defecto)
- 1 por código duplicado
Menores
- 2 por asignación de variables que pueden ser retornadas inmediatamente

Algunos hallazgos de se consideran Falso positivo:
- Código duplicado: dado que la estructura de los Entity y los DTO, pese a ser similares, en realidad no hay forma de simplificar dicho código.
- Constructores private para clases abstract (Converters), no se hacen porque generan bajas en cubrimiento

### Pruebas de usuario
En el anterior ciclo se evidenció que aunque los desarrolladores finalizaban sus asignaciones no se preocupaban por cómo estas interactuaban con otras, existiendo algunas veces funcionalidades que no tenían acceso si no se insertaban datos específicos en la base de datos (condiciones provenientes de otros módulos). Dado esto y para medir los costos de calidad y no conformidad se decidió que toda funcionalidad sería probada por otro(s) miembros del equipo que no la hubieran desarrollado. Para tal fin se destinó un 20% del tiempo estimado de desarrollo.
El proceso redundó en:
- Detección de errores en R11 (relacionados con frontend y logic)
- Detección de error en R12 (relacionado con frontend)
- Discución de algunos escenarios que debieron ser explicados al probador (inicialmente parecían errores, pero no lo fueron)
