Después de entrenar el agente, obtenemos un vector de observaciones u estados por los que ha pasado, aumentándolo en cada simulación.

Cada uno de esos estados, será un argumento a pasar a nuestra función de dibujo, junto con la recompensa actual, la dimensión del entorno y las paredes u obstáculos que nos podemos encontrar en este.

Para dibujar el entorno primero pre-visualizamos una matriz correspondiente a las casillas del mapa del agente ordenadas numéricamente.

Una vez tenemos el entorno y las casillas / estados enumerados, podemos acceder a cualquiera de ellos obteniendo su fila y su columna (usando la función find() y buscando la casilla correspondiente).

     [row, col] = find(env == position)

El problema principal que tenı́amos era que las filas y columnas, no representaban exactamente (X, Y) en coordenadas, si no que salı́an ”volteadas”.

Por ejemplo, para sacar la posición del estado 1, su fila y columna son [1, 1], lo cual se representa de la siguiente manera:

xxxxxxxxxxxxxxxxxxxxxxxx

En rojo aparecen las coordenadas que nos dan [fila, columna] y en verde, dónde está realmente el estado 1.

No hemos encontrado ninguna regla para poder solventar este problema haciendo una simple suma o resta. Las dos propuestas que encontramos son las siguientes:

***

#### Voltear el mapa

Cambiando el orden de las casillas, conseguimos un efecto similar.

xxxxxxxxxxxxxxxxxxxxxx

Si ahora queremos [fila, columna] del estado 1, su posición será [1, 4], lo que corresponde con las coordenadas que queremos realmente.

Esta modificación sirve tanto para las posiciones del Pacman y recompensa como para las paredes y obstáculos si se dibujan con plot().

No obstante, querı́amos utilizar la función fill() para rellenar todo el cuadro correspondiente a paredes y obstáculos. Aunque las posiciones fueran correctas,no conseguı́amos colocar de manera adecuada los obstáculos aleatorios del entorno.

#### Cambiar el orden del eje Y

La otra solución que hemos encontrado es decrementar el eje Y desde 0 hasta el número de filas + 2.

Esta solución es mucho mas sencilla de implementar y va acorde con el modelo inicial del entorno que tenı́amos.

***

Para dibujar todos los elementos del entorno, obteniendo su fila y su columna, se pueden representar de manera sencilla utilizando plot().

Para los bloques y paredes, hemos utilizado fill(), función a la cual se le pasan los vértices del polı́gono que queremos rellenar y representar.




