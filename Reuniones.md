# Reuniones del equipo
## Reunión del día 17-02-2016
### Gestión del proyecto
Se utilizará Scrum para gestionar el proyecto. Eduardo Ibañez será el scrum master del equipo; a su vez el equipo de desarrollo estará formado por todos los miembros del grupo (Cristina Lahoz, Jorge Martínez, Eduardo Ibañez, Daniel Forcén y Patricia Lázaro). No habrá director de proyecto.

### La aplicación
La aplicación estará dirigida a la conserjería y otro PAS de los edificios del campus Río Ebro de la Universidad de Zaragoza.

El campus contará con varias capas de información que se superpondrán sobre un mapa de los edificios. Estas capas se organizan tal que:
	
* Capa de puertas: contará con información de las puertas, tanto interiores como exteriores, diciendo si están abiertas o no.
* Capa de ventanas: contará con información de las ventanas, diciendo si están abiertas o no.
* Capa de comida: mostrará la ubicación de las cafeterías, incluyendo el horario de comedor y el menú diario.
* Capa de eboca: mostrará la posición de las máquinas de eboca.
* Capa de temperatura: mostrará la temperatura en cada habitación.
* Capa de iluminación: mostrará si las luces están encendidas o no para cada habitación.
* Capa de laboratorios: mostrará los laboratorios y mostrará el número de ordenadores ocupados (del número total de ordenadores por laboratorio).
* Capa de aulas: mostrará las aulas.
* Capa de presencia: mostrará si hay alguien o no en una habitación.
* Capa de ocupación de cafeterías: mostrará la cantidad de mesas ocupadas en las cafeterías.
	
Los **sensores** de los que contará el campus son: sensor en puertas (interiores y exteriores) y ventanas para saber si están abiertas o cerradas; sensor de temperatura e iluminación en las habitaciones; sensor de presencia en las habitaciones.

Las funcionalidades con las que contará el sistema serán:
* Botón para cerrar todas las puertas, tanto exteriores como interiores, y las ventanas.
* Botón para saber la temperatura global por edificio.
* Apagar las luces si no hay nadie en una habitación en un marco de tiempo (timeout).

## Reunión del día 18-02-2016
### Gestión del proyecto
* Jorge Martínez será el dueño del producto
* Cristina Lahoz se encargará del envío de las hojas de esfuerzo

### Aplicación
* Los botones de cerrar puertas, ventanas, apagar luces, etc. se podría hacer por sectores (o plantas).
* Regular la calefacción mediante botones
* Presencia como número de personas
* Buscador de habitaciones dentro de edificios
* Mostrar despachos también
* Para cada habitación, poder modificar los elementos: apagar/encender luces, cerrar/abrir ventanas...
* Pintar el entorno del edificio (zonas de parking...)
* Mostrar todas las capas desde el principio
* Escalar la información (desde lejos se ve resumida, de cerca se ve más detallada)

Plan de producto a un año vista o centrarnos en el primer lanzamiento, saber qué funcionalidad vamos a meter y ver lo que entrar en el primer y segundo sprint.

#### Pila de alto nivel
* Mostrar mapa global (el mapa de Google): geolocalizado y centrado en el campus.
* Superponer mapas de edificios: integrar el mapa interior dentro del mapa global. Se puede escalar con distintos niveles de zoom. Para cierto nivel de detalle las acciones se realizan sobre edificios, secciones o habitaciones concretas (apagar luces, etc). Qué cosas se muestran a qué nivel de escala, etc. Implementar funcionalidad de las plantas. A su vez: Crear el mapa, localización de espacios/puntos (localizar lugares, incluyendo puertas, aulas...), Interacción con el mapa
* Simular sensores: simular los sensores (no pintar). Sensores booleanos y enteros (asociados a espacios y asociados a un punto).
* Capas de información: como delimitar habitaciones, etc. No incluye la funcionalidad de abrir/cerrar puertas... 
* Capas interactivas: para abrir/cerrar puertas, etc... Incluye los botones de cerrar todo, etc.
* Buscador: buscador de lugares (habitaciones, despachos, aulas...) dentro de los edificios. Incluye hacer zoom de forma automática hasta el nivel de zoom en el que se ve el lugar buscado.

Referencias: [zaragoza.es](http://www.zaragoza.es/sedeelectronica/), [mazemap.com](mazemap.com)

## Reunión del día 25-02-2016

Se ha decidido que en el primer sprint se realizarán las siguientes tareas: mostrar el mapa global; superponer el mapa de edificios (poder subir/bajar plantas, diferente detalle en diferente zoom); simular sensores (puerta, presencia, temperatura); capas de información (superponer capas -> presencia, temperatura, puertas); capas interactivas (puertas, temperatura).

También se ha decidido que la capa interactiva se implementará como una lista de switches, sliders... Es decir, como una nueva pantalla a la que se pasa pinchando en una estancia, sección o edificio.

La aplicación tendrá una pantalla con tres botones (Ada Byron, Torres Quevedo y Betancourt) como pantalla inicial. Una vez pasemos a la pantalla del mapa, centrado sobre uno de los tres edificios, se podrá navegar por el mapa libremente, sin tener que regresar a la pantalla inicial.

* Duración de la reunión: 1h.