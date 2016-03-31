# TESTS

Usaremos **Protractor** para realizar test end-2-end a través de la GUI disponible que nos ofrece la emulacion del la app en Google Chrome. Al estilo de Robotium en Android.
También se va a usar **Gulp** para automatizar las tareas (Gulp lo usaremos para la cobertura).

## Instalación

Hacemos Sync en el repositorio y accedemos a la carpeta **Smartcampus**

`$ cd Smartcampus`

Ahora instalamos las dependencias con npm con el siguiente comando:

`$ npm install`

Esto instalará todas las dependencia del archivo **package.json** _[gulp, gulp-clean, gulp-instanbul, istanbul, protractor y q]_ en la carpeta **node_modules**.

## Lanzamiento tests automáticos

Ahora que tenemos las dependencias instaladas, lanzamos el script de tests con el siguiente comando [Acordaros de lanzar primero **ionic serve -b** en otra terminal!!]:

`$ npm run test`

Esto ejecutará el comando con dicho nombre que hay dentro del archivo **package.json**. En este caso ejecutará _"protractor tests/e2e-tests.conf.js"_

Si nos da problemas de **selenium**, podemos arreglarlo con el siguiente comando:

`$ ./node_modules/protractor/bin/webdriver-manager update`

## Lanzamiento de tests con cobertura

Una vez instaladas todas las dependencias, para lanzar los tests con cobertura se ha creado otro script en **package.json** llamado _testcover_. Este script llamará a tareas de Gulp para copiar/mover/borrar archivos, lanzará _"protractor tests/e2e-tests_**Coverage**_.conf.js"_ y generará el report con la cobertura de código en el archivo **coverage/integration/index.html**. Si queréis saber más en profundidad como funciona me preguntas en persona :kissing_heart: 

`$ npm run testcover`