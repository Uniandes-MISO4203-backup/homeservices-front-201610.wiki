### Requerimiento
* El sistema debe permitir a un cliente ver un listado de las cotizaciones enviadas por los contratistas interesados en un trabajo. 
* Antes de la fecha de cierre sólo podrá listarlos y ver su estado (Aceptado, Rechazado o Pendiente)
* Después de la fecha de cierre podrá ver los datos de la cotización (costo, descripción, etc)

###Prediseño
* Entidades a crear:No hay entidades a crear. Se depende de la entidad realizada en R7 que representa la invitación a cotizar. Se asume en R8 se la cotizacion se guardará como atributos adicionales en el mismo modelo.
![prediseño](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/NuevoDocumento%203_1.jpg)
* Modificaciones a otras entidades: No hay modificaciones
* Que relaciones hay que agregar: No hay relaciones adicionales
* Queries en el persistense: En el service request del modelo "InvitacionCotizar" deberá tener un método List &gt;InvitacionCotizar&gt; getByCustomerId(Long customerId) (R7 probablemente lo desarrolle). 
* Métodos logic:  List &gt;InvitacionCotizar&gt; getByCustomerId(Long customerId) (R7 probablemente lo desarrolle).
* DTO requeridos o que debe modificar: Los mismos de R7 y R8, adicionando el contractor (objeto completo)
* Converters requeridos o que debe modificar: Los mismos de R7 y R8, adicionando la busqueda del contractor para retornar el objeto completo (al solicitar lista de objetos)
* Servicio REST API: 

Método|URI|Acción|Parámetros|Cuerpo|Retorno
:--:|:--:|:--:|:--:|:--:|:--:
**GET**|serviceRequests/*:serviceRequestsid*/invitacioncotizars/*|Lista de invitaciones a cotizar asociado a ServiceRequest|**@PathParam serviceRequestsid**: Identificador de instancia de ServiceRequest<||Lista de registros de invitaciones a cotizar(Invitaciones)
```javascript
{
    id: '' /*Tipo Long*/,
    contractor: {} /*Contractor*/,
    state: '' /*String*/,
    createdAt: '2016040411111' /* DateTime*/,
    description: '' /*String*/,
    value: 10000 /*BigDecimal*/
}
```


* Prototipo visual Wireframe:
![wireframe](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/predise%C3%B1o/documents/screenshot-localhost%209000%202016-04-06%2015-25-39.png)
* Dependencia a otras pantallas en desarrollo: dependo de la lista de service request para el customer http://localhost:9000/#/serviceRequest/ . desde allí sale el botón de acceso
![Boton ](https://raw.githubusercontent.com/MISO4203-201610/HomeServices-Front/ba0f5950ea66a5cbbeb48bea102d280e0675a61e/documents/screenshot-localhost%209000%202016-04-06%2014-35-46.png)