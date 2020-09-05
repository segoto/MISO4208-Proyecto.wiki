# Habítica
[Diagrama casos de uso](https://drive.google.com/file/d/1AheMBK8S8jmet9HMyN8G7aagNvN8xBpn/view?usp=sharing)
![Diagrama casos de uso](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Casos%20de%20Uso%20Habitica.png)

[Modelo de dominio](https://drive.google.com/file/d/1IKgGRTDyR3as2qEbD2iA3SY_vw7N4qFz/view?usp=sharing)
![](https://raw.githubusercontent.com/segoto/MISO4208-Proyecto/master/images/dominio.png)


## Web
Diagrama de contexto
![](https://raw.githubusercontent.com/segoto/MISO4208-Proyecto/master/images/contexto.png)
Diagrama de Gui
![](https://raw.githubusercontent.com/segoto/MISO4208-Proyecto/master/images/gui.png)

## Móvil
[Diagrama de contexto](https://drive.google.com/file/d/1atEblELdX9BK-PWjMUV5E6Rn69SrG4lm/view?usp=sharing)
![Diagrama de contexto](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Diagrama%20de%20Contexto%20Habitica.png)

[Diagrama de GUI](https://drive.google.com/file/d/1OiAJjySkfWwk0GYIcH4sEidKY6WXWjAl/view?usp=sharing)

## Arquitectura

Funcionalidades
1.	Ejecutar pruebas Headless 
2.	Ejecutar pruebas E2E 
3.	Cargar Script de pruebas
4.	Visualizar resultados de las pruebas.
5.	Descargar los resultados de las pruebas.
6.	Visualizar comparación de tiempos de ejecución entre pruebas Headless y E2E


### Diagrama de Dominio
![Despliegue](https://raw.githubusercontent.com/segoto/MISO4208-Proyecto/master/images/Sprint1_dominio.png)

### Diagrama de Componentes y Despliegue
![Componentes](https://raw.githubusercontent.com/segoto/MISO4208-Proyecto/master/images/Sprint1_componentes.png)


### GUI
Es la presentación gráfica de la aplicación con la cual el usuario puede interactuar y probar las funcionalidades escritas anteriormente.

### Controller
Hace referencia a un controlador que se encargara de recibir y gestionar todas las peticiones de la interfaz gráfica con el fin de poder atender cada una de las peticiones y a su vez evitar sobrecargar de trabajo a los siguientes componentes.

### Core 
Este componente es el encargado de reunir y exponer las funcionalidades de los dos principales componentes de la aplicación.

### Reportero
Encargado de administrar los resultados de las pruebas. 

### BD
Base de datos donde se almacenan los resultados de las pruebas.

### Worker
Se encuentran los entornos de ejecución para cada técnica de prueba. Si se desea hacer una prueba E2E se usará el entorno dentro del worker de E2E. Por el otro lado, si se desea hacer una prueba Headless se usará el entorno dentro del worker Headless.

# My Expenses
[Diagrama de dominio](https://app.lucidchart.com/invitations/accept/a64f311b-bbfd-485e-8625-a33b7ccea418) <br>
![Diagrama de dominio](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/diagramaDominio%20-%20DiagramaDominio.png) <br>
[Diagrama de contexto](https://app.lucidchart.com/invitations/accept/a64f311b-bbfd-485e-8625-a33b7ccea418)<br>
![Diagrama de contexto](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/Sprint%201%20-%20contexto.png)<br>
Diagrama de GUI
![Diagrama de GUI](https://github.com/segoto/MISO4208-Proyecto/blob/master/images/GUI.jpeg)
## Funcionalidades
* Crear una cuenta donde se maneja información financiera.
* Añadir ingresos y egresos sobre una cuenta creada.
* Crear categorías de gastos
* Crear entidades de pago y quienes pagan
* Eliminar categorías de gastos
* Eliminar entidades de pago y quienes pagan
* Eliminar cuentas
* Exportar CSV
* Importar CSV