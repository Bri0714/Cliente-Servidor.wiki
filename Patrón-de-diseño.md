# Patrón de Diseño Modelo-Vista-Controlador (MVC)

## Introducción al Patrón MVC

El **Modelo-Vista-Controlador (MVC)** es un **patrón de diseño arquitectónico** ampliamente utilizado en el desarrollo de software para organizar el código de manera modular y mejorar su mantenimiento. Su principal objetivo es **separar la lógica de negocio, la interfaz de usuario y la gestión de eventos**, permitiendo que cada componente sea independiente y reutilizable.

### **Componentes del MVC**

1. **Modelo (Model)**  
   - Representa los datos y la lógica de negocio de la aplicación.
   - Gestiona el acceso a la base de datos o cualquier otro recurso de datos.
   - No debe contener lógica de presentación.

2. **Vista (View)**  
   - Se encarga de la presentación de los datos al usuario.
   - Recibe datos del modelo y los muestra de una manera comprensible.
   - No debe contener lógica de negocio.

3. **Controlador (Controller)**  
   - Actúa como intermediario entre la Vista y el Modelo.
   - Procesa las entradas del usuario y llama a los métodos apropiados del modelo.
   - Actualiza la vista en función de los cambios en el modelo.

### **Ventajas del Patrón MVC**
- **Separación de responsabilidades**, lo que facilita la mantenibilidad del código.
- **Reutilización de componentes**, permitiendo usar el mismo modelo con diferentes vistas.
- **Facilita las pruebas unitarias**, ya que cada componente puede probarse por separado.
- **Mejor organización del código**, reduciendo la complejidad y aumentando la escalabilidad.

---

# Implementación del MVC en la Aplicación para consultar tarjetas de crédito

A continuación, se describe cómo se implementó el patrón **MVC** en la aplicación para consultar tarjetas de crédito.




