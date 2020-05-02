## Objetivo acordado con el docente: 
- Armar un script de perros en adopción para cargar en la base. Mostrar un frontend donde se pueda filtrar perros por algún criterio y mostrar esa lista con los perros, preferentemente una foto. BONUS: Login, pero en principio no.

## Diagrama de arquitectura

![Diagrama](https://github.com/tip-2020-c1-grupo1/refugio-docs/blob/master/tipPOC.jpg)

## **Backend**

Los componentes principales del backend son los modelos:
- model.py >> Animal 
- model.py >> ImageAnimal 

Un animal además de contener información tal y como nombre, raza, género, tipo, también puede tener varias instancias de ImageAnimal, modelo que representa una imagen del animal.
Las mencionadas clases son subclases de Model, una clase que forma parte del módulo de django.db la cual nos permite hacer un mapeo bastante straight forward contra la base de datos y ciertos métodos de retrieve de la base de datos tales como Animal.objects.all() el cual retorna una lista con todos los animales guardados en la db.

- views.py >> AnimalViewSet
- views.py >> ImageAnimalViewSet

Los ViewSet forman parte de lo que sería el 'la capa de servicio'. Es el intermediario entre el router (quien hace las veces de 'Controller') y la capa de persistencia. Acompañados de los ViewSets están los Serializers que sirven para especificar como se debe representar el objeto de dominio en este caso en formato json. Usa como colaborador a AnimalManager

- managers.py >> AnimalManager

Esta clase está al nivel de capa de persistencia, es la encargada de realizar las consultas a la base de datos.

## **Frontend**

Los componentes principales del frontend son:

- AnimalsApi.js
Aqui se encuentran las promises de axios correspoondientes a la API de Animales necesarias para utilizar en AnimalList y sus colaboradores


- AnimalList.js
Dispone de una grilla de AnimalCard , un buscador en AnimalToolbar y un objeto para manejar el paginado en AnimalPagination.

- AnimalCard.js
De los componentes que componen a AnimalList es el que muestra la información del Animal

- AnimalToolbar.js
Muestra un buscador para filtrar resultados y un multiselect de opciones para la búsqueda por campo

- AnimalPagination
Te permite seleccionar la pagina correspondiente para ir a buscar elementos al backend por medio de AnimalsApi

0. ## Caso de uso Prueba de concepto
* El usuario entra a la aplicación y ve un listado de animales paginado
* El usuario hace uso del buscador usando los filtros y sólo se muestran los animales que aplican a la búsqueda.
