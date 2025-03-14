![image](https://github.com/user-attachments/assets/dbe44842-83d5-4651-815e-108bf14ace26)
# Arquitectura Cliente-Servidor con Monitor y Sockets

## Introducción
Esta arquitectura implementa un sistema Cliente-Servidor con componentes adicionales para mejorar la **disponibilidad, rendimiento y escalabilidad**. El sistema incorpora un **Balanceador de Carga** y un **Monitor de Estado** que trabajan de manera independiente para optimizar la distribución del tráfico y garantizar la salud del sistema. La comunicación entre los componentes se realiza a través de **sockets** en lugar de HTTP.

## Componentes de la Arquitectura

### Cliente
Representa la aplicación que se comunica con el sistema mediante **sockets**.
Se conecta al **Balanceador de Carga**, enviando solicitudes de servicio.
No conoce directamente la infraestructura de servidores subyacente.
Recibe respuestas del **Servidor** a través del **Balanceador de Carga**.

### Balanceador de Carga
Actúa como punto de entrada único para los clientes.
Distribuye las conexiones **socket** entre múltiples instancias de **Servidores**.
Utiliza **algoritmos de balanceo de carga** como **Round Robin, Least Connections o IP Hash** para distribuir las solicitudes de manera eficiente.
Consulta al **Monitor de Estado** para decidir a qué servidor redirigir cada conexión.

### Servidor
**Establece una conexión con el Balanceador de Carga mediante sockets**.
Procesa las solicitudes recibidas y **envía la respuesta de vuelta al Cliente** a través del Balanceador de Carga.
Si es necesario, se comunica con la **Base de Datos** mediante conexiones directas de sockets o consultas SQL.
Su **estado y rendimiento** son monitoreados en tiempo real por el **Monitor de Estado**.

### Base de Datos
Almacena los datos persistentes del sistema.
Gestiona conexiones de múltiples **Servidores** a través de sockets o protocolos específicos de bases de datos.
Asegura **consistencia, integridad y concurrencia** de los datos.

### Monitor de Estado
**Supervisa constantemente los servidores** a través de conexiones **socket**.
Mide métricas de rendimiento como **uso de CPU, memoria, latencia y tiempos de respuesta**.
Se comunica con el **Balanceador de Carga** para **actualizar el estado** de cada servidor.
Detecta **fallos** y puede marcar servidores como inactivos para que el **Balanceador de Carga** los omita hasta que se restablezcan.

## Flujo de Comunicación
1. El **Cliente** establece una conexión **socket** con el **Balanceador de Carga** y envía una solicitud de servicio.
2. El **Balanceador de Carga** selecciona un **Servidor** disponible (considerando el estado monitoreado).
3. La conexión del **Cliente** se redirige al **Servidor** más adecuado.
4. El **Servidor** procesa la solicitud y, si es necesario, se comunica con la **Base de Datos** mediante **sockets** o **consultas SQL**.
5. La respuesta es enviada de vuelta al **Cliente** a través del **Balanceador de Carga**.

## Beneficios de la Arquitectura con Sockets
**Baja latencia:** Reducción del tiempo de respuesta en comparación con HTTP.
**Conexión persistente:** Permite una comunicación **bidireccional en tiempo real** sin la sobrecarga de establecer y cerrar múltiples conexiones HTTP.
**Alta Disponibilidad:** Si un **Servidor** falla, el **Balanceador de Carga** puede redirigir la conexión a otro **Servidor** disponible.
**Escalabilidad:** Se pueden añadir más **Servidores** para soportar un mayor número de conexiones simultáneas.
**Eficiencia:** Al utilizar **sockets**, se reducen los tiempos de espera y se optimiza el uso de **recursos del sistema**.

## Consideraciones de Implementación
Para el **Balanceador de Carga**, se pueden utilizar herramientas como **NGINX con módulo stream, HAProxy, Traefik o soluciones cloud como AWS ELB**.
El **Monitor de Estado** puede implementarse con **Prometheus, Nagios, Zabbix o herramientas de monitoreo en tiempo real**.
Es fundamental implementar un **mecanismo de detección de fallos** para identificar servidores inactivos.
Se recomienda utilizar estrategias de **escalado automático**, basadas en métricas como el **uso de CPU, memoria y número de conexiones activas**.