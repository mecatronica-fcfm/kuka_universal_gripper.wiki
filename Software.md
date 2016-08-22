Software:

En la presente sección se entrega la información correspondiente al software desarrollado y utilizado en el control del gripper universal, y su uso implementado en el robot kuka kr6.

Una característica importante del software desarrollado es que el sistema que controla la funcionalidad del gripper es independiente a la interfaz que utilizamos para manejar el robot  kuka.

 El software lo separamos en las siguientes 3 secciones.


##1.Sistema de Control de Gripper:

El sistema de control ocupa el framework Ros,

 ![Gráfico de conexión entre nodos y tópicos de ROS involucrados](http://i63.tinypic.com/hweeqw.jpg)

 












###Arduino Gripper





###Gripper Interface





2. Control de los movimientos del Kuka KR6:

El control del robot kuka se realizó a través de la interfaz desarrollada en ros que podemos encontrar en el siguiente repositorio [KUKA KR6 with KRC2 controller] (https://github.com/rorromr/kuka_kr6)

De este repositorio nos fue de especial utilidad la clase KukaCommander que se encuentra en el paquete kuka_driver, la cual nos permite controlar el movimiento del robot kuka y su velocidad de movimiento. 



3. Programas Usuario: 

3.1 Lector de Rutinas:

3.2 Interactive Gripper:





