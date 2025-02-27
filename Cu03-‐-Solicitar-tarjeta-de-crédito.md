## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Solicitar tarjeta de crédito |
| Descripción | Permite al cliente solicitar una tarjeta de crédito proporcionando su _**id_cliente**_ (entero) e _**ingresos**_ (valor flotante mayor a 0). El sistema genera un _**numero_tarjeta**_ único y asigna un _**cupo_total**_ que es el doble de los ingresos, registrando esta información en la base de datos. |
| Datos de entrada | _**id_cliente**_ y _**ingresos**_ |
| Datos de salida | _**numero_tarjeta**_ y _**cupo_total**_ |
| Actor | Cliente |
| Requerimientos base | [Rq03](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos), [Rq07](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos) |
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. El cliente ingresa su _**id_cliente**_ e _**ingresos**_ | 1.1. El sistema valida los formatos de ambos datos. |
| | 1.2. Se calcula el _**cupo_total**_ = 2 x _**ingresos**_. |
| | 1.3. El sistema genera un _**numero_tarjeta**_ único. |
| | 1.4. Se guarda en la base de datos la asociación: _**numero_tarjeta**_, _**cupo_total**_ y  _**id_cliente**_. |
| 2. El sistema retorna el _**numero_tarjeta**_ y el _**cupo_total**_ asignado.| |


## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. Si la información ingresada es inválida | 1.1. se muestra un mensaje de error y no se procede con la generación de la tarjeta. |
