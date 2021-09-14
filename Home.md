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

 5) Resistencias de 1k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.
 

# **Descripción**


### _¿Cómo lo hace?_


# **Resultados**
1.¿Cómo garantizas que los retardos son de aproximadamente 1 segundo?
2. Presenta el diagrama de flujo del programa desarrollado

# **Conclusiones**

Notamos que para este programa iban a ser necesarias varias variables, el mejor ejemplo de esto son los display, cuyas cuentas iban a ser únicas y por ende debía crearse una variable para cada una, o bien para cada display. Eventualmente a estas variables se les restó un número a forma de switch para decidir el caso a aplicar y mostrar ese número.

También fueron necesarias varias subrutinas, pues la complejidad del programa aumentó a comparación de las prácticas anteriores. Si bien pudimos reutilizar parte del código y lógica que habíamos diseñado anteriormente, fue necesario integrarlo todo junto con las adiciones necesarias en ambas partes (tanto lógica como código). Esto último siendo por supuesto lo más retador del proyecto.

La mayor parte del trabajo fue hecho de manera remota: el código y la simulación en Proteus. La parte física fue hecha en su mayoría en el laboratorio, principalmente fue de gran utilidad el poder medir los periodos de las señal en los cambios presentados por el display, de esta forma logramos ser obtener tiempos más precisos.

De los tres párrafos anteriores concluímos tres aspectos principales:
   1) La reutilización de código es de gran ayuda, además de ahorrar una gran cantidad de tiempo
   2) Con bases lógicas de otros proyectos podemos generar programas más complejos
   3) Es importante dividir el trabajo tanto remoto como físcio (de laboratorio) inteligentemente, de forma que se pueda sacar el mayor provecho de        los aparatos que se encuentran en el laboratorio