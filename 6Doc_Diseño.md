## 6.1. Diseño general

La solución propuesta consiste en una arquitectura cliente-servidor, basada en una aplicación móvil nativa para Android y una API REST desarrollada con FastAPI, encargada de gestionar la persistencia, consulta y lógica de negocio de los datos. Este enfoque permite una comunicación eficiente, escalable y mantenible entre la interfaz de usuario y el sistema de gestión de información.

### Arquitectura general

El diseño del sistema se divide en tres capas principales:

- **Frontend (Aplicación Android)**: desarrollada en Kotlin usando Android Studio. Esta capa se encarga de la interacción con el usuario, la navegación entre vistas, la visualización de datos y el consumo de los servicios REST ofrecidos por el backend.
- **Backend (API REST)**: implementada en Python con FastAPI, SQLAlchemy y Pydantic. Expone endpoints para acceder a juegos, usuarios, reseñas y valoraciones, incluyendo autenticación y gestión de sesiones.
- **Base de datos relacional (MySQL)**: almacena la información estructurada necesaria para el funcionamiento de la plataforma, como datos de usuarios, videojuegos, géneros, plataformas y las relaciones entre estos elementos.

### Diseño de la base de datos
Para la modelización de los datos, se ha planteado una estrategia progresiva:

- **Modelo Entidad-Relación (E/R)**: representa gráficamente las entidades clave (usuario, videojuego, reseña, plataforma, etc.) y sus relaciones, incluyendo las N:N como la que existe entre videojuegos y plataformas, o videojuegos y géneros.
- **Modelo Relacional**: traducción del modelo E/R en una estructura tabular para usar en un SGBD que incluye claves primarias, claves foráneas y restricciones de integridad.
- **Normalización**: se aplican las formas normales (hasta 3FN como mínimo) para eliminar redundancias y asegurar la coherencia de los datos.

## 6.2. Diseño detallado

#### Análisis de requisitos

Los requisitos de la información ya se explicitan en las especificaciones del sistema, pero vamos a repasar un poco las ideas principales:

- Queremos almacenar la mayor información posible sobre los videojuegos accesibles en la aplicación. Los usuarios podrán escribir reseñas y puntuar dichos juegos. Además, estos mismos usuarios podrán dar "me gusta" a las reseñas de otros usuarios en la plataforma.
- Los usuarios también podrán crear colecciones de juegos y contarán con tres colecciones predeterminadas: `por jugar`, `jugando` y `jugados`.
- Si un usuario cuenta con un gran número de reseñas con valoraciones positivas podrá convertirse en GoodGamer y añadir juegos que aún no existan a la plataforma.

---

### Modelo conceptual - **Esquema Entidad-Relación** (E-R)

A continuación, planteamos las distintas entidades necesarias:

#### Juego

Entidad: Juego (futuro nombre en base de datos: `games`)

Atributos: <u>id_juego</u>, título, sinopsis, foto, horas de juego, fecha de lanzamiento, plataformas, géneros, media de puntuación, número de backlogs/wishlist, igdb_id.

#### Usuario

Usuarios (users)
Atributos: <u>id_usuario</u>, usuario, contraseña, email, fecha_creación, steam_id_64, is_good_gamer

#### Reseña

Entidad: Reseña (futuro nombre en base de datos: `review`)

Atributos: <u>id_reseña</u>, id_usuario, game_id, titulo, cuerpo, estrellas, plataforma, horas jugadas, fecha de creación

#### Colección

Entidad: Colección (futuro nombre en base de datos: `lists`)

Atributos: <u>id_coleccion</u>, id_usuario, titulo y fecha de creación

### Relaciones

- Un `usuario` puede **agrupar uno o varios juegos en una o varias** `colecciones`.

- Un `usuario` puede **escribir ninguna o una reseña como máximo de un** `juego` como máximo.

- **Una y solo una** `reseña` puede **recibir ninguno o varios** `me gusta`.

#### Versión final

Este es el diagrama E/R finalizado con la cardinalidad, atributos y relaciones correctas y digitalizado:

![Versión final del diagrama E/R](img/ERversionFinal.jpg)

---

### Modelo lógico - Esquema Relacional

#### Tablas de la base de datos

- games (**id**, title, description, cover_photo, time_to_beat, launch_date, igdb_id, stars_average, genre_id, platform_id)

- platforms (**id**, name)

- genres (**id**, name)

- users (**id**, username, password_hash, email, steam_id_64, is_good_gamer)

