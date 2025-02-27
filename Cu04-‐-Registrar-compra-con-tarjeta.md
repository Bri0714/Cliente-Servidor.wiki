## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Registrar compora con tarjeta |
| Descripción | Permite al cliente registrar una compra realizada con una tarjeta, ingresando los datos: _**(numero_tarjeta, id_transaccion, fecha, monto, descripcion)**_. Es necesario que el _**numero_tarjeta**_ exista en la base de datos y el _**id_transaccion**_ no debe estar registrado previamente para esa tarjeta.
 |
| Datos de entrada | _**numero_tarjeta**_, _**id_transaccion**_, _**fecha**_, _**monto**_, _**descripcion**_. |
| Datos de salida | N/A |
| Actor | Cliente |
| Requerimientos base | [Rq04](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos), [Rq07](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos) |
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. El cliente ingresa los datos de la compra:  | 1.1. El sistema valida los formatos de ambos datos. |
| | 1.2. Se calcula el _**cupo_total**_ = 2 x _**ingresos**_. |
| | 1.3. El sistema genera un _**numero_tarjeta**_ único. |
| | 1.4. Se guarda en la base de datos la asociación: _**numero_tarjeta**_, _**cupo_total**_ y  _**id_cliente**_. |
| 2. El sistema retorna el _**numero_tarjeta**_ y el _**cupo_total**_ asignado.| |


## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. Si la información ingresada es inválida | 1.1. se muestra un mensaje de error y no se procede con la generación de la tarjeta. |
