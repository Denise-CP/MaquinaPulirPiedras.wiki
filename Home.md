**Tabla Pulido Piedras**

Esta tabla contendrá información sobre los tipos de piedras, niveles de pulido, el estado de la máquina, y una clave foránea que podría representar algún tipo de relación entre las piedras o niveles.

**Atributos:**

id_pulido (INT): Identificador único del pulido. Clave primaria (PK).
tipo_piedra (VARCHAR): El nombre del tipo de piedra (granito, mármol, cuarzo, etc.).
nivel_pulido (INT): El nivel de pulido alcanzado.
maquina_prendida (BOOLEAN): Si la máquina estaba encendida (1) o apagada (0).
fecha_pulido (TIMESTAMP): Fecha y hora del pulido.
piedra_padre (INT): Clave foránea que referencia a otra piedra dentro de la misma tabla. Clave foránea (FK).


CREATE TABLE PulidoPiedras 

    id_pulido INT AUTO_INCREMENT PRIMARY KEY,
    tipo_piedra VARCHAR(50) NOT NULL,
    nivel_pulido INT NOT NULL,
    maquina_prendida BOOLEAN NOT NULL,
    fecha_pulido TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    piedra_padre INT,
    FOREIGN KEY (piedra_padre) REFERENCES PulidoPiedras(id_pulido)


**Descripción de los Atributos:**

id_pulido: Clave primaria que identifica cada operación de pulido.

tipo_piedra: El nombre de la piedra (granito, mármol, cuarzo, etc.).

nivel_pulido: Define el nivel de pulido alcanzado.

maquina_prendida: Indica si la máquina estaba encendida (1) o apagada (0).

fecha_pulido: Fecha y hora en que se realizó el pulido.

piedra_padre: Clave foránea que referencia otro registro de pulido (opcional), lo que permite una relación entre las piedras si es necesario.

**Ejemplo de Uso:**

La clave foránea piedra_padre podría usarse para establecer relaciones entre distintos pulidos de piedras. Por ejemplo, si una piedra de granito es pulida varias veces, puedes registrar en qué momento y con qué nivel de pulido fue pulida previamente.

Este diseño permite incluir tanto la clave primaria como la clave foránea dentro de la misma tabla, mientras que almacena toda la información de las piedras y la máquina de pulido en un solo lugar.

