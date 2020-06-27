Requisitos
- [Git](https://git-scm.com)
- [Heroku-CLI](https://devcenter.heroku.com/articles/heroku-cli)

# Frontend

Se deploya manual desde el dashboard de Heroku. Se elige el branch a deployar y se presiona Deploy Branch

![Front deploy](https://raw.githubusercontent.com/tip-2020-c1-grupo1/refugio-docs/master/Imagenes/deployFront.png)

# Backend

Este repositorio no está sincronizado con github por ende el deploy se dispara con el siguiente comando

`git push heroku master`

Una vez deployado se deben correr en la consola los siguientes comandos

`heroku run python manage.py migrate`

`heroku run python manage.py loaddata fixture/rest_api.json`

`heroku run python manage.py createsuperuser`

En caso de querer droppear la base de datos reiniciar el add-on de postgres y luego ejecutar los anteriores comandos.

![Add-on postgres](https://raw.githubusercontent.com/tip-2020-c1-grupo1/refugio-docs/master/Imagenes/postgresReset.png)