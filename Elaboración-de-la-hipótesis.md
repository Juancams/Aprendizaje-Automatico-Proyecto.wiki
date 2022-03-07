Para abordar este problema, tendremos que diseñar un algoritmo que pueda generar todas las transiciones y recompensas de cada estado, teniendo en cuenta las 4 acciones que puede realizar (left, right, up, down). Para ello, cada estado tendrá que tener en cuenta sus vecinos.

Para las acciones de movimiento horizontal (left, right), habrá que tener en cuenta su estado siguiente y anterior y para las acciones del movimiento vertical, habrá que tener en cuenta cuántas columnas tendrá nuestro mapa de estados y hacer operaciones matemáticas simples de suma y resta.

A la hora de abordar el problema más básico, lo primero era establecer unas posiciones conocidas y comprobar el funcionamiento del agente en dicho entorno. Por ello se empezó generando posiciones concretas para el caso de un único escenario.

El siguiente objetivo consistı́a en generar posiciones aleatorias, tanto de la comida como del estado inicial del agente. Para ello, se debı́a tener en cuenta dos premisas, que el agente estuviera en una posición válida, como fuera de una pared, y que la posición inicial y final no fueran la idénticas.

Continuando con el proceso, para conseguir generar el ejemplo con varias comidas, se debı́a enlazar el estado final anterior, con la posición de partida nueva, teniendo en cuenta la hipótesis de que, se alcanza siempre esos estados. En caso de no ser alcanzable el estado final, el agente optará por desplazarse sin rumbo claro para evitar la penalización de acabar en un estado pared.

Cabe destacar que en cada entrenamiento, el agente solo tiene en cuenta cómo llegar a un único estado (la recompensa). Es decir, si en la siguiente iteración cambiamos la recompensa de lugar, el agente no sabrá llegar hasta ella sin entrenarse previamente.

Por ello, cada escenario nuevo que se le plantee, debe pasar por un proceso de entrenamiento, de modo que, cada comida nueva generada, equivale a un nuevo entorno para resolver.
