0. ## Caso de uso Prueba de concepto
* El usuario entra a la aplicación y ve un listado de animales paginado
* El usuario hace uso del buscador usando los filtros y sólo se muestran los animales que aplican a la búsqueda.

1. ## Un usuario hace login en la aplicación
_Precondición: Anteriormente el usuario completó satisfactoriamente el proceso de **registro**_
* Un usuario entra a la aplicación por primera vez y es redirigido a la pantalla principal
* El usuario clickea el botón 'Iniciar sesión'
* Emerge una pantalla de login solicitando ingresar con usuario y contraseña o con gmail
  * En caso de éxito el usuario es redirigido a la pantalla principal de la aplicación
  * En caso de error el usuario es notificado si es que sus credenciales no son válidas y se pide un reintento o en su defecto que no está registrado y se le ofrece registrarse.