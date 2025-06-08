## 1.1.- Acceso a la máquina virtual

Para el acceso SSH necesitaremos nuestro usuario, contraseña, host y puerto.

Aparte, contaremos con un certificado válido HTTPS en la siguiente URL:

https://goodgames.informatica.iesgrancapitan.org/

## 1.2.- Conexión SSH

Tenemos que ejecutar el siguiente código en PowerShell / CMD:

```bash
ssh -p puerto usuario@dominio
```

Luego insertaremos la contraseña y accederemos al servidor propiamente dicho (por consola de comandos).