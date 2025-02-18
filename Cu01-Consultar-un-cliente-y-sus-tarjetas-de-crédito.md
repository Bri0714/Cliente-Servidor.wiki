## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Consultar cliente y sus tarjetas de crédito |
| Descripción | consulta un cliente con su ID. Luego retorna la información almacenada en la Base de Datos, si no existe arroja un mensaje diciendo que no posee tarjetas de crédito.|
| Datos de entrada | id_cliente, opcional (fecha_inicio, fecha_fin) |
| Datos de salida | nombre, nombre_banco, numero_tarjeta, cupo_total, fecha, monto, descripcion |
| Actor | Cliente |
| Requerimientos base | [Rq01]() |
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
| 1. Si el id_cliente no se encuentra en la Base de Datos | 1.1. Mensaje que notifica que no se encontró un cliente con ese ID |
| 2. Si no hay transacciones en las fechas estipuladas | 1.1. Mensaje que notifica que no hay movimientos en las fechas estipuladas |