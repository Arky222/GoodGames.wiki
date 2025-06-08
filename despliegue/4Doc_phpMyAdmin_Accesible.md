## 4.1.- phpMyAdmin accesible desde url/phpmyadmin

Ahora hacemos que sea accesible desde nuestra_ruta/phpMyAdmin:

```bash
ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf-available/phpmyadmin.conf
a2enconf phpmyadmin
systemctl reload apache2
```

Ahora lanzamos desde phpMyAdmin [nuestro script SQL](https://github.com/iesgrancapitan-proyectos/202425dam-junio-GoodGames-SergioMartinezAlexCoca/blob/main/db/db_scripts/init.sql).
