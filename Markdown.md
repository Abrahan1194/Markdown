📂 Privilegios de Datos
Estos privilegios permiten manipular directamente la información almacenada en las tablas (leer, insertar, actualizar o eliminar datos).

1. SELECT
Permite leer datos de una tabla. Es ideal para otorgar acceso de "solo lectura" a usuarios que necesitan generar informes.

SQL

-- Contexto: Tabla de productos
-- | id | nombre_producto | precio |
-- |----|-----------------|--------|
-- | 1  | Laptop          | 1200.50|
-- | 2  | Teclado         | 75.00  |
-- | 3  | Mouse           | 30.00  |

SELECT nombre_producto, precio FROM productos WHERE precio > 100;
Objetivo: Obtener los productos cuyo precio es mayor a 100.

2. INSERT
Permite insertar nuevos registros en una tabla. Es crucial para procesos de registro de usuarios o para agregar productos al inventario.

SQL

-- Contexto: Tabla de clientes
-- | id | nombre | email              |
-- |----|--------|--------------------|
-- | 1  | Juan   | juan@example.com   |

INSERT INTO clientes (nombre, email) VALUES ('Pedro', 'pedro@example.com');
Objetivo: Agregar un nuevo cliente a la tabla clientes.

3. UPDATE
Permite modificar registros existentes. Es esencial para corregir datos o actualizar información de usuarios.

SQL

-- Contexto: Tabla de usuarios
-- | id | nombre_usuario | email              |
-- |----|----------------|--------------------|
-- | 1  | usuario1       | oldemail@example.com|

UPDATE usuarios SET email = 'newemail@example.com' WHERE id = 1;
Objetivo: Actualizar el correo electrónico de un usuario específico.

4. DELETE
Permite eliminar registros de una tabla. Se usa para limpiar datos, borrar cuentas inactivas o eliminar productos sin stock.

SQL

-- Contexto: Tabla de productos
-- | id | nombre_producto | stock |
-- |----|-----------------|-------|
-- | 1  | Monitor         | 50    |
-- | 2  | Teclado         | 0     |

DELETE FROM productos WHERE stock = 0;
Objetivo: Borrar productos con un stock de 0.

5. FILE
Permite leer o escribir archivos en el sistema de archivos del servidor. Es útil para la carga masiva de datos (ej. desde un archivo CSV).

SQL

-- Contexto: Archivo productos.csv en el servidor y tabla productos vacía
-- Contenido de productos.csv:
-- 1,Laptop,1200.50

LOAD DATA INFILE 'C:/path/to/productos.csv'
INTO TABLE productos
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
Objetivo: Cargar los datos de un archivo CSV a la tabla productos.

🏗️ Privilegios de Estructura
Estos privilegios permiten modificar la estructura de las bases de datos y sus objetos (tablas, vistas, procedimientos, etc.).

6. CREATE
Permite crear nuevas tablas, bases de datos o índices. Es fundamental durante el desarrollo y diseño de una base de datos.

SQL

-- Contexto: La tabla 'pedidos' no existe.

CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    id_cliente INT,
    fecha_pedido DATE,
    total DECIMAL(10, 2)
);
Objetivo: Crear una nueva tabla llamada pedidos.

7. ALTER
Permite modificar la estructura de una tabla existente. Se utiliza para añadir, eliminar o cambiar columnas.

SQL

-- Contexto: Tabla pedidos ya creada
-- | id | id_cliente | fecha_pedido | total |

ALTER TABLE pedidos ADD COLUMN fecha_envio DATE;
Objetivo: Agregar una nueva columna a la tabla pedidos.

8. DROP
Permite eliminar estructuras completas, como tablas o bases de datos. Es un privilegio de alto riesgo, reservado para administradores.

SQL

-- Contexto: Tabla productos_obsoletos
-- | id | nombre | precio |

DROP TABLE productos_obsoletos;
Objetivo: Eliminar la tabla productos_obsoletos.

9. INDEX
Permite crear o eliminar índices. Los índices son vitales para optimizar el rendimiento de las consultas en tablas grandes.

SQL

