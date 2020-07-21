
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



