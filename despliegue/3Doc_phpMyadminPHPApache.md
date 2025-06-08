## 3.1.- Instalación phpMyadmin

Ahora instalamos phpmyadmin para poder gestionar la base de datos con una interfaz web:

```bash
apt install phpmyadmin -y
```

Durante la instalación:

- Elegir apache2 como servidor web.
- Usar dbconfig-common para configuración automática.
- Introducir una contraseña de acceso (por ejemplo: goodgames1234).

## 3.2.- Módulos necesarios para PHP en Apache

Ahora instalamos PHP y el módulo para Apache:

```bash
apt update
apt install php libapache2-mod-php php-mysql -y
systemctl restart apache2
```