-- Contexto: Tabla de usuarios
-- | id | nombre | email |

CREATE INDEX idx_email ON usuarios (email);
Objetivo: Crear un índice en el campo email para acelerar las búsquedas.

10. CREATE TEMPORARY TABLES
Permite crear tablas temporales que existen solo durante la sesión del usuario. Son útiles para almacenar resultados intermedios.

SQL

-- Contexto: Tabla de ventas
-- | id | id_cliente | total |

CREATE TEMPORARY TABLE ventas_cliente AS
SELECT id_cliente, SUM(total) AS total_gastado
FROM ventas
GROUP BY id_cliente;
Objetivo: Crear una tabla temporal con el total de ventas por cliente.

11. SHOW VIEW
Permite ver la definición de una vista. Útil para entender la lógica de una vista sin poder modificarla.

SQL

-- Contexto: Vista ventas_mensuales
-- | mes | total_ventas |

SHOW CREATE VIEW ventas_mensuales;
Objetivo: Mostrar la consulta SQL utilizada para crear la vista ventas_mensuales.

12. CREATE VIEW
Permite crear nuevas vistas. Las vistas son útiles para simplificar consultas complejas y limitar el acceso a datos sensibles.

SQL

-- Contexto: Tablas clientes y pedidos

CREATE VIEW clientes_con_mas_de_3_compras AS
SELECT c.nombre, COUNT(p.id) AS num_compras
FROM clientes c
JOIN pedidos p ON c.id = p.id_cliente
GROUP BY c.nombre
HAVING COUNT(p.id) > 3;
Objetivo: Generar una vista que muestre clientes con más de 3 compras.

13. TRIGGER
Permite crear disparadores. Los disparadores son rutinas que se ejecutan automáticamente tras un evento (insertar, actualizar, borrar).

SQL

-- Contexto: Tablas ventas y log_ventas

CREATE TRIGGER registro_nueva_venta
AFTER INSERT ON ventas
FOR EACH ROW
INSERT INTO log_ventas (id_venta, fecha_insercion) VALUES (NEW.id, NOW());
Objetivo: Crear un disparador que registre cada nueva venta en una tabla de log.

14. EVENT
Permite crear eventos programados. Se utilizan para automatizar tareas de mantenimiento, como la eliminación de datos antiguos.

SQL

-- Contexto: Tabla de registros

CREATE EVENT borrar_registros_antiguos
ON SCHEDULE EVERY 1 MONTH
DO
    DELETE FROM registros WHERE fecha_creacion < NOW() - INTERVAL 1 YEAR;
Objetivo: Crear un evento que borre registros antiguos cada mes.

15. CREATE ROUTINE
Permite crear procedimientos almacenados o funciones. Son bloques de código reutilizables que mejoran la eficiencia y la modularidad.

SQL

-- Contexto: Tabla de productos

CREATE PROCEDURE aplicar_descuento_general(IN porcentaje DECIMAL(5, 2))
BEGIN
    UPDATE productos SET precio = precio * (1 - porcentaje / 100);
END;
Objetivo: Crear un procedimiento para aplicar un descuento a todos los productos.

16. ALTER ROUTINE
Permite modificar la definición de una rutina existente. Útil para actualizar la lógica sin recrear la rutina.

SQL

-- Contexto: Procedimiento aplicar_descuento_general ya existe.

ALTER PROCEDURE aplicar_descuento_general(IN porcentaje DECIMAL(5, 2), IN categoria VARCHAR(50))
BEGIN
    UPDATE productos SET precio = precio * (1 - porcentaje / 100) WHERE categoria = categoria;
END;
Objetivo: Modificar un procedimiento para que reciba un nuevo parámetro.

17. EXECUTE
Permite ejecutar funciones o procedimientos. Útil para otorgar a un usuario la capacidad de usar una rutina sin ver su código.

SQL

-- Contexto: Procedimiento aplicar_descuento_general ya existe.

CALL aplicar_descuento_general(10, 'Electronica');
Objetivo: Ejecutar la rutina que aplica un 10% de descuento a productos de una categoría específica.

