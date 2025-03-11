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



## 📌 Relaciones de Dependencia en el Diagrama UML

### 1. **`ClienteVista` ➔ `ClienteControlador` (Composición)**

- **Explicación**:  
  La Vista (`ClienteVista`) inicializa y **posee** al Controlador. Relación fuerte: el Controlador no existe sin la Vista.
- **Código**:  
  ```python
  class ClienteVista:
      def __init__(self):
          self.controlador = ClienteControlador(self)  # Inyección de dependencia
  ```

### 2. **`ClienteControlador` ➔ `ClienteModelo` (Composición)**
 
- **Explicación**:  
  El Controlador **gestiona** el Modelo (`ClienteModelo`), encargado de comunicarse con el servidor.
- **Código**:  
  ```python
  class ClienteControlador:
      def __init__(self):
          self.modelo = ClienteModelo()  # Acceso directo al Modelo
  ```

### 3. **`ClienteControlador` ⇢ `ClienteVista` (Dependencia)**

- **Explicación**:  
  El Controlador **usa métodos** de la Vista para actualizar la interfaz (ej: `mostrar_clientes()`), pero no la posee.
- **Código**:  
  ```python
  class ClienteControlador:
      def cargar_clientes(self):
          self.vista.mostrar_clientes(...)  # Llamada a la Vista
  ```

### 4. **`Main` ⇢ `ClienteVista` (Dependencia)**

- **Explicación**:  
  La clase `Main` inicia la Vista (`ClienteVista`) pero no la controla después de su creación.
- **Código**:  
  ```python
  def main(page):
      ClienteVista(page)  # Creación sin retención de referencia
  ```

**✅ Validación del MVC**:  
Ambos lados (servidor/cliente) cumplen con la separación de responsabilidades:
- **Modelo**: Solo datos/lógica de negocio.
- **Vista**: Solo UI/comunicación.
- **Controlador**: Intermediario sin estado propio.
```