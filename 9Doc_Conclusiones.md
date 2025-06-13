## 9.1.- Grado de consecución de objetivos

El siguiente proyecto se propuso para el desarrollo de una aplicación móvil nativa para Android destinada a la gestión de videojuegos y la consulta de información relacionada. A continuación, se detalla el grado de consecución de los objetivos planteados:

### Objetivo General

*   **Diseñar y desarrollar una aplicación móvil completa que sirva como plataforma de referencia para la gestión de videojuegos y la consulta de información relacionada.**
    *   **Grado de consecución:** conseguido.
    *   **Justificación:** Se ha desarrollado una aplicación Android funcional, como se describe en el `Manual_Usuario.md`, que permite a los usuarios gestionar sus colecciones de videojuegos (_backlog_), buscar títulos y consultar información detallada sobre ellos. El manual muestra la infraestructura de backend necesaria para su funcionamiento.

### Objetivos Específicos

*   **Implementar una interfaz intuitiva en Android Studio utilizando Kotlin.**
    *   **Grado de consecución:** Totalmente conseguido.
    *   **Justificación:** El `Manual_Usuario.md` detalla las diferentes pantallas y flujos de navegación (Pestaña Inicio, Colecciones, Perfil), evidenciando una interfaz de usuario desarrollada en Kotlin para la plataforma Android.

*   **Crear una base de datos que almacene usuarios, videojuegos, plataformas, géneros, reseñas y relaciones entre ellos.**
    *   **Grado de consecución:** Totalmente conseguido.
    *   **Justificación:** Las funcionalidades descritas en el `Manual_Usuario.md` (perfiles de usuario, detalles de juegos, colecciones, reseñas) requieren una base de datos relacional. El propio manual menciona la instalación y configuración de MariaDB Server, confirmando su implementación.

*   **Diseñar y desarrollar una API REST propia que permita gestionar los datos y autenticar usuarios.**
    *   **Grado de consecución:** Totalmente conseguido.
    *   **Justificación:** El `Manual_Despliegue.md` describe el proceso de despliegue de una API FastAPI, incluyendo su ejecución con Uvicorn y la configuración como servicio systemd. El mismo manual confirma funcionalidades de autenticación (Registro, Inicio de Sesión) que dependen de esta API.

*   **Internacionalización de la aplicación, permitiendo el uso en varios idiomas.**
    *   **Grado de consecución:** abordado, pero no implementado por completo.
    *   **Justificación:** Existe un sistema de selección de idioma, pero es muy rudimentario y solo muestra Inglés y Español. Además, algunas pantallas no están completamente traducidas, lo que limita la experiencia de usuario en otros idiomas.

*   **Integrar información externa mediante APIs como IGDB y HowLongToBeat.**
    *   **Grado de consecución:** Parcialmente conseguido.
    *   **Justificación:** Como se describe en el `Manual_Usuario.md` la "Búsqueda de Juegos" y la "Pantalla de Detalles del Juego" implican la integración con IGDB para obtener datos de videojuegos. Sin embargo, la integración de HowLongToBeat no ha sido posible, debido a la falta de una API oficial y tiempo.

*   **Asegurar una experiencia de usuario segura mediante autenticación y almacenamiento cifrado de contraseñas.**
    *   **Grado de consecución:** Totalmente conseguido.
    *   **Justificación:** Tal y como se detalla en el `Manual_Usuario.md` en los procesos de "Registro" e "Inicio de Sesión" se utiliza el protocolo HTTPS (para la API), asegurando la comunicación. Además, se cifran las contraseñas como parte del sistema de autenticación.

*   **Establecer una arquitectura escalable que permita integrar nuevas funcionalidades en el futuro.**
    *   **Grado de consecución:** Totalmente conseguido.
    *   **Justificación:** La elección de tecnologías modernas y modulares (Kotlin para Android, FastAPI para el _backend_ y una base de datos relacional) proporciona una base sólida para la escalabilidad y la adición de futuras funcionalidades.

### Objetivos Secundarios

*   **Implementar un sistema de notificaciones _push_.**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** No se ha podido abordar debido a falta de tiempo.

*   **Desarrollar un sistema de noticias (RSS u otras API).**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** No se ha podido abordar debido a falta de tiempo.

*   **Introducir una sección de _marketplace_ o _merchandising_.**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** No se ha podido abordar debido a falta de tiempo.

*   **Incorporar funciones sociales como sistema de seguidores, comentarios en reseñas, etc.**
    *   **Grado de consecución:** Parcialmente conseguido.
    *   **Justificación:** Se ha implementado la funcionalidad de "Gestionar 'Me Gusta' en Reseñas" (`Manual_Usuario.md`), lo cual es un primer paso hacia funciones sociales. Sin embargo, no se han desarrollado sistemas de seguidores o comentarios directos en reseñas.

