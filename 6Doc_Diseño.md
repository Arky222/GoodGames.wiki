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

Esta carpeta se encuentra en el mismo directorio que el `db/docker-compose.yml` y su contenido se copiará dentro de la carpeta del contenedor de docker reservada para ello. En nuestro caso, contiene el script SQL indicado anteriormente.

### Testeo BD

Para el testeo de la base de datos, hemos indicado algunos valores de ejemplo. Una vez se lance la aplicación, estos valores serán eliminados de la base de datos.

Estos valores se han introducido en la base de datos a mano a través de `PhpMyAdmin` y su consola de SQL. El script se puede encontrar en `db/dbscripts/zexampledata.sql`

Una vez ejecutado el código que pone en marcha la API y habiendo realizado la conexión a la base de datos y el código pertinente en Python, podemos observar que podemos acceder a la información de la base de datos correctamente. El siguiente ejemplo es de una llamada con Imsomnia (a la API, en este momento, todo local):

![Llamada a API con Imsomnia](img/ejemplollamadaAPI.png)

### Diagrama de componentes

#### Estructura del código

| Componente | Paquete | Tipo                     | Descripción larga |
| ----------------------- | ------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AddToListDialog         | com.pfg.goodgames.ui.components | UI Composable            | Diálogo modal que permite al usuario añadir un juego a una lista existente o crear una nueva lista para agregar el juego. Incluye gestión del estado local para mostrar cargando, errores, listado de listas del usuario, y controles para crear nuevas listas. |
| CreateListDialog        | com.pfg.goodgames.ui.components | UI Composable            | Diálogo modal para la creación de una nueva lista o colección de juegos. Valida el nombre ingresado, maneja el enfoque automático en el campo de texto, y permite cancelar o confirmar la creación, notificando al componente padre mediante callbacks. |
| PasswordField           | com.pfg.goodgames.ui.components | UI Composable            | Componente de campo de texto especializado para ingresar contraseñas, que permite alternar la visibilidad del texto para facilitar la entrada y evitar errores. Incluye diseño personalizado con fondo translúcido y manejo de estados de visibilidad. |
| UserListItem            | com.pfg.goodgames.ui.components | UI Composable            | Componente que representa un elemento de la lista de usuario, mostrando detalles como nombre de la lista, descripción y número de juegos incluidos, usado para mostrar visualmente cada lista en interfaces de usuario. |
| WriteReviewDialog       | com.pfg.goodgames.ui.components | UI Composable            | Diálogo para que el usuario pueda escribir una reseña de un juego, incluyendo campos para título, texto y valoración, con botones para cancelar o enviar la reseña, y gestión de estado local para validaciones y errores. |
| AddToListViewModel      | com.pfg.goodgames.ui.screens    | ViewModel                | ViewModel que maneja la lógica para el flujo de añadir un juego a listas de usuario. Gestiona la carga de datos desde la API, mantiene estados de carga y error, controla la creación de listas nuevas, la adición a listas existentes y la visibilidad del diálogo. |
| CollectionsScreen       | com.pfg.goodgames.ui.screens    | UI Composable            | Pantalla principal para gestionar las colecciones de listas de usuario. Maneja estados de carga, errores, y listado de colecciones. Permite la selección de listas para navegar a su contenido, así como crear o eliminar listas con diálogos de confirmación y creación. |
| CollectionsViewModel    | com.pfg.goodgames.ui.screens    | ViewModel                | ViewModel que gestiona la lógica para la pantalla de colecciones de listas de usuario. Controla la carga de listas del usuario desde la API, gestiona estados de carga, errores, diálogos de creación y eliminación de listas. Incluye métodos para cargar detalles del usuario, crear nuevas listas, mostrar y ocultar diálogos, y confirmar la eliminación de listas. Actualiza el estado UI reactivo mediante `StateFlow`. |
| GameViewModel           | com.pfg.goodgames.ui.screens    | ViewModel                | ViewModel que gestiona la lógica para la pantalla de detalles de un juego. Maneja la carga de información del juego, plataformas disponibles, y reseñas con estados de carga y error. Incluye métodos para abrir y cerrar el diálogo de escribir reseña, enviar reseñas nuevas, obtener detalles y plataformas del juego, obtener y actualizar reseñas, y gestionar acciones de "like" y "dislike" en reseñas. Utiliza coroutines para operaciones asíncronas. |
| HomeViewModel           | com.pfg.goodgames.ui.screens    | ViewModel                | ViewModel que gestiona la lógica para la pantalla principal (home) de la app. Mantiene flujos reactivos de juegos en tendencia, próximos lanzamientos y resultados de búsqueda. Controla el estado de búsqueda con debounce, maneja el texto de búsqueda y muestra mensajes snackbar al usuario. Usa coroutines para cargar datos y actualizar resultados. |
| ListContentScreen       | com.pfg.goodgames.ui.screens    | Composable               | Pantalla Compose que muestra el contenido de una lista de juegos específica de un usuario. Gestiona la carga de detalles y elementos de la lista mediante un ViewModel (`ListContentViewModel`). Incluye estados de carga, error y lista vacía con distintos mensajes y componentes visuales. Permite eliminar juegos de la lista mediante swipe con confirmación en un diálogo. Actualiza el título del padre y muestra snackbars en caso de error. Usa componentes personalizados como `GlassCard`, `GlassButton` y un fondo con gradiente. Implementa navegación hacia el detalle del juego al pulsar un elemento. |
| GameListItem            | com.pfg.goodgames.ui.screens    | Composable               | Composable que representa un elemento individual de juego dentro de la lista. Muestra el título del juego dentro de una tarjeta personalizada (`GlassCard`) y es clickable para navegar a la pantalla de detalle del juego. |
| ListContentUiState      | com.pfg.goodgames.ui.screens    | Data class               | Estado UI para la pantalla de contenido de lista de juegos, que contiene: los detalles de la lista (`ListContentResponse?`), un indicador de carga (`isLoading`), un mensaje de error (`error`), el id del juego que se está eliminando (`removingGameId`), si se debe mostrar el diálogo de confirmación para borrar un juego (`showDeleteConfirmDialog`) y el juego a eliminar (`gameToRemove`). Representa el estado completo de la UI y es observado por la Compose screen. |
| ListContentViewModel    | com.pfg.goodgames.ui.screens    | ViewModel                | ViewModel responsable de manejar la lógica de negocio de la pantalla de contenido de listas. Carga los detalles del usuario (usando `UserSessionManager` y `ApiClient`) y la lista de juegos asociada, maneja estados de carga y error, y controla la eliminación de juegos en la lista con confirmación previa. Usa corrutinas para llamadas asíncronas a la API y actualiza un `MutableStateFlow` que es observado por la UI. |
| LoginScreen             | com.pfg.goodgames.ui.screens    | @Composable              | Pantalla de login con campos para usuario y contraseña, que incluye validación básica (no campos vacíos), hash MD5 local de la contraseña antes de enviar, botón para iniciar sesión y enlace para navegar a registro. Usa componentes personalizados (`GlassCard`, `GlassButton`, `PasswordField`) y diseño con fondo degradado y efectos translúcidos para un look moderno. Estado local gestionado con `remember`. |
| ProfileScreen           | com.pfg.goodgames.ui.screens    | @Composable              | Pantalla que muestra información detallada del perfil del usuario autenticado. Gestiona distintos estados UI (cargando, éxito, error, no logueado) usando un ViewModel que obtiene datos del `UserSessionManager`. Muestra la foto de perfil, nombre, username, email, fecha de nacimiento, Steam ID y estado "Good Gamer" con íconos representativos. Usa diseño con fondo degradado y tarjetas translúcidas (`GlassCard`). |
| ProfileUiState          | com.pfg.goodgames.ui.screens    | Sealed class             | Representa los distintos estados UI posibles en la pantalla de perfil: `Loading`, `Success` (con datos del usuario), `Error` (con mensaje), y `NotLoggedIn` para cuando no hay token. Permite al ViewModel y UI manejar la visualización adecuada según el estado actual. |
| ProfileViewModel        | com.pfg.goodgames.ui.screens    | ViewModel                | ViewModel que gestiona la lógica para la pantalla de perfil. Al inicializarse intenta obtener el token de autenticación desde `UserSessionManager`. Si no hay token, emite estado `NotLoggedIn`. Si hay token, realiza una llamada asíncrona a la API para obtener detalles del usuario (`ApiClient.getUserDetails()`), actualizando el estado UI a `Success` con datos o `Error` si falla. Maneja el estado UI con un `MutableStateFlow` para ser observado desde la UI Compose. |
| ProfileViewModelFactory | com.pfg.goodgames.ui.screens    | ViewModelFactory         | Factory para instanciar `ProfileViewModel`, inyectando `UserSessionManager`. Permite que la pantalla `ProfileScreen` cree su ViewModel con dependencia externa gestionada, facilitando la inyección y pruebas. |
| SignUpScreen            | com.pfg.goodgames.ui.screens    | UI Composable            | Pantalla de registro de usuario que incluye campos para nombre de usuario, email, contraseña (y confirmación), nombre, apellidos, fecha de nacimiento y Steam ID opcional. Realiza validaciones de formato y coherencia de datos en cliente. Usa un DatePickerDialog para selección de fecha y transforma la contraseña con MD5 antes de enviar. Incluye enlace para cambiar a pantalla de login. |
| Colors.kt               | com.pfg.goodgames.ui.theme      | Theme Colors             | Archivo que define la paleta de colores para el tema Glassmorphism, incluyendo variantes para tema claro y oscuro, colores de superficie con transparencias para efecto vidrio, colores acento modernos, y colores específicos para campos de entrada y botones. También provee getters composables para cambiar colores según el modo claro/oscuro del sistema. |
| GlassComponents.kt      | com.pfg.goodgames.ui.theme      | UI Composables           | Contiene múltiples componentes reutilizables con efecto glassmorphism para la UI, incluyendo modificadores para aplicar fondo y borde translúcido, tarjetas (`GlassCard`), superficies (`GlassSurface`), botones (`GlassButton`), barra superior (`GlassTopAppBar`), barra de navegación inferior (`GlassBottomNavigationBar`), elementos de navegación (`GlassNavigationItem`), botón flotante (`GlassFloatingActionButton`), campos de texto (`GlassTextField`) y campos de contraseña (`GlassPasswordField`). Incluye soporte para temas claros y oscuros. |
| Shapes.kt               | com.pfg.goodgames.ui.theme      | Definición de formas     | Define las formas y esquinas redondeadas usadas en la UI de la app, con distintos tamaños predefinidos (small, medium, large) y variantes extra como pillShape, cardShape y dialogShape para unificar el estilo visual de los componentes. |
| Theme.kt                | com.pfg.goodgames.ui.theme      | Definición de temas      | Define dos esquemas de color (LightColors y DarkColors) para la aplicación siguiendo la estética glassmorphism, usando colores personalizados para los elementos principales, de fondo, secundarios y variantes de superficie. Incluye la función composable `AppTheme` que selecciona automáticamente el esquema según el modo oscuro del sistema y aplica los estilos (colores, tipografía y formas) globalmente a la app. |
| Typography.kt           | com.pfg.goodgames.ui.theme      | Definición de tipografía | Define un conjunto personalizado de estilos tipográficos para la aplicación basados en Material3, con jerarquía clara para diferentes tamaños y pesos de fuente. Incluye estilos para display, headlines, títulos, texto cuerpo y etiquetas, con propiedades como tamaño, peso, interlineado y espaciado. |
| ImageCarousel & ReviewItemCard | com.pfg.goodgames.ui.components | UI Composables | Componentes UI para mostrar un carrusel horizontal de imágenes con distintas transformaciones de URL según el tipo (capturas, artworks, miniaturas) y una tarjeta de reseña detallada que incluye título, estrellas, usuario, plataforma, fecha formateada, texto de la reseña, horas jugadas, contador de likes con botón interactivo para dar o quitar "like" mostrando un indicador de carga cuando se está procesando la acción. Usa GlassCard para el fondo translúcido, manejo de estados, y composables Material3 para diseño y tipografía. |

#### Diagrama de componentes visual

![Diagrama de componentes](img/DiagramaComponentes.png)