# 🎯 Diagrama de Clases

**link:** 
https://lucid.app/lucidchart/8e1f0bf8-e689-4abd-a77a-cbdc972fb85d/edit?invitationId=inv_61ba279e-2d2b-4c9b-a62f-5b436a0b06a7&page=0_0#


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