- reviews (**id**, *user_id*, *game_id*, title, body, stars, *platform_id*, hours_spent, created_at)

- review_likes (**review_id**, **user_id**, liked_at)

- lists (**id**, *user_id*, *game_id*, name, created_at)

- list_items (**list_id**, **game_id**, added_at)

### Normalización (3FN)

#### Normalización (1FN)

Para cumplir con la normalización 1FN, debemos hacer que todos los atributos sean atómicos.

En este caso ya se cumple dicha condición.

#### Normalización (2FN)

Para cumplir con la normalización 2FN, debemos tener la 1FN y además, todos los atributos que no forman parte de la clave principal deben tener una dependencia funcional completa hacia esta.

Esto efectivamente se cumple. De hecho, todas las fechas que antes aparecían en relaciones dentro del diagrama E/R, ahora aparecen como atributos en las tablas pertinentes.

#### Normalización (3FN)

Para cumplir con la normalización 3FN debe estar en 2FN y, además, se deben eliminar las dependencias transitivas.

En este caso, lo cumplimos parcialmente. Por ejemplo, dado que podemos tener varios registros en algunos casos (p. ej. varios géneros o varias plataformas en los juegos y varios juegos en las colecciones), deberíamos generar una tabla nueva con la lista de registros.

Cuando queramos conocer la lista de juegos que hay dentro de una colección, deberemos seleccionar todos los registros de list_items que coincidan con el list_id que le pasamos. Sin embargo, no hemos hecho lo mismo para la lista de géneros y de plataformas intermedia que genera cada juego, por lo que necesitaríamos generar dos tablas nuevas:

```
Table game_genres {
  game_id int [pk, ref: > games.id]
  genre_id int [primary key, ref: > genres.id]
  Note: 'Relación N:M entre juegos y géneros'
}

Table game_platforms {
  game_id int [pk, ref: > games.id]
  platform_id int [pk, ref: > platforms.id]
  Note: 'Relación N:M entre juegos y plataformas'
}
```

Es decir, dos tablas en las que contengamos el id de juego y el id de plataforma (tantas veces como géneros y plataformas tenga el juego). De esta forma, alcanzamos el siguiente esquema relacional final


![Esquema relacional final](img/RelacionalVersionFinal.png)

---

### DBML

Aquí dejamos el código en formato DBML:

```dbml
Project GameReviewSystem {
  database_type = "MySQL"
}

Table platforms {
  id int [pk, increment]
  igdb_id int
  name varchar(100) [not null, unique]
}

Table genres {
  id int [pk, increment]
  igdb_id int
  name varchar(100) [not null, unique]
}

Table games {
  id int [pk, increment]
  title varchar(255) [not null]
  igdb_id int
  indexes {
    (igdb_id)
  }
}

Table game_platforms {
  game_id int [not null, ref: > games.id]
  platform_id int [not null, ref: > platforms.id]
  primary key (game_id, platform_id)
}

Table game_genres {
  game_id int [not null, ref: > games.id]
  genre_id int [not null, ref: > genres.id]
  primary key (game_id, genre_id)
}

Table users {
  id int [pk, increment]
  username varchar(100) [not null, unique]
  password_hash varchar(255) [not null]
  full_name varchar(255) [not null]
  birth_date date [not null]
  profile_picture_url varchar(500)
  email varchar(255) [not null, unique]
  steam_id_64 bigint
  is_good_gamer boolean [not null, default: false]
}

Table reviews {
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  game_id int [not null, ref: > games.id]
  title varchar(255) [not null]
  body text
  stars tinyint [not null, note: "1-5", dbdefault: 1]
  platform_id int [not null, ref: > platforms.id]
  hours_spent int [note: "Must be >= 0"]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table review_likes {
  review_id int [not null, ref: > reviews.id]
  user_id int [not null, ref: > users.id]
  liked_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  primary key (review_id, user_id)
}

Table lists {
  id int [pk, increment]
  user_id int [not null, ref: > users.id]
  name varchar(100) [not null]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  indexes {
    (user_id, name) [unique]
  }
}

Table list_items {
  id int [pk, increment]
  list_id int [not null, ref: > lists.id]
  game_id int [not null, ref: > games.id]
  added_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}
```

---

### Contenedor de Docker

A continuación, indicamos el `db/docker-compose.yml` que hemos utilizado para lanzar la base de datos en un contenedor de Docker:

```yml
version: '3.8'

services:
  mysql:
    image: mysql:latest
    container_name: mysql-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: "${MYSQL_ROOT_PASSWORD}"
      MYSQL_DATABASE: "${MYSQL_DATABASE}"
      MYSQL_USER: "${MYSQL_USER}"
      MYSQL_PASSWORD: "${MYSQL_PASSWORD}"
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./db_scripts/init.sql:/docker-entrypoint-initdb.d/init.sql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: always
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      PMA_USER: "${MYSQL_USER}"
      PMA_PASSWORD: "${MYSQL_PASSWORD}"
    ports:
      - "8080:80"

volumes:
  mysql_data:
```

Como se puede observar, utilizamos las dos últimas imágenes de docker de `mysql` y `phpmyadmin`. Para el usuario, la base de datos y las contraseñas, hemos decidido utilizar un archivo `.env` (este archivo no estará disponible en el repositorio, pero puedes ver [la documentación aquí](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/) sobre cómo usarlo en docker).

Este archivo de variables de entorno se debe denominar `.env`, debe hallarse en la misma ruta que el `db/docker-compose.yml` y debe contener la siguiente estructura:

```txt
MYSQL_ROOT_PASSWORD=VALOR
MYSQL_DATABASE=VALOR
MYSQL_USER=VALOR
MYSQL_PASSWORD=VALOR
```

Por otra parte, la siguiente línea, permite indicar una carpeta del sistema en la que colocaremos el script de nuestra base de datos (en nuestro caso: `db/dbscripts/init.sql`):

```txt
./db_scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
```

Esta carpeta se encuentra en el mismo directorio que el `db/docker-compose.yml` y su contenido se copiará dentro de la carpeta del contenedor de docker reservada para ello. En nuestro caso, contiene el siguiente script SQL:

```sql
-- Tabla de plataformas
CREATE TABLE platforms (
  id INT AUTO_INCREMENT PRIMARY KEY,
  igdb_id INT,
  name VARCHAR(100) NOT NULL UNIQUE
);

-- Tabla de géneros
CREATE TABLE genres (
  id INT AUTO_INCREMENT PRIMARY KEY,
  igdb_id INT,
  name VARCHAR(100) NOT NULL UNIQUE
);

-- Tabla de juegos
CREATE TABLE games (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  igdb_id INT
);

-- Tabla de relación N:N entre juegos y plataformas
CREATE TABLE game_platforms (
  game_id INT NOT NULL,
  platform_id INT NOT NULL,
  PRIMARY KEY (game_id, platform_id),
  FOREIGN KEY (game_id) REFERENCES games(id),
  FOREIGN KEY (platform_id) REFERENCES platforms(id)
);

-- Tabla de relación N:N entre juegos y géneros
CREATE TABLE game_genres (
  game_id INT NOT NULL,
  genre_id INT NOT NULL,
  PRIMARY KEY (game_id, genre_id),
  FOREIGN KEY (game_id) REFERENCES games(id),
  FOREIGN KEY (genre_id) REFERENCES genres(id)
);

-- Tabla de usuarios
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255) NOT NULL,
  birth_date DATE NOT NULL,
  profile_picture_url VARCHAR(500),
  email VARCHAR(255) NOT NULL UNIQUE,
  steam_id_64 BIGINT,
  is_good_gamer BOOLEAN NOT NULL DEFAULT FALSE
);

-- Tabla de reseñas
CREATE TABLE reviews (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  game_id INT NOT NULL,
  title VARCHAR(255) NOT NULL,
  body TEXT,
  stars TINYINT NOT NULL CHECK (stars BETWEEN 1 AND 5),
  platform_id INT NOT NULL,
  hours_spent INT CHECK (hours_spent >= 0),
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (game_id) REFERENCES games(id),
  FOREIGN KEY (platform_id) REFERENCES platforms(id)
);

-- Tabla de “me gusta” a reseñas
CREATE TABLE review_likes (
  review_id INT NOT NULL,
  user_id INT NOT NULL,
  liked_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (review_id, user_id),
  FOREIGN KEY (review_id) REFERENCES reviews(id),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Tabla de listas de usuario (ej. backlog, wishlist…)
CREATE TABLE lists (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  name VARCHAR(100) NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE (user_id, name),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Tabla de items en cada lista
CREATE TABLE list_items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  list_id INT NOT NULL,
  game_id INT NOT NULL,
  added_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (list_id) REFERENCES lists(id),
  FOREIGN KEY (game_id) REFERENCES games(id)
);

CREATE INDEX idx_games_igdb_id ON games(igdb_id);
```

