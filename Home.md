# Math-Socket

Math socket es un proyecto de programación que se basa en un juego de mesa multijugador usando sockets de java donde los jugadores se mueven a través de un tablero con distintas casillas las cuales presentan diferentes situaciones para el jugador que afectan o potencian su avance en el camino a recorrer para llegar a la casilla final y obtener el gane, las casillas avanzar por turno se definen mediante el lanzamiento de un dado.

Cada casilla tiene un efecto distinto para la jugabilidad:
1. La casilla de reto:
   > al caer en esta casilla envía un reto matemático al otro jugador, si lo responde bien mantiene su lugar sino retrocede una casilla.

2. La casilla de túnel:
   > al caer en esta casilla transporta al jugador de 1 a 3 casillas hacia adelante.

3. La casilla de trampa:
   > al caer en esta casilla transporta al jugador de 1 a 3 casillas hacia atrás.

## Diagrama de clases

![diagrama de clases](https://viewer.diagrams.net/?tags=%7B%7D&highlight=FFFFFF&edit=_blank&layers=1&nav=1&title=Diagrama%20sin%20t%C3%ADtulo.drawio.png#R7V1bc5s4FP41ntl9SIebHecxtpP0ku2mdbbd7psMsq0EEBEisfPrV8LCBgswjsE0mJlMxxIHEPo%2BnZsOtKMPncUNAd78L2xBu6Mp1qKjjzqa1u9q7F%2FesVx16H3dWPXMCLJWfeqmY4xeoehURG%2BALOgnBCnGNkVestPErgtNmugDhOCXpNgU28m7emAGpY6xCWy59yey6HzVa%2FT6sQMfIZrNxa11XREjd0AkLTr8ObDwS6xLv%2BroQ4IxXf1yFkNo89mLJubnp%2BVP%2B%2Faxd%2FP5m%2F8E%2Fhl8uf%2F642x1set9TlkPlUCXvvnSn39NzP%2B%2BPDxff%2Fn72jHG7uXTFTkzuuLZ6DKaMWixCRRNTOgcz7AL7KtN74DgwLUgv6zCWhuZW4w91qmyzgdI6VKwAQQUs645dWxxlD0GWf4rzg8bv3jjQzdqjhbxg6OlaBWcBzFfPg6IKR7q9XF6%2FfGH8fCvd3f97UW5uZx8PhPzpVBAZpDmTJIuLshnJsYqMc03EDuQjZIJEGgDip6T1AOCwbO13AYk9kPglI5Z3rCfgR2IO33FFlYlIP0X5NjA5YhNsUsjTNnAB8BGM5f9NtlEQsI6niGhiK2aS3GAciQH5hzZ1i1Y4oBPj0%2BB%2BRi1BnNM0Cu7LIhAZYcJFZBrvYTEmJ8pMCTQZzJ3EYbquusW%2BFTImNi2geejSThgLuIwjJA7wJRiJ7pQgoXrxRk2KMGP6%2FWu7s0cPhtwkQt1dDRaQEI%2FnhkCnZeNslF7om8e0zNGpGbS6CFu950pRODO2CSs76fpSuJ%2BatH7MUQStwM2A94FFA74NPoSKdeP%2BnaeqhJPkTvFxAEmwq7EVjbhNMZMG05pJi99j13Dnd2GMiNj0%2FNdPDDvwuzcqR1yYo4sC7ohZyigYEUrThQPI5eGM9IdsD82b0OuhbpsQEPWVjdt9sfFCR1il9ELoJBHkHH2BXLepjAsd%2FHuZtgyCdy%2BAJembjQJRg9YBDYOwBx9IkxXugkqB%2BbI0aoNZl2C2WVWZQQJNOe4BbtUsM%2F7xwM71aORXQgO9qfXpwBBYrVwlwu3qhg1L25DwluC2Eahpxjz0mUvagf%2BDkMyDBAE4PdhOHCmSqTQZVLoKQSwwQTad9hHlDsM%2BoisZLeIUZdhVvWCrle%2FIlC7EqgsjLnjtvmPPztDrXPJxsIIpasht7c7mOzX%2BJpn58SkJTlhCHKkPm2cuywpv6hU9BRZxwuMyE95voZpteqYXdg%2BaRUZKKMnoXXUvMSHi%2F55MjdhdHdlJ8LWHSSITQEPqqtIWajnnXeZs4jGHVNWl2SCbQteLTwe%2F2MX%2BhLkGRkMpc1glJfBOFeSGYXCGQy9%2F6YMRrf7jjIYfYm1nuJBAlwLy2w9EXOyXsrvJ4WhXmTgaGGSonbeO5ClRjv7w117KkOTw9sJMyNmG9eWjPQx8xjpSMs5Ztyu64rQrj%2BNoclJSgnkU89jvAHXuhMZmpyeYsHNd4Bec4L7vMNmOIUBIjsFwiAkM6kRAGIBMg4m%2BWI8q4EJW%2F45Egx%2BulOGwFyRxim0Cild1DLpVWUw5OzcGDmBzU1TyKYBcgFBskvSxrxH2LVXiqo8rdekIDeVqD2JqBagzXOVZS7lLtvfMrhNHbEqRzun7BSVg2rRGLYElygd1LTiGZ8NH2T6NBNMSPZRj0Alz7dAbu5hj7kvuQLh1hOD54R9l3KY1ytoKdSLHMt02N7LuQTWEfZe9rP18Y2S9AUkFnB5%2Bx%2Fi1DtOoVj6%2FCJp6fXuFiyrnRpxVvnWO3rOmKKA7HfrVtbgVl70klwwinqZ6nnjvUxVTt2AU7UJ6zX7jpzMtoKoAlhr9zLlJAUDwwy4Rcyuz4lEMgt0zDk0H7MdwZP3CfcnSmGnUK3KKVTlNMFHdhoeQ%2FJsQ9r6GzX4G4aWtP9nWr8oTyL13WCHQ644cqDv89cFT1Xt9AoTbE%2B3YzvmKU%2FryAU4rdtxMKznBWE1qvImU7btt6sBbwiYopSKjdauHMGuKBk5jZ0lgc2PYyMFFC8lYwud17PzcvPmFZ0U1EJacZb9LjFtSjWJH0wogZAv%2BOYh%2BdbyoZLwPmZZYPqQ5RyGhQhdtkCXC3Ttbzdqclpj9ZhDbvrTcxHQ8TgT0g5NndPLZNRMocKlhqpSGYnkhEcbehxu9NWCrl1VKU9NTguIfCa5E34c9HdkPsk9cICLx8EE5NUFbl83S85Ck%2BAB5Jcievl7681VRBUysaCZUo2cXNlhG%2B2GBNf722iPVmrVG%2B3d7ffU1CPvtGtyLopHfBKEbYaihsx34ZcWoyCgwRkK%2BWW3VUHnptbr9SlufhgTT9Vq9AsTb9%2BMeA7NDrIZUUlJ65aWCWvRfTM9J795GKxyRpzZshFbt3lvnbw%2B5RwdwcxiUD%2F%2F0n7upf31pVulUTCaLRr05NaBHeZqFlAbx%2F3AxvprGr868Y9plP3hz%2FTVJjK%2FO7%2BiEe2tVe7cqlv%2BjL79ZZWKndsoxvl9%2BGEYcYKcKR8UzdjBkpI%2FwHIYdfQjUUdV%2BjVzR5f3Ue6xYwLmViq8PCjFv2xjpCN82EXSKRcFzVA3J6fajBhJl3cIWi86a1mXHhxV50XLOXvEFuKCdT34XquFannVdlsNFS9SfNsnst%2BVHmrr23brocrKFivTQ4Zeh%2FNcsqcbFdBW78BuZ%2Fa1KIV5rOCn3wS4Sv%2FgYzpc%2Fa1wQ%2B12jwvWRQPAiipUKn87dcsW6tufs3gzWKy5%2BZ9vVuKb%2F0BIv%2Fof)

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
  Cada objetivo de este proyecto presento un reto mental a cada uno de los integrantes. Para poder resolver estos retos, fue necesaria la creación de diversos algoritmos:
  *   ***Casilla de reto***
  Este algoritmo consiste en mostrar la ventana de reto cuando un jugador cae en una casilla de reto. Esta ventana contiene una operación, formada por dos números aleatorios entre 1 y 50, y un operador al azar, entre suma, resta, multiplicación y división. Para la creación de esta, se usaron varios elementos de Swing, además de 3 diferentes generadores de números aleatorios: los primeros dos definen los números que se usaran en la operación y el tercero define cual operación se usara. Luego se espera una respuesta por parte del jugador. Al recibir la respuesta, se envía al otro jugador un valor booleano según corresponda, con el cual se define si el jugador se mantendrá en su posición o se moverá hacia atrás.

  *   ***Casillas de túnel y trampa***
  Estos algoritmos consisten en mover al jugador un cantidad aleatoria de espacios entre 1 y 3, dependiendo de cual sea: túnel mueve hacia adelante y trampa hacia atrás. Para esto, solamente se mueve el jugador en la dirección que se necesite la cantidad aleatoria.
  *   ***Ventana de inicio***
  Consiste en una ventana creada con varios elementos de swing, en los cuales podrán ingresar su nombre, y elegir si serán el servidor o cliente del juego. En el caso de elegir servidor, se esperara a que otro jugador elija ser cliente. Una vez hay un servidor y un cliente, se mueve a la pantalla de juego.
  *   ***Ventana de juego***
  Este algoritmo consiste en crear una lista doblemente enlazada, la cual consiste en un elemento inicial, 14 elementos aleatorios entre túnel, trampa y reto; y un elemento final. A partir de esta lista, es creada una cuadricula con botones, asociados a una matriz. Una vez creada, se posicionan ambos jugadores en la posición inicial. Al hacer esto, los jugadores son asignados la posición 0 en la lista doblemente enlazada. La comunicación entre los jugadores se efectúa por medio de sockets, donde el primer jugador es el servidor y el segundo el cliente.
  *   ***Lista doblemente enlazada***
  Consiste en la creación y asociación de nodos, el primer nodo creado se llamara la cabeza de la lista y el ultimo se llamara la cola. Cada nodo entre estos tiene un elemento siguiente y uno previo. Cada nodo tiene, además, un valor asociado aleatorio según le corresponda entre trampa, túnel y reto.
  *   ***Jugadores***
  La creación de los jugadores consiste en cargar imágenes en ambos el cliente y el servidor asignarlos a la casilla inicial, y se les asigna el valor 0 en la lista. Vale recalcar que ambos jugadores tienen un valor "posición", y que en el caso de ambos este tiene un valor de 0 inicialmente. Para el movimiento de los jugadores, se cambia el valor "posición" y con esto se mueven dentro del tablero.
  *   ***Movimiento de Jugadores***
  Para el movimiento de los jugadores, se agrega una imagen a la posicion en el Array que corresponde a la posicion de cada jugador. Al tirar un dado, el valor de posicion cambia dentro de la matriz.
  *   ***Dado***
  Este algoritmo determina la cantidad de casillas que se moverán los jugadores dentro del juego. Consiste en un generador de números aleatorios entre el 1 y el 4.
## Problemas encontrados

* El layout de java swing es bastante complicado de usar sin agregar "layout manager" por lo que se decidió usar un layout para cada pantalla del proyecto, borderlayout y gridlayout para evitar complejidades, esto a cambio de estética para el juego.

* Envió de datos para las situaciones dadas en cada casilla a través de los sockets que permita la funcionalidad de dichas situaciones ante el movimiento de los jugadores.