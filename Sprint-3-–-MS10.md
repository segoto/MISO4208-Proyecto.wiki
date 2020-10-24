# Estrategia de Pruebas
La meta de este Sprint es implementar pruebas tipos VRT(Visual Regression Testing) y técnicas de generación automática de escenarios. Lo anterior tiene como objetivo el detectar defectos visuales y abarcar un mayor conjunto de estados posibles de las aplicaciones con el fin de encontrar errores y/o bugs. Para lograr este objetivo se tiene lo siguiente:
* 6 horas semanales/persona para la implementación de las pruebas VRT
* 4 horas semanales/persona para la generación automática de escenarios
* 3 horas semanales/persona para añadir las nuevas funcionales tanto para el Frontend como para el Backend

Herramientas utilizadas:
* ResembleJS
* Cypress
* Mockaroo
* Podam
* Faker.js
* React
* Express

## Funcionalidades 
1. Ejecutar pruebas Random Habitica Móvil y MyExpenses
2. Ejecutar pruebas E2E, Random, VRT Habitica Web.
3. Configurar la cantidad de repeticiones de las pruebas.
4. Visualizar resultados.

## Frontend

El diseño en front de la herramienta fue desarrollado con React y corre en el puerto 8000. Este consta de 3 tarjetas que permiten dar clic a cada una de las pruebas ya implementadas en back para cada una de las aplicaciones. Por otro lado, cuando se realizan las pruebas web se podrá observar posteriormente el json obtenido de la ejecución de cada una de las pruebas realizadas (este tipo de renderización se mantendrá de forma temporal pues se debe tomar la decisión acerca de cual es la información más relevante que se le enseñará al usuario por cada tipo de prueba). La aplicación realiza las peticiones a backend donde se encuentra el desarrollo de cada una de las pruebas y recibe el json que se muestra como resultado de cada uno de los test.
### Avance
Se comienza con el desarrollo de la interfaz de VRT que es la nueva funcionalidad en la plataforma.

## Backend
El back de la herramienta está desarrollada con express y corre en el puerto 3000. En el back se puede encontrar en el archivo index.js dentro de la carpeta Routes, cada una de las rutas que ejecutan cada una de las pruebas para cada una de las aplicaciones. En particular, el random testing se ejecuta por medio de un comando que se ejecuta sobre la terminal para poder abrir el emulador del celular y realizar los random testing para cada una de las aplicaciones (es importante resaltar que se debe perfeccionar el comando para poder hacer una espera pues no siempre se ejecutan los test por el tiempo de carga del emulador).
### Avances
Se realiza el desarrollo de las pruebas VRT. Esta actualización se puede encontrar en la directorio cypress/integration, junto con el uso de la librería ResembleJS en en el archivo routes/vrt.js.

## Arquitectura de la aplicación

### Diagrama de despliegue
* El mayor cambio en este diagrama se ve en los workers pues se agregan las pruebas VRT. <br>
![Diagrama de despliegue](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/DespliegueSprint3MS7.png)
### Diagrama de componentes
* El mayor cambio en este diagrama se ve en los workers pues se agregan las pruebas VRT. <br>
![Diagrama de componentes](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/ComponentesSprint3MS7.png)
## Actividades a realizar la próxima semana:
* Finalizar la implementación de la generación de datos inicializada en el taller 7.
* Finalizar y mejorar la interfaz de la aplicación (GUI)
* Definir la información relevante para quien realiza las pruebas y de esta forma diseñar una interfaz que muestre la información para que sea fácil de entender.
* Mejorar el random testing de las aplicaciones móviles evitando que el monkey pueda ejecutar acciones como salirse de la aplicación, entre otros aspectos no tan relevantes.

## FakerJS para login en BDT
En este sprint, hicimos uso de la herramienta FakerJS para la generación de datos aleatorios en el login. Para esto, creamos 10 entradas. Seguimos discutiendo si deberíamos incluir datos generados en el registro, dado que no sabemos si sería apropiado crear múltiples registros (ya que el servidor no tiene un ambiente para QA, entonces todos los que se crean exitosamente, se guardan).
En el archivo [login.feature](https://github.com/segoto/MISO4208-Proyecto/blob/master/backend/features/login/login.feature) pueden ver los casos que se generaron aleatoriamente (que producen error).

## Aspectos a mejorar:
* El grupo debe tener una comunicación más efectiva para así poder asignar las tareas de forma más efectiva.
* El grupo debe comenzar a realizar las actividades con mayor anticipación para que de esta forma el tiempo no sea justo y de esta forma tanto los resultados como el análisis de los mismos puedan tener una mayor calidad.

 
