# 4. Especificación del sistema

Esta sección detalla los aspectos clave del sistema desde el punto de vista funcional, de información y tecnológico. Se pretende establecer una base sólida sobre la que construir tanto la aplicación móvil como el _backend_ que le da soporte.

---

### Arquitectura del sistema

Por otro lado, será necesario dividir la aplicación en tres capas:

1. **Frontend móvil (Android)**
   - Lenguaje: Kotlin
   - Entorno: Android Studio
   - Almacenamiento local: Room (SQLite)
   - Comunicación con API: Retrofit

2. **Backend (API REST con HTTPs)**
   - Framework: FastAPI (Python)
   - ORM: SQLAlchemy
   - Base de datos: MySQL
   - Validación: Pydantic
   - Seguridad: Auth0 con tokens JWT y uso de protocolo HTTPs
   - Documentación automática: Swagger / ReDoc

3. **Base de datos en Servidor externo**
   - Persistencia de datos (con uso de MySQL)
   - Índices para búsquedas eficientes (solo en tablas más utilizadas)
   - Foreign Keys para garantizar integridad

El resultado de la arquitectura sería el siguiente:

![Modelo cliente-servidor aplicado a nuestra app](<img/modelo cliente-servidor.png>)

### Estándares de comunicación

- Todas las peticiones se realizarán mediante _HTTP(S)_ con formato de intercambio _JSON_.
- Los endpoints estarán organizados de forma lógica por recursos: `/users/`, `/games/`, `/reviews/`, etc.
- Autenticación mediante token JWT pasado en el encabezado `Authorization: Bearer`.

---

## 4.1. Requisitos funcionales

El sistema debe permitir a los usuarios realizar todas las operaciones esperables de una plataforma de gestión de backlog de videojuegos. Para ello, se identifican los siguientes requisitos funcionales:

#### _Requisitos funcionales generales_

- RF1 — Registro y autenticación de usuarios con almacenamiento seguro de credenciales.
- RF2 — Inicio de sesión mediante correo y contraseña
- RF3 — Validación con tokens y haciendo uso de _Auth0 (JWT)_
- RF4 — Búsqueda de videojuegos por título con autocompletado.
- RF5 — Visualización de información detallada de cada videojuego:
    - Sinopsis
    - Duración estimada de juego
    - Plataformas en las que está disponible
    - Géneros asociados
    - Puntuación media (agregadas por los usuarios)
    - Reseñas (agregadas por los usuarios)
- RF6 — Creación, edición y eliminación de reseñas por parte del usuario.
- RF7 — Valoración de juegos mediante sistema de estrellas (1–5) y "me gusta" a reseñas de otros usuarios.
- RF8 — Visualización de la biblioteca personal de juegos (el _backlog_ del usuario), con las siguientes categorías predeterminadas:
    - Jugado
    - Jugando actualmente
    - Pendiente de jugar
- RF9 — Comunicación fluida entre la app y el backend a través de una API RESTful basada en JSON.
    - Los endpoints protegidos requerirán autenticación JWT.
    - Validación de datos de entrada tanto en la _app_ como en el _backend_.

#### _Requisitos funcionales de cara al futuro_

- RFO10 — **Posible integración futura** con servicios de terceros como _Google_ o _Steam_.
- RFO11 — Capacidad para recibir recomendaciones de juegos personalizadas (a implementar en futuras versiones).
- RFO12 — Posibilidad de denunciar contenido inapropiado o usuarios (previsto a largo plazo).
- RFO13 — Registro y visualización del progreso en juegos (porcentaje, capítulos, etc.).

## 4.2. Requisitos de información

Para cubrir los requisitos funcionales anteriores será necesario almacenar una determinada información. La persistencia de dicha información requerirá el diseño de un modelo entidad-relación, que se transformará a un modelo relacional y, tras la normalización, a una base de datos MySQL.

### Entidades a persistir

#### RI1 — Usuarios

- RI1.1 — Nombre de usuario único
- RI1.2 — Dirección de correo electrónico
- RI1.3 — Contraseña (almacenada de forma cifrada y segura)
- RI1.4 — Fecha de nacimiento
- RI1.5 — Imagen de avatar (opcional)
- RI1.6 — Steam ID (opcional, para posibles integraciones futuras)

#### RI2 — Videojuegos

- RI2.1 — Título
- RI2.2 — Plataformas en las que está disponible
- RI2.3 — Géneros asociados
- RI2.4 — Sinopsis
- RI2.5 — Duración estimada (media calculada o obtenida de fuentes como _HowLongToBeat_)
- RI2.6 — Puntuación agregada (media ponderada de _reviews_ y valoraciones)
- RI2.7 — Imagen de portada o captura

#### RI3 — Reseñas

- RI3.1 — Autor de la reseña (usuario)
- RI3.2 — Juego reseñado
- RI3.3 — Texto libre de la reseña
- RI3.4 — Puntuación (de 1 a 5 estrellas)
- RI3.5 — Fecha de publicación
- RI3.6 — Número de "me gusta" asociados

#### RI4 — Likes

- RI4.1 — Usuario que da el like
- RI4.2 — Reseña a la que se lo da
- RI4.3 — Fecha del like

#### RI5 — Relación usuario-juego

- RI5.1 — Estado del juego: _Jugado_, _Jugando_, _Pendiente_
- RI5.2 — Fecha de inicio y fin (si corresponde)
- RI5.3 — Progreso (% o capítulo alcanzado)
- RI5.4 — Favorito (booleano)

### RIO6 — Futuras ampliaciones previstas

- RIO6.1 — Noticias RSS relacionadas con juegos, integradas en la app.
- RIO6.2 — Productos relacionados o merchandising del juego.