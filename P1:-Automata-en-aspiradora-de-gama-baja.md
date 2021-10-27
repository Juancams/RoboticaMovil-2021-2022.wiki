## Introducción
La intención de esta primera parte de la practica es hacer que una aspiradora sea autónoma sin hacer uso de localización, simplemente de sus sensores. También, aplicar un algoritmo lo suficientemente eficiente para que limpie una gran parte de la casa en 15 minutos.

## Sistema
Haremos uso de una maquina de estados que en función de la información que le proporcionen sus sensores actuará de una forma u otra.

El funcionamiento principal de la aspiradora es avanzar, cambiar de dirección si tiene alguna pared u objeto cerca y ademas realizar espirales para limpiar. Las aspiradora ,siempre y cuando encuentre mucho terreno libre, intentará realizar una espiral. El resto de funcionamiento será muy similar a un bump & go pero en este caso con el laser para evitar choques con los mueves.

## Hardware
Como actuadores tendremos las ruedas del robot las cuales se podrán mover de forma linear y angular para avanzar y girar la aspiradora.

Como sensores disponemos de dos: Un láser LIDAR 180º para saber la distancia con todas las paredes y muebles de la casa y los bumper que funcionaran como botones que al ser presionados nos indicaran que el robot se ha chocado con algo (central / izquierda / derecha).

## Software
### Solución con bumper
- Esta primera solución se puede llamar choca gira ya que funciona de la siguiente manera: Avanzo hasta que uno de mis bumper ha sido presionado (choque), me retiro un poco, giro y vuelvo a avanzar.

- Todo esto como ya he nombrado anteriormente funciona con una maquina de estados, específicamente de 3 estados: Avanzar, Retroceder y Girar.

- Para optimizar un poco el giro dependiendo del bumper que se presione giro en una dirección o en otra, si me toca el de la derecha voy a la izquierda y si es el de la izquierda pues voy a mi derecha. Además si recibe un choque de frente escoge una dirección a la que girar al azar.

- Por ultimo para evitar que se quede en un posible bucle he añadido un tiempo mínimo y máximo de alejamiento y giro y cuando tenga que hacer una de estas acciones cogerá un valor al azar dentro de ese rango. Con esto conseguimos que a veces gire mas o menos e igual con el retroceso.

- Está solución es bastante optima para limpiar y mas barata en cuanto a componentes ya que es capaz de limpiar bastante pero lo malo es que va siempre chocándose con todo y en la vida real puede llegar a mover o tirar cosas.

