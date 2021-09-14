# **Resumen**
A lo largo de esta primera práctica integradora, lo que se realizó fue precisamente integrar los conocimientos adquiridos en las prácticas 1 y 2, para poder implementar un temporizador de 3 minutos, el cual permitiría visualizar los segundos y minutos con 3 _displays_. Este circuito contaría con 3 _push buttons_, los cuales nos servirían para iniciar el temporizador, pausar la cuenta y reiniciar la cuenta.

De acuerdo con nuestra implementación, al momento de conectar el circuito a la corriente, comenzaría la cuenta de 3:00 a 2:59, y así disminuyendo los segundos hasta llegar a 0. Para cambiar el estado de las decenas de segundo dependía de cuando terminara el ciclo de las unidades de segundo, y lo mismo para los minutos que dependían a su vez de las decenas de segundo.

Para trabajar con los tiempos correctos, reutilizamos fragmentos de código de la práctica 2, ya que anteriormente sabíamos qué tipo de instrucciones (y qué cantidad de veces) se tenían que realizar para obtener ciclos de 1 segundo.

Finalmente se pudo comprobar el funcionamiento del circuito de forma simulada en _Proteus_, comprobando que los tiempos de cambio entre segundos era correcto, así como las instrucciones para los _push buttons_. Así después pudimos pasarlo de forma física a un _protoboard_ y realizar mediciones que confirmaban completamente el correcto funcionamiento del programa implementado.

# **Conceptos básicos**
### _Temporizador digital_
Dispositivo, con frecuencia programable, que permite como otros dispositivos electrónicos/digitales una magnitud física, en este caso algo tan esencial como el tiempo.

### _Señal de reloj_
Señal binaria que sirve para coordinar las acciones de un circuito, para el caso del microcontrolador PIC18f4550 contamos con ciclos de 4MHz.

### _Instrucción NOP_
Instrucción de _ensamblador_ que realiza un simple ciclo sin operar.



# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) 3 push button: componente eléctrico que realiza cierta función al presionarse, puesto que permite o evita el paso de corriente.

 4) 3 Display de 7 segmentos: dispositivo electrónico de visualización, son utilizados para representar números o letras.

 5) Resistencias de 10k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.
 

# **Descripción**
El propósito es hacer un temporizador de máximo 3 minutos con 3 botones que controlan su funcionamiento:
* Inicio o reinicio
* Pausa
* Valor de inicio personalizado

Para llevar la cuenta descendiente, se utilizaron 3 displays de 7 segmentos de ánodo común. Por este motivo, el puerto A, B y D del PIC18F4550 se asignaron como salidas, ya que por ahí salen los números correspondientes codificados a los displays. Con el propósito de recibir la información de los botones, se usaron RC0, RC1 y RC2 como entradas.
Con propósito de monitoreo, se utilizó RC4 como salida. Aquí se colocó un LED que se encendía y apagaba siguiendo el cambio por segundo del temporizador, esto con el fin de observar en el osciloscopio si los tiempos son precisos.

