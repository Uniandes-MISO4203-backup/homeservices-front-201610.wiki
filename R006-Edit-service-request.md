|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R006 |
|Nombre caso de uso:| Edit service request |
|Autor: | Diego Ruiz |
|Actor:| Customer |
|Resumen:| El actor edita una solicitud de servicio en la aplicación |
|Precondición: | El usuario debe estar autenticado en la aplicación, y tener al menos una solicitud activa |
|Curso básico de eventos:| 1. El usuario selecciona la opción _Service Request_ del menú principal en la aplicación. |
|                        | 2. EL usuario selecciona la opción _Edit_ para la solicitud a editar, la aplicación despliega el formulario con los campos necesarios para la solicitud. |
|                        | 3. El usuario digita la información y guarda la solicitud. |
|                        | 4. La solicitud ha sido editada en la aplicación |
|Postcondición:| La aplicación ha editado una solicitud de servicio |
|Caminos de excepción: |En el paso 3 cuando la información no esta completa la aplicación le informa al usuario para que intente nuevamente.|