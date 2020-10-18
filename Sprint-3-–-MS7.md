# Estrategia de Pruebas
Para esta entrega, dividimos a los integrantes para que cada uno tuviese un rol diferente. Una persona estuvo encargada de realizar las pruebas BDT, 2 se encargaron de crear el front-end de la aplicación para que sea más amigable con el usuario, y otro se encargó de implementar las colas en el back-end.

* 2 horas/persona para la implementación y funcionamiento de las colas en el back-end
* 3 horas/persona para la creación del front-end y conectarlo con el back-end
* 4 horas/persona para el diseño de las pruebas BDT y RT

## Pruebas Implementadas
* Registro a Habitica Web (BDT)
  * Pruebas positivas: campos completos y correctos
  * Pruebas negativas: campos incompletos y datos erróneos
* Ingreso a Habitica Web (BDT)
  * Pruebas positivas: campos completos y correctos
  * Pruebas negativas: campos incompletos y datos erróneos
* RT en Habitica Web y móvil, y MyExpenses

# Diseño Herramienta

**Diagrama de Componentes**
![componentes](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint2_componentes.png)

**Diagrama de Despliegue**
![componentes](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint2_despliegue.png)
## Frontend
El diseño en front de la herramienta fue desarrollado con React y corre en el puerto 8000. Este consta de 3 tarjetas que permiten dar clic a cada una de las pruebas ya implementadas en back para cada una de las aplicaciones. Por otro lado, cuando se realizan las pruebas web se podrá observar posteriormente el json obtenido de la ejecución de cada una de las pruebas realizadas (este tipo de renderización se mantendrá de forma temporal pues se debe tomar la decisión acerca de cual es la información más relevante que se le enseñará al usuario por cada tipo de prueba). La aplicación realiza las peticiones a backend donde se encuentra el desarrollo de cada una de las pruebas y recibe el json que se muestra como resultado de cada uno de los test.
## Backend
El back de la herramienta está desarrollada con express y corre en el puerto 3000. En el back se puede encontrar en el archivo index.js dentro de la carpeta Routes, cada una de las rutas que ejecutan cada una de las pruebas para cada una de las aplicaciones. En particular, el random testing se ejecuta por medio de un comando que se ejecuta sobre la terminal para poder abrir el emulador del celular y realizar los random testing para cada una de las aplicaciones (es importante resaltar que se debe perfeccionar el comando para poder hacer una espera pues no siempre se ejecutan los test por el tiempo de carga del emulador). 

# Funcionalidades Herramienta

1. Ejecutar pruebas Random Habitica Móvil
2. Ejecutar pruebas E2E y Random Habitica Web 
3. Configurar la cantidad de repeticiones de las pruebas.
4. Visualizar resultados.

# Demos
## Demo de funcionamiento de Random Testing en MyExpenses
El comportamiento ejecutado por el random testing efectuado en MyExpenses con la semilla 1601485471020, lo podrá encontrar en el video que se encuentra al darle clic al siguiente [enlace](https://youtu.be/CdMR5mvIGL0). Por otro lado, es importante resaltar que se buscará mejorar este acercamiento limitando las pruebas únicamente al uso de la aplicación a la hora de ejecutar el comando (aspecto no tenido en cuenta para este sprint).

# Defectos Encontrados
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
