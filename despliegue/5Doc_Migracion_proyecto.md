## 5.1.- Migrar el proyecto Python al servidor

A continuación, tenemos que copiar la carpeta del proyecto python en el servidor, usaremos el comando scp para hacerlo por SSL. Pero antes, tenemos que crear la carpeta y aportarle los permisos necesarios.

```bash
mkdir /opt/api
chown -R goodgames:goodgames /opt/api
chgrp -R goodgames /opt/api
chmod -R 775 /opt/api
```

Una vez hecho esto, en otra consola desde el dispositivo en el que contamos con el proyecto:

```bash
scp -P puerto -r "rutaproyecto/api" usuario@servidor:/opt/api/
```

En nuestro caso, la habremos copiado en opt/api.
