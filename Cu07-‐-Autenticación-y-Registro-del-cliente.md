## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Manejo de Múltiples Conexiones |
| Descripción | Permite al cliente autenticarse en el sistema utilizando _**(id_cliente, password)**_. Si el usuario no está registrado, se le da la opción de registrarse con los datos _**(id_cliente, nombre, password)**_.|
| Datos de entrada | _**id_cliente**_, _**password,**_, _**nombre**_ |
| Datos de salida | N/A |
| Actor | Cliente |
| Requerimientos base | [Rq07](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos) |
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. El cliente ingresa _**id_cliente**_ y _**password**_ para iniciar sesión. | 1.1. El sistema verifica la existencia y validez de los datos en la base de datos. |
|  | 1.2. Si los datos son correctos, se establece la sesión. |
|  | 1.3. Si el usuario no existe, se le permite registrarse ingresando _**(id_cliente, nombre, password)**_. |
|  | 1.4. El sistema guarda la información del nuevo usuario en la base de datos (en caso de registro).|


## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. Si el cliente ingresa datos incorrectos.  | 1.1. Se muestra un mensaje de error indicando qué dato es erróneo. |
