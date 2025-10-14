# Diagramas de casos de uso:

Link a los diagramas en Lucidchart de Inicio de Sesión y Registro:
https://lucid.app/lucidchart/47e0e6d8-e65a-4a41-a68c-0145ef605546/edit?viewport_loc=-466%2C-544%2C2776%2C1367%2C0_0&invitationId=inv_06c747ed-58b9-46b0-8c8f-2e7fe434a192


Link a los diagramas en Lucidchart Panel de administrador y referido:
https://lucid.app/lucidchart/981a4f09-4a0b-40da-9fb8-656f40b7ce5b/edit?beaconFlowId=41528C415E828BC2&invitationId=inv_b37decaf-8afa-4162-b988-29b65534e7d1&page=0_0#

# Evidencia 6: Arquitectura y Modelado del Software

### Ejemplo: caso de uso de Registro
<img width="721" height="454" alt="image" src="https://github.com/user-attachments/assets/f5b4c6cb-6c90-4a95-8f5d-d2f619b43cfb" />

El usuario accede a la aplicación ingresando por Botón "Registro", debe llenar el formulario con sus datos, la aplicación valida en base de datos que los mismos seas correctos y que no exista previamente ese usuario, en caso de ser correctos se acepta y se redirige a "Inicio de sesión".

### Diseño Base de datos (Usuarios - Inventario)
<img width="251" height="237" alt="image" src="https://github.com/user-attachments/assets/042ce43d-b72f-44b7-af9c-d1c345a68e31" />


En relación al caso de uso explicado, una vez que el usuario envía el formulario con datos validos desde la aplicación Angular (Frontend), el Backend se encarga de revisar que el correo del usuario no exista en Base de Datos (Tabla Usuarios), además debe verificar si el usuario indicó si es "Referido" o no:

   a) En el caso de no serlo se genera el usuario y se crea un inventario para el mismo (Tabla Inventario);

   b) En el caso de indicar que es Referido, debió añadir el campo de correo del usuario administrador, en ese caso el Backend valida que exista ese    correo y en ese caso asigna el mismo inventario para el usuario referido que se esta registrando.

De esta forma el usuario completa su registro en la aplicación recibiendo un mensaje de éxito y siendo redirigido al Inicio de sesión.
El usuario "Referido" es un colaborador del usuario "Administrador" teniendo limitaciones de operaciones dentro de la aplicación.

### Principio SOLID

**Principio Seleccionado: Single Responsibility (Responsabilidad Única)**
Se identificó la aplicación del principio de responsabilidad única en el archivo categoria.service.ts, ubicado en: Frontend/src/app/services/categoria.service.ts


**Fundamentación**
El principio de Responsabilidad Única establece que una clase debe tener una única razón para cambiar, es decir, una única responsabilidad. En este caso, CategoriaService cumple con este principio porque:

* Su única función es interactuar con la API para gestionar datos de categorías.
* No contiene lógica de presentación, validación ni operaciones de otras entidades.
* Está desacoplado de otros servicios como productos o usuarios, lo que evita dependencias innecesarias.

**Beneficios para el Sistema**
* Mantenibilidad: Si se modifica la estructura de las categorías o la URL de la API, solo se actualiza este servicio.
* Escalabilidad: Se pueden agregar nuevos servicios para otras entidades sin afectar el de categorías.
* Testeo: Es fácil simular peticiones HTTP y verificar el comportamiento del servicio en pruebas unitarias.