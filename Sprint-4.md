# Estrategia de Pruebas

Para esta entrega, dividimos a los integrantes para que cada uno tuviese un rol diferente. Una persona fue encargada de crear los mutantes para la app de Habitica, otro se encargo de implementar mejoras en la interfaz, otro creo los workers independientes y también se realizaron pruebas de mutación con MyExpenses y mejoras en las pruebas VRT.

* 3 horas/persona para la implementación y funcionamiento de las colas en el back-end
* 3 horas/persona para la creación mutantes.
* 3 horas/persona implementación de pruebas VRT para las aplicaciones móviles.
* 3 horas/persona para la implementación de workers.

## Herramientas utilizadas:
* ResembleJS
* Cypress
* Mockaroo
* Podam
* Faker.js
* React
* Express
* MutApk


## Frontend

El diseño en front de la herramienta fue desarrollado con React y corre en el puerto 8000. Este consta de 3 tarjetas que permiten dar clic a cada una de las pruebas ya implementadas en back para cada una de las aplicaciones. Por otro lado, cuando se realizan las pruebas web se podrá observar posteriormente los resultados de manera gráfica e interpretados para el usuario, mostrando si estos fueron satisfactorios. Además se agrego la cola de peticiones las cuales muestran el progreso de las pruebas, el estado de la cola y las pruebas ya completadas. Se agregaron las funcionalidades de VRT móvil a la interfaz y los resultados son cargados en esta mostrando las imágenes, sus comparaciones y resultados.

## Implementaciones
* Cola de pruebas y estados de ejecución
* VRT Habitica móvil
* VRT MyExpenses
* Workers

# Diseño Herramienta

### Diagrama de despliegue
* El mayor cambio en este diagrama se ve en los workers pues se agregan las pruebas VRT. <br>
![Diagrama de despliegue](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/DespliegueSprint3MS7.png)
### Diagrama de componentes
* El mayor cambio en este diagrama se ve en los workers pues se agregan las pruebas VRT. <br>
![Diagrama de componentes](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/ComponentesSprint3MS7.png)

## Backend
El back de la herramienta está desarrollada con express y corre en el puerto 3000. En el back se puede encontrar en el archivo index.js dentro de la carpeta Routes, cada una de las rutas que ejecutan cada una de las pruebas para cada una de las aplicaciones. En particular, el random testing se ejecuta por medio de un comando que se ejecuta sobre la terminal para poder abrir el emulador del celular y realizar los random testing para cada una de las aplicaciones (es importante resaltar que se debe perfeccionar el comando para poder hacer una espera pues no siempre se ejecutan los test por el tiempo de carga del emulador). 


# Defectos Encontrados

## Habitica Web BDT

En la interfaz de Habitica al hacer random testing, con clicks, se generan las siguientes notificaciones que no se eliminan a menos que se haga click sobre ellas, pero no tienen alguna señal de que puedan ser cerradas y se acumulan ocupando gran parte de la pantalla.

![Interface](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/def1.png)

## Habitica Web BDT
Cuando hicimos la prueba para registrarse en la página, dejando todos los campos vacíos, obtuvimos un error en la respuesta que esperaba la prueba. Esto era que el mensaje de error esperado no se estaba mostrando en la página. Por esta razón, decidimos profundizar en este problema y nos dimos cuenta de que cuando el correo está vacío, no se muestran las mismas alertas que utiliza cuando el username o la clave están vacíos (una notificación roja al lado derecho superior de la pantalla), sino las alertas por defecto del browser. En este caso, el defecto fue una falta de consistencia en la forma como se despliegan las notificaciones al usuario.

**Este es el comportamiento que esperábamos:**<br>
![Expected Behavior](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint%202/Expected.png)

**Este es el comportamiento real:**<br>
![Real Behavior](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint%202/Real.png)


Así mismo, nos dimos cuenta que en la página de inicio (donde existe otro formulario para registrarse), sí se muestra de la forma esperada.<br>
![Behavior on Home Page](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint%202/HomePage.png)

**Así fue como dio el test de registro con todos los campos vacíos:**<br>
![Tests](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint%202/Tests.png)