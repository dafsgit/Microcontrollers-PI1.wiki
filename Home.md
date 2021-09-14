# **Resumen**


# **Conceptos básicos**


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