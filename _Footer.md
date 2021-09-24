# Descripción del problema

Se busca desarrollar un juego de mesa para dos jugadores simultáneos. Este consiste de un tablero de 6x6 en el cual se podrán encontrar los siguientes 3 tipos de casillas: 
* Reto
* Túnel
* Trampa

Mediante el uso de una lista doblemente enlazada se crean las casillas para poder retoreceder entre casillas en el caso que se requiera. Un 50% de las casillas serán de reto y otro 50% serán distribuídas entre túnel y trampa. Para la conexión entre jugadores se utilizarán sockets, donde un jugador será representado por el servidor y el otro será el cliente. Para ganar el juego un jugador debe avanzar por medio de turnos un máximo de 4 casillas hasta llegar hasta el final del tablero. Cada movimiento será dado por un dado y dentro de las mismas casillas podrá haber una que cause al jugador retroceder un número de casillas.

# Diagrama de clases
![](https://github.com/Ismael473/ProyectoMathSocket/blob/master/Diagrama_de_Clases_Proyecto_MathSocket.png)

# Estructuras utilizadas
Mediante el uso de la estructura de datos denominada "Singleton", se crea el tablero y el sistema de casillas, donde se guardan los datos que se generan en el transcurso del juego. Este tipo de estructura nos permite saber que ya existen datos como que ya hay código corriendo en ese momento y así se puede mantener la información de cada jugador y de sus posiciones así como los retos utilizados.

# Algoritmos utilizados

El algoritmo utilizado para saber en qué casilla cayó el usuario es mediante la obtención de datos por parte de una variable llamada posición, presente en jugador, a la cual se le suma el valor obtenido con el lanzamiento del dado, y posteriormente se analiza la casilla que tiene el valor de la posición y se activan las funciones de reto, avance o de trampa.

