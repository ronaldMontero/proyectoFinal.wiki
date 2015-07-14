# ENUNCIADO DEL PROYECTO CONTROL DE RUTAS BUSES

Crear una Solución con el nombre “SolucionProyecto2Grupo[#]”, basado en modelo N-Capas debe 

contener las siguientes capas (UserInterface, Bussiness, Datalayer, DynamicObjects):


***
## Usuarios

1. Formulario de Ingreso a la aplicación: este formulario permite el ingreso de usuarios permitidos 

y activos de la tabla “Login”.  10 ptos

2. Formulario de mantenimiento: crear y editar usuarios (Se pueden desactivar usuarios). 10 ptos 

***

## Control Buses

1. Formulario para Crear nuevas Rutas. Las rutas deben contener el itinerario, la fecha de salida y 

el estado inicial (Solo se pueden seleccionar los estados Pendiente o Desactivada).  5 ptos

2. Formulario para Editar Rutas: Cabe aclarar que solo se pueden desactivar las rutas que no han 

iniciado su trayectoria. 5 ptos

3. Formulario para Consulta de rutas pendientes. 5 ptos 

4. Formulario para Consulta de rutas finalizadas. 5 ptos

5. Formulario que muestre el proceso para la ejecución de cada ruta. En este formulario se debe 

visualizar el control de las rutas en ejecución, aquí se debe mostrar el mapa de la ruta que lleva 

un bus (Queda a iniciativa del grupo la visualización del mapa de la trayectoria de las rutas en 

ejecución), se validarán los siguientes pasos para ejecutar una ruta:  

a. Correcto manejo de los procesos. 10 ptos

b. Cada proceso toma la ruta del archivo indicada en la tabla Itinerario que le corresponde 

según su itinerario y del archivo se debe obtener toda la información relacionada con los 

destinos: salida, intermedios y llegada. Adjunto archivo ejemplo. 15 ptos

itinerario_SJO_LMO.txt

c. El mapa debe mostrar todos los destinos: salida, intermedios y llegada, así como el 

tiempo que ha recorrido entre uno y otro destino en tiempo real según la información 

suministrada por el archivo. Cada proceso se ejecuta en segundos para su respectiva 

revisión. 10 ptos

d. Se debe controlar el bloqueo de rutas que se crucen en un mismo destino, por ejemplo si 

existen 2 rutas que cruzan por el mismo destino como GUA a la misma hora 12:01:30, se 

debe controlar cuál será el proceso que pasa primero y cuál sería el siguiente. Este 

bloqueo debe ser controlado desde la aplicación entre clases, no desde la base de datos 

5 ptos

e. Durante la ejecución de las rutas por cada punto de destino que se pasa sea: salida, 

intermedio y llegada en la ruta, se debe anotar en una tabla Bitacora que ud debe crear 

en la base de datos, donde debe aparecer la fecha, itinerario, hora y destino. Además 

debe actualizar la fecha y hora de llegada y el estado de la ruta en la tabla Ruta si la ruta 

fue Finalizada. 10 ptos

***


Ejemplo de la tabla bitácora: 

Fecha Itinerario Hora Destino 

01-07-2015 SJO-LMO 12:00:00 SJO 

01-07-2015 SJO-LMO 12:01:30 GUA 

01-07-2015 SJO-LMO 12:02:30 LMO 

 Creación de la tabla Bitacora. 5 ptos

8. Instalador del proyecto: Esta aplicación debe contener un archivo para la instalación en 

cualquier computadora (creación archivo MSI). 5 ptos