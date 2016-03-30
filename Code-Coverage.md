# Code Coverage

Para calcular el code coverage he encontrado Istanbul (https://github.com/gotwarlost/istanbul). 
Aquí hay un ejemplo: https://gist.github.com/jbarrus/286cee4294a6537e8217
Aqui otro ejemplo: http://www.jujens.eu/posts/en/2015/Sep/25/code-coverage-istanbul-protractor/

## Instalación

Abrimos la carpeta de la app y instalamos las dependencias. (Se nos creará una carpeta llamada node_modules)

`$ cd SmartCampus`

`$ npm install istanbul`

`$ npm install q`

## Ejecución de cobertura

He cambiado el archivo de configuración de los test de Protractor, así solamente hace falta volver a ejecutar los test

`$ cd tests`

`$ protractor e2e-tests.conf.js`