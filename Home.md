# Math-Socket

Math socket es un proyecto de programación que se basa en un juego de mesa multijugador usando sockets de java donde los jugadores se mueven a través de un tablero con distintas casillas las cuales presentan diferentes situaciones para el jugador que afectan o potencian su avance en el camino a recorrer para llegar a la casilla final y obtener el gane, las casilla a avanzar por turno se definen mediante el lanzamiento de un dado.

Cada casilla tiene un efecto distinto para la jugabilidad:
1. La casilla de reto:
   > al caer en esta casilla envía un reto matemático al otro jugador, si lo responde bien mantiene su lugar sino retrocede una casilla.

2. La casilla de tunel:
   > al caer en esta casilla transporta al jugador de 1 a 3 casillas hacia adelante.

3. La casilla de trampa:
   > al caer en esta casilla transporta al jugador de 1 a 3 casillas hacia atrás.

## Diagrama de clases

## Descripción de las estructuras de datos desarrolladas 
 Ante las diferentes variantes en la jugabilidad y las diferentes situaciones que se pueden gestar se toma cuenta el uso de diferentes de estructuras de datos para el manejo de datos que dentro del programa conciernen para dar la jugabilidad esperada. A continuación, se menciona las estructuras utilizadas:
          
1. ***Vector.***
          
2.  ***Matriz.***
          
3. ***Listas Enlazadas.***

  De esta forma se implementa las diferentes estructuras que facilitan el desarrollo del proyecto, por consiguiente se comenta en qué situación o    parte del código se implementan las ya mencionadas estructuras:

  * ***Vector:***
    Se implementa para adjuntar las imágenes utilizadas en el juego dentro de dicho vector y posteriormente la implementación de dichas imágenes mediante 
    un recorrido en la interfaz grafica tomando en cuenta la asignación de casilla. 

  *  ***Matriz:***
  Se implementa una matriz para la generación de casillas mediante dos recorridos al nivel de interfaz gráfica, esta matriz posee intervalos de números para generar la cantidad de casillas requeridas y con esto se puede hacer recorridos en posiciones requeridas, de esta forma se logra acceder a dichas casillas para administrar las diferentes acciones al caer el jugador en una determinada casilla.

  *   ***Listas enlazadas:***
  Mediante el uso de listas enlazadas se generan las situaciones para cada casilla las cuales están descritas como: túnel, reto, trampa y final. Estas asignaciones se identifican mediante el numero de casilla asignada alrededor del recorrido, además estas situaciones se generan de forma aleatoria para cada casilla dando así lugar de presentar situaciones diferentes para cada casilla en cada partida iniciada. 

   Finalmente, al hacer la implementación de las diferentes estructuras de datos descriptas se logra la funcionalidad del juego y se cree que la implementación de estas facilita el manejo de datos para el desarrollo de las diferentes funcionalidades requeridas entorno al ambiente de ejecución correcta del juego.


## Descripción detallada de los algoritmos desarrollados

## Problemas encontrados