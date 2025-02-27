## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Consultar el Historial de una Tarjeta de Crédito |
| Descripción | Consultar una tarjeta de crédito por numero de tarjeta y opcionalmente por un rango de fechas, luego de esto retornara de la base de datos la información asociada al numero de tarjeta y al rango de fechas, si no existe arroja un mensaje de error.|
| Datos de entrada | numero_tarjeta |
| Datos de salida | id_compra, numero_tarjeta, fecha, monto, descripcion |
| Actor | Cliente |
| Requerimientos base | [Rq01](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos), [Rq02](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos), [Rq07](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos)|
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. Registrar los datos de entrada |  |
| 2. Enviar la solicitud al servidor | 2.1. Validar los datos y realizar la consulta |
|  | 2.2. Enviar la respuesta con los datos de salida |
| 4. Mostrar los datos al cliente |  |

## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. Si el numero_tarjeta no se encuentra en la Base de Datos | 1.1. Mensaje que notifica que no se encontró una tarjeta con ese numero de tarjeta |
| 2. Si el numero_tarjeta no tiene transacciones asociadas | 2.1. Mensaje que notifica que no se encontró transacciones con ese numero de tarjeta |
| 3. Si el numero_tarjeta no tiene transacciones en las fechas estipuladas| 3.1. Mensaje que notifica que no se encontró transacciones en el rango de fecha seleccionado |
