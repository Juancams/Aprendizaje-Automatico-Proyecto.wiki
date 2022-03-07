El propósito principal de este proyecto consiste en resolver un problema (un juego, clasificación de imágenes, etc) utilizando alguna técnica de Aprendizaje Automático. Esto es, en otras palabras, hacer que un agente resuelva algún problema de forma automática en base a unos datos iniciales.

La propuesta que tenı́amos era el juego Snake, un juego cuya base es una serpiente que va creciendo de tamaño a medida que encuentra recompensas. 
Para abordar dicha idea al completo, nos resultaba un poco costoso y lioso de entender, por lo que adaptamos todo lo que llevábamos al juego Pacman, que sigue el mismo funcionamiento de obtener recompensas pero sin aumentar su tamaño, lo que nos facilita bastante el procedimiento.

Para entender el porqué de la complejidad del Snake, primero tenemos que entender la teoría en la que nos hemos basado y como hemos ido aplicando esta paso a paso para abordar nuestro Pacman automático.

Para resolver cualquiera de las dos variantes, nos hemos basado en la técnica de Aprendizaje por Refuerzo, una técnica que consiste en someter al agente a una serie de entrenamientos hasta alcanzar una media o el mejor resultado posible.

Para explicar con claridad el procedimiento, hemos seguido el método científico.