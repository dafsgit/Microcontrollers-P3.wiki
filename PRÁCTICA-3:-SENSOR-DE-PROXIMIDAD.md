# **Resumen**
A lo largo de esta tercera práctica de laboratorio fue desarrollado un sistema con un sensor ultrasónico basado en microcontrolador, donde se determinaban las distancias medidas con el ancho de pulso del sensor, y se interpretaban a través de un arreglo de displays de 7 segmentos. Esto con el objetivo de dar uso a puertos,  interrupciones  y  timers  para  el  desarrollo  de  aplicaciones  de  mayor  complejidad, donde los tiempos de respuesta son cruciales.

A diferencia prácticas anteriores donde programábamos con lenguaje ensamblador, en esta ocasión pudimos poner en práctica la programación del microcontrolador en lenguaje C. Para la configuración del Timer se dio uso del reloj interno. Como se ha mencionado antes, para medir las distancia fue utilizado un sensor ultrasónico de modelo HC-SR04, para el cual fueron asignados 2 pines del microcontrolador, uno como señal de _trigger_ y otro como _echo_.

El sensor funcionaba mandando un tren de pulsos que al chocar en la superficie regresaban al mismo sensor, para que después de ser medido el tiempo transcurrido entre que se emitían y regresaban, se interpretara por el microcontrolador y a partir de ciertas operaciones apoyándonos de las especificaciones del sensor, se pudiera calcular la distancia medida entre el sensor y aquella superficie.

Finalmente, se realizó una sección de código para decodificar el valor de la distancia en centímetros y pudiera ser mostrada en los displays de 7 segmentos, asignados a los puertos A, B y D, los cuáles eran correspondientes a las decenas, unidades y decimas de segundos.

Para esta práctica fue utilizado de nuevo el entorno de programación MPLAB X IDE, con la inclusión del entorno de simulación Proteus 8 Professional, ya que este permitía simular el sensor.


# **Conceptos básicos**
### _Lenguaje de programación C_
Lenguaje de medio nivel que dispone de las estructuras típicas de los lenguajes de alto nivel pero, a su vez, dispone de construcciones del lenguaje que permiten un control a bajo nivel. Con el se desarrollan tanto aplicaciones como sistemas operativos a la vez que forma la base de otros lenguajes más actuales como Java, C++ o C#.  

### _Sensor ultrasónico_
Dispositivo electrónico que mide la distancia mediante el uso de ondas ultrasónicas. El cabezal emite una onda ultrasónica y recibe la onda reflejada que retorna desde el objeto. Los sensores ultrasónicos miden la distancia al objeto contando el tiempo entre la emisión y la recepción.

### _Trigger_
Parte del sensor ultrasónico que se encarga de mandar el pulso de ultrasonidos.

### _Echo_
Parte del sensor ultrasónico que se encarga de recibir el pulso de ultrasonidos.

# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) 3 Display de 7 segmentos: dispositivo electrónico de visualización, son utilizados para representar números o letras.

 4) Sensor de proximidad ultrasónico HC-SR04: dispositivo que mide la distancia mediante el uso de ondas ultrasónicas y recibe la onda reflejada que retorna desde el objeto. Mide la distancia al objeto contando el tiempo entre emisión y recepción.

 5) Resistencias de 10k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.

# **Descripción**
El propósito de esta práctica es instrumentar un sensor ultrasónico HC-SR04.
Se utilizaron 3 displays de 7 segmentos de ánodo común para mostrar la distancia medida por el sensor en centímetros. Por este motivo, el puerto A, B y D del PIC18F4550 se asignaron como salidas, ya que por ahí salen los números correspondientes codificados a los displays. Con el propósito de mandar la señal de trigger del sensor, se usó RC0 como salida y para recibir el echo se usó RC1 como entrada. Para medir los pulsos con los que se maneja el sensor se utilizó el Timer 1 del microcontrolador.

