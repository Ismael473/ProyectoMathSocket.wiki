# Descripción del problema

Se busca desarrollar un juego de mesa para dos jugadores simultáneos. Este consiste de un tablero de 6x6 en el cual se podrán encontrar los siguientes 3 tipos de casillas: 
* Reto
* Túnel
* Trampa

Mediante el uso de una lista doblemente enlazada se crean las casillas para poder retoreceder entre casillas en el caso que se requiera. Un 50% de las casillas serán de reto y otro 50% serán distribuídas entre túnel y trampa. Para la conexión entre jugadores se utilizarán sockets, donde un jugador será representado por el servidor y el otro será el cliente. Para ganar el juego un jugador debe avanzar por medio de turnos un máximo de 4 casillas hasta llegar hasta el final del tablero. Cada movimiento será dado por un dado y dentro de las mismas casillas podrá haber una que cause al jugador retroceder un número de casillas.

# Diagrama de clases
![](https://github.com/Ismael473/ProyectoMathSocket/blob/master/Diagrama_de_Clases_Proyecto_MathSocket.png)

# Estructuras utilizadas


#Algoritmos utilizados

