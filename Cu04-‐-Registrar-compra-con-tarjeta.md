## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Registrar compora con tarjeta |
| Descripción | Permite al cliente registrar una compra realizada con una tarjeta, ingresando los datos: _**(numero_tarjeta, id_transaccion, fecha, monto, descripcion)**_. Es necesario que el _**numero_tarjeta**_ exista en la base de datos y el _**id_transaccion**_ no debe estar registrado previamente para esa tarjeta.
| Datos de entrada | _**numero_tarjeta**_, _**id_transaccion**_, _**fecha**_, _**monto**_, _**descripcion**_. |
| Datos de salida | N/A |
| Actor | Cliente |
| Requerimientos base | [Rq04](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos), [Rq07](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos) |
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. El cliente ingresa los datos de la compra: _**numero_tarjeta**_, _**id_transaccion**_, _**fecha**_, _**monto**_, _**descripcion**_. | 1.1. El sistema verifica la existencia de _**numero_tarjeta**_. |
| | 1.2. Se comprueba que _**id_transaccion**_ no haya sido registrado anteriormente. |
| | 1.3. El sistema guarda la transacción en la base de datos. |
| 2. El sistema confirma el registro de la compra.| |


## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. Si el _**numero_tarjeta **_no existe o el _**id_transaccion**_ ya está registrado| 1.1. se muestra un mensaje de error y no se guarda la información. |

