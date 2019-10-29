INSTITUTO POLITÉCNICO NACIONAL

UNIDAD PROFESIONAL INTERDISCIPLINARIA DE INGENIERÍA CAMPUS ZACATECAS
 

INGENIERÍA EN SISTEMAS COMPUTACIONALES


ANÁLISIS DE ALGORITMOS
Mtro. Roberto Oswaldo Cruz Leija


Caballo Avido 

Jazmín Abigail Mena Zamora

3CM1


28 de octubre de 2019


Introducción 
El problema del caballo es un antiguo problema matemático en el que se pide que, teniendo una cuadrícula de n x n casillas y un caballo de ajedrez colocado en una posición cualquiera ( x, y ), el caballo pase por todas las casillas y una sola vez. Lo que resulta en n2-1 movimientos.
Muchos matemáticos han buscado una solución matemática a este problema, entre ellos Leonhard Euler.
Se han encontrado muchas soluciones a este problema y de hecho no se sabe con seguridad de cuántas maneras diferentes es posible solucionarlo.
Algunas variaciones de este problema han sido estudiadas por los matemáticos, tales como:
•	Buscar soluciones cíclicas, en la cual se debe llegar a la misma casilla de la cual se partió.
•	Tableros de diferente número de columnas o diferente número de filas.
•	Juegos de dos jugadores basados en la idea.
•	Problemas usando ligeras variaciones en la forma de moverse el caballo.
El problema del caballo es una forma del problema más general problema de la ruta Hamiltoniana en la teoría de grafos.
A la derecha podemos apreciar una de las posibles soluciones en un tablero de ajedrez convencional de ocho columnas por ocho filas. Abajo, una solución cíclica en que la casilla de destino es justo la anterior a la de partida.

Pasos para resolver el problema del caballo: 
1.	Escoja una casilla inicial, si (el tamaño del tablero) es impar escoja una casilla cuyo color sea blanca, inclúyala al tour y siga al paso 2. 

2. Pase a la siguiente casilla (la casilla m+1) tal que: 
sea alcanzable legalmente desde la -esima casilla. Aún no haya sido visitada 
es la casilla con el menor número de posibles jugadas 

2.	De las casillas candidatas pase a la casilla más cercana a cualquiera de las esquinas del tablero. Si existe un empate entre varias casillas pase al paso 4. De lo contrario, incluya la casilla ganadora al tour y regrese al paso 2. 

3.	De las casillas empatadas con menor distancia pase a la casilla más cercana a una de las paredes del tablero. Si existe un empate entre varias casillas pase al paso 5. De lo contrario, incluya la casilla ganadora al tour y regrese al paso 2. 

5. De las casillas aun empatadas pase a la casilla siguiente dependiendo del orden de los movimientos del caballo en sentido horario y teniendo como punto de inicio el cuadrante correspondiente a la casilla inicial del tour. Solo una casilla puede cumplir está condición, por tanto, inclúyala al tour y regrese al paso 2. 

Resultados 

Posición del tablero (1,1)

Posición del tablero (1,8)
 
Posición del tablero (8,1)

Posición del tablero (8,8) 
 

Conclusiones 
El algoritmo del caballo se emplea para obtener las posiciones posibles dentro del movimiento dentro del tablero, aunque para resolver las posiciones de las esquinas, el tiempo empleado era mínimo para las posiciones del centro se demoraba más en encontrar la solución. Se podrían que hacer algunas más operaciones porque ya hay mucho espacio para que el caballito se pueda mover. Algunos algoritmos que existen se pueden implementar en varios tipos de problemas, desde pequeños hasta grandes, de tal forma que el tiempo de solución sea también pequeño o bien grande (dependiendo).
