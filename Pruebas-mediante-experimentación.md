Para probar nuestra hipótesis, hacemos uso de Matlab y sus funciones orientadas al aprendizaje reforzado. En primer lugar generamos las paredes, debemos identificar los estados que formarán parte de estas mediante operaciones matemáticas, siendo ”c” el numero de columnas:

- La pared superior estará formada por los ”c” primeros
estados.
- La pared inferior estará formada por los ”c” últimos
estados.
- La pared lateral derecha estará formada por todos aquel-
los estados cuya división entre ”c” tenga un resto 0.
- La pared lateral izquierda estará formada por todos aque-
llos estados cuyos estados anteriores divididos entre ”c”
nos da como resultado un resto 0.

***

El siguiente paso es generar obstáculos aleatorios que tendrán la misma funcionalidad que las paredes.

Una vez generado nuestro mapa de paredes, obstáculos y posiciones libres, determinamos la posición inicial de nuestro Pacman, teniendo en cuenta que debe estar situado en una posición libre.

Teniendo en cuenta que realizaremos un número determinado de experimentos, por cada experimento generaremos una comida en una posición libre distinta.

***

Generaremos el proceso de Markov de la siguiente manera:

- Nuestros estados terminales serán aquellos que hacen
que nuestro experimento finalice, es decir, el estado de
comida, o los estados correspondientes a obstáculos y
paredes.
- Nuestras posibles acciones serán izquierda, derecha, ar-
riba y abajo.
- Por cada estado, determinaremos sus transiciones y sus
recompensas:
    - Si el estado actual se corresponde con una pared u obstáculo, todas las transiciones serán a ese mismo estado con recompensa 0.
    - Determinamos las transiciones y recompensas a los estados derecha, izquierda, arriba y abajo de nuestro estado actual.
    - Si alguno de estos futuros estados se corresponde con una pared, la transición a este tendrá una recompensa de -1000000 para evitar 
      visitarlo.
    - Si un futuro estado no se corresponde con una pared o con una comida, la transición a este tendrá una recompensa de -1 por haber 
      gastado un movimiento.
    - Si un futuro estado se corresponde con la comida (estado final) la transición a este tendrá una recompensa de 100, asegurando ası́ que 
      lo visitaremos.

***
Una vez generado nuestro proceso de Markov, debemos generar el entorno con la función de alto nivel de matlab ”rlMDPEnv”, a continuación se especifica el estado inicial en el que se encontrará el agente en la experiencia en la que se encuentre, se genera la tabla Q y una representación de la misma.

El siguiente paso es la creación del agente utilizando la representación de la tabla Q y por último ya se podrı́a realizar el entrenamiento del agente, en nuestro caso el número máximo de episodios será 200.

