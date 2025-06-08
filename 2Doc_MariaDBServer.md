## 2.1.- Instalación MariaDB

Debian no cuenta con mysql-server por defecto, por lo que usaremos MariaDB-server. De cualquier manera, la compatibilidad es total, incluso con el conector de python para mysql, por lo que no tendremos problema.

> ⚠️ **ATENCIÓN:** A partir de este punto, **todos los comandos deberán ejecutarse como superusuario (root)**.  
> Si no estás logueado como `root`, añade `sudo` al principio de cada comando.

Primero instalamos mariadb y comprobamos si está enabled:

```bash
    apt install mariadb-server -y
    systemctl is-enabled mysql
```

Iniciamos el servicio y configuramos las opciones de seguridad:

```bash
    systemctl start mariadb
    systemctl mysql_secure_installation
```

## 2.2.- Configuración de seguridad

Durante la configuración de seguridad (mysql_secure_installation), responder a todo "Y", excepto en el unix_socket, que se debe responder "n".

- Resumen de respuestas recomendadas:
- Switch to unix_socket authentication: `n`
- Change the root password: `y`
- Remove anonymous users: `y`
- Disallow root login remotely: `y`
- Remove test database: `y`
- Reload privilege tables: `y`

```bash
NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user. If you've just installed MariaDB, and
haven't set the root password yet, you should just press enter here.

Enter current password for root (enter for none):
OK, successfully used password, moving on...

Setting the root password or using the unix_socket ensures that nobody
can log into the MariaDB root user without the proper authorisation.

You already have your root account protected, so you can safely answer 'n'.

Switch to unix_socket authentication [Y/n] n
 ... skipping.

You already have your root account protected, so you can safely answer 'n'.

Change the root password? [Y/n] y
New password:
Re-enter new password:
Password updated successfully!
Reloading privilege tables..
 ... Success!


By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] y
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] y
 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] y
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] y
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!
```

Una vez veamos el mensaje de `Thanks for using MariaDB!`, estará todo configurado para solo acceder de forma local con el usuario root que hayamos indicado.


## 2.3.- Creación de la BD

Ahora vamos a crear la base de datos y el usuario para la API:

```bash
mariadb
```

Y dentro del cliente de MariaDB:

```bash
CREATE DATABASE goodgamesdb;
CREATE USER 'apigoodgames'@'localhost' IDENTIFIED BY 'goodgamesapi';
GRANT ALL PRIVILEGES ON goodgamesdb.* TO 'apigoodgames'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```