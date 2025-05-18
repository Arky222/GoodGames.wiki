# 1. Introducción

Este proyecto consiste en el desarrollo de una aplicación móvil nativa para Android enfocada en la gestión de un _backlog_ de videojuegos, similar a lo que _GoodReads_ ofrece para libros o _TV Time_ para series.

> [!IMPORTANT]
> Entendemos un _backlog_ como la lista de títulos que un jugador ha jugado, está jugando, desea jugar, etc. Es decir, un medio con el que llevar un control exhaustivo de los títulos (juegos, series, libros) que el usuario desee.

La idea principal es permitir a los usuarios realizar un seguimiento de los videojuegos que han jugado, están jugando o desean jugar, a la vez que se les proporciona información detallada sobre los mismos.

La aplicación aglutinará en un solo lugar datos clave de videojuegos como su duración media (que podría ser extraída, p. ej., de _HowLongToBeat_ o calculada a través de las reseñas propias en la plataforma), plataformas en las que se encuentra disponible el juego, sinopsis, críticas de otros usuarios, valoraciones agregadas de expertos, e incluso funcionalidades futuras como _merchandising_ o noticias relacionadas.

Además, contará con un sistema de usuarios y reseñas, y se apoyará en una _API REST_ desarrollada con _FastAPI_ para la autenticación y el acceso a los datos.

### 1.1. Justificación

Más allá de su utilidad técnica, esta aplicación responde también a una necesidad creciente en la sociedad actual: gestionar de forma más consciente el ocio digital.

En una época donde el contenido es prácticamente inabarcable y las opciones de entretenimiento se multiplican exponencialmente, disponer de una herramienta que centralice, organice y dé sentido a nuestros hábitos de juego puede convertirse en una forma de autocuidado y gestión del tiempo.

El proyecto no solo busca ofrecer información objetiva sobre los videojuegos, sino también fomentar la reflexión sobre el uso que hacemos de ellos: qué jugamos, por qué lo hacemos, cuánto tiempo invertimos, qué nos aporta. De esta forma, promueve un consumo cultural más intencional, conectado con nuestras preferencias y valores.

En definitiva, esta aplicación aspira a ser una plataforma de referencia tanto para jugadores ocasionales como para entusiastas del medio, y una herramienta que permita visibilizar el videojuego no solo como producto de ocio, sino también como fenómeno cultural digno de análisis, organización y disfrute consciente.