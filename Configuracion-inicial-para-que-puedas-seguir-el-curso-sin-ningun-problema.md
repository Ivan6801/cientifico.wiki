<h1>👷‍♀️Configuracion inicial para que puedas seguir el curso sin ningun problema 🚧</h1>
Creamos configuracion inicial ejecutando

* mkdir Nombre_carpeta
* cd Nombre_carpete
* git init 
* npm init -y
* code .

 Creamos nuestras carpetas de la siguiente forma
* ![](https://static.platzi.com/media/user_upload/Untitled-8b9510ec-cdb5-4e40-9a2b-705a6b9a694e.jpg)

Una carpeta public con nuestro index.htm y una carpeta src que dentro contega nuestro archivo index.js y nuestras carpetas pages( para las pagina) routes (se almacenaran nuestras rutas) styles( nuestros estilos) utils( algunas utilidades que tendremos).

En nuestro index.html creamos la estructura básica.
* Dentro del <body> creamos un <main> con clase Main
* Dentro del <main> un <header> con clase Header y un id header
* Dentro del <main> una <section> con un id content
* Dentro de la <section> un con un id loading

Nos quedaria algo asi:

***

Luego de esto instalamos las dependencias que necesitamos
* npm install @babel/core babel-loader html-webpack-plugin webpack webpack-cli@3.3.11 webpack-dev-server --save-dev 



