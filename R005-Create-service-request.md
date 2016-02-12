|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R005 |
|Nombre caso de uso:| Create service request |
|Autor: | Diego Ruiz |
|Actor:| Customer |
|Resumen:| El actor crea una solicitud de servicio en la aplicación |
|Precondición: | El usuario debe estar autenticado en la aplicación |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación y selecciona login. |
|                        | 2. EL usuario selecciona la opción de _Create account_ el formulario de registro se despliega. |
|                        | 3. El usuario digita su información seleccionando la opción de rol y da continuidad a la validación del registro. |
|                        | 4. La cuenta ha sido creada en la aplicación |
|Postcondición:| Se puede acceder a la aplicación con el caso de uso R001 |
|Caminos de excepción: |En el paso 3 cuando la información no esta completa el sistema le informa al usuario para que intente nuevamente.|