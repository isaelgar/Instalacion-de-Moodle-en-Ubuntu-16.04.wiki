Bienvenido a la Instalacion-de-Moodle-en-Ubuntu-16.04 wiki!


1) Lo primero que se debe de hacer es usar el comando sudo apt-get update para que los repositorios que vamos a ocupar estén actualizados.
2) Para instalar moodle necesitamos de ciertos requisitos que son: tener instalada la ultima versión de apache2, para esto ocupamos el codigo sudo apt-get install apache2.
3) Otro de los requisitos es tener mysql instalado en su ultima version por lo cual tendremos que introducir el siguiente codigo, sudo apt-get install mysql-server mysql-client php-mysql, dentro de esta instalacion se nos mostraran 2 pantallas en las cuales nos pedira una nueva contraseña para mysql donde el usuario sera root, posteriormente se puede cambiar este nombre de usuario si a si lo requiere.
4) Una vez cumpliendo estos requisitos comprobaremos que funciona php, esto lo haremos creando un archivo con el nombre info.php y dentro pondremos el siguiente codigo, <?php phpinfpo(); ?> una vez echo esto copiaremos el archivo y lo pondremos en la siguiente direccion var/www/html, una vez realizado esto, abriremos el navegador y pondremos en la barra de busqueda localhost/info.php y nos aparecera la informacion de php instalada, con eso sabremos que todos los requisitos estan completos.
5)En caso de que las carpetas no esten disponibles con los permisos necesarios pondremos el siguiente codigo: sudo chmod -R 777 var/www/html.
6)Si los cambios aun no se reflejan en la pagina localhost tendremos que reiniciar el servicio de apache para que esto surta efecto esto lo hacemos con el siguiente codigo sudo service-apache2 restart y pondremos nuestra contreaseña.
7)Una opcion para administrar moodle es instalar phpmyadmin y esto lo haremos con el siguiente codigo sudo apt-get install phpmyadmin, durante la instalacion aparecera una pantalla con dos opciones le pondremos barra espaciadora al que dice apache2 y con la tecla tab brincaremos a la opcion aceptar y damos enter, una segunda pantalla aparecera dando dos opciones si o no, daremos que no y proseguiremos normalmente, despues de eso terminara la instalacion normalmente.
8)para comprobar que todo esto funciono entramos en el navegador y en la barra de busqueda escribimos localhost/phpmyadmin
9)se configurara en el idioma ingles, el usuario sera: root y la contraseña la que pusimos anteriormente durante la instalación.
10)Una vez descargado moodle en su ultima versión, movemos la carpeta a la siguiente dirección var/www/html
11)Para proseguir con la instalacion necesitamos ir al navegador y en la barra de búsqueda ponemos lo siguiente localhost/moodle, esto nos llevara a una pagina donde seleccionaremos el lenguaje (ingles si no no funciona).
12)la siguiente pagina nos pedira el tipo de sql seleccionamos y damos siguiente, lo que sigue es darle permisos a la instalacion con el siguiente codigo sudo chmod -R 777 /var/www/html/moodle con esto daremos permisos y pasaremos a la siguiente pagina donde nos apareceran los permisos.
13) el servidor revisara que paquetes hacen falta especificando claramente los que son, los instalaremos para que podamos seguir.
14) una vez echo esto se verificaran varios parametros de instalacion esto demorara bastante tiempo y al final tendria que ir todo bien.
15)la siguiente pantalla nos mostrara las configuraciones iniciales como usuario contraseñas y parámetros iniciales.
16) una vez echo esto podremos entrar a la cuenta de administrador y crear nuestro curso. 
 



