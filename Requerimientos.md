## **Requerimientos Funcionales**  
| Código | Descripción | Usuario | Desarrollador |
| ------------- | ------------- | ------------- | ------------- | 
| Rq01 | El cliente puede solicitar información sobre un usuario ingrensando su _**id_cliente**_ con formato _**entero**_, donde el sistema analizara el formato ingresado de _**id_cliente**_ y le retorna de la base de datos: _**(id_cliente, nombre, id_tarjeta, nombre_banco, numero_tarjeta, cupo_total, cupo_disponible)**_ que es la información asociada al _**id_cliente**_. De no encontrar información asociada o no encontrar el _**id_cliente**_ el sistema arroja un mensaje de error. | N/A | Andres Puentes - Brian Amezquita |
| Rq02 | El cliente puede solicitar el historial de transacciones de una tarjeta especifica por su _**id_tarjeta**_ con formato _**entero**_, donde el sistema analizara el formato ingresado de _**id_tarjeta**_, además si lo desea podrá filtrar por un rango de  _**fecha_inicio**_ y _**fecha_fin**_, donde _**fecha_fin**_ debe ser posterior a _**fecha_inicio**_ y de no seleccionar un rango de fechas se seleccionaran todas las transacciones, luego le retornara de la base de datos: _**(id_tarjeta, id_transaccion, fecha, monto, descripcion)**_ que es la información asociada a _**(id_tarjeta, fecha_inicio y fecha_fin)**_. De no encontrar información asociada, no encontrar el _**id_tarjeta**_ o no encontrar transacciones en las fechas estipuladas el sistema arrojara un mensaje de error. | N/A | Andres Puentes - Brian Amezquita |
| Rq03 | El cliente puede solicitar una tarjeta de crédito ingresando su _**id_cliente**_ con formato _**entero**_ y  _**ingresos**_ con formato _**flotante**_ donde el sistema analizara el formato ingresado de _**id_cliente**_ e _**ingresos** y le devolverá un  | N/A | Andres Puentes - Brian Amezquita |
fecha, producto, precio, lugar, descontando del cupo de la tarjeta seleccionada

## **Requerimientos No Funcionales**  

| Código | Descripción | Usuario | Desarrollador |
| ------------- | ------------- | ------------- | ------------- | 
| Rq01 | El sistema debe permitir la comunicación usando _**TCP**_ entre un _**cliente**_ y un _**servidor**_ mediante _**sockets**_, gestionando _**múltiples**_ clientes simultáneamente. | N/A | Andres Puentes - Brian Amezquita |
| Rq02 |  | N/A | Andres Puentes - Brian Amezquita |
| Rq03 |  | N/A | Andres Puentes - Brian Amezquita |
