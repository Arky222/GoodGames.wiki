## 10.1.- Configuración del proxy inverso

Ahora configuramos el proxy inverso con Apache:

```bash
a2enmod proxy proxy_http proxy_balancer proxy_connect proxy_html rewrite headers
systemctl restart apache2
nano /etc/apache2/sites-available/000-default.conf
```

Y añadimos lo siguiente:

```txt
RequestHeader set Content-Type "application/json" env=REDIRECT_API
ProxyPreserveHost On

ProxyPass /api http://127.0.0.1:8000
ProxyPassReverse /api http://127.0.0.1:8000

# Opcional: para evitar problemas con websockets si usas
ProxyPass /api/ws ws://127.0.0.1:8000/ws
ProxyPassReverse /api/ws ws://127.0.0.1:8000/ws
```

## 10.2.- Reinicio de Apache

Reiniciamos apache:

```bash
systemctl restart apache2
```