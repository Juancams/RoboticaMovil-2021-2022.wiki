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

