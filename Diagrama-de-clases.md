# 🎯 Diagrama de Clases

**link:** 
https://lucid.app/lucidchart/8e1f0bf8-e689-4abd-a77a-cbdc972fb85d/edit?invitationId=inv_61ba279e-2d2b-4c9b-a62f-5b436a0b06a7&page=0_0#

# 🎯 Cohesión 

## **Cohesión de las Clases Seleccionadas**

**Clase Producto:** Muestra una cohesión funcional. 
Existe alta cohesión ya que todos sus atributos (id_producto, codigo, nombre, stock, precio) y el método +consultarHistorial() se centran en la gestión y descripción de un producto individual y su función es inherentemente unitaria por ende la cohesión es funcional. La responsabilidad de esta clase está claramente definida: ser un contenedor para toda la información y comportamiento relacionados con un producto.
Ejemplo: consultarHistorial() usa id_producto para buscar operaciones en HistorialOperaciones.

**Clase Inventario:** Muestra una cohesión comunicacional ya que acceden a los mismos datos del inventario para llevar a cabo sus funciones.
Sus métodos (+obtenerDetallePorProducto(), +consultar_metricas(), +actualizarStock(), etc.) están completamente enfocados en la lógica de negocio de la gestión de un inventario. No realiza tareas ajenas a su propósito principal, lo que la hace fácil de entender, mantener y reutilizar.
Ejemplo: consultar_por_producto() y actualizarStock() dependen del mismo contexto: mantener actualizado el stock.

**Clase Categoría:**  Muestra una cohesión funcional.
Este es el tipo de cohesión más fuerte y se considera el ideal en el diseño de software. Se da cuando todos los elementos de una clase contribuyen de forma esencial a una única y bien definida tarea o a la representación de un solo concepto.
Están directamente relacionados con la gestión y la representación de una categoría. Los atributos definen las propiedades de una categoría, y el método +ver_categoria() se encarga de una operación intrínseca a la categoría misma (mostrar sus detalles).
Ejemplo: Los atributos nombre y descripción son propiedades fundamentales para identificar y describir una categoría.

# 🎯 Acoplamiento

**Acoplamiento entre Categoría y Producto**
Es del tipo acoplamiento de datos, ya que una clase (en este caso, Producto) utiliza un objeto de otra clase (Categoría) como uno de sus atributos o, como en este caso, se relaciona con ella a través de una asociación.
El diagrama muestra una asociación entre Categoría y Producto donde un producto pertenece a una única categoría, y una categoría puede tener muchos productos. El Producto no accede a la lógica interna de Categoría ni a sus métodos, solo conoce la existencia de la categoría para poder asociarse a ella. Esta dependencia se basa en el intercambio de datos (la relación), lo que lo convierte en un acoplamiento de datos, un tipo de acoplamiento débil y deseable.

**Acoplamiento entre Inventario y Producto**
El acoplamiento entre Inventario y Producto es un acoplamiento por Sello, ya que en este tipo de acoplamiento, un módulo le pasa a otro una estructura de datos completa, incluso si el segundo solo necesita una parte. En tu diagrama, Inventario "contiene" múltiples objetos Producto. Métodos como +obtenerDetallePorProducto() o +actualizarStock() en la clase Inventario operan sobre los objetos Producto completos, accediendo a sus atributos (id_producto, stock, precio, etc.).
La relación de composición entre Inventario y Producto implica que la clase Inventario gestiona una colección de objetos Producto. Para realizar sus operaciones (como actualizar el stock o consultar detalles), Inventario debe interactuar con los objetos Producto como entidades completas. Esto significa que Inventario recibe o manipula la estructura de datos completa del Producto, incluso si en una operación específica solo necesita, por ejemplo, el stock.

**Acoplamiento entre Inventario y Categoría**
No existe relación entre Inventario y Categoría por ende, no existe acoplamiento. El Inventario no se comunica directamente con Categoría, sino que lo hace a través de la clase Producto.
El diagrama muestra que Inventario tiene un método +consultar_por_categoria(). Esto implica que Inventario necesita información de Categoría para realizar su consulta. La comunicación debe pasar a través de los objetos Producto que están dentro del Inventario. 

# 🎯 Propuesta de Mejora


## Reducir el acoplamiento con la implementación de metodología DTO

¿Qué es un DTO?
Un DTO es un objeto simple, sin lógica de negocio, cuya única función es transportar datos entre diferentes capas o módulos de una aplicación. A diferencia de las entidades de dominio (como Producto o Usuario en tu diagrama), que contienen tanto datos como lógica, un DTO solo tiene atributos y métodos para acceder a ellos (getters y setters).
Al usar DTOs, las clases de la capa de presentación o servicio ya no necesitan conocer la estructura interna completa de las entidades de dominio. En lugar de pasar un objeto Producto entero (con todos sus métodos y atributos), solo se pasa un ProductoDTO que contiene únicamente los datos relevantes para la operación. Esto evita el acoplamiento por sello (Acoplamiento por Sello (o de Estructura de Datos)), donde se pasa una estructura de datos completa aunque solo se necesite una parte.