⚙️ Privilegios de Administración
Estos privilegios otorgan capacidades de gestión del sistema, como crear usuarios, asignar permisos o monitorear procesos.

18. GRANT OPTION
Permite a un usuario otorgar a otros los mismos privilegios que él posee. Es un privilegio de alto nivel, ideal para administradores delegados.

SQL

-- Contexto: Usuario administrador
GRANT SELECT ON tienda.productos TO 'nuevo_usuario'@'localhost';
Objetivo: Otorgar permisos de lectura a un nuevo usuario en una tabla específica.

19. SUPER
Permite ejecutar operaciones administrativas avanzadas, como cambiar variables globales o detener procesos. Es el privilegio más poderoso después del usuario root.

SQL

-- Simulación de cambio de una variable global.
SET GLOBAL max_connections = 200;
Objetivo: Aumentar el número máximo de conexiones permitidas en el servidor.

20. PROCESS
Permite ver y, si se combina con otros permisos, cancelar procesos activos en el servidor. Es clave para diagnosticar problemas de rendimiento.

SQL

-- Mostrar procesos activos y simular la cancelación de uno.
SHOW FULL PROCESSLIST;
KILL 12345;
Objetivo: Mostrar los procesos en ejecución y cancelar uno específico.

21. RELOAD
Permite recargar privilegios y otros componentes del servidor sin reiniciarlo. Es necesario después de cambiar permisos de usuarios.

SQL

-- Después de hacer cambios con GRANT o REVOKE.
FLUSH PRIVILEGES;
Objetivo: Recargar los permisos para que los cambios surtan efecto.

22. SHUTDOWN
Permite apagar el servidor de MySQL. Es un privilegio de alto riesgo, reservado para administradores del sistema.

SQL

-- Este comando apaga el servidor, por lo tanto, no debe ser ejecutado en producción sin precaución.
SHUTDOWN;
Objetivo: Apagar el servidor de MySQL.

23. SHOW DATABASES
Permite ver todas las bases de datos disponibles en el servidor.

SQL

SHOW DATABASES;
Objetivo: Listar todas las bases de datos a las que el usuario actual tiene acceso.

24. LOCK TABLES
Permite bloquear tablas para uso exclusivo. Se usa para operaciones que requieren consistencia, como respaldos o migraciones.

SQL

-- Bloquear la tabla, realizar una operación y desbloquearla.
LOCK TABLES clientes WRITE;
UPDATE clientes SET nombre = 'Nuevo Nombre' WHERE id = 1;
UNLOCK TABLES;
Objetivo: Bloquear una tabla para evitar modificaciones por parte de otros usuarios.

25. REFERENCES
Permite el uso de claves foráneas. Es necesario para crear una restricción de clave foránea que referencie a otra tabla.

SQL

-- Contexto: Tablas clientes y pedidos
CREATE TABLE pedidos (
    id INT PRIMARY KEY,
    id_cliente INT,
    FOREIGN KEY (id_cliente) REFERENCES clientes(id)
);
Objetivo: Crear una relación de clave foránea entre las tablas clientes y pedidos.

26. REPLICATION CLIENT
Permite consultar el estado de la replicación, como los logs binarios. Es clave para la supervisión de la replicación.

SQL

SHOW BINARY LOGS;
Objetivo: Mostrar los archivos de log binario utilizados para la replicación.

27. REPLICATION SLAVE
Permite que un servidor actúe como esclavo en un sistema de replicación.

SQL

-- Comando para configurar el servidor como esclavo (requiere configuración avanzada).
CHANGE MASTER TO MASTER_HOST='maestro_ip', MASTER_USER='replica_user', MASTER_PASSWORD='password';
Objetivo: Configurar el servidor para replicar datos desde un servidor maestro.

28. CREATE USER
Permite crear nuevos usuarios. Es fundamental para la gestión de acceso en cualquier sistema multiusuario.

SQL

-- Crear un nuevo usuario y otorgarle permisos de solo lectura.
CREATE USER 'lectura_user'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT ON *.* TO 'lectura_user'@'localhost';
Objetivo: Crear un nuevo usuario con permisos de SELECT globales.