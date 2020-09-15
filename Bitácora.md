Bitácora del proyecto de más reciente a más antigua.
## Sprint 1 (en proceso)
### Microsprint 1
* **Agosto 18 - 2020** <br>
Juan Gómez crea el repositorio e invita a sus compañeros a formar parte del mismo. También por medio de una encuesta que se hizo internamente se deciden las aplicaciones que se utilizarán a lo largo del semestre y se registra lo realizado en la semana 1 del proyecto.
* **Agosto 20 - 2020** <br>
Los integrantes de los grupos se apropiaron de una de las aplicaciones elegidas en específico para que pudiesen familiarizarse con ella y se acordó que cada uno de ellos usaría la aplicación lo más a menudo posible.
En este caso Dany y Andrés encargados de profundizar en especial en Habitaca, crearon cuentas en la plataforma movil y desktop, y empezaron a hacer uso de ella. Crearon hábitos y daily tasks, los cuales se cumplieron y empezaron a personalizar sus personajes.
Sergio también descargo su aplicación MyExpenses y empezó a hacer uso de ella como log de todo lo que gasta y para llevar sus finanzas personales.

* **Agosto 24 - 2020** <br>
Dany Benavides creo el modelo de dominio y el diagrama de la gui, en este caso fue necesario tomar capturas de pantalla de cada una de las posibles pantallas de la aplicación. En este caso fueron cerca de 30 de ellas, para la construcción del diagrama se siguió lógicamente como un usuario usaría la aplicación desde un principio y se incluyen este work-flow. Se considero pertinente hacer capturas de pantalla de los pop-up y pantallas que en si no representan un link pero hacen parte de la gui y le dan información importante al usuario.
Para el modelo de dominio fue necesario realizar 3 iteraciones ya que son bastantes los elementos que la aplicación relaciona y tiene una gran cantidad de relaciones entre ellos.

* **Agosto 27 - 2020** <br>
Dany y Andrés realizaron el modelo de casos de uso una vez ya habían usado el juego por un tiempo, en este caso se añadieron casos de uso no obvios como la participación en desafíos grupales o la creación de party's con amigos.

* **Agosto 29 - 2020** <br>
Dany creo el modelo de contexto el cuál no presento mayor complejidad ya que es una aplicación que no tiene la necesidad de interactuar con sistemas externos a excepción de unos pocos como lo es el sistema de pagos con Amazon.

* Se realizó la primera versión de la arquitectura de la aplicación con el objetivo de realizar una aplicación que fuera sencilla y practica para la posterior implementación de la misma. Por otro lado, se encontraron dificultades a la hora de idear que funcionalidades debería requerir una aplicación de este estilo debido al desconocimiento del alcance que esta deba tener. Además, al no tener un objetivo claro de cuantos usuarios debería soportar se hizo una solución que es poco o nada flexible.

## Sprint 2
### Microsprint 1
* **Septiembre 14 - 2020** <br>
Se creó la primera suite de pruebas para la aplicación web Habitica. Para esto, se creó un API al cual se llama una ruta URL en específico, esto inicia la ejecución de las tareas y, finalmente, retorna un JSON con el resultado. Por el momento, las pruebas se corren con Postman y no tienen ninguna interfaz gráfica, por lo que el resultado retornado son los datos crudos. En siguientes entregas, procesaremos estos datos para mostrarlos de una forma más amigable.

