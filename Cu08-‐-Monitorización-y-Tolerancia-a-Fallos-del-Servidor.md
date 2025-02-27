## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Monitorización y Tolerancia a fallos del servidor |
| Descripción | Garantiza la alta disponibilidad del servidor mediante la monitorización periódica y la capacidad de reintentar su levantamiento en caso de caídas. Además, se implementa un mecanismo de timeout en las peticiones del cliente.|
| Datos de entrada | N/A |
| Datos de salida | N/A |
| Actor | Cliente |
| Requerimientos base | [Rq08](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos) |
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. El módulo se activa al iniciar la máquina. | 1.1. Monitorea el estado del servidor cada 2 minutos. |
|  | 1.2. Si el servidor se detecta inactivo, el módulo intenta reiniciarlo hasta 5 veces. |
|  | 1.3. En caso de no lograr levantar el servidor, se registra el fallo en un log con la fecha. |
|  | 1.4. Paralelamente, el cliente establece un timeout de 2 minutos para cada petición.|
|  | 1.5. Si la petición no recibe respuesta, el cliente reintenta hasta 5 veces y, de fallar, también se registra el fallo en el log.|

