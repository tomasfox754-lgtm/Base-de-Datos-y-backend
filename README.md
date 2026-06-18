<img width="1909" height="1853" alt="Captura desde 2026-06-18 11-42-20" src="https://github.com/user-attachments/assets/41779794-9172-40f2-b64d-2c12a7f2eaf5" />

# Base-de-Datos-y-backend
CREATE TABLE peliculas (
    id INT NOT NULL AUTO_INCREMENT,
    titulo VARCHAR(100) NOT NULL,
    genero VARCHAR(50) NOT NULL,
    duracion VARCHAR(20) NOT NULL,
    clasificacion VARCHAR(20) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE salas (
    id INT NOT NULL AUTO_INCREMENT,
    sala VARCHAR(50) NOT NULL,
    capacidad INT NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE funciones (
    id INT NOT NULL AUTO_INCREMENT,
    pelicula_fk INT NOT NULL,
    sala_fk INT NOT NULL,
    fecha_funcion DATE NOT NULL,
    hora_funcion TIME NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (pelicula_fk) REFERENCES peliculas(id),
    FOREIGN KEY (sala_fk) REFERENCES salas(id)
);

CREATE TABLE clientes (
    id INT NOT NULL AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    PRIMARY KEY (id)
);

CREATE TABLE pagos (
    id INT NOT NULL AUTO_INCREMENT,
    cliente_fk INT NOT NULL,
    funcion_fk INT NOT NULL,
    medio_pago VARCHAR(50) NOT NULL,
    monto DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (cliente_fk) REFERENCES clientes(id),
    FOREIGN KEY (funcion_fk) REFERENCES funciones(id)
);

INSERT INTO peliculas (titulo, genero, duracion, clasificacion)
VALUES
('Inception', 'Sci-Fi', '148 min', 'PG-13'),
('The Lion King', 'Animación', '88 min', 'G');

INSERT INTO salas (sala, capacidad)
VALUES
('Sala 1', 100),
('Sala 2', 80);

INSERT INTO funciones (pelicula_fk, sala_fk, fecha_funcion, hora_funcion)
VALUES
(1, 1, '2025-07-20', '18:00:00'),
(2, 2, '2025-07-20', '16:00:00'),
(1, 1, '2025-07-20', '18:00:00');

INSERT INTO clientes (nombre, correo, telefono)
VALUES
('Ana López', 'ana.lopez@email.com', '3120001111'),
('Carlos Martínez', 'carlos.m@email.com', '3105552222'),
('Pedro Gómez', 'pedro.gomez@email.com', '3137773333');

INSERT INTO pagos (cliente_fk, funcion_fk, medio_pago, monto)
VALUES
(1, 1, 'Tarjeta Crédito', 22.00),
(2, 2, 'Efectivo', 15.00),
(3, 3, 'Nequi', 22.00);


UPDATE clientes
SET telefono = '3001234567'
WHERE id = 1;


SHOW TABLES;

SELECT * FROM peliculas;
SELECT * FROM salas;
SELECT * FROM funciones;
SELECT * FROM clientes;
SELECT * FROM pagos;
