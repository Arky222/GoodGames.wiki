## 6.1.- Instalación Python

Ahora instalamos Python en la máquina virtual y, si queremos crear un entorno con las librerias necesarias, podemos hacer lo siguiente:

```bash
apt update
apt install python3 python3-pip
```

## 6.2.- Instalación del entorno de Python

```bash
apt install python3-venv
```

En nuestro caso, vamos a usar el entorno propio del proyecto:

```bash
source /opt/api/venv/bin/activate
/opt/api# uvicorn api:APIapp --host 127.0.0.1 --port 8000
```

Pero si queremos partir de cero, tendríamos que seguir las instrucciones del punto 6.3.

## 6.3.- Entorno limpio de Python

```bash
cd /opt/api
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install fastapi uvicorn pydantic
pip install sqlalchemy python-dotenv mysql-connector-python
pip install python-jose
```