### _¿Cómo lo hace?_
Lo primero que se tiene que realizar es encender el Global Interrupt Enable, después se hace lo mismo con el Peripheral Interrupt Enable, pues el Timer 1 es considerado como periférico. De la misma forma, se tiene que limpiar la Interrupt Flag del timer y encender su Enable individual.
```
INTCONbits.GIE = 1;
INTCONbits.PEIE = 1;
PIR1bits.TMR1IF = 0;
PIE1bits.TMR1IE = 1;			
```
Se configura el Timer 1 para que siga al reloj interno, con prescaler 1:1, se desactiva la sincronización del reloj externo con el reloj del sistema y con modo de 16 bits.
```
T1CONbits.TMR1CS = 0;
T1CONbits.T1CKPS = 0b00;
T1CONbits.T1SYNC = 1;
T1CONbits.RD16 = 1;   
```
Dentro del ciclo infinito, lo primero que se realiza es mandar un pulso de 10 us al trigger del sensor ultrasónico. Cuando se recibe esta señal, el sensor manda un tren de pulsos que chocan en las superficies y regresa a él. Con base en el tiempo que se tarda la señal en volver se calcula la distancia al objeto.
```
PORTCbits.RC0 = 1;
__delay_us(10);
PORTCbits.RC0 = 0;
```
El sensor ultrasónico manda una señal en ALTO por el pin echo en el lapso de tiempo en el que el tren de pulsos todavía no vuelve. Se midió el tiempo que dura en ALTO este pin con el Timer 1, inicializando su valor en cero.
```
while(PORTCbits.RC1 == 0);
TMR1_WriteTimer(0);
T1CONbits.TMR1ON = 1;
while(PORTCbits.RC1 == 1);
T1CONbits.TMR1ON = 0;
```
Se obtiene el valor en que se quedó el timer y se divide entre 1, ya que un ciclo de instrucción equivale a 1 us, así se obtiene el valor de tiempo que se tardó en microsegundos. Luego, de acuerdo con el datasheet del sensor, basta con dividir el tiempo en microsegundos entre 58 para obtener la distancia en centímetros a la que está la superficie que hizo rebotar la señal.
```
float time = (float)TMR1_ReadTimer()/(float)1;
float cm = time/(float)58;
```
Ya que se obtuvo la distancia en centímetros, se tiene que mostrar por medio de los displays de 7 segmentos. Para esto, es necesario dividir el número en dígitos: primero se multiplica la cantidad por 10 para tener el primer decimal en el lugar de las unidades, castear el valor a entero para eliminar el resto y poder realizar operaciones de módulo de 10 para obtener cada número. Después, cada dígito se manda a una función que expresa ese número en el display de ánodo común. Por el puerto D se muestra el primer decimal, por el puerto B las unidades y por el puerto A las decenas de la cantidad en centímetros. El puerto B tiene una configuración para mandar señal en BAJO al bit más significativo, que es el que se utilizaría para el punto decimal.
```
cm = cm * 10;
int uni = (int)cm % 10;
cm = cm / 10;
int dec = (int)cm % 10;
cm = cm / 10;
int cen = (int)cm % 10;
decode_seven_PORTD(uni);
decode_seven_PORTB(dec);
decode_seven_PORTA(cen);

__delay_us(60);
```
Por último, de acuerdo con la datasheet, se debe considerar un delay de 60 us para volver a hacer el procedimiento de medición y que el sensor funcione correctamente.

# **Resultados**
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje C. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento antes de armarlo en físico. Esto gracias a que en _Proteus_ se puede simular el sensor ultrasónico, ya que posee las librerías de este componente.

Para armar el circuito completo se utilizó el PIC18F4550, resistencias de 10K ohms, de 50 ohms, 3 displays de 7 segmentos y la representación de una fuente de voltaje de 5V para simular la señal en ALTO. También se puede añadir un osciloscopio para monitorear el comportamiento de las señales en contacto con el sensor.

El esquemático del circuito se ve así:
![](https://github.com/dafsgit/Microcontrollers-P3/blob/main/images/circuito.png)

Se hicieron distintas pruebas en el simulador _Proteus_ para comprobar el funcionamiento del programa:
* La distancia configurada en el sensor fue de 11.4 cm. Podemos ver que la cantidad se muestra correctamente. Aunque no se incluyó en la simulación, al lado del segundo dígito iría el punto decimal, pues está programado con el pin RB7.
![](https://github.com/dafsgit/Microcontrollers-P3/blob/main/images/circuito114.png)

* La distancia configurada en el sensor fue de 86 cm. Podemos ver que la cantidad también se muestra correctamente en los displays.
![](https://github.com/dafsgit/Microcontrollers-P3/blob/main/images/circuito86.png)

* La distancia configurada en el sensor fue de 37.5 cm. Podemos ver que la cantidad se muestra correctamente, con esto concluimos el funcionamiento exitoso del código.
![](https://github.com/dafsgit/Microcontrollers-P3/blob/main/images/circuito375.png)

Una vez que se verificó que las distancias fueran muy similares a la realidad, el circuito se armó en físico, programando el PIC18F4550 con ayuda del Pickit 3 y MPLAB X IPE. Para hacer un poco más sencilla la implementación física, se utilizó una pantalla LCD para mostrar la distancia que registra el sensor. El comportamiento del circuito se puede observar [AQUÍ](https://youtu.be/cKDGHWBPmCw).

# **Conclusiones**

Si bien tuvimos problemas iniciales con las configuraciones de los pines debido a que estas cambiaron a lenguaje C, finalmente pudimos ver un funcionamiento correcto en la simulación de Proteus y en la implementación física. Es importante mencionar que antes de que la práctica saliera bien, presentamos problemas en el circuito físico por lo que fue necesario probar con un multímetro que los cables, pines y componentes estuvieran recibiendo correctamente la señal de voltaje.

Esta práctica fue retadora debido a las múltiples problemáticas presentadas, pero al solucionarlas aprendimos aún más y desarrollamos un mejor entendimiento para los proyectos futuros.