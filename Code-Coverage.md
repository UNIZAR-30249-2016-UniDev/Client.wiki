# Code Coverage

Para calcular el code coverage he encontrado Istanbul (https://github.com/gotwarlost/istanbul). 

* Aquí hay un ejemplo: https://gist.github.com/jbarrus/286cee4294a6537e8217 [Me crea los archivos de coverage pero no sale la cobertura, no analiza ningún archivo y sale cobertura 100% :tired_face: ]
* Aqui otro ejemplo: http://www.jujens.eu/posts/en/2015/Sep/25/code-coverage-istanbul-protractor/ [No me crea nada :disappointed: . Aqui una imagen de lo que me sale: https://gyazo.com/0a9be7dc1385a47acbbb4c4060779407]

## Instalación

Abrimos la carpeta de la app y instalamos las dependencias. (Se nos creará una carpeta llamada node_modules)

`$ cd SmartCampus`

`$ npm install istanbul`

`$ npm install q`

## Ejecución de cobertura

He cambiado el archivo de configuración de los test de Protractor, así solamente hace falta volver a ejecutar los test. (Acordaros de tener _ionic serve_ corriendo)

`$ cd tests`

`$ protractor e2e-tests.conf.js`

Dentro de la carpeta **"tests"** se nos habrá creado una carpeta llamada **"results"** con el resultado de los tests