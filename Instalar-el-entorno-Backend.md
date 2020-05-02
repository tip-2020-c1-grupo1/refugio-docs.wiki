# Requisitos

- [Python3](https://www.python.org/downloads/)
- [SQLite](https://www.sqlite.org/download.html)

## Instalación

1. En la consola ejecutar el siguiente comando para instalar virtualenv

`$ python -m pip install virtualenv`

2. Clonar el [repositorio backend](https://github.com/tip-2020-c1-grupo1/refugio-backend)

`$ git clone https://github.com/tip-2020-c1-grupo1/refugio-backend.git`

3. Entrar a la carpeta del repositorio y crear el entorno virtual

`$ cd tip-2020-c1-grupo1`

`$ virtualenv  env -p python3`

`$ source env/bin/activate`

4. Instalar las dependencias con pip

`$ pip install -r requirements.txt`

5. Ejecutar migraciones

`$ python manage.py makemigrations`

`$ python manage.py migrate`

`$ python manage.py createsuperuser`

6. Popular la base de datos desde un archivo

`$ python manage.py loaddata fixture/rest_api.json`

## Levantar el servidor

`$ python manage.py runserver --settings=project.settings_sqlite`

Entrar con el browser a la siguiente URL [http://localhost:8000/api/users/](http://localhost:8000/api/users/) o hacer un request GET con cualquier REST Client.