*   **Permitir el registro del progreso del juego (porcentaje, trofeos).**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** No se ha podido abordar debido a falta de tiempo.

*   **Ofrecer recomendaciones inteligentes de juegos.**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** No se ha podido abordar debido a falta de tiempo.

*   **Compatibilidad multiplataforma y sincronización en la nube (extensión a PC).**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** El proyecto se ha centrado en una aplicación nativa para Android. No se ha extendido para PC u otras plataformas.
    
*   **Modo sin conexión (offline).**
    *   **Grado de consecución:** No implementado.
    *   **Justificación:** No se ha podido abordar debido a falta de tiempo.

En conclusión, se ha logrado materializar con éxito el objetivo general y muchos de los objetivos específicos, entregando una aplicación Android funcional para la gestión de colecciones de videojuegos con una API robusta. Si bien algunas funcionalidades avanzadas y objetivos secundarios no fueron abordados o solo se implementaron parcialmente, la base construida es sólida y permite futuras implementaciones.

## 9.2.- Problemas encontrados

Durante el desarrollo del proyecto GoodGames, se han presentado varios desafíos y problemas que han requerido atención y soluciones específicas. A continuación, se detallan los principales problemas encontrados, las soluciones propuestas y la justificación de las decisiones adoptadas:

1. **Integración de APIs Externas:**
   - **Problema:** La integración con APIs externas como IGDB debido a la necesidad de hacer llamadas a múltiples APIs a la vez.
   - **Solución Propuesta:** Extremar la precaución a la hora de organizar las llamadas a las APIs, esperando a que unas llamadas terminen para lanzar otras.
   - **Solución Adoptada:** Se implementó una API REST propia que actúa como intermediaria, gestionando las solicitudes a las APIs externas y proporcionando los datos necesarios a la aplicación móvil.

2. **Autenticación y Seguridad:**
   - **Problema:** Asegurar la autenticación de usuarios y el almacenamiento seguro de contraseñas.
   - **Solución Propuesta:** Implementar un sistema de autenticación robusto y utilizar almacenamiento cifrado para las contraseñas.
   - **Solución Adoptada:** Se utilizó FastAPI para gestionar la autenticación de usuarios, implementando JWT (JSON Web Tokens) para asegurar las sesiones y el almacenamiento cifrado de contraseñas en la base de datos.

3. **Despliegue de la API:**
   - **Problema:** Desplegar la API en un entorno accesible y seguro.
   - **Solución Propuesta:** Utilizar un servicio de hosting confiable (en el propio instituto) y configurar HTTPS para la comunicación segura (ya configurado).
   - **Solución Adoptada:** La API se desplegó en un servidor con HTTPS configurado, garantizando la seguridad de las comunicaciones entre la aplicación móvil y el backend.

4. **Gestión de Colecciones y Reseñas:**
    - **Problema:** Implementar un sistema eficiente para que los usuarios puedan crear, gestionar y eliminar colecciones y reseñas de juegos.
    - **Solución Propuesta:** Diseñar una base de datos relacional que permita la gestión de relaciones entre usuarios, juegos, colecciones y reseñas.
    - **Solución Adoptada:** Se desarrolló una base de datos relacional que soporta todas las operaciones necesarias para la gestión de colecciones y reseñas, permitiendo a los usuarios interactuar con sus datos de manera efectiva.

## 9.3.- Futuras mejoras

El proyecto GoodGames ha alcanzado un estado funcional básico, pero siempre hay oportunidades para mejorar sus capacidades. A continuación, se presentan algunas posibles mejoras y ampliaciones que podrían implementarse en futuras versiones:

1. **Internacionalización:**
   - Implementar soporte para múltiples idiomas, permitiendo a los usuarios seleccionar su idioma preferido y mejorando la accesibilidad de la aplicación a un público más amplio.
2. **Notificaciones Push:**
   - Integrar un sistema de notificaciones push para alertar a los usuarios sobre actualizaciones de juegos, nuevas reseñas o actividades en sus colecciones, mejorando la interacción y el compromiso del usuario.
3. **Sistema de Recomendaciones:**
   - Desarrollar un sistema de recomendaciones personalizadas basado en las colecciones y reseñas de los usuarios, utilizando algoritmos de aprendizaje automático para sugerir juegos que podrían interesarles.
4. **Registro de Progreso de Juego:**
   - Permitir a los usuarios registrar su progreso en los juegos, incluyendo horas jugadas, logros desbloqueados y niveles alcanzados, creando una experiencia más inmersiva.
5. **Modo Offline:**
   - Implementar un modo offline que permita a los usuarios acceder a sus colecciones y reseñas sin conexión a Internet, sincronizando los datos cuando se restablezca la conexión.
6. **Marketplace de Juegos:**
   - Crear un marketplace dentro de la aplicación donde los usuarios puedan comprar, vender o intercambiar juegos, fomentando una comunidad activa y dinámica.