### Testeo BD

Para el testeo de la base de datos, hemos indicado algunos valores de ejemplo. Una vez se lance la aplicación, estos valores serán eliminados de la base de datos:

```sql
-- Insertar plataformas
INSERT INTO platforms (igdb_id, name) VALUES
(1, 'PC'),
(2, 'PlayStation 4'),
(3, 'Xbox One'),
(4, 'Nintendo Switch'),
(5, 'PC VR');

-- Insertar géneros
INSERT INTO genres (igdb_id, name) VALUES
(1, 'Action'),
(2, 'Adventure'),
(3, 'RPG'),
(4, 'Shooter'),
(5, 'Strategy');

-- Insertar juegos
INSERT INTO games (title, igdb_id) VALUES
('The Witcher 3: Wild Hunt', 1),
('Red Dead Redemption 2', 2),
('Super Mario Odyssey', 3),
('DOOM Eternal', 4),
('Sid Meiers Civilization VI', 5);

-- Relación entre juegos y plataformas
INSERT INTO game_platforms (game_id, platform_id) VALUES
(1, 1), -- The Witcher 3: Wild Hunt en PC
(1, 2), -- The Witcher 3: Wild Hunt en PS4
(2, 2), -- Red Dead Redemption 2 en PS4
(2, 3), -- Red Dead Redemption 2 en Xbox One
(3, 4), -- Super Mario Odyssey en Switch
(4, 1), -- DOOM Eternal en PC
(4, 2), -- DOOM Eternal en PS4
(5, 1), -- Civilization VI en PC
(5, 2); -- Civilization VI en PS4

-- Relación entre juegos y géneros
INSERT INTO game_genres (game_id, genre_id) VALUES
(1, 1), -- The Witcher 3: Wild Hunt es Action
(1, 3), -- The Witcher 3: Wild Hunt es RPG
(2, 1), -- Red Dead Redemption 2 es Action
(2, 2), -- Red Dead Redemption 2 es Adventure
(3, 2), -- Super Mario Odyssey es Adventure
(4, 4), -- DOOM Eternal es Shooter
(5, 5); -- Civilization VI es Strategy

-- Insertar usuarios
INSERT INTO users (username, password_hash, full_name, birth_date, profile_picture_url, email, steam_id_64, is_good_gamer) VALUES
('gamer123', 'hashed_password_1', 'John Doe', '1990-05-15', 'http://example.com/profile1.jpg', 'johndoe@example.com', 12345678901234567, TRUE),
('player456', 'hashed_password_2', 'Jane Smith', '1985-10-25', 'http://example.com/profile2.jpg', 'janesmith@example.com', 23456789012345678, FALSE);

-- Insertar reseñas
INSERT INTO reviews (user_id, game_id, title, body, stars, platform_id, hours_spent) VALUES
(1, 1, 'Amazing Game!', 'The Witcher 3 is a masterpiece of RPG design!', 5, 1, 100),
(2, 2, 'Epic Adventure', 'Red Dead Redemption 2 has one of the best stories in gaming!', 5, 2, 75);

-- Insertar "me gusta" a reseñas
INSERT INTO review_likes (review_id, user_id, liked_at) VALUES
(1, 2, '2025-05-10 12:00:00'),
(2, 1, '2025-05-10 13:00:00');

-- Insertar listas de usuario
INSERT INTO lists (user_id, name) VALUES
(1, 'Backlog'),
(1, 'Wishlist'),
(2, 'Wishlist');

-- Insertar items en listas
INSERT INTO list_items (list_id, game_id) VALUES
(1, 1), -- Backlog de John Doe tiene The Witcher 3
(1, 2), -- Backlog de John Doe tiene Red Dead Redemption 2
(2, 3), -- Wishlist de John Doe tiene Super Mario Odyssey
(2, 4), -- Wishlist de John Doe tiene DOOM Eternal
(3, 5); -- Wishlist de Jane Smith tiene Civilization VI
```

Estos valores se han introducido en la base de datos a mano a través de `PhpMyAdmin` y su consola de SQL. El script se puede encontrar en `db/dbscripts/zexampledata.sql`

Una vez ejecutado el código que pone en marcha la API y habiendo realizado la conexión a la base de datos y el código pertinente en Python, podemos observar que podemos acceder a la información de la base de datos correctamente. El siguiente ejemplo es de una llamada con Imsomnia (a la API, en este momento, todo local):

![Llamada a API con Imsomnia](img/ejemplollamadaAPI.png)