Comunicación limpia: Si un servicio necesita los datos de un producto para una operación específica (por ejemplo, solo el nombre y el precio), se podría crear un ProductoPrecioDTO que solo contenga esos dos campos. Esto hace que la comunicación sea más explícita y limita la dependencia de los módulos a solo los datos que realmente necesitan. Esto se alinea con el principio de Acoplamiento de Datos, el más deseable.

Encapsulamiento de la base de datos: Si el esquema de tu base de datos cambia (por ejemplo, si añades un nuevo campo a la tabla de productos), solo necesitas actualizar la entidad de dominio. Si usas DTOs, no es necesario que las capas de presentación o servicio cambien, a menos que necesiten usar el nuevo dato. Esto desacopla el modelo de datos de la lógica de la aplicación.

Ejemplo de Mejora
Considera el método +obtenerDetallePorProducto() en la clase Inventario. En el diseño actual, probablemente devuelve un objeto de la clase Producto.

Propuesta de mejora con DTO:

Creación de un DTO: Se crea una nueva clase simple llamada ProductoDetalleDTO.

class ProductoDetalleDTO {
    private String nombre;
    private String codigo;
    private double precio;
    // getters y setters
}

# 🎯 Modularización

Diseñar una arquitectura modular, escalable y clara, basada en nuestras funcionalidades y el diagrama de clases.

## 🧱 Arquitectura modular propuesta

## 🔍 Detalle de cada módulo


1. ### Usuario

Gestiona el registro, consulta, edición y eliminación de usuarios del sistema, incluyendo la asignación de roles (admin o normal).

**Requerimientos funcionales:**

a) Registro de usuarios

b) Gestión de roles (admin, usuario normal)

c) Listado, eliminación de usuarios (solo admin)

**Clases del diagrama:**

* Usuario

* Admin (hereda de Usuario)

**Justificación:**

Estas clases representan las entidades que gestionan el sistema y hacen pedidos.
Se encargan del registro, autenticación, y gestión de usuarios según su tipo.


2. ### Autenticación 

Encargado del inicio de sesión, generación de tokens JWT y control de acceso según el rol del usuario.

**Requerimientos funcionales:**

a) Login con JWT o sesiones

b) Middleware de permisos por rol

**Justificación:**

Aunque no hay una clase Login o Token, la autenticación se basa en Usuario, y puede modelarse como lógica de negocio en este módulo.


3. ### Inventario

Administra los productos disponibles, su stock, frecuencia de reposición y alerta cuando hay bajo inventario.

**Requerimientos funcionales:**

a) Gestión de productos (crear/editar/eliminar)

b) Consulta del inventario y stock

c) Alertas por bajo stock

d) Registro de frecuencia de reposición

**Clases del diagrama:**

* Inventario

* Producto

**Justificación:**

Inventario tiene métodos como consultar_métricas() y actualizar_stock().
Producto gestiona código, nombre, stock, precio.


4. ### Categorías

Permite crear, editar y eliminar categorías, así como asociarlas a productos para organizar el inventario.

**Requerimientos funcionales:**

a) Crear, editar y eliminar categorías

b) Asociar productos a categorías

**Clases del diagrama:**

* Categoría

**Justificación:**

Categoría tiene relación con Producto.

Métodos como ver_categoria() forman parte de este módulo.


5. ### Reportes

Genera reportes filtrables por fechas, categorías o productos, e incluye cálculos de métricas relevantes del inventario.

**Requerimientos funcionales:**

a) Filtrado por fecha, categoría, producto

b) Generación de reportes

c) Cálculo de métricas

**Justificación:**

Los métodos de resumen, métricas y reportes se manejan aquí, aunque las clases estén en otros módulos.

6. ### Operaciones

Registra todas las entradas y salidas de productos, permite consultar el historial y calcular montos totales de operaciones.

**Requerimientos funcionales:**

a) Basado en la clase HistorialOperaciones del diagrama

b) Registro de movimientos (entradas/salidas)

c) Consultar historial por producto

d) Calcular monto total

**Clases del diagrama:**

* HistorialOperaciones

**Justificación:**

Esta clase maneja el historial de entradas/salidas.
Métodos clave: calcularMontoTotal(), generarReporte().


7. ### Database

Administra la conexión a la base de datos, configuración de ORM y manejo de sesiones de datos para todo el sistema.

**Requerimientos funcionales:**

a) Conexión a base de datos

**Justificación:**

Este módulo soporta técnicamente a todos los anteriores, administrando conexiones y ORM.