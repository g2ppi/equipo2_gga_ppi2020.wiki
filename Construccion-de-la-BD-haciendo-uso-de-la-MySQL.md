![](https://github.com/g2ppi/equipo2_gga_ppi2020/blob/circleci-project-setup/cade58ee-4f6d-41ee-92a0-9367e5ca38c3.jpg)

# Código.

 USE bpar41blvt9stxpl1sgc ;

DROP TABLE IF EXISTS ejercicio_usuario;
DROP TABLE IF EXISTS rutina_usuario;
DROP TABLE IF EXISTS  usuario;
DROP TABLE IF EXISTS  ejercicio;
DROP TABLE IF EXISTS  tipousuario;
DROP TABLE IF EXISTS Rutina;

CREATE TABLE tipousuario (
    id VARCHAR(2) UNIQUE NOT NULL,
    nombre VARCHAR (25) NOT NULL,
    apellido1 VARCHAR(50) NOT NULL,
    apellido2 VARCHAR(50)  NULL,
    Cargo ENUM ('Usuario','Administrador') NOT NULL,
    PRIMARY KEY(id)
    
);

CREATE TABLE usuario (
    nickname VARCHAR(20) UNIQUE NOT NULL,
    nombre VARCHAR (25) NOT NULL,
    nombre2 VARCHAR (25) NULL,
    apellido1 VARCHAR(50) NOT NULL,
    apellido2 VARCHAR(50)  NULL,
    correo VARCHAR (200) NOT NULL,
    telefono VARCHAR (15) NULL,
    contraseña VARCHAR (50) NOT NULL,
    con_contraseña VARCHAR (50) NOT NULL,
    tipo_usuario VARCHAR(2) UNIQUE NOT NULL,
    PRIMARY KEY (nickname),
    FOREIGN KEY (tipo_usuario) REFERENCES tipousuario (id)
    
);

CREATE TABLE Rutina (
    id VARCHAR(5) UNIQUE NOT NULL,
    dia VARCHAR(5)  NOT NULL,
    mes VARCHAR(5)  NOT NULL,
    hora VARCHAR(5)  NOT NULL,
    alarma VARCHAR(5) UNIQUE NULL,
    PRIMARY KEY (id)
    
);

CREATE TABLE rutina_usuario (
	id_rutinas VARCHAR(5) UNIQUE NOT NULL,
    nickname VARCHAR(20) UNIQUE NOT NULL,
    PRIMARY KEY(id_rutinas, nickname),
    FOREIGN KEY(id_rutinas) REFERENCES Rutina(id),
    FOREIGN KEY(nickname) REFERENCES usuario(nickname)
);

CREATE TABLE ejercicio (
    id VARCHAR(5) UNIQUE NOT NULL,
    nombre VARCHAR (25) NOT NULL,
    descripcion VARCHAR (500) NOT NULL,
    area ENUM ('brazos','abdomen','piernas') NOT NULL,
     PRIMARY KEY (id),
    FOREIGN KEY(id) REFERENCES ejercicio_usuario(id)

);

CREATE TABLE ejercicio_usuario (
	id_rutinas VARCHAR(5) UNIQUE NOT NULL,
    id_ejercicio VARCHAR(5) UNIQUE NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY(id) REFERENCES Rutina(id)
);