# API
### Modificar la capa de negocio para que la validación de tokens incluya la mejora de caducidad
En UserDao se ha creado una consulta que devuelve al usuario con token no expirado que se le pasa como parámetro. Desde expiradoUserDetailsServiceImpl se hace una llamada a este método que devolverá un usuario siempre que el token no esté expirado.
### Ampliar la capa de negocio para poder ofrecer un servicio de clases de padel, incluyendo la seguridad. El diseño es abierto
Se ha creado un controlador y un recurso para Training que implemetan las funcionalidades requeridas en la aplicación. Además se ha modificado SecurityConfig para que haya seguridad en esta parte tal y como se muestra en el diagrama de casos de uso
### Modificar o realizar los test de las mejorar anteriores
Se han añadido los test necesarios para probar la primera parte del apartado.
Para el segundo apartado, se ha probado el funcionamiento sin seguridad, superando todos los test. Al probar la aplicación con seguridad no se han podido pasar los test, pues daba error de autorización al generar un token para un jugador o entrenador, y no se han podido solventar.