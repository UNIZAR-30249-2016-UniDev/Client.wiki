Automated Test Ionic

Usaremos Protractor para realizar test end 2 end a través de la GUI disponible que nos ofrece la emulacion del la app en Google Chrome. Al estilo de Robotium en Android.

Instalación

$ npm install -g protractor

$ webdriver-manager update

Configuración

$ mkdir -p tests/e2e-tests

$ cd tests

A continuación creamos un archivo de configuración e2e-tests.conf.js

    exports.config = {  
    capabilities: {
            'browserName': 'chrome',
            'chromeOptions': {                
                args: ['--disable-web-security']
            } 
        },
        baseUrl: 'http://localhost:8100',
        specs: [
            'e2e-tests/**/*.tests.js'
        ],
        jasmineNodeOpts: {
            isVerbose: true,
        }
    };

- BrowserName: Nombre del explorador
- ChromeOptions: disabe security para poder hacer peticiones http
- BaseUrl: url de nuestra app
- specs: archivos con los test
- isVerbose: para que salga log

Creando los test

Creamos un archivo dentro de tests/e2e-tests con nombre prueba.tests.js en el que se escribirán los test con Protractor.

Pueden verse tutorial y ejemplos aquí: http://angular.github.io/protractor/#/tutorial

Para buscar los nombres de los elementos de la GUI podemos usar Elementor https://github.com/andresdominguez/elementor

Lanzar los test

Primero lanzamos ionic

$ ionic serve -b

Y a continuación ejecutamos los tests

$ protractor e2e-tests.conf.js

La salida debe mostrarse ya que hemos configurado los test con verbose activado.
