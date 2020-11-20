![](https://github.com/g2ppi/equipo2_gga_ppi2020/blob/circleci-project-setup/2138892d-62d2-4434-a401-22f11f366c13.jpg)
# Código.
 USE  birhhp7m9npsaomt0uec;
DROP TABLE IF EXISTS ejercicio_usuario;
DROP TABLE IF EXISTS rutina_usuario;
DROP TABLE IF EXISTS usuario;
DROP TABLE IF EXISTS ejercicio;
DROP TABLE IF EXISTS tipousuario;
DROP TABLE IF EXISTS Rutina;

CREATE TABLE tipousuario (
    id VARCHAR(2) UNIQUE NOT NULL,
    descripcion VARCHAR(50) NULL,
    nombre VARCHAR (25) NOT NULL,
    PRIMARY KEY(id)
);

CREATE TABLE ejercicio (
    id VARCHAR(5) UNIQUE NOT NULL,
    nombre VARCHAR (25) NOT NULL,
    descripcion VARCHAR (500) NOT NULL,
    PRIMARY KEY (id)
 
);

CREATE TABLE usuario (
    nickname VARCHAR(20) UNIQUE NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    correo VARCHAR (200) NOT NULL,
    nombre VARCHAR (25) NOT NULL,
    telefono VARCHAR(10) NOT NULL,
    contraseña VARCHAR (50) NOT NULL,
    con_contraseña VARCHAR (50) NOT NULL,
    tipo_usuario VARCHAR(2)NOT NULL,
    PRIMARY KEY (nickname),
    FOREIGN KEY (tipo_usuario) REFERENCES tipousuario (id)
);


CREATE TABLE Rutina (
    id VARCHAR(5) UNIQUE NOT NULL,
    alarma VARCHAR(5) UNIQUE NULL,
    fecha VARCHAR(10) NOT NULL,
    hora VARCHAR(5) NOT NULL,
    PRIMARY KEY (id)

);
CREATE TABLE rutina_usuario (
    cons  int(5) AUTO_INCREMENT, 
    id_rutinas VARCHAR(5) NOT NULL,
    id_usuario VARCHAR(20)  NOT NULL,
    calificacion VARCHAR (50) NOT NULL,
    PRIMARY KEY(cons),
    FOREIGN KEY(id_rutinas) REFERENCES Rutina(id),
    FOREIGN KEY(id_usuario) REFERENCES usuario(nickname)
    
);

CREATE TABLE ejercicio_usuario (
    cons int(5) AUTO_INCREMENT,
    id_rutinas VARCHAR(5) UNIQUE NOT NULL,
    id_ejercicio VARCHAR(5)  NOT NULL,
    PRIMARY KEY (cons),
    FOREIGN KEY(id_rutinas) REFERENCES Rutina(id),
    FOREIGN KEY(id_ejercicio) REFERENCES ejercicio(id)

);