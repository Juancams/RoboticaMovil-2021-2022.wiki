![](https://github.com/Juancams/RoboticaMovil-2021-2022/blob/main/P2/Portada.jpeg?raw=true)

## Introducción
Nuestro objetivo con esta práctica es conseguir que un coche de Fórmula 1 recorra un circuito en el menor tiempo posible. Para ayudar a conseguirlo tenemos una línea roja desde la que el coche tiene que guiarse para intentar estar en la parte superior o cerca de la línea en todo momento. 

## Sistema
Usaremos un sistema reactivo (bucle infinito) al que le he dado diferentes soluciones para mejorar la estabilidad y tiempos del coche.

Función principal del coche: sigo la línea y si me alejo de ella intentaré corregirla volviendo a girar hacia ella.

![](https://github.com/Juancams/RoboticaMovil-2021-2022/blob/main/P2/sistema.png?raw=true)

## Hardware
Tenemos una cámara como sensor, que tenemos que usar para seguir la línea.

También tenemos los motores de los robots como actuadores, y con ellos controlaremos la velocidad y rotación del coche.

## Software
Aquí mostraré cómo he desarrollado el programa con diferentes soluciones.

### Open CV
- Para empezar, uso cv2 para capturar la imagen sin procesarla, filtrarla y aplicar una máscara a la imagen. Más tarde, calculo el centro de la máscara (el centro de la línea en este caso) y usaría ese centro para hacer que el auto intente estar siempre encima o cerca de él. Aquí puede ver la imagen después de aplicar un filtro HSV.

![](https://github.com/Juancams/RoboticaMovil-2021-2022/blob/main/P2/filtro.jpeg?raw=true)

### Solución usando casos
- Esto es lo primero que se me ocurrió y lo más básico. Conociendo el centro, primero le di un pequeño rango en el que no hará nada, llamado rango 0. Si el auto pasara ese rango, lo corregiría girándolo hacia él.

- Si pasara el rango 0, entraría en el rango 1 donde giraba poco a poco hacia esa dirección y si salía de este rango pasaría al rango 2 de error en el que aumentaba el giro, haciéndolo más abrupto. Este último rango se usa más para estabilizar o hacer un giro en la curva. Es una programación bastante sencilla como primera idea.

- Los inconvenientes de esta solución es que el robot zigzagueaba todo el tiempo de una manera irreal, por lo que no era la mejor solución sino una idea válida.

### Solución usando un controlador P (Kp)
- Empezar a utilizar un controlador nos ayudó a calcular el error, que equivale a la distancia del centro del coche con la distancia con el centro de la línea y transformarlo en una nueva salida corregiría este error.

- Mejora de la estabilidad bastante buena si se compara con la otra solución, debido a que el movimiento del automóvil es más natural en esta simulación. 

- El inconveniente era la velocidad, ya que si era muy alta lo hacía bastante oscilante y en ocasiones este controlador no alcanzaba para calcular la salida necesaria para corregir el error y acaba colisionando.

### Solución usando un controlador PI (Kp | Ki)
- Tomando todo lo anterior del controlador P, agregar el controlador I no mejorará demasiado la estabilidad sino que se mejorará la rotación y con esto lograremos dos cosas.

- La función principal del controlador I es recopilar el error para que pueda corregirse más rápido.

- La primera mejora que vemos es que al recoger el error al realizar un giro, el error que se genera comienza a corregirse más rápido ya que es mayor que antes cuando solo se usa P.

- La segunda mejora es que si dejamos de ver la línea, el controlador P dejará de darnos un error, pero teniendo el error recogido en el controlador I podremos corregirlo rápidamente y hacer que vea la línea.

- Aun así, con solo estos dos controladores no logramos que pueda ir a alta velocidad, porque incluso si recoge el error no puede corregirlo rápidamente y se colapsaría.

### Solución usando un controlador PD (Kp | Kd)
- Añadiendo el controlador D a P veremos grandes mejoras. En esta práctica, no sería necesario utilizar el controlador I para obtener una buena solución, pero sería más refinado.

- La función del controlador D es comparar el error en cada vuelta del lazo y podremos ver si el error se está corrigiendo o no.

- Solo con estos dos mandos podemos aumentar mucho la velocidad y tomar las curvas bastante bien y sería un sistema bastante estable.

### Solución usando un controlador PID (Kp | Ki | Kd)
- Como venía diciendo, esta solución sería la mejor, porque reúne las otras dos soluciones. Con la D podemos anticiparnos al futuro sabiendo si el error se está corrigiendo o no y con la I conseguiremos que vaya mejor en las curvas y que no se pierda si deja de ver la línea.

- Con esta solución podemos aumentar mucho la velocidad constante respecto al resto de controladores (muy similar a la del PD) pero el inconveniente es que a mayor velocidad mayor error, y esto creará una gran inestabilidad.

- Para corregir esto, la salida del controlador que aplicamos al giro del automóvil también podría aplicarse a la velocidad, por lo que si el automóvil da un giro 2, también reducirá la velocidad en 2. No es la mejor solución, pero sirve como un arreglo para poder ir más rápido en línea recta (cuando es estable) y reducirlo en curva (cuando se genera un error mayor).

### Solución usando un controlador PID y Kv
- Como en soluciones anteriores hemos utilizado la constante proporcional (Kp), la constante derivada (Kd) y la constante integradora (Ki), agregamos otra que será la constante de desintegración (Kv).

- Con esta constante y utilizando una fórmula es posible calcular una velocidad que cambiará en función del error y Kp.

- Además, gracias a esta fórmula podemos establecer una velocidad máxima y mínima. Nuestro coche cambiará su velocidad dentro de este rango dependiendo de la situación.

## Conclusiones 
- Con este pequeño repaso del funcionamiento de cada controlador y el efecto que tuvieron en esta práctica, hemos podido ver las diferentes soluciones que se pueden dar, cómo optimizarlas poco a poco y conseguir una mayor estabilidad a altas velocidades.

- Lógicamente, el mejor controlador es el PID, pero para poder conformarlo antes hay que saber qué se consigue con cada uno y afinar gradualmente las constantes para conseguir la mayor estabilidad posible. Si comienza a diseñar el controlador en el orden que le he explicado, sería posible obtener una solución antes de aplicar un PID directamente.

- La computadora que se utilizará puede ser limitante, ya que el simulador consume muchos recursos por lo que cv2 y hacer los cálculos será más lento, por lo que es muy probable que el programa falle.

## Solución Final
- En mi caso decidí elegir un controlador PID aunque el integrador tiene un valor muy bajo ya que lo uso principalmente para recuperación y cambios bruscos. Para cambiar la velocidad estoy usando la constante Kv. Tras depurar todas las variables mi ordenador me ha permitido llegar a 34 segundos por vuelta de forma bastante estable.