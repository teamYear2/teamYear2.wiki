Diagrama Relacional (lógico): https://lucid.app/lucidchart/2f28014c-7637-4c95-90e7-9d37519ee700/edit?viewport_loc=-807%2C-239%2C2505%2C1081%2C0_0&invitationId=inv_b7a50461-2f76-455f-a119-dc035a4e8229

Diagrama Entidad-Relación (conceptual): https://drive.google.com/file/d/1kGxVJ2KKaTUSbnM0PPCEbAtXO4bF2Oyo/view?usp=sharing

Diagrama Relacional (físico): 

-- 1. Tabla Categorías
CREATE TABLE Categorias (
    idCategoria SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255)
);

-- 2. Tabla Productos
CREATE TABLE Productos (
    idProducto SERIAL PRIMARY KEY,
    idCategoria INT NOT NULL,
    codigo VARCHAR(100) UNIQUE NOT NULL,
    descripcion VARCHAR(255),
    nombre VARCHAR(100) NOT NULL,
    FOREIGN KEY (idCategoria) REFERENCES Categorias(idCategoria)
);

-- 3. Tabla Inventario
CREATE TABLE Inventario (
    idInventario SERIAL PRIMARY KEY,
    descripcion VARCHAR(255),
    fechaCreacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TYPE tipo_operacion_enum AS ENUM ('entrada', 'salida');

-- 4. Tabla DetalleOperaciones
CREATE TABLE DetalleOperaciones (
    idOperaciones SERIAL PRIMARY KEY,
    idInventario INT NOT NULL,
    idProducto INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    tipoOperacion tipo_operacion_enum NOT NULL,
    fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (idInventario) REFERENCES Inventario(idInventario),
    FOREIGN KEY (idProducto) REFERENCES Productos(idProducto)
);

-- 5. Tabla Usuarios
CREATE TABLE Usuarios (
    dni INT PRIMARY KEY,
    idInventario INT NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    telefono INT,
    contrasena VARCHAR(20) NOT NULL,
    referido VARCHAR(100),
   FOREIGN KEY (idInventario) REFERENCES Inventario(idInventario)
);
