# Resumen
Este informe presenta el primer avance con respecto al uso de Arduino. Para esto, se han programado dos circuitos led en el software de Arduino, el primer programa es el mas básico y realiza la operación de encender el led; el segundo programa modifica el delay de la señal del led, reduciendo la intermitencia de la luz generada. Tambien se responden diversas preguntas como por ejemplo: ¿Que es un led y como funciona? y ¿Como funciona un reloj de cuarzo?

# Procedimiento
Para realizar un circuito mediante un Arduino, es necesario tener conocimiento previo de programación y del funcionamiento de este; debido a ello, se comienza la experiencia con una explicación detallada del profesor y de los procedimientos a seguir durante el laboratorio.

Primeramente se preparan las herramientas a utilizar, que en este caso serán: un Arduino Uno R3, una Protoboard, una resistencia pequeña, un led y cables de conexión.

Mediante el uso del software Arduino, se programa el primer circuito a utilizar; luego de manera preventiva, se verifica si el funcionamiento del código es el correcto.

![primer codigo](https://puu.sh/EthOS/a236034f37.png)

Luego se realizan las conexiones en la placa de pruebas Protoboard. Para ello se conecta la señal de tierra o GND del Arduino a la linea negativa de la Protoboard, luego se conecta el pin 13 de la placa al positivo del led; cabe destacar el uso de una resistencia pequeña en caso de seguridad.

![primer circuito](https://puu.sh/Eti9Y/58a12c3735.png)

Para el segundo código, se implementa un ciclo "for", para generar una intermitencia en la señal del led cada vez mayor.

![segundo codigo](https://puu.sh/EthNW/1cde704ca8.png)

Para mayor claridad se adjunta un diagrama del circuito Led.
![](http://puu.sh/EtjL7/c66b5fe1fb.jpg)


 


# Preguntas planteadas

## ¿Que es un led?
La tecnología conocida como LED (por sus siglas en inglés, Light Emitting Diode, que en español significa Diodo Emisor de Luz) también conocida como Diodo Luminoso consiste básicamente en un material semiconductor que es capaz de emitir una radiación electromagnética en forma de Luz.  Los diodos son componentes electrónicos que permiten el paso de la corriente en un solo sentido, en sentido contrario no dejan pasar la corriente. En el sentido en que su conexión permite pasar la corriente se comporta como un interruptor cerrado y en el sentido contrario de conexión, como un interruptor abierto.

## ¿Como funciona?
El funcionamiento es muy sencillo. Cuando conectamos con polarización directa el diodo led el semiconductor de la parte de arriba permite el paso de la corriente que circulará por las patillas (cátodo y ánodo) y al pasar por el semiconductor, este semiconductor emite luz.

![](http://puu.sh/EtiHI/b605912bcc.png)

## ¿Cual es la potencia de su funcionamiento?
El funcionamiento del led, generalmente está entre 1.7 y 3.3 voltios, depende del color del diodo y de la composición de metales.

![](http://puu.sh/EtiNM/f1b9da2504.png)

## ¿Como funciona un reloj de cuarzo?
Estos movimientos de cuarzo, funcionan a través de las vibraciones de un cristal de cuarzo. Este cristal tiene corriente eléctrica generada por una pila. Su característica principal es que vibra u oscila cuando es atravesado por una corriente eléctrica de tipo alterna.
En electrónica un oscilador es un dispositivo capaz de convertir la energía de corriente continua en corriente alterna de una determinada frecuencia.