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

Dentro del <body> creamos un <main> con clase Main

Dentro del <main> un <header> con clase Header y un id header

Dentro del <main> una <section> con un id content

Dentro de la <section> un <div> con un id loading

Nos quedaria algo asi:

 <!DOCTYPE html>
 <html lang="en">
 <head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <link type="text/css" href="styles.css" rel="stylesheet">
   <title>Document</title>
 </head>
 <body>
   <main class="Main">
     <header class="Header" id="header"></header>
     <section id="content">
       <div class="loading"></div>
     </section>
   </main>
 </body>
 </html>