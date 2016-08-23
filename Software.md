En la presente sección se entrega la información correspondiente al software desarrollado y utilizado en el control del gripper universal, y su uso implementado en el robot kuka kr6.

Una característica importante del software desarrollado es que el sistema que controla la funcionalidad del gripper es independiente a la interfaz que utilizamos para manejar el robot  kuka. Tanto el control del gripper y del robot Kuka están desarrollados en Ros y el lenguaje en el que está programado es python. 

 El software lo separamos en las siguientes 3 secciones.

##1.Sistema de Funcionamiento del Gripper:

###Funcionalidad: 

Para establecer comunicación entre el arduino que actua prendiendo o apagando el gripper y el Pc Master con que deseamos manipular el Gripper se hace uso de Ros. Se establecen ambos como Nodos que se envian mensajes entre ellos, como indicamos en el siguiente diagrama.

![Gráfico de conexión entre nodos y tópicos de ROS involucrados](http://i63.tinypic.com/hweeqw.jpg)

Desde el PC Master se crea un nodo de Control del Gripper el cual se encarga de publicar en el topic **gripper_cmd** el estado del gripper, el nodo Arduino se suscribe a este topic, y enciende o apaga el relé que controla el gripper, mientras el relé esté encendido el gripper estará agarrando un objeto. El nodo Arduino publica en el topic **gripper_state** un mensaje customizado del tipo [state_msg](https://github.com/mecatronica-fcfm/kuka_universal_gripper/blob/master/msg/state_msg.msg) el cual contiene información del tiempo de ejecución del programa y el estado en el que se encuentra el relé. 

###Nodo Arduino:
Para poder utilizar el Arduino Uno como un nodo de ros se hace uso de [rosserial_arduino] (http://wiki.ros.org/rosserial_arduino).
El arduino funciona como nodo publisher y suscriber. Su principal función es suscribirse al topic gripper_cmd desde donde recibe un Bool que indica la acción que debe ejecutar, al llegar un mensaje True, el arduino encenderá el relé conectado al pin A0, y al llegar un mensaje False lo apagará. Una función secundaría es la de publicar en el topic gripper_state, el estado en el que se encuentra el relé y el tiempo desde que se ejecuta el programa, esto sirve para detectar problemas entre la comunicación del nodo de control y el nodo Arduino. 

Codigo:  [GripperArduino.ino](https://github.com/mecatronica-fcfm/kuka_universal_gripper/blob/master/Arduino/GripperArduino.ino)

### Nodo Controlador (Gripper Interface):

El nodo controlador es el nodo encargado de publicar el mensaje que será leído por el arduino, indicando el estado del gripper (cerrado o abierto). 

Para la creación de este nodo construimos la clase Gripper en Python (usando rospy), la cual crea un objeto publisher y suscriber, el cual se encarga de publicar constantemente con un rate de 10 Hz el mensaje al topic gripper_cmd. Y a la vez se suscribe a gripper_state para recibir e informar el estado del gripper y el tiempo de ejecución del programa.

* ## **Clase Gripper:**   



 
**Funciones de la clase Gripper**
  * **Gripper.start():** Inicializa la publicación constante del mensaje en el topic gripper_cmd
  * **Griper.update_state():** La función que se encarga de publicar constantemente el mensaje en el topic gripper_cmd
  * **Gripper.set(Bool):** Función que cambia el mensaje a publicar.
  * **Gripper.open():** Cambia el mensaje a publicar a False (suelta objeto).
  * **Gripper.close():** Cambia el mensaje a publicar a True (agarre de objeto).
  * **Gripper.shutdown():** Detiene la publicación del mensaje.
  * **Gripper.Callback():** Función para recibir el mensaje state_msg desde el arduino, y lo publica con logdebug( state_msg).

Codigo: [gripper_interface.py] (https://github.com/mecatronica-fcfm/kuka_universal_gripper/blob/master/src/kuka_universal_gripper/gripper_interface.py)

##2.Control de los movimientos del Kuka KR6:

El control del robot kuka se realiza a través de la interfaz desarrollada en ros que podemos encontrar en el siguiente repositorio [KUKA KR6 with KRC2 controller] (https://github.com/rorromr/kuka_kr6).

De este repositorio nos fue de especial utilidad la interfaz desarrollada en python, la clase KukaCommander que se encuentra en el paquete kuka_driver, la cual nos permite controlar el movimiento del robot kuka y su velocidad de movimiento a través de funciones en python.



##3.Programas Usuario: 

### Lector de Rutinas:

Programa python que nos permite ejecutar una rutina predefinida escrita en un archivo de texto. Este programa funciona utilizando las clases Gripper y KukaCommander, para mover el kuka y manipular el gripper.

Funciona interpretando cada linea de texto de la rutina como un comando hacia el Kuka-Gripper.

El codigo del lector lo que encontramos en la carpeta scripts de nuestro paquete en Ros, además se incluye un lector de prueba que nos sirve para probar nuestras rutinas sin la utilización del robot manipulador:

Código lector : [lector.py](https://github.com/mecatronica-fcfm/kuka_universal_gripper/blob/master/scripts/lector.py)

Código lector de prueba: [lector_prueba.py](https://github.com/mecatronica-fcfm/kuka_universal_gripper/blob/master/scripts/lector_prueba.py)


### Kuka Shadow Gripper:

El Kuka Shadow es un programa en el repositorio kuka_kr6 que nos permite mover el robot kuka con cinemática inversa, moviendo un robot "sombra" a la posición que deseamos mover el kuka. Funciona a través de la herramienta rviz de visualización 3D de Ros. 

A este programa se le incorporaron las funcionalidades del gripper, permitiendo que ademas de mover el robot, se pudiese cerrar y abrir el gripper, dando como resultado el programa Kuka Shadow Gripper. 

Codigo: [interactive_gripper.py](https://github.com/mecatronica-fcfm/kuka_universal_gripper/blob/master/scripts/interactive_gripper.py)

![](http://i68.tinypic.com/2d6we15.png)



