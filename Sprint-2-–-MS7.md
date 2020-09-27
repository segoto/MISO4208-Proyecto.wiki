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

# Funcionalidades Herramienta

1. Ejecutar pruebas Random Habitica Móvil
2. Ejecutar pruebas E2E y Random Habitica Web 
3. Configurar la cantidad de repeticiones de las pruebas.
4. Visualizar resultados.

# Demos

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
