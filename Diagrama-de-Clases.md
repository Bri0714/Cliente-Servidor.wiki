## SERVIDOR 

![Diagrama de Clases  (3)](https://github.com/user-attachments/assets/53c1fe77-9fbb-4c07-99b8-6f28df0f96df)

## 📌 Relaciones de Dependencia en el Diagrama UML

### 1. **`ServidorVista` → `Controlador` (Dependencia "use")**
- **Descripción**:  
  La Vista (`ServidorVista`) **usa** al Controlador para procesar las peticiones recibidas desde los clientes.


- **En Código**:  
  ```python
  class ServidorVista:
      def __init__(self):
          self.controlador = Controlador()  # Instancia directa del Controlador

### 1. **`Controlador → BaseDeDatos (Dependencia "use")**
- **Descripción**:  
   El Controlador usa el Modelo (BaseDeDatos) para acceder y manipular los datos de la base de datos

- **En Código**:  
  ```python
  class Controlador:
    def __init__(self):
        self.db = BaseDeDatos()  # Instancia directa del Modelo (BD)


## CLIENTE

![Diagrama de Clases  (4)](https://github.com/user-attachments/assets/0d7cd927-06ec-465a-96dc-024ae89a4b4a)
