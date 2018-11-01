Para el uso con Cloud9 hay que actualizar los componentes que trae por defecto el servicio. Los siguientes pasos son para configurar el IDE para poder trabajar con la aplicacion.

1. Revisar que la cuenta de Cloud9 este conectada con Github, esto se ve en el apartado de "Conected Services" en la configuracion del perfil.

2. Crear un nuevo Workspace donde le ponemos un nombre que queramos, agregamos el link del repositorio donde dice _"clone from git"_: 
   > git@github.com:jsalcinar/BogotaSegura.git
   
   y como template seleccionamos el que dice ruby con el icono de Rails.

El workspace se creara, y el projecto quedara clonado ahi mismo. Queda actualizar el entorno de trabajo.

3. Ejecutar
   > cd ..
   
   Para salirse del workspace, con el fin de evitar posibles errores.

4. Para actualizar ruby ejecutar los siguientes comandos:
   > rvm install ruby-2.5.1

   > rvm --default use ruby-2.5.1
   
   Con esto cuando se ejecute _"ruby -v"_ deberia salir la version 2.5.3 de ruby. **En lo posible asegurarse de vez en cuando que la version de ruby siempre sea esa, a veces puede pasar que se regresa a una version mas vieja, si se da el caso, volver a ejecutar el segundo comando.**

5. Para actualizar node.js se usan comandos similares:
   > nvm install 10.13.0

   > nvm alias default 10.13.0

   Cuando se ejecute node -v, deberia salir la version 10, al igual que con ruby, **verificar de vez en cuando que la version siempre sea esa.**

6. Para la instalacion de yarn, ejecutar los siguientes comandos:
   > curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -

   > echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

   > sudo apt-get update && sudo apt-get install yarn

   Con esto yarn deberia quedar instalado.

7. Para la instalacion de Rails primero verificar que la version de ruby y la de node esten actualizadas, ademas de verificar que no estamos dentro del workspace. Luego ejecutar los siguientes comandos:
   > gem install rails

   > gem install bundler
   
   Con esto deberia quedar instalado rails, al ejecutar "rails -v" debe de aparecer la ultima version de rails.

8. Para la configuracion de Posgresql, aunque la version que usa el programa es la 9.5, no pude actualizarla, por que 
   Cloud9 usa la 9.3, pero no deberia haber problema al usarla. Para iniciar o reiniciar el servicio de Postgresql, 
   ejecutar:
   >  sudo service postgresql restart

   Despues de ejecutarlo, el servicio deberia de estar corriendo. Para la configuracion de Postgresql ejecutar:
   > sudo -u postgres psql

   Esto nos llevara al shell de Posgresql aqui corremos:
   >   create role bogota with superuser login password 'segura';

   Deberia de salir CREATE ROLE tal cual, eso indica que el comando se ejecuto satisfactoriamente.
   
   Otra forma de crear el rol es con los siguientes comandos:
   > sudo -u postgres createuser bogota -s

   > sudo -u postgres psql

   > \password bogota

   Luego pedira la contraseña, ingresamos bogota, y luego confirmamos.

   Para salir del shell escribir "\q" sin las comillas.
   
   Postgresql normalmente espera un usuario igual al del usuario del pc, para cambiar esto ejecutamos:
   > sudo nano /etc/postgresql/9.3/main/pg_hba.conf

   Esto nos abrira un editor de texto en la terminal, bajamos hasta la parte que dice:
   > "local" is for Unix domain socket connections only

   La siguiente linea tendra:
   > local   all             all                                     peer

   la cambiamos por
   > local   all             all                                     md5
   
   El peer lo tendremos que reemplazar por md5. Luego guardamos los cambios con Ctrl+O y Enter y luego cerramos con 
   Ctrl+X. Por ultimo reiniciamos el servicio de Posgresql con el comando de mas arriba.

9. Entrar al repositorio con:
   > cd workspace/

   Y ejecutar los siguientes comandos:
   > bundle install

   > rails db:reset

   > rails db:migrate

   > rails db:seed

10. Para agregar heroku como repositorio remoto primero ejecutar:
    > heroku login

    E ingresar las credenciales.
    Ejecutar:
    > git remote add heroku https://git.heroku.com/bogotasegura2018.git

    Luego podemos hacer
    > git push heroku master 
  
    para actualizar la aplicacion en heroku.

11. Para correr la aplicacion, hacer click en el boton superior que dice "Run Project", se abrira una nueva pestaña de la terminal, donde iniciara el server de Rails, al comienzo hay un link, cuando uno hace click, sale un menu donde uno puede abrirlo en una nueva pestaña del navegador, o una pestaña del ide, escoger la que mas guste.