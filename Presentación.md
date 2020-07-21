# Bodystyle

### Release
[![GDocumentación](https://img.shields.io/badge/bodystyle-v3.5.0-<COLOR>.svg)](https://bodystyle.000webhostapp.com)
[![Licencia](https://img.shields.io/badge/MIT-3.5.0-blue.svg)](https://github.com/FedericoManzano/bodystyle/blob/master/LICENCE)

### Dependencias
[![show-code](https://img.shields.io/badge/showcode-1.1.1-red.svg)](https://github.com/FedericoManzano/show-code)
[![dynamics-tips](https://img.shields.io/badge/dynamicstips-1.8.0-red.svg)](https://github.com/FedericoManzano/dynamics-tips)
[![jquery](https://img.shields.io/badge/jquery-3.5.0-yellow.svg)](https://jquery.com/)
[![Npm](https://img.shields.io/badge/NPM-3.5.4-blue.svg)](https://www.npmjs.com/package/body-ui)
[![webpack](https://img.shields.io/badge/webpack-4.43.0-blue.svg)](https://github.com/FedericoManzano/bodystyle/blob/master/webpack.config.js)
[![css-loader](https://img.shields.io/badge/cssloader-3.6.0-blue.svg)](https://github.com/webpack-contrib/css-loader)
[![style-loader](https://img.shields.io/badge/styleloader-1.2.1-blue.svg)](https://github.com/webpack-contrib/style-loader)
[![package](https://img.shields.io/badge/size-3.98MB-purple.svg)](https://www.npmjs.com/package/body-ui)

Es una librería para la rápida creación de la interfaz de usuario en los sitios y aplicaciones web. 
A través de tecnologías como **Webpack**, **Babel** y **Sass** se crearon un conjunto de funcionalidades típicas en el desarrollo de frontend de páginas web.
En este documento se detallan las funcionalidades, la estructura y la/s dependencias utilizadas.

## Documentación :mag_right:

Podemos ver la explicación de todas las funcionalidades de la librería a través del siguiente enlace que se lleva a la documentación.

[https://bodystyle.000webhostapp.com](https://bodystyle.000webhostapp.com/)

## Contenido

- [Estructura](https://github.com/FedericoManzano/bodystyle/wiki/Presentaci%C3%B3n#Estructura)
- [Get Started]()
- [Descarga]()
- [Instalación]()
- [SPA]()
- [Licencia]()

## Estructura

* bodystyle
  * dist
    * css
     * bodystyle.css
     * bodustyle.map
     * bodystyle.min.css
     * grillaSolo.css
     * grillaSolo.map 
     * tema-claro.css 
     * tema-claro.map 
     * tema-oscuro.css `Proviende de` [show-sintax]() 
     * tema-oscuro.map
  * js
    * bodystyle.js
    * bodystyle.min.js 
    * bodystyle.bundle.js 
    * bodystyle.bundle.min.js
  * sass 
    * [Archivos sass]()
  * src 
    * modulos 
      * [archivos js]()
    * app.js
  * [README.md]() 
  * [package.json]() 
  * [LICENCE]() 
  * [webpack.congig.js]()  

## Get Started 

Para añadir la librería de forma rápida en un documento `html` para realizar pruebas simplemente añadimos los enlaces que contienen el código de los archivos del repositorio de bodystyle.

### Archivos 

```html
<link rel="stylesheet" href="https://ghcdn.rawgit.org/FedericoManzano/bodystyle/master/dist/css/bodystyle.min.css"/>
<script src="https://ghcdn.rawgit.org/FedericoManzano/bodystyle/master/dist/js/bodystyle.min.js"></script>
``` 

### Plantilla de ejemplo 

```html
<!DOCTYPE html>
<html>
    <head>
        <!-- META obligatorio para poder utilizar la libreria -->
        <meta name="viewport" content="width=device-width, initial-scale=1.0">

        <!-- Link con el CDN de los estilos css  -->
        <link rel="stylesheet" href="https://ghcdn.rawgit.org/FedericoManzano/bodystyle/master/dist/css/bodystyle.min.css">
    </head>
    <body>
        <h1>Hola Mundo !!! <span class="badge badge-rojo">New</h1>
        <script src="https://ghcdn.rawgit.org/FedericoManzano/bodystyle/master/dist/js/bodystyle.min.js"></script>
    </body>
</html> 
```



