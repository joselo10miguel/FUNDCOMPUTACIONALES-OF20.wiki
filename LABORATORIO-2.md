                   #           Tarea 

•Nombre : Joselito Miguel Ordoñez Sanmartim
•Paralelo:”A”
•Tema: Consulta e investigacion.

•# Sistema de numeración

Un sistema de numeración es un conjunto de símbolos y reglas de generación que permiten construir todos los números válidos. Un sistema de numeración puede representarse como: o N=(S,R) donde: . N=Es el sistema de numeración considerado (p.ej. decimal, binario, hexadecimal, etc.). • S=Es el conjunto de símbolos permitidos en el sistema. En el caso del sistema decimal son {0,1,...9}; en el binario son {0,1}; en el octal son {0,1,...7}; en el hexadecimal son {0,1,...9,A,B,C,D,E,F}. • R= Son las reglas que nos indican qué números y qué operaciones son válidos en el sistema, y cuáles no. En un sistema de numeración posicional las reglas son bastante simples, que la numeración romana requiere reglas algo más elaboradas.
•CONVERSIÓN DE DECIMAL (CON DECIMALES) A BINARIO

    El proceso de convertir un número decimal con decimales a binario es casi idéntico al pasaje sin decimales. Para llevar a cabo esta conversión debemos:
    Se transforma la parte entera a binario (este paso es el que venimos haciendo cuando tenemos números sin decimales)
    Ahora, se transforma la parte fraccionaria. Al contrario de la parte entera, ahora debemos multiplicar por 2. Si el resultado que obtenemos es mayor o igual a 1 se anotará como un 1 (uno) en binario, de lo contrario, si es menor, se anotará un 0 (cero). Por último, luego de realizar ambas multiplicaciones, se juntarán los números obtenidos en orden.

EJEMPLO 1

• 0,8125 (decimal) • 0,8125 x 2 = 1,625 (1 en binario) • 0,625 x 2 = 1,25 (1 en binario) • 0,25 multiplicado entre 2 da como resultado 0,5 (0 en binario) • 0,5 multiplicado entre 2 da como resultado 1,0 (1 en binario) En orden el resultado es 1101, por lo tanto 0,8125 es 0,1101 en binario
EJEMPLO 2

3,25 (decimal) Primero, calculamos la parte entera (3) que como bien ya sabemos, es 11 en binario. • 0,25 multiplicado entre 2 da como resultado 0,5 (0 en Qbinario) • 0,5 multiplicado entre 2 da como resultado 1,0 (1 en binario)

= 11,0100 (completamos con 0 hasta llegar siempre a 4 números binarios).
• Convertir de binario a decimal

Si tenemos el número binario 1000011011 y queremos saber cuál es su equivalente en la notación decimal, debemos escribir las potencias de dos. De derecha a izquierda, comenzamos por 20, luego 21, 22, 23…y así sucesivamente. Es importante recordar que empezamos por la derecha, o sea, en el orden inverso de la lectura tradicional. Para que nos sea más fácil el cálculo, es recomendable escribir también el valor de cada potencia, es decir, 20=1, luego 21=2, 22=4, 23=8, etc. El segundo paso es escribir debajo el número binario, colocando cada cifra en el valor correspondiente de la potencia de dos. Acto y seguido, sumamos solamente las potencias de dos que tienen valor 1, pues la que tienen valor 0 suman exactamente eso, 0. De esta manera, encontramos que las potencias que tienen valor 1 en este ejemplo son 29, 24, 23, 21 y 20. Sumamos los valores correspondientes de estas potencias: 512+16+8+2+1 y el resultado de esta suma es el número decimal correspondiente. En este caso, el número binario 1000011011 es igual al número decimal 539.
Operaciones con números binarios
• Suma de números Binarios

Las posibles combinaciones al sumar dos bits son Ejemplo 1

    • 0 + 0 = 0
    • 0 + 1 = 1
    • 1 + 0 = 1
    • 1 + 1 = 10 Ejemplo 2

        100110101

            11010101
        ———————————
        1000001010 Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este "1" se llama arrastre). A continuación se suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta terminar todas la columnas (exactamente como en decimal).

•Resta de números binarios

El algoritmo de la resta en binario es el mismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es más sencilla. Los términos que intervienen en la resta se llaman minuendo, sustraendo y diferencia. Ejemplo 1 Ejemplo 2

    17 - 10 = 7 (2=345) * 217 - 171 = 46 (3=690)

        10001                       *     11011001    

        -01010 * -10101011
        —————— * —————————
        01111 * 00101110

•Producto de números binarios

El algoritmo del producto en binario es igual que en números decimales; aunque se lleva cabo con más sencillez, ya que el 0 multiplicado por cualquier número da 0, y el 1 es el elemento neutro del producto. Ejemplo 1 Ejemplo 2 *10110 por 1001: *1010 por 10
* 10110 101 * X 1001 x 10 .

    —————————
        10110 000
        * 00000 . 101 . * 00000 1010 * 10110
        * —————————
        * 11000110

•División de números binarios

La división en binario es similar a la decimal, la única diferencia es que a la hora de hacer las restas, dentro de la división, estas deben ser realizadas en binario. Por ejemplo, vamos a dividir 100010010 (274) entre 1101 (13): Ejemplo 1

    100010010 |1101

            ——————

        0000 010101
    ———————
    10001
        1101
    ———————
    01000
        0000
    ———————
    10000
        1101
    ———————
    00111
        0000
    ———————

     01110

    - 1101

    ———————

     00001