### _¿Cómo lo hace?_
Primero, se crean variables llamadas `MINU`, `DECA` y `SEGU`, tendrán el valor actual de los minutos, las decenas y unidades de segundo, respectivamente. Se inicializan con los valores de 3, 0 y 0, que es el inicio de la cuenta por default (3 minutos, también es el máximo). Después, inicia la cuenta regresiva; esto se logra inicializando el bit 0 de una variable llamada `CONTANDO` con señal en ALTO.
Después de inicializar todas las variables, de manera secuencial se ejecuta una etiqueta llamada `WAITING`, que primero lee los valores de los botones de control.
```
    BTFSC PORTC, 0
    CALL INIT_BUTTON
    CALL    MILIS_100	
    BTFSC PORTC, 1
    CALL STOP_BUTTON
    CALL    MILIS_100			
    BTFSC PORTC, 2
    CALL VAL_BUTTON
    CALL    MILIS_100			
```
Si alguno de los tres botones está presionado, llama a etiquetas que contienen la operación correspondiente a la operación que se desea, seguido de  una llamada a la función `MILIS_100`, que espera 100ms a que se suelte el botón presionado.
La función de iniciar o reiniciar comprueba el estado de la variable `CONTANDO`, si está en ALTO significa que sí está contando, entonces reinicia la cuenta desde 3 minutos. Si está en BAJO, significa que no está contando, así que lo único que hace es cambiar la variable a ALTO para que empiece a contar desde el valor actual.
```
INIT_BUTTON:
    BTFSS	CONTANDO, 0
    GOTO	IB_NC
    MOVLW	0x03
    MOVWF	MINU
    MOVLW	0x00
    MOVWF	DECA
    MOVLW	0x00
    MOVWF	SEGU
    BCF	    CONTANDO, 0
    RETURN

IB_NC:
    BSF	    CONTANDO, 0
    RETURN
```
La función de pausa o stop cambia la variable `CONTANDO` a BAJO. Por último, el botón de valor personalizado revisa el estado de `CONTANDO`; si está en ALTO, significa que está contando e ignora la llamada al botón. Si está en BAJO, manda al programa a la etiqueta `SHOW`, que se explicará a continuación.
```
STOP_BUTTON:
    BCF	    CONTANDO, 0
    RETURN

VAL_BUTTON:
    BTFSC   CONTANDO, 0
    RETURN
    GOTO    SHOW
```
Después de verificar el estado de los botones y sus acciones, la rutina `WAITING` verifica el estado de la variable `CONTANDO`, si está en BAJO, regresa el programa al inicio de la etiqueta. Si está en ALTO, el programa continua de manera secuencial a la etiqueta `SHOW`.
```
    BTFSS CONTANDO, 0
    GOTO  WAITING

SHOW:    
    CALL  PARSE_MINU
    MOVWF PORTA
    CALL  PARSE_DECA
    MOVWF PORTB
    CALL  PARSE_SEGU
    MOVWF PORTD
    
    BTFSC CONTANDO, 0
    CALL  TIMER
    
    MOVF  SEGU, W
    BZ	  RET_9
    
    DECF  SEGU, F
    GOTO  WAITING
```
La etiqueta `SHOW` llama primero a rutinas para adquirir el código para el display del valor actual del temporizador. Cada una de estas rutinas trae las variables a `WREG` y hace una estructura switch con restas para encontrar su valor y hacer un branch al caso que corresponde. Los minutos tienen valores de 0 a 3, las decenas de segundo de 0 a 5 y las unidades de 0 a 9.
```
PARSE_MINU:
    MOVF MINU, W
    BZ	C0
    
    MOVF MINU, W
    SUBLW 0x01
    BZ	C1
    
    MOVF MINU, W
    SUBLW 0x02
    BZ	C2
    
    MOVF MINU, W
    SUBLW 0x03
    BZ	C3
    
    BRA C0
    
PARSE_DECA:
    MOVF DECA, W
    BZ	C0
    
    MOVF DECA, W
    SUBLW 0x01
    BZ	C1
    
    MOVF DECA, W
    SUBLW 0x02
    BZ	C2
    
    MOVF DECA, W
    SUBLW 0x03
    BZ	C3
    
    MOVF DECA, W
    SUBLW 0x04
    BZ	C4
    
    MOVF DECA, W
    SUBLW 0x05
    BZ	C5
    
    BRA C0
    
PARSE_SEGU:
    MOVF SEGU, W
    BZ	C0
    
    MOVF SEGU, W
    SUBLW 0x01
    BZ	C1
    
    MOVF SEGU, W
    SUBLW 0x02
    BZ	C2
    
    MOVF SEGU, W
    SUBLW 0x03
    BZ	C3
    
    MOVF SEGU, W
    SUBLW 0x04
    BZ	C4
    
    MOVF SEGU, W
    SUBLW 0x05
    BZ	C5
    
    MOVF SEGU, W
    SUBLW 0x06
    BZ	C6
    
    MOVF SEGU, W
    SUBLW 0x07
    BZ	C7
    
    MOVF SEGU, W
    SUBLW 0x08
    BZ	C8
    
    MOVF SEGU, W
    SUBLW 0x09
    BZ	C9
    
    BRA C0
```
Los casos para el display se componen de sólo una instrucción, ya que lo único que hacen es regresar a la llamada con la literal de cada número en `WREG`. Cuando se vuelve a la rutina `SHOW`, las variables se expresan en el puerto asignado. Se vuelve a checar el estado de `CONTANDO`, si está en ALTO, se le llama a la rutina `TIMER`, que se explicó en la Práctica 2. Si está en BAJO, se salta la llamada y continua de manera secuencial. Después sigue la operación de decremento a las variables. Se trae la variable de segundos y si no es cero, se decrementa y vuelve a la etiqueta `WAITING`.
```
C9:    
    RETLW b'01101111'
    ;RETLW b'00010000'
C8:
    RETLW b'01111111'
    ;RETLW b'00000000'
C7:
    RETLW b'00000111'
    ;RETLW b'01111000'
C6:
    RETLW b'01111101'
    ;RETLW b'00000010'
C5:
    RETLW b'01101101'
    ;RETLW b'00010010'
C4:
    RETLW b'01100110'  
    ;RETLW b'00011001'
C3:
    RETLW b'01001111'
    ;RETLW b'00110000'
C2:
    RETLW b'01011011'
    ;RETLW b'00100100'
C1:					
    RETLW b'00000110'
    ;RETLW b'01111001'
C0:					
    RETLW b'00111111'
    ;RETLW b'01000000'
```
Si la variable de unidades de segundo es cero, se brinca a la rutina para regresar el valor a 9, donde después se trae la variable de las decenas de segundo; si no es cero, se decrementa y se regresa a la rutina `SHOW`. Si es cero, se brinca a la rutina para regresar el valor a 5. Aquí se trae la variable de minutos y si no es cero, se decrementan y regresa a `SHOW`. Si es cero, se llama a la rutina correspondiente de que el tiempo se acabó, donde todas las variables se ponen a cero y se manda a todos los puertos el código del número cero a todos los displays. Después de esto, el programa regresa a la rutina `WAITING` para ejecutarse de nuevo.
```
RET_9:
    MOVLW 0x09
    MOVWF SEGU
    
    MOVF  DECA, W
    BZ	  RET_5
    
    DECF  DECA
    GOTO  SHOW

RET_5:
    MOVLW 0x05
    MOVWF DECA
    
    MOVF  MINU, W
    BZ	  ZEROS
    
    DECF  MINU
    GOTO  SHOW
    
ZEROS:
    MOVLW	0x00
    MOVWF	DECA
    MOVLW	0x00
    MOVWF	SEGU
    MOVLW       b'00111111'
    MOVWF	PORTA
    MOVWF	PORTB
    MOVWF	PORTD
    GOTO	WAITING
```

# **Resultados**
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje ensamblador. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento antes de armarlo en físico. Esto gracias a que en _Proteus_ se puede añadir el microcontrolador a un circuito para simular su funcionamiento real.

Para armar el circuito completo se utilizó el PIC18F4550, resistencias de 10K ohms, de 50 ohms, 1 LED, 3 push buttons, 3 displays de 7 segmentos y la representación de una fuente de voltaje de 5V para simular la señal en ALTO.

El esquemático del circuito se ve así:
![](https://github.com/dafsgit/Microcontrollers-PI1/blob/main/images/circuito.png)

Una vez que se verificó que los tiempos fueran muy similares a la realidad, el circuito se armó en físico, programando el PIC18F4550 con ayuda del Pickit 3 y MPLAB X IPE. El vídeo del funcionamiento se puede encontrar dando clic [AQUÍ](https://youtu.be/vdjcM_5xOak).

El circuito físico armado se ve así:
![](https://github.com/dafsgit/Microcontrollers-PI1/blob/main/images/circuito_fisico.jpeg)

1) ¿Cómo garantizas que los retardos son de aproximadamente 1 segundo?
Lo comprobamos al correr un temporizador de celular al mismo tiempo que el circuito construido. El desfase fue de aproximadamente 0.5 segundos por minuto, lo que equivale a un porcentaje de error de 0.83%.

2) Presenta el diagrama de flujo del programa desarrollado

![](https://github.com/dafsgit/Microcontrollers-PI1/blob/main/images/df.png)

# **Conclusiones**

Notamos que para este programa iban a ser necesarias varias variables, el mejor ejemplo de esto son los display, cuyas cuentas iban a ser únicas y por ende debía crearse una variable para cada una, o bien para cada display. Eventualmente a estas variables se les restó un número a forma de switch para decidir el caso a aplicar y mostrar ese número.

También fueron necesarias varias subrutinas, pues la complejidad del programa aumentó a comparación de las prácticas anteriores. Si bien pudimos reutilizar parte del código y lógica que habíamos diseñado anteriormente, fue necesario integrarlo todo junto con las adiciones necesarias en ambas partes (tanto lógica como código). Esto último siendo por supuesto lo más retador del proyecto.

La mayor parte del trabajo fue hecho de manera remota: el código y la simulación en Proteus. La parte física fue hecha en su mayoría en el laboratorio, principalmente fue de gran utilidad el poder medir los periodos de las señal en los cambios presentados por el display, de esta forma logramos ser obtener tiempos más precisos.

De los tres párrafos anteriores concluimos tres aspectos principales:
   1) La reutilización de código es de gran ayuda, además de ahorrar una gran cantidad de tiempo
   2) Con bases lógicas de otros proyectos podemos generar programas más complejos
   3) Es importante dividir el trabajo tanto remoto como físico (de laboratorio) inteligentemente, de forma que se pueda sacar el mayor provecho de        los aparatos que se encuentran en el laboratorio