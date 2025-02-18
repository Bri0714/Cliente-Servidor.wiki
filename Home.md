## Aplicativo para ver saldos y movimientos de tarjetas de crédito
Aplicativo que permite visualizar y filtrar por rango de fecha los movimientos y saldos de las tarjetas de crédito de un cliente, compuesto por los siguientes campos: ID del cliente, Consecutivo tarjeta (Para consulta especifica), rango de fecha. 
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| Python | 3.x o superior |
| SQLite3 | 3.x o superior |
| Datetime | 3.x o superior |

# **Sistemas Distribuidos**  

## **Integrantes**  
- **Brian Alexander Amezquita Parada**  
- **Andres Santiago Puentes Munevar**  

### **Profesor:**  
**Giovanny Alexander Briceño Riveros**  

📍 **Bogotá, 2025**  

---

## **Aplicativo para ver saldos y movimientos de tarjetas de crédito**  

Esta aplicación permite que los clientes de un banco consulten los movimientos y el saldo de sus tarjetas de crédito, donde pueden buscar por rangos de fecha específicos. El programa tiene una arquitectura Cliente - Servidor y aplica el patrón de diseño MVC (Modelo-Vista-Controlador), asegurando una separación clara entre la lógica de negocio, la interfaz de usuario y la gestión de datos.  

## **Instrucciones para Descargar y Ejecutar el Programa en Visual Studio Code IDE 1.97.2**  

### **1️⃣ Descargar Visual Studio Code IDE 1.97.2**  
Si aún no tienes Visual Studio Code instalado, sigue estos pasos:  
1. Descarga  Visual Studio Code 1.97.2 desde la página oficial:  
   - [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)  
2. Instala Visual Studio Code siguiendo las instrucciones según tu sistema operativo.  
3. Asegúrate de tener configurado **Python 3.x o superior**.  

### **2️⃣ Clonar el Repositorio**  
1. Abre la terminal o Git Bash y ejecuta:  
   ```bash
   git clone [URL_DEL_REPOSITORIO]
   ```
2. Abre Visual Studio Code y selecciona **"Abrir Archivo"**.  
3. Navega hasta la carpeta donde clonaste el repositorio y ábrelo.  

### **3️⃣ Configurar Dependencias**  
- La aplicación usa **SQLite3** y **Datatime**. Asegúrate de agregar las librerías necesarias en Visual Studio Code:  
  1. En la terminal de python escribe **python -m venv venv**.  
  2. Ahora activamos el entorno virtual en la terminal **venv\Scripts\activate**.  
  3. Importamos las librerias 
```python
import sqlite3
import datetime

```


### **4️⃣ Ejecutar la Aplicación**  
1. En la barra lateral de Visual Studio Code, abre la carpeta Servidor.  
2. Abre el archivo **Controlador.py** en la ubicación `Servidor/Controlador/Controlador.py`.   
3. Ejecuta el servidor en la terminal: `python Servidor/Controlador/Controlador.py`  

---

## **Pruebas y Validaciones**  
🔹 **Restricciones Implementadas:**  
✅ 

🔹 **Casos de Prueba:**  
- ✅  
-  ❌  


---
