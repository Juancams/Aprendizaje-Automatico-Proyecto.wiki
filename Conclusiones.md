En conclusión, a través del aprendizaje por refuerzo, se consigue generar un agente capaz de tomar decisiones, en un entorno concreto, que esta determinado por una serie de reglas, y con el fin de resolver un problema con éxito.

En este caso, nuestro agente es un Pacman, y el problema a resolver es la obtención de comida evitando obstáculos.

Dentro de las posibles mejoras, para optimizar el proceso de aprendizaje y extender la funcionalidad, se podrı́a ampliar la percepción del agente, de forma que pudiera obtener más información del entorno (p.ej información de la vecindad).

Esto permitirı́a generar entornos más complejos, lo que evitarı́a la necesidad de entrenar al agente por cada comida generada, o dicho de otro modo, permitirı́a resolver problemas más completos y genéricos.

Cabe destacar que se puede llegar a resolver el problema del juego ”Snake”, partiendo de la base expuesta en este artı́culo. Aplicando una extensión de la funcionalidad y definiendo las reglas pertinentes. 
No obstante, según el orden que hemos seguido para entrenar nuestro agente Pacman, llegarı́a un punto en el que todos los estados del mapa serı́an estados terminales.
Es decir, tenemos que tener en cuenta su movimiento y la ”cola” que lleva detrás para no chocarse consigo mismo.
Con lo cual, a cada paso que diera el agente, tendrı́amos que reordenar las recompensas, creando un nuevo proceso de decisión de Markov.

Estos últimos detalles, tendrı́an que solventarse de una manera distinta a la que se plantea aquı́.



