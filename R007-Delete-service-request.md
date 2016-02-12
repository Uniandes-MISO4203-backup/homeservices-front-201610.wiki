|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R007 |
|Nombre caso de uso:| Delete service request |
|Autor: | Diego Ruiz |
|Actor:| Customer |
|Resumen:| El actor borra una solicitud de servicio en la aplicación |
|Precondición: | El usuario debe estar autenticado en la aplicación, y tener al menos una solicitud de servicio activa |
|Curso básico de eventos:| 1. El usuario selecciona la opción _Service Request_ del menú principal en la aplicación. |
|                        | 2. EL usuario selecciona la opción _Delete_ para la solicitud a borrar.|
|                        | 3. La solicitud ha sido borrada en la aplicación |
|Postcondición:| La aplicación ha borrado una solicitud de servicio |
|Caminos de excepción: |En el paso 2 cuando el usuario no tiene solicitudes no podrá realizar la acción.|