## 9.1.- Titulo

Ahora creamos el servicio systemd para FastAPI con Uvicorn:

```bash
nano /etc/systemd/system/fastapi.service
```

Con el siguiente contenido:

```txt
[Unit]
Description=FastAPI with Uvicorn
After=network.target

[Service]
User=root
WorkingDirectory=/opt/api/api
Environment="PATH=/opt/api/api/venv310/bin"
ExecStart=/opt/api/api/venv310/bin/uvicorn api:APIapp --host 127.0.0.1 --port 8000
Restart=always

[Install]
WantedBy=multi-user.target
```

## 9.2.- Reinicio systemd

Guardamos y reiniciamos el systemd:

```bash
systemctl daemon-reload
systemctl enable fastapi.service
systemctl start fastapi.service
```

Con el siguiente comando podemos comprobar el estado de nuestro servicio:

```bash
systemctl status fastapi.service
```