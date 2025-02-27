## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Manejo de Múltiples Conexiones |
| Descripción | Posibilidad de crear y realizar varias conexiones simultaneas "Clientes" hacia el servidor usando el protocolo TCP y Sockets.|
| Datos de entrada | N/A |
| Datos de salida | N/A |
| Actor | Cliente |
| Requerimientos base | [Rq06](https://github.com/Bri0714/Cliente-Servidor/wiki/Requerimientos) |
| Autor | AndrewP05 / Bri0714 – 18/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. Varios clientes inician conexión con el servidor | 1.1. El servidor gestiona cada conexión en un hilo independiente |
| 2. Cada cliente realiza diferentes solicitudes | 2.1. El servidor responde a cada cliente sin interferencias |


## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. Si el servidor recibe demasiadas conexiones simultáneas | 1.1. Se rechazan nuevas conexiones hasta liberar recursos |
