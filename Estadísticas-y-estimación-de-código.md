## Reporte de código y relación con estimación PROBE

### Desarrollo
Los datos de las métricas pueden ser vistos de forma detallada por capa y tipo de requerimiento en: https://docs.google.com/spreadsheets/d/15iCVFsbHondfiwZkQRZxwedPCKYVgyMdAXsq8ILGL4E/edit?usp=sharing

| | Frontend LOC| Frontend Test LOC|Total frontend| Services LOC| Services TEST LOC | Total services|Logic LOC | Logic Test LOC |Total logic| 
|------|------|------|------|------|------|------|------|------|------|
|Requerimientos |448 |316 |764|358 |252 |610 |325 |319| 644 |
|Deuda técnica |117 |112 |229|210 |953 |1163 |55 |480|535 | 
|Total |565|428|993|568|1205|1773|380|799|1179| 


![](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image.png)
![](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(1).png)

#### Medición
Para la medición se creó un script bash que se encarga de obtener las métricas por cada uno de las revisiones del repositorio git así:
- Se aprovecha el repositorio y la herramienta CLOC de unix para obtener la cantidad de líneas en cada una de las revisiones.
- Se obtiene cantidad de líneas en cada uno de los directorios (para separar capas) y se hace lo mismo para la revisión padre.
- Las revisiones merge no se tienen en cuenta (es código que ya está contabilizado y tiene 2 padres)
- Se genera un csv para filtrarse según desarrollador y comentario (que debe tener el Id del requerimiento)

### Comparación con estimados iniciales PROBE
Los datos de las métricas pueden ser vistos de forma detallada en la hoja Comparativo PROBE de: https://docs.google.com/spreadsheets/d/15iCVFsbHondfiwZkQRZxwedPCKYVgyMdAXsq8ILGL4E/edit?usp=sharing

![](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(2).png)

Se encontró una variación alta con respecto a la estimación PROBE así:

| | Estimado | Real | % | Análisis | Análisis por requerimiento|
|----|----|----|----|----|----|
|Frontend| 260|764|294%|Todas las tareas fueron subestimadas, una de las causas es porque el desarrollo requirió redefinir algunos templates copiados de los originales del NGCrud con algunas variaciones y las estimaciones del código de pruebas fueron muy inexactas |[Ver](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(6).png) ![](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(6).png)|
|Services|1220|610|50%|Se sobrestimó la cantidad de líneas de código. R12 y R15 presentan variaciones pequeñas, pero R13, R17 y R11 se desfasan bastante del estimado. Probablemente haya que escoger otros proxy mas acertados o revisar las tareas desfasadas en qué fallo la estimación |[Ver](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(7).png) ![](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(7).png)|
|Logic|1098|644|59%|Se sobrestimó la cantidad de líneas de código. Las tareas que se les estimó poco código (R13, R15 y R17), son mas o menos acertadas. Probablemente el proxy P (pequeñas) está bien definido, pero el M y G (mediano y grande) deben ser reevaluados. | [Ver](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(8).png) ![](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/image%20(8).png) |