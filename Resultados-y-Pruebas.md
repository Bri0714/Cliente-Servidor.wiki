# Resultados y Pruebas del Sistema de gestión de tarjetas de crédito
## Introducción

Este documento detalla las pruebas realizadas al sistema de gestión de tarjetas de crédito desarrollado con el patrón de diseño MVC. Se validaron distintos escenarios para garantizar la funcionalidad y robustez del sistema.
---

## Pruebas Realizadas

### 1. Consulta Exitosa de las tarjetas de un cliente
**Descripción:** Verificar que al consultar un cliente se muestran los datos de las tarjetas asociadas al mismo de manera correcta.

**Pasos:**
1. Seleccionar un cliente.
2. No seleccionar un rango de fechas.
3. Ver los detalles

**Resultado esperado:** El sistema muestra los datos de la o las tarjetas asociadas al cliente seleccionado.

![image](https://github.com/user-attachments/assets/41a227bd-3355-4b2a-ad32-1f24969ed01b)

---

### 2. Tarjetas sin compras
**Descripción:** Mostrar que cuando no se tiene compras registradas con la o las tarjetas el contador de compras sera **0**, se tendra disponible todo el saldo y no mostrara compras.

**Pasos:**
1. Seleccionar un cliente sin compras.
2. No seleccionar un rango de fechas.
3. Ver los detalles

**Resultado esperado:** El sistema muestra los datos de la o las tarjetas asociadas al cliente seleccionado pero sin compras.


![image](https://github.com/user-attachments/assets/f3f84ba1-0292-4b75-ba83-1c81dc52150c)

---

### 3. Filtro por rango de fechas
**Descripción:** Filtrar las compras con la o las tarjetas según un rango de fecha seleccionado por el cliente.

**Pasos:**
1. Seleccionar un cliente.
2. Seleccionar un rango de fechas.
3. Ver los detalles
**Resultado esperado:** El sistema muestra los datos de la o las tarjetas asociadas al cliente seleccionado en el rango de fechas seleccionado.

![image](https://github.com/user-attachments/assets/8c77ee2d-b38e-46f0-82a6-590f728e78c8)



