## 7.1. Herramientas hardware

Dado que el desarrollo se centra en una aplicación Android y un _backend_ en entorno de servidor, los requerimientos hardware son relativamente modestos. Se utilizarán los siguientes recursos físicos:

- **Ordenador de desarrollo principal**  
  - Procesador: procesador de 4 núcleos o superior
  - Memoria RAM: mínimo 8 GB
  - Almacenamiento SSD (preferiblemente con al menos 256 GB libres)
  - Sistema operativo: Windows, macOS o Linux

- **Dispositivos móviles**  
  - Smartphones Android con distintas versiones del sistema. Mínimo SDK 29 (Android 10 o superior)
  - Opcional: tabletas Android y/o emuladores para pruebas adicionales

- **Conexión a internet estable**  
  - Para sincronización con repositorio GitHub, pruebas de API y documentación en línea.

## 7.2. Herramientas software

El ecosistema de desarrollo se compone de herramientas modernas, multiplataforma y en su mayoría de código abierto o gratuitas para uso educativo:

### Desarrollo móvil (Android)
- **Android Studio** (IDE oficial para Android)
- **Kotlin** (lenguaje de programación principal)
- **Room** (base de datos local en Android)
- **Retrofit** (comunicación con API REST)
- **Jetpack Compose** (composición visual de la app)

### Backend / API REST
- **Python 3.11**
- **FastAPI** (framework para desarrollo de la API)
- **SQLAlchemy** (ORM para conexión a base de datos)
- **Pydantic** (validación de datos)
- **MySQL** (motor de base de datos relacional)
- **Uvicorn** (servidor ASGI para FastAPI)

### Integración de APIs externas
- **IGDB API** (información de videojuegos, trailers, etc.)

### Control de versiones y documentación
- **Git** + **GitHub** (repositorio, seguimiento de cambios)
- **GitHub Wiki** (documentación del proyecto)
- **Markdown** (sintaxis de la documentación)

### Otros
- **Insomnia** (pruebas de endpoints de API REST)
- **Draw.io** (para diagramas de arquitectura o entidad-relación)
- **Trello** (para la organización del trabajo)

## 7.3. Personal

- **Desarrolladores del proyecto**
    - [@Smarcas](https://github.com/Smarcas) — Responsable principalmente del _backend_ (gestión de la base de datos SQL, creación de los endpoints usando FastAPI, SQLAlchemy y Pydantic en Python) y de la documentación.
    - [@Alecocluc](https://github.com/Alecocluc) — Responsable principalmente del _frontend_ (comunicación con la api propia y creación de la interfaz móvil).

- **Tutor docente**
    - Acompaña el desarrollo desde el punto de vista pedagógico.
    - Supervisa el cumplimiento de objetivos formativos y temporales.

## 7.4. Presupuesto

No existe ningún presupuesto para el presente proyecto, pero en caso de necesitar desarrollarlo, sería necesario tener en cuenta, principalmente, al personal desarrollando la aplicación y, de forma secundaria, el _hosting_ en el que mantengamos la información.