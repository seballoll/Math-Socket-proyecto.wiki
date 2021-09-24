# Math-Socket

Math socket es un proyecto de programación que se basa en un juego de mesa multijugador usando sockets de java donde los jugadores se mueven a través de un tablero con distintas casillas las cuales presentan diferentes situaciones para el jugador que afectan o potencian su avance en el camino a recorrer para llegar a la casilla final y obtener el gane, las casillas avanzar por turno se definen mediante el lanzamiento de un dado.

Cada casilla tiene un efecto distinto para la jugabilidad:
1. La casilla de reto:
   > al caer en esta casilla envía un reto matemático al otro jugador, si lo responde bien mantiene su lugar sino retrocede una casilla.

2. La casilla de tunel:
   > al caer en esta casilla transporta al jugador de 1 a 3 casillas hacia adelante.

3. La casilla de trampa:
   > al caer en esta casilla transporta al jugador de 1 a 3 casillas hacia atrás.

## Diagrama de clases

![diagrama de clases](https://i.ibb.co/fCzSBjw/diagrama-mathsocket-drawio.png)

## Descripción de las estructuras de datos desarrolladas 
 Ante las diferentes variantes en la jugabilidad y las diferentes situaciones que se pueden presentar se toma cuenta el uso de varias estructuras de datos para el manejo dentro del programa. A continuación, se menciona las estructuras utilizadas:
          
1. ***Vector.***
          
2.  ***Matriz.***
          
3. ***Listas Doblemente Enlazadas.***

  De esta forma se implementan las diferentes estructuras que permiten el desarrollo del proyecto.
A continuación se comenta en qué situación o parte del código se implementan las estructuras:

  * ***Vector:***
    Se implementa para adjuntar las imágenes utilizadas en el juego dentro del vector y posteriormente la implementación de dichas imágenes mediante 
    un recorrido en la interfaz grafica tomando en cuenta la asignación de casilla. 

  *  ***Matriz:***
  Se implementa una matriz para la generación de casillas mediante dos recorridos al nivel de interfaz gráfica, esta matriz posee intervalos de números para generar la cantidad de casillas requeridas y con esto se puede hacer recorridos en posiciones requeridas, de esta forma se logra acceder a dichas casillas para administrar las diferentes acciones al caer el jugador en una determinada casilla.

  *   ***Listas Doblemente enlazadas:***
  Mediante el uso de listas doblemente enlazadas se generan las situaciones para cada casilla las cuales están descritas como: inicio, túnel, reto, trampa y final. Estas asignaciones se identifican mediante el numero de casilla asignada alrededor del recorrido, además estas situaciones se generan de forma aleatoria para cada casilla dando así lugar de presentar situaciones diferentes para cada casilla en cada partida iniciada. 

   Finalmente, al hacer la implementación de las diferentes estructuras de datos descriptas se logra la funcionalidad del juego y se cree que la implementación de estas facilita el manejo de datos para el desarrollo de las diferentes funcionalidades requeridas entorno al ambiente de ejecución correcta del juego.


## Descripción detallada de los algoritmos desarrollados
  Cada objetivo de este proyecto presento un reto mental a cada uno de los integrantes. Para poder resolver estos retos, fue necesaria la creacion de diversos algoritmos:
  *   ***Casilla de reto***
  Este algoritmo consiste en mostrar la ventana de reto cuando un jugador cae en una casilla de reto. Esta ventana contiene una operacion, formada por dos numeros aleatorios entre 1 y 50, y un operador al azar, entre suma, resta, multiplicacion y division. Para la creacion de esta, se usaron varios elementos de Swing, ademas de 3 diferentes generadores de numeros aleatorios: los primeros dos definen los numeros que se usaran en la operacion y el tercero define cual operacion se usara. Luego se espera una respuesta por parte del jugador. Al recibir la respuesta, se envia al otro jugador un valor booleano segun corresponda, con el cual se define si el jugador se mantendra en su posicion o se movera hacia atras.

  *   ***Casillas de tunel y trampa***
  Estos algoritmos consisten en mover al jugador un cantidad aleatoria de espacios entre 1 y 3, dependiendo de cual sea: tunel mueve hacia adelante y trampa hacia atras. Para esto, solamente se mueve el jugador en la direccion que se necesite la cantidad aleatoria.
  *   ***Ventana de inicio***
  Consiste en una ventana creada con varios elementos de swing, en los cuales podran ingresar su nombre, y elegir si seran el servidor o cliente del juego. En el caso de elegir servidor, se esperara a que otro jugador elija ser cliente. Una vez hay un servidor y un cliente, se mueve a la pantalla de juego.
  *   ***Ventana de juego***
  Este algoritmo consiste en crear una lista doblemente enlazada, la cual consiste en un elemento inicial, 14 elementos aleatorios entre tunel, trampa y reto; y un elemento final. A partir de esta lista, es creada una cuadricula con botones, asociados a una matriz. Una vez creada, se posicionan ambos jugadores en la posicion inicial. Al hacer esto, los jugadores son asignados la posicion 0 en la lista doblemente enlazada. La comunicacion entre los jugadores se efectua por medio de sockets, donde el primer jugador es el servidor y el segundo el cliente.
  *   ***Lista doblemente enlazada***
  Consiste en la creacion y asosiacion de nodos, el primer nodo creado se llamara la cabeza de la lista y el ultimo se llamara la cola. Cada nodo entre estos tiene un elemento siguiente y uno previo. Cada nodo tiene, ademas, un valor asociado aleatorio segun le corresponda entre trampa, tunel y reto.
  *   ***Jugadores***
  La creacion de los jugadores consiste en cargar imagenes en ambos el cliente y el servidor asignarlos a la casilla inicial, y se les asigna el valor 0 en la lista. Vale recalcar que ambos jugadores tienen un valor "posicion", y que en el caso de ambos este tiene un valor de 0 inicialmente. Para el movimiento de los jugadores, se cambia el valor "posicion" y con esto se mueven dentro del tablero.
  *   ***Dado***
  Este algoritmo determina la cantidad de casillas que se moveran los jugadores dentro del juego. Consiste en un generador de numeros aleatorios entre el 1 y el 4.
## Problemas encontrados

* El layout de java swing es bastante complicado de usar sin agregar "layout manager" por lo que se decidió usar un layout para cada pantalla del proyecto, borderlayout y gridlayout para evitar complejidades, esto a cambio de estética para el juego.