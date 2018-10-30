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
   > rvm install ruby-2.5.3

   > rvm --default use ruby-2.5.3
   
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

7. Para la instalacion de Rails primero verificar que la version de ruby y la de node esten actualizadas, luego ejecutar los siguientes comandos:
   > gem install rails

   > gem install bundler
   
   Con esto deberia quedar instalado rails, al ejecutar "rails -v" debe de aparecer la ultima version de rails.
