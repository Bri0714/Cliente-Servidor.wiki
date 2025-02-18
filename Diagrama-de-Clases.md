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

```markdown
# 🔍 Relaciones de Dependencia UML (Servidor + Cliente)

---

## 🖥 **Servidor (MVC)**

### 1. **`ServidorVista` ➔ `Controlador` (Composición)**
- **Tipo**: Composición (🖤 línea sólida con diamante negro en UML).
- **Explicación**:  
  La Vista (`ServidorVista`) **crea y posee** al Controlador. Ambos comparten ciclo de vida: si se destruye la Vista, también se destruye el Controlador.
- **Código**:  
  ```python
  class ServidorVista:
      def __init__(self):
          self.controlador = Controlador()  # Creación directa
  ```

### 2. **`Controlador` ➔ `BaseDeDatos` (Composición)**
- **Tipo**: Composición (🖤 línea sólida con diamante negro).  
- **Explicación**:  
  El Controlador **contiene** el Modelo (`BaseDeDatos`). Accede directamente a la lógica de persistencia de datos.
- **Código**:  
  ```python
  class Controlador:
      def __init__(self):
          self.db = BaseDeDatos()  # Instancia única del Modelo
  ```

---

## 📱 **Cliente (MVC)**

### 1. **`ClienteVista` ➔ `ClienteControlador` (Composición)**
- **Tipo**: Composición (🖤 línea sólida con diamante negro).  
- **Explicación**:  
  La Vista (`ClienteVista`) inicializa y **posee** al Controlador. Relación fuerte: el Controlador no existe sin la Vista.
- **Código**:  
  ```python
  class ClienteVista:
      def __init__(self):
          self.controlador = ClienteControlador(self)  # Inyección de dependencia
  ```

### 2. **`ClienteControlador` ➔ `ClienteModelo` (Composición)**
- **Tipo**: Composición (🖤 línea sólida con diamante negro).  
- **Explicación**:  
  El Controlador **gestiona** el Modelo (`ClienteModelo`), encargado de comunicarse con el servidor.
- **Código**:  
  ```python
  class ClienteControlador:
      def __init__(self):
          self.modelo = ClienteModelo()  # Acceso directo al Modelo
  ```

### 3. **`ClienteControlador` ⇢ `ClienteVista` (Dependencia)**
- **Tipo**: Dependencia (`----->` línea discontinua con flecha).  
- **Explicación**:  
  El Controlador **usa métodos** de la Vista para actualizar la interfaz (ej: `mostrar_clientes()`), pero no la posee.
- **Código**:  
  ```python
  class ClienteControlador:
      def cargar_clientes(self):
          self.vista.mostrar_clientes(...)  # Llamada a la Vista
  ```

### 4. **`Main` ⇢ `ClienteVista` (Dependencia)**
- **Tipo**: Dependencia (`----->` línea discontinua con flecha).  
- **Explicación**:  
  La clase `Main` inicia la Vista (`ClienteVista`) pero no la controla después de su creación.
- **Código**:  
  ```python
  def main(page):
      ClienteVista(page)  # Creación sin retención de referencia
  ```

---

## 🔑 **Clave de Símbolos UML**
- **Composición (🖤)**:  
  Línea sólida + diamante negro. Indica **posesión fuerte** (el objeto contenedor gestiona el ciclo de vida del contenido).  
  Ej: `ServidorVista` → `Controlador`.

- **Dependencia (`----->`)**:  
  Línea discontinua + flecha. Indica **uso temporal** sin posesión.  
  Ej: `Controlador` usa métodos de `Vista`.

---

**✅ Validación del MVC**:  
Ambos lados (servidor/cliente) cumplen con la separación de responsabilidades:
- **Modelo**: Solo datos/lógica de negocio.
- **Vista**: Solo UI/comunicación.
- **Controlador**: Intermediario sin estado propio.
```