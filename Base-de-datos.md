**Tabla pulir piedras**

Diseño tabla base de datos

![image](https://github.com/user-attachments/assets/e4d9be27-1700-4cbb-8dc3-df7f96cde9b3)


CREATE TABLE maquinapulirpiedras  (

    id INT AUTO_INCREMENT PRIMARY KEY,

    tipo_piedra VARCHAR(50) NOT NULL,

    nivel_pulido VARCHAR(10) NOT NULL,

    estado_pulido BOOLEAN NOT NULL
);


10 Sentencias select

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('marmol', '1', 0);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('granito', '2', 0);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('cuarzo', '3', 1);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('piedra caliza', '1', 1);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('marmol', '2', 0);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('granito', '3', 1);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('marmol', '3', 1);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('cuarzo', '1', 0);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('piedra caliza', '2', 0);

INSERT INTO maquinapulirpiedras (tipo_piedra, nivel_pulido, estado_pulido) VALUES ('granito', '1', 1);



Consultas select

1. Selecciona todas las piedras en estado no comenzado
SELECT * FROM maquinapulirpiedras WHERE estado_pulido = 0;

2. Selecciona todas las piedras de mármol
SELECT * FROM maquinapulirpiedras WHERE tipo_piedra = 'marmol';

3. Selecciona las piedras con nivel de pulido 3
SELECT * FROM maquinapulirpiedras WHERE nivel_pulido = '3';

4. Cuenta cuántas piedras hay de cada tipo
SELECT tipo_piedra, COUNT(*) FROM maquinapulirpiedras GROUP BY tipo_piedra;

5. Selecciona las piedras cuyo pulido ha comenzado
SELECT * FROM maquinapulirpiedras WHERE estado_pulido = 1;


