![Diagrama de Clases  (3)](https://github.com/user-attachments/assets/53c1fe77-9fbb-4c07-99b8-6f28df0f96df)

## 📌 Relaciones de Dependencia en el Diagrama UML

### 1. **`ServidorVista` → `Controlador` (Dependencia "use")**
- **Descripción**:  
  La Vista (`ServidorVista`) **usa** al Controlador para procesar las peticiones recibidas desde los clientes.

- **Tipo de Relación**:  
  **Asociación de composición** (línea continua con flecha sólida en UML, aunque conceptualmente es una dependencia "use").

- **En Código**:  
  ```python
  class ServidorVista:
      def __init__(self):
          self.controlador = Controlador()  # Instancia directa del Controlador