# TESTS

Usaremos **Protractor** para realizar test end-2-end a través de la GUI disponible que nos ofrece la emulacion del la app en Google Chrome. Al estilo de Robotium en Android.
También se va a usar **Gulp** para automatizar las tareas (Gulp lo usaremos para la cobertura).

## Instalación

Hacemos Sync en el repositorio y accedemos a la carpeta **Smartcampus**

`$ cd Smartcampus`

Ahora instalamos las dependencias con npm con el siguiente comando:

`$ npm install`

Esto instalará todas las dependencia del archivo **package.json** _[gulp, gulp-clean, gulp-instanbul, istanbul, protractor y q]_ en la carpeta **node_modules**.

Actualizamos los drivers de selenium con este comando, para corregir un error que nos saldría más adelante:

`$ ./node_modules/protractor/bin/webdriver-manager update`

## Lanzamiento tests automáticos

Ahora que tenemos las dependencias instaladas, lanzamos el script de tests con el siguiente comando [Acordaros de lanzar primero **ionic serve -b** en otra terminal!!]:

`$ npm run test`

Esto ejecutará el comando con dicho nombre que hay dentro del archivo **package.json**. En este caso ejecutará _"protractor tests/e2e-tests.conf.js"_ , esto lanzará la app en Chrome, y ejecutará todos los tests que hay dentro de la carpeta **tests/e2e-tests** y nos indicará si hay fallos o no.

## Lanzamiento de tests con cobertura

Una vez instaladas todas las dependencias, para lanzar los tests con cobertura se ha creado otro script en **package.json** llamado _testcover_. 

`$ npm run testcover`

Este script llamará a tareas de Gulp para:

1. Generar los JS instrumentados (necesarios para calcular la cobertura)
2. Crear un backup de los JS originales
3. Sustituir los JS originales por los instrumentados
4. Ejecutará _"protractor tests/e2e-tests_**Coverage**_.conf.js"_ que generará un archivo .json en el directorio **coverage/integration/json** con los datos obtenidos
5. Limpiará los archivos basura generados y volverá a dejar los archivos JS originales en su sitio
6. Creará el report con la cobertura de código en el archivo **coverage/integration/index.html**. 

Si queréis saber más en profundidad como funciona me preguntas en persona :kissing_heart: 