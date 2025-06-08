## 7.1.- Actualizar Python

Si surge algún error, debemos comprobar la version de Python. En nuestro caso, teníamos python 3.9.2, lo cual genera un error con Pydantic. Vamos a actualizar Python, pero, dado que Debian no cuenta con las nuevas actualizaciones de Python por defecto, debemos compilarlo de forma manual de la fuente oficial:

```bash
apt install build-essential libssl-dev zlib1g-dev libncurses5-dev libreadline-dev libffi-dev libsqlite3-dev wget

cd /usr/src
wget https://www.python.org/ftp/python/3.10.11/Python-3.10.11.tgz
tar xzf Python-3.10.11.tgz
cd Python-3.10.11
./configure --enable-optimizations
make -j $(nproc)
make altinstall
```

En realidad, no hemos instalado python encima de Python 9.3.2, sino que lo hemos instalado aparte con make altinstall.

## 7.2.- Creación del entorno virtual con el nuevo Python secundario

Ahora sí creamos un entorno virtual en el que instalamos todas las dependencias necesarias:

```bash
cd /opt/api/api
/usr/local/bin/python3.10 -m venv venv310
source venv310/bin/activate
pip install --upgrade pip
pip install fastapi uvicorn pydantic
pip install sqlalchemy python-dotenv mysql-connector-python
pip install python-jose
/opt/api# uvicorn api:APIapp --host 127.0.0.1 --port 8000
```