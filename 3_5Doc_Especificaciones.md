# 4. Especificación del sistema

Esta sección detalla los aspectos clave del sistema desde el punto de vista funcional, de información y tecnológico. Se pretende establecer una base sólida sobre la que construir tanto la aplicación móvil como el _backend_ que le da soporte.

## 4.1. Requisitos funcionales

El sistema debe permitir a los usuarios realizar todas las operaciones esperables de una plataforma de gestión de backlog de videojuegos. Para ello, se identifican los siguientes requisitos funcionales:

#### _Requisitos funcionales generales_

- Registro y autenticación de usuarios con almacenamiento seguro de credenciales.
- Inicio de sesión mediante correo y contraseña
- Validación con tokens y haciendo uso de _Auth0 (JWT)_
- Búsqueda de videojuegos por título con autocompletado.
- Visualización de información detallada de cada videojuego:
    - Sinopsis
    - Duración estimada de juego
    - Plataformas en las que está disponible
    - Géneros asociados
    - Puntuación media (agregadas por los usuarios)
    - Reseñas (agregadas por los usuarios)
- Creación, edición y eliminación de reseñas por parte del usuario.
- Valoración de juegos mediante sistema de estrellas (1–5) y "me gusta" a reseñas de otros usuarios.
- Visualización de la biblioteca personal de juegos (el _backlog_ del usuario), con las siguientes categorías predeterminadas:
    - Jugado
    - Jugando actualmente
    - Pendiente de jugar
- Comunicación fluida entre la app y el backend a través de una API RESTful basada en JSON.
    - Los endpoints protegidos requerirán autenticación JWT.
    - Validación de datos de entrada tanto en la _app_ como en el _backend_.

#### _Requisitos funcionales de cara al futuro_

- **Posible integración futura** con servicios de terceros como _Google_ o _Steam_.
- Capacidad para recibir recomendaciones de juegos personalizadas (a implementar en futuras versiones).
- Posibilidad de denunciar contenido inapropiado o usuarios (previsto a largo plazo).
- Registro y visualización del progreso en juegos (porcentaje, capítulos, etc.).

---

### Arquitectura del sistema

Por otro lado, será necesario dividir la aplicación en tres capas:

1. **Frontend móvil (Android)**
   - Lenguaje: Kotlin
   - Entorno: Android Studio
   - Almacenamiento local: Room (SQLite)
   - Comunicación con API: Retrofit

2. **Backend (API REST)**
   - Framework: FastAPI (Python)
   - ORM: SQLAlchemy
   - Base de datos: MySQL
   - Validación: Pydantic
   - Seguridad: Auth0 con tokens JWT
   - Documentación automática: Swagger / ReDoc

3. **Base de datos**
   - Persistencia de datos (con uso de MySQL)
   - Índices para búsquedas eficientes (solo en tablas más utilizadas)
   - Foreign Keys para garantizar integridad

### Estándares de comunicación

- Todas las peticiones se realizarán mediante _HTTP(S)_ con formato de intercambio _JSON_.
- Los endpoints estarán organizados de forma lógica por recursos: `/users/`, `/games/`, `/reviews/`, etc.
- Autenticación mediante token JWT pasado en el encabezado `Authorization: Bearer`.

## 4.2. Requisitos de información

Para cubrir los requisitos funcionales anteriores será necesario almacenar una determinada información. La persistencia de dicha información requerirá el diseño de un modelo entidad-relación, que se transformará a un modelo relacional y, tras la normalización, a una base de datos MySQL.

### Entidades a persistir

#### Usuarios

- Nombre de usuario único
- Dirección de correo electrónico
- Contraseña (almacenada de forma cifrada y segura)
- Fecha de nacimiento
- Imagen de avatar (opcional)
- Steam ID (opcional, para posibles integraciones futuras)

#### Videojuegos

- Título
- Plataformas en las que está disponible
- Géneros asociados
- Sinopsis
- Duración estimada (media calculada o obtenida de fuentes como _HowLongToBeat_)
- Puntuación agregada (media ponderada de _reviews_ y valoraciones)
- Imagen de portada o captura

#### Reseñas

- Autor de la reseña (usuario)
- Juego reseñado
- Texto libre de la reseña
- Puntuación (de 1 a 5 estrellas)
- Fecha de publicación
- Número de "me gusta" asociados

#### Likes

- Usuario que da el like
- Reseña a la que se lo da
- Fecha del like

#### Relación usuario-juego

- Estado del juego: _Jugado_, _Jugando_, _Pendiente_
- Fecha de inicio y fin (si corresponde)
- Progreso (% o capítulo alcanzado)
- Favorito (booleano)

### Futuras ampliaciones previstas

- Noticias RSS relacionadas con juegos, integradas en la app.
- Productos relacionados o merchandising del juego.