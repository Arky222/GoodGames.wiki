## 8.1.- Iniciación de Uvicorn por primera vez

La primera vez que iniciamos Uvicorn, lo haremos desde el entorno que hemos mencionado anteriormente, de forma que veamos si ejecuta el código correctamente.

```bash
source /opt/api/api/venv310/bin/activate
uvicorn api:APIapp --host 127.0.0.1 --port 8000
```

Este será el momento de realizar el DEBUG necesario para que la API funcione correctamente a nivel de código en el servidor.

En nuestro caso, tuvimos varios problemas con la versión de Python y solventamos los problemas antes de continuar con el despliegue.