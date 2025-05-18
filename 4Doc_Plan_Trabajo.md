## 5.1. Fases de desarrollo

A continuación, se plantea una estimación de plan de trabajo para el desarrollo de la aplicación propuesta.

### A lo largo del proyecto
- Documentación del código y de las herramientas.
- Subida del código y actualización de la presente wiki en GitHub.

### Fase 1 – Planificación y análisis (Semana 1)

- Estudio del problema, objetivos y requisitos.
- Diseño de base de datos (relaciones N:N, normalización).
- Boceto de pantallas y flujos de usuario.

### Fase 2 – Backend y Frontend iniciales (Semanas 2-3)

#### Backend
- Estructura del proyecto en FastAPI.
- Modelos SQLAlchemy y validación con Pydantic.
- Endpoints principales REST para juegos, usuarios, reseñas, etc.
- Lógica de autenticación y encriptación de contraseñas.

#### Frontend
- Conexión a la API: peticiones REST con Retrofit y Kotlin.
- Diseño de vistas principales (login, home, detalles, etc.).
- Implementación básica de listas de usuario.

### Fase 3 – Backend y Frontend avanzados (Semanas 4-6)

#### Backend
- Modificación de los endpoints REST de acuerdo a las necesidades de la app.
- Implementación de autenticación con tokens (Auth0).
- Integración del almacenamiento local con Room.

#### Frontend
- Implementación de funcionalidad avanzada de la aplicación.
- Listas de usuario complejas y pantallas avanzadas.
- Rediseño de la interfaz de usuario (con especial enfoque en el diseño).

### Fase 4 – Integración y refinamiento (Semanas 6-7)

- Pruebas completas (flujo de usuario, errores).
- Mejora de experiencia de usuario (UX/UI).
- Manual de instalación, despliegue y usuario.

### Fase 5 – Entrega final (Semana 8)

- Revisión final de la documentación.
- Preparación de presentación.

## 5.2. Reparto de responsabilidades

En la siguiente tabla se detallan las funciones destinadas a cada usuario de manera **principal**. Sin embargo, ambos usuarios serán participes de las distintas fases y responsabilidades del proyecto.

| Fase / Tarea                                      | Responsable |
| ------------------------------------------------- | ----------- |
| Diseño general del sistema                        | Ambos       |
| Diseño del modelo de base de datos                | Usuario 1   |
| Desarrollo del backend (API, lógica, BD)          | Usuario 1   |
| Documentación técnica y wiki del proyecto         | Usuario 1   |
| Diseño de interfaz en Android (UI)                | Usuario 2   |
| Comunicación entre frontend y backend             | Usuario 2   |
| Testeo funcional de la aplicación                 | Ambos       |
| Integración final y pruebas de usuario            | Ambos       |
