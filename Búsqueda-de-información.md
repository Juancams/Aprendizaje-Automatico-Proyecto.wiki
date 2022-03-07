Para este problema, la idea principal que surgió fue abordarlo con aprendizaje por refuerzo. Al final, cuando un
ser humano se enfrenta por primera vez a un juego por el estilo, no sabe como conseguir la victoria y lo único que hace es perder. Una vez se da cuenta de como perder, empieza a explorar otras opciones hasta que en algún momento consigue llegar a la primera victoria e intenta replicarlo en el resto de partidas.

El aprendizaje por refuerzo es lo mas parecido a como jugarı́a una persona por lo que pensamos que serı́a lo mas apropiado para este problema.

Dicho método consiste principalmente en dividir el entorno en celdillas, a las cuales llamaremos estados, donde definimos las transiciones posibles y las recompensas que obtenemos a cada paso que damos.

Los estados donde tenemos obstáculos, tienen una penalización muy negativa; y las comidas, tienen una recompensa muy positiva la cual hay que alcanzar.

Ambos estados se consideran estados terminales, estados donde si se accede, el procedimiento ha acabado.

El objetivo del Aprendizaje por Refuerzo es extraer que acción es la más indicada en cada estado para obtener la mayor recompensa posible.