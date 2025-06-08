## 11.1.- Redirección con HTTPS

Configuramos el puerto 443:

```bash
nano /etc/apache2/sites-available/default-ssl.conf
```

Y añadimos lo siguiente:

```txt
<Location /api>
    ProxyPreserveHost On
    ProxyPass http://127.0.0.1:8000
    ProxyPassReverse http://127.0.0.1:8000
    RequestHeader set X-Forwarded-Proto https
    RequestHeader set X-Forwarded-For %{REMOTE_ADDR}s
</Location>
```

## 11.2.- Redirección API ruta base

Para que la redirección sea correcta, tenemos que hacer lo siguiente:

```bash
nano api.py
```

Y modificar:

```python
APIapp = FastAPI(
    title="GoodGames API",
    description="API con todos los endpoints necesarios para gestionar la base de datos de la app GoodGames.",
    version="1.3",
    contact={
        "name": "Sergio Martínez ||| Álex Coca",
        "url": "https://github.com/iesgrancapitan-proyectos/202425dam-junio-GoodGames-SergioMartinezAlexCoca.git",
    }
)
```

Por

```python
APIapp = FastAPI(
    title="GoodGames API",
    description="API con todos los endpoints necesarios para gestionar la base de datos de la app GoodGames.",
    version="1.3",
    root_path="/api",
    contact={
        "name": "Sergio Martínez ||| Álex Coca",
        "url": "https://github.com/iesgrancapitan-proyectos/202425dam-junio-GoodGames-SergioMartinezAlexCoca.git",
    }
)
```

Es decir, añadir la propiedad `root_path="/api"`. Aunque esto no será necesario en los últimos commits de la API.

## 11.3.- Variables de entorno

Por último, conviene aclarar las propiedades que necesitamos en nuestro .env:

```.env
MYSQL_ROOT_PASSWORD=
MYSQL_DATABASE=
MYSQL_USER=
MYSQL_PASSWORD=
JWT_PASSWORD=
```