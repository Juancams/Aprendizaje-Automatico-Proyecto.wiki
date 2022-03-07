Para resolver el problema, hemos abordado diferentes subproblemas para ir poco a poco escalándolo hasta llegar a una versión final.

#### _Pacman sin paredes - Una comida._

Sistema simple en el cual el Pacman tiene que llegar hasta la recompensa / comida por el camino más óptimo dentro de un entorno cerrado.

Además, en los estados extremos (”paredes”), el Pacman solo puede tomar acciones que le conduzcan de nuevo al entorno, salir fuera supone una acción que le dejaría en el mismo estado en el que se encuentra.

#### _Pacman con paredes - Una comida._

En este segundo caso, una vez realizado el apartado anterior
habría que generar las paredes del entorno, zonas a las que el
Pacman puede acceder pero le suponen una recompensa muy
negativa.

Al realizar esto, el Pacman ya tendrı́a opciones de perder ya
que podrı́a chocarse contra ellas y finalizar su recorrido.

#### _Pacman con paredes - Varias comidas._

En el mismo entorno planteado en el apartado anterior,
generamos _n_ comidas aleatorias.

Cada vez que el Pacman llega a una recompensa, se
genera la siguiente y ası́ sucesivamente hasta un número
finito _n_.

#### _Pacman con paredes y obstáculos - Varias comidas._

Por último, generarı́amos en el entorno diferentes bloques u obstáculos por los que el Pacman no puede avanzar y perder en caso de que lo intentase. De esta forma, generaríamos un mapa totalmente aleatorio y se irían generando comidas, añadiendo así el caso en el que el Pacman no tenga ninguna posibilidad de ganar.



