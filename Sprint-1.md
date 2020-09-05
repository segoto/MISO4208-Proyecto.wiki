# Sprint 1
## Descripción de las aplicaciones:
### Descripción de la aplicación MyExpenses:
MyExpenses es una aplicación móvil que permite tener un registro acerca de los ingresos y egresos del usuario. Adicionalmente permite exportar la información en diferentes formatos como QIF o CSV.
#### Estrategia de pruebas:
* Se considera que para probar la aplicación se tendrá un costo de 35 horas/persona teniendo en cuenta la exploración inicial teniendo en cuenta todas las posibles interfaces encontradas en el diagrama GUI desarrollado a partir de Droidbot. Estas pruebas serán E2E. 
* El dispositivo con el que se probará esta aplicación será Motorola Moto One 4GB de RAM y un procesador Snapdragon 625 2GHz, junto con un computador Asus Pro B9440UA con procesador Intel Core i7 y 16GB de RAM.
* Las primeras pruebas serán funcionales al ser exploratorias y E2E.
#### Funcionalidades a probar:
* Crear una cuenta donde se maneja información financiera.
* Añadir ingresos y egresos sobre una cuenta creada.
* Crear categorías de gastos
* Crear entidades de pago y quienes pagan
* Eliminar categorías de gastos
* Eliminar entidades de pago y quienes pagan
* Eliminar cuentas
* Exportar CSV
#### Muestra de la aplicación y funcionalidades (exploraciones):
Pantalla recien instalada la aplicación:<br>
![Inicial](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/InicialMyExpenses.jpeg)<br>
Pantalla creación de cuenta:<br>
![creacion cuenta](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/CreacionCuenta.jpeg)<br>
Pantalla eliminar cuenta:<br>
![Eliminar cuenta](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/EliminarCuenta.jpeg)<br>
Pantalla de creación de categoria:<br>
![Creación Categoria](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/MenuCategorias.jpeg)<br>
Pantalla de eliminar categoría: <br>
![Eliminar Categoria](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/EliminarCategoria.jpeg)<br>
Pantalla de eliminada categoría: <br>
![Eliminada Categoria](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/CategoriaEliminada.jpeg)<br>
Pantalla creación entidad:<br>
![Creación entidad](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/CreacionDeInstituciones.jpeg)<br>
Pantalla eliminar entidad:
![Eliminar Institucion](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/EliminarInstitucion.jpeg)<br>
Pantalla crear transacción:
![Creación Transacción](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/CrearTransaccion.jpeg)<br>
Pantalla exportar CSV:
![Exportar transacción](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/ExportarTransaccion.jpeg)<br>

# Habitaca (Web)
## Descripción de la aplicación Habitaca
Habitaca es una aplicación que te motiva a alcanzar tus metas a través de un juego RPG, su objetivo es hacer la vida como un juego y ayuda a sus usuarios a desarrollar hábitos a través de recompensas y penalidades dentro del juego. Además tiene una fuerte comunidad que ayuda a otros usuarios a inspirarse para llegar a sus metas y convertirse encerronas saludables, trabajadoras y felices.

**Página web:** https://habitica.com/static/home

**Repositorio Github:** https://github.com/HabitRPG/habitica

## Estrategia de pruebas:
### Presupuesto de pruebas
* **Recurso Humano:** 1 tester.
* **Tiempo:** Los tiempos invertidos y el detalle de cada actividad fueron los siguientes:

 - Ambiente de desarrollo, clonación del repositorio y funcionamiento local: 2 horas
 - Selección de características a probar: 2 horas
 - Pruebas E2E funcionalidades de creación de tasks y cuentas: 4 horas
 - Pruebas E2E de interacción con otros jugadores y varias cuentas a la vez: 10 horas
 - Pruebas de funcionalidad de chat: 5 horas
 - Pruebas unitarias y de código: 12 horas

### Infraestructura disponible
Para las pruebas se cuenta con el dispositivo de las siguientes características:
* Computer: MacBook Pro (13-inch, 2019, Two Thunderbolt 3 ports)
* Operating System: macOS Mojave version 10.14.5
* Language: English
* System Manufacturer: Apple
* Processor: 1.4 GHz Intel Core i5
* Memory: 8 GB 2133 MHz LPDDR3
* Graphics: Intel Iris Plus Graphics 645 1536 MB

### Posibles herramientas a usar
* Cypress
* Puppeteer
### Funcionalidades a probar
1. Creación de cuenta nueva y login<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/1Habitaca.png)
2. Creación de cada una de las posibles tasks<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/2Habitaca.png)<br>
3. Interacción con popups<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/3Habitaca.png)<br>
4. Completar actividades<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/4Habitaca.png)<br>
5. Equipar herramientas<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/5Habitaca.png)<br>

6. Comprar items en la tienda<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/6Habitaca.png)<br>

7. Chatear con la comunidad<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/7Habitaca.png)<br>

8. Creación de party, invitación de otro usuario y que este la acepte<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/8Habitaca.png)<br>

9. Unirse a un guild<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/9Habitaca.png)<br>

10. Unirse a un challenge y completar actividades<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/10Habitaca.png)<br>

11. Personalización de avatar<br>
![](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/11Habitaca.png)<br>

# Habitica (Móvil)
## Estrategia de pruebas:
### Presupuesto de pruebas
* **Recurso Humano:** 1 tester.
* **Tiempo:** Los tiempos invertidos y el detalle de cada actividad fueron los siguientes:

 - Ambiente de desarrollo, clonación del repositorio y funcionamiento local: 2 horas
 - Selección de características a probar: 2 horas
 - Pruebas E2E funcionalidades de creación de tasks y cuentas: 4 horas
 - Pruebas E2E de interacción con otros jugadores y varias cuentas a la vez: 10 horas
 - Pruebas de funcionalidad de chat: 3 horas
 - Pruebas unitarias y de código: 12 horas

### Infraestructura disponible
Para las pruebas se cuenta con el dispositivo de las siguientes características:
* Celular: iPhone 7 32GB
* Operating System: iOS 14.0 Beta 7
* System Manufacturer: Apple

## Funcionalidades por probar:
**Registrarse en la aplicación**
![Registro](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Habitica%20Movil/register.PNG)


**Logearse en la aplicación**
![Login](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Habitica%20Movil/login.PNG)


**Agregar un nuevo reward**
![Agregar reward](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Habitica%20Movil/addReward.PNG)


**Agregar un nuevo habit/task/To do**
![Agregar habit/task/todo](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Habitica%20Movil/addHabit.PNG)



**Filtrar habits/tasks/To dos**
![Filtrar](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Habitica%20Movil/filter.PNG)


**Editar avatar**
![Editar avatar](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Habitica%20Movil/avatar.PNG)

## Arquitectura

Funcionalidades
1. Ejecutar pruebas Headless 
2. Ejecutar pruebas E2E 
3. Cargar Script de pruebas
4. Configurar la cantidad de repeticiones de las pruebas.
5. Visualizar resultados de las pruebas.
6. Descargar los resultados de las pruebas.
7. Visualizar comparación de tiempos de ejecución entre pruebas.

**Diagrama de Clases**
![clases](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint1_dominio.png)

**Diagrama de Componentes y Despliegue**
![componentes](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint1_componentes.png)