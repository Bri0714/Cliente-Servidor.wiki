## SERVIDOR 

![Diagrama de Clases  (3)](https://github.com/user-attachments/assets/53c1fe77-9fbb-4c07-99b8-6f28df0f96df)

![Diagrama de Clases](https://github.com/user-attachments/assets/419ea44a-cdc5-4ede-901a-5295a68a6b1b)


# Relaciones de Dependencia en el Diagrama UML

## 1. `ServidorVista` → `Controlador` (Dependencia "use")
- **Descripción**:  
  La capa de Vista, representada por `ServidorVista`, se encarga de gestionar las conexiones y peticiones de los clientes. Para procesar estas solicitudes, la vista **usa** al `Controlador`, que actúa como intermediario entre la presentación (Vista) y la lógica de negocio/datos (Modelo).

- **En Código**:
  ```python
  class ServidorVista:
      def __init__(self, host="localhost", puerto=5000):
          # Configuración del servidor y conexión de red
          self.host = host
          self.puerto = puerto
          self.servidor = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
          self.servidor.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
          # Dependencia directa: instanciamiento del Controlador
          self.controlador = Controlador()
          self.ejecutando = True

# 2. Controlador → BaseDeDatos (Dependencia "use")

## Descripción
El **Controlador** implementa la lógica de negocio y coordina operaciones entre la vista y el modelo. Utiliza la clase `BaseDeDatos` (Modelo) para gestionar:
- Conexiones a bases de datos
- Ejecución de consultas
- Modificaciones de datos

**Propósito**: Separar la lógica de acceso a datos de la lógica de negocio.

- ## ¨**En Código**:
  ```python
  class Controlador:
      def __init__(self):
          # Dependencia directa: instanciamiento del Modelo (BaseDeDatos)
          self.db = BaseDeDatos()
          # Lock para manejo de concurrencia en operaciones críticas
          self.bloqueo = Lock()
          self.tarjetas_bloqueadas = {}  # Diccionario para controlar bloqueos en tarjetas


## 3. Otros Aspectos Relevantes del Sistema

### Gestión de la Base de Datos en `BaseDeDatos`:
- Se establece la conexión a una base de datos **SQLite**.
- Se crean las tablas necesarias (`cliente`, `tarjeta`, `compras` y `pago`) si no existen.
- Se implementan métodos para:
  - Precargar datos.
  - Registrar clientes, tarjetas, compras y pagos.
  - Consultar detalles (por cliente o por tarjeta).

### Concurrencia y Seguridad en el `Controlador`:
- El `Controlador` utiliza un objeto **Lock** para prevenir condiciones de carrera.
- Se aplican mecanismos de bloqueo temporal en las tarjetas durante consultas o actualizaciones concurrentes.

### Comunicación Cliente-Servidor en `ServidorVista`:
- La clase `ServidorVista` implementa un **servidor basado en sockets** que, mediante **hilos**, atiende múltiples clientes de forma concurrente.
- Cada petición del cliente se procesa mediante el `Controlador`, asegurando la **separación de responsabilidades**.



## CLIENTE

![Diagrama de Clases  (4)](https://github.com/user-attachments/assets/0d7cd927-06ec-465a-96dc-024ae89a4b4a)

![Diagrama de Clases](https://github.com/user-attachments/assets/b3f40840-23e9-4d0f-9ae7-1c09d08efde4)



## 📌 Relaciones de Dependencia en el Diagrama UML (Cliente)

### 1. **`ClienteVista` ➔ `ClienteControlador` (Composición)**
- **Explicación**:  
  La Vista, representada por `ClienteVista`, es responsable de la interfaz de usuario y la interacción con el usuario. En su constructor se crea e inyecta el `ClienteControlador`, estableciendo una relación de composición, ya que el controlador no tendría sentido sin la vista.
- **Código**:
  ```python
  import flet as ft
  from Controlador.controlador import ClienteControlador

  class ClienteVista:
      def __init__(self, page: ft.Page):
          self.page = page
          # Inyección de dependencia: la vista crea y posee al controlador
          self.controlador = ClienteControlador(self)
          # ... (inicialización de controles y otros elementos de la UI)

## 2. ClienteControlador ➔ ClienteModelo (Composición)

**Explicación:**  
El `ClienteControlador` se encarga de la lógica de negocio y coordina la comunicación entre la vista y el servidor. Para ello, instancia el `ClienteModelo`, que se ocupa de la comunicación con el servidor, estableciendo así una relación de composición.

- **Código:**: 
   ```python
   from Modelo.modelo import ClienteModelo
   import threading
   import time

   class ClienteControlador:
       def __init__(self, vista):
           # Acceso directo al Modelo: el controlador crea y posee al modelo
           self.modelo = ClienteModelo()
           self.vista = vista
           self.ultimo_detalle = None
           self.tarjeta_actual = None  # Almacena la tarjeta actualmente consultada
           self.pending_actions = []   # Cola de acciones pendientes en caso de fallo

          # Inicia un hilo para monitorizar la conexión con el servidor
          threading.Thread(target=self.monitor_conexion, daemon=True).start()

       # Ejemplo de método donde se utiliza la vista para actualizar la UI
       def cargar_clientes(self):
           # Se obtiene la lista de clientes y se actualiza la vista
           clientes = self.modelo.enviar_peticion({"accion": "listar_clientes"})
           self.vista.mostrar_clientes(clientes)

## 3. ClienteControlador ⇢ ClienteVista (Dependencia)

**Explicación:**  
Aunque el controlador posee el modelo, para actualizar la interfaz y notificar cambios, usa métodos de la vista. Esta dependencia es direccional: el controlador llama a funciones en la vista (por ejemplo, para mostrar mensajes, detalles o actualizar controles), pero no controla la existencia de la vista.

- **Código**:
   ```python
   class ClienteControlador:
       # ... (otros métodos e inicialización)

       def conectar_al_servidor(self):
           respuesta = self.modelo.conectar()
           if "mensaje" in respuesta:
               # Uso de la vista para mostrar mensajes al usuario
               self.vista.mostrar_mensaje(respuesta["mensaje"])
               self.vista.habilitar_ver_detalles()
           else:
               self.vista.mostrar_mensaje("Error: No se pudo conectar al servidor")

## 4. Main ⇢ ClienteVista (Dependencia)

**Explicación:**  
La función principal (o el punto de entrada) del cliente crea la instancia de `ClienteVista` y la inicia, estableciendo una relación de dependencia. A partir de ese momento, la vista se encarga de gestionar la interfaz y la interacción con el usuario.

- **Código:**: 
   ```python
   import flet as ft
   from ClienteVista import ClienteVista

   def main(page: ft.Page):
       # Creación e inicialización de la vista; la referencia se pasa internamente
       ClienteVista(page)

   # La función 'ft.app(target=main)' se encarga de iniciar la aplicación Flet.
   if __name__ == "__main__":
       ft.app(target=main)



## ✅ Validación del MVC (Modelo-Vista-Controlador)

En esta arquitectura:

- **Modelo:** `ClienteModelo` se encarga de la lógica de comunicación con el servidor y la manipulación de datos.
- **Vista:** `ClienteVista` es responsable de la interfaz de usuario y la interacción directa con el usuario, usando Flet para crear la UI.
- **Controlador:** `ClienteControlador` actúa como intermediario, coordinando la comunicación entre la Vista y el Modelo, sin poseer estado propio significativo.



