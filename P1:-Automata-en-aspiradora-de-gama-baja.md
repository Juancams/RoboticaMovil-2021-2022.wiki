## Introducción
La intención de esta primera parte de la practica es hacer que una aspiradora sea autónoma sin hacer uso de localización, simplemente de sus sensores. También, aplicar un algoritmo lo suficientemente eficiente para que limpie una gran parte de la casa en 15 minutos.

## Sistema
Haremos uso de una maquina de estados que en función de la información que le proporcionen sus sensores actuará de una forma u otra.

El funcionamiento principal de la aspiradora es avanzar, cambiar de dirección si tiene alguna pared u objeto cerca y ademas realizar espirales para limpiar. 