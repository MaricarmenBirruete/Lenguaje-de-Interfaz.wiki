## **2.1 Ensamblador (y ligador) a utilizar**

**Turbo Assembler**

Turbo Assembler o TASM es un ensamblador desarrollado por Borland el cual además de permitir ensamblar código MASM (Microsoft Macro Assembler) en su modo de compatibilidad, es capaz de soportar programación orientada a objetos desde la versión 3.0 y de generar código para 16 o 32 bits.

La característica más importante de Turbo Assembler es que es compatible con lenguajes de alto nivel, por ejemplo: Turbo Pascal, Turbo Basic, Turbo C, Turbo C++.

**Turbo Linker**

Turbo Linker o T-Link es el enlazador (ligador) incluido con Turbo Assembler, el cual se encarga de generar el código ejecutable a partir del código objeto generado por TASM.

## **2.2 Ciclos numéricos**

Un ciclo, conocido también como iteración, es larepetición de un proceso un cierto número de veceshasta que alguna condición se cumpla. En estos ciclosse utilizan los brincos condicionales basados en elestado de la bandera.

Como en cualquier otro lenguaje de programación, hay ocasiones en las que es necesario hacer que el programa no siga una secuencia lineal, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa, es para esto que se utilizan los ciclos.

Los ciclos predefinidos de ensamblador son los siguientes:

**LOOP:**

Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

Ejemplo:

mov cx,25 :    Número de veces que se repetirá el ciclo, en este caso 25.
ciclo:  Etiqueta que se utilizará como referencia para el ciclo loop.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loop:  Ciclo loop que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero.

**LOOPE:**

Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

Ejemplo:

ciclo: Etiqueta que se utilizará como referencia para el ciclo loope.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loope: Ciclo loope que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a uno.

**LOOPNE:**

Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loope.

Ejemplo:

ciclo: Etiqueta que se utilizará como referencia para el ciclo loopne.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loopne: Ciclo loopne que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a cero.

**LOOPZ:**

Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

Ejemplo:

ciclo: Etiqueta que se utilizará como referencia para el ciclo loopz.
int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loopz: Ciclo loopz que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a uno.

**LOOPNZ:**

Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loopz.

Ejemplo:

ciclo: Etiqueta que se utilizará como referencia para el ciclo loopnz.
int 21h: Instrucción contenida dentro del ciclo.
loopnz: Ciclo loopnz que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a cero.

![](https://i.ytimg.com/vi/yPwnf_TvCHk/maxresdefault.jpg)


## **2.3 Captura básica de cadenas**

Dentro del lenguaje ensamblador no existe el tipo de dato cadena (string en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.

El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:

**MOVSB:**

Mueve un byte desde una localidad de memoria hasta otra.

**MOVSW:**

Mueve una palabra desde una localidad de memoria hasta otra.

**LODSB:**

Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.

**LODSW:**

Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.

Ejemplo:

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/captura.png)

## **2.4 Comparación y prueba**

La comparación y prueba son instrucciones especiales con las que cuenta el microprocesador, estas son CMP y TEST respectivamente.

**Comparación (CMP):**

Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.

Ejemplo:

CMP ah,10h: Compara el valor almacenado en el registro ah con el valor 10 hexadecimal.

**Prueba (TEST):**

Verifica que los valores que se le introduzcan como parámetros sean iguales relizando la operación lógica AND, no almacena ningún resultado pero modifica banderas según sea necesario.

Ejemplo:
TEST al, 1: Verifica que el valor almacenado en al sea 1.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/958ca-captura.png?w=660&zoom=2)

## **2.5 Saltos**

Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: condicionales e incondicionales.

Saltos Incondicionales:

Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

También se puede contar como un salto incondicional la instrucción CALL, la cual llama una procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inicio la llamada a procedimiento, pero eso se ve con más detalle en la sección 3.1.

Ejemplo:

Salto: Etiqueta a la que se hará referencia para el salto incondicional.
JMP Salto: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto.
Saltos Condicionales:

Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto, los saltos condicionales son los siguientes:

JA (Jump if Above):

Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).

JAE (Jump if Above or Equal):

Salta cuando el valor es superior o igual, su condición es equivalente al salto JNB (Jump if Not Below).

JB (Jump if Below):

Salta cuando el valor es menor, su condición es equivalente al salto JNAE (Jump if Not Above or Equal).

JBE (Jump if Below or Equal):

Salta cuando el valor es menor o igual, su condición es equivalente al salto JNA (Jump if Not Above).

JE (Jump if Equal):

Salta cuando el valor es igual.

JZ (Jump if Zero):

Salta cuando el valor es cero.

JNE (Jump if Not Equal):

Salta cuando el valor no es igual.

JNZ (Jump if Not Zero):

Salta cuando el valor no es cero.

JG (Jump if Greater):

Salta cuando el valor es mayor, su condición es equivalente al salto JNLE (Jump if Not Less or Equal).

JGE (Jump if Greater or Equal):

Salta cuando el valor es mayor o igual, su condición es equivalente al salto JNL (Jump if Not Less).

JL (Jump if Less):

Salta cuando el valor es menor, su condición es equivalente al salto JNGE (Jump if Not Greater or Equal).

JLE (Jump if Less or Equal):

Salta cuando el valor es menor o igual, su condición es equivalente al salto JNG (Jump if Not Greater).

Ejemplo:

Salto:  Etiqueta a la que se hará referencia para el salto condicional.
CMP al, bl: Comparación entre el valor almacenado en al y el almacenado en bl.
JG Salto: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto si el valor de al es mayor al de bl.

## **2.6 Ciclos condicionales**

Los ciclos condicionales también se pueden implementar en lenguaje ensamblador mediante el uso de las instrucciones de salto condicional. Estas instrucciones permiten saltar a una dirección específica en el programa dependiendo de una condición que se evalúa en tiempo de ejecución.

La estructura básica de un ciclo "while" en lenguaje ensamblador es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222527824-5a9968b5-c24c-4073-9cec-5400a5d85804.png)

En este caso, la etiqueta "while" se refiere al inicio del ciclo. El conjunto de instrucciones que se encuentran debajo de la etiqueta se ejecutarán mientras la condición sea verdadera. La instrucción "cmp" compara el valor de "ax" con 5 y la instrucción "jle" salta a la etiqueta "while" si "ax" es menor o igual a 5.

El ciclo "for" en lenguaje ensamblador se puede implementar utilizando una estructura similar, pero con la ayuda de un contador. Por ejemplo:

![image](https://user-images.githubusercontent.com/111895496/222527938-dc9886c1-3509-4a39-982f-677647c51ab9.png)

En este caso, la instrucción "mov" inicializa el contador "cx" en 5. El conjunto de instrucciones que se encuentran debajo de la etiqueta "for" se ejecutarán mientras el contador sea diferente de cero. La instrucción "loop" decrementa el contador y salta a la etiqueta "for" si el contador no es cero.

## **2.7 Incremento y decremento**

En lenguaje ensamblador, el incremento y el decremento se realizan utilizando las instrucciones "inc" y "dec", respectivamente. Estas instrucciones modifican el valor de un registro o de una posición de memoria en una unidad.

La instrucción "inc" se utiliza para incrementar el valor de un registro o de una posición de memoria en una unidad.

Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222528438-7bbeaa4b-9ebb-442f-b69d-753b411c4f77.png)

Por ejemplo, para incrementar el valor del registro "ax", se puede utilizar la siguiente instrucción:

![image](https://user-images.githubusercontent.com/111895496/222528559-61fb947c-5ddf-4736-8ed4-7623baa2b3c1.png)

La instrucción "dec", por otro lado, se utiliza para decrementar el valor de un registro o de una posición de memoria en una unidad.

![image](https://user-images.githubusercontent.com/111895496/222528691-aaa171d2-66a7-4b77-a804-af1591c763e7.png)

Para decrementar el valor de una posición de memoria, se debe especificar la dirección de memoria entre corchetes:

![image](https://user-images.githubusercontent.com/111895496/222528806-fcaa4f22-b7b1-47a9-936a-cc95a04d441b.png)

En este caso, la instrucción decrementará el valor de la posición de memoria apuntada por el registro "si".

## **2.8 Captura de cadenas con formato**

En lenguaje ensamblador, la captura de cadenas con formato se realiza mediante la función "scanf". Esta función permite leer una cadena de caracteres desde la entrada estándar y almacenarla en una variable en formato ASCII.

La sintaxis de la función "scanf" es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222529297-9c1a8232-0e01-40f8-afd8-097c4ccee630.png)

En esta sintaxis, "formato" es una cadena de caracteres que especifica el tipo de datos que se espera leer y "direccion_variable" es la dirección de memoria de la variable en la que se almacenará el valor leído. El formato utilizado en "scanf" es similar al utilizado en el lenguaje de programación C.

## **2.9 Instrucciones aritméticas**

El lenguaje ensamblador cuenta con un conjunto de instrucciones aritméticas que permiten realizar operaciones matemáticas como suma, resta, multiplicación y división. Estas instrucciones operan directamente sobre los registros de la CPU o sobre las posiciones de memoria especificadas.

Suma: la instrucción "add" se utiliza para sumar dos valores. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222530366-ffdc1639-2d27-4c1b-9d6d-8248e71ed6c4.png)

Por ejemplo, para sumar el valor del registro "ax" y el valor del registro "bx" y almacenar el resultado en "ax", se puede utilizar la siguiente instrucción:

![image](https://user-images.githubusercontent.com/111895496/222530603-b70be5b7-c64d-4028-9e22-20d1e6e7aa2e.png)

Resta: la instrucción "sub" se utiliza para restar dos valores. Su sintaxis es similar a la de "add":

![image](https://user-images.githubusercontent.com/111895496/222530428-2f242bbc-affe-4079-b120-4e585cbb7657.png)

Multiplicación: la instrucción "mul" se utiliza para multiplicar dos valores sin signo. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222530502-627c4785-c806-42ba-b030-c4da1bd9c6fc.png)

La instrucción "mul" multiplica el valor del registro "ax" por el valor especificado en "origen" y almacena el resultado en los registros "dx" y "ax".

División: la instrucción "div" se utiliza para dividir dos valores sin signo. Su sintaxis es similar a la de "mul":

![image](https://user-images.githubusercontent.com/111895496/222530823-a7fdfbe4-a50f-4850-89e7-670625e62d42.png)

La instrucción "div" divide el valor de los registros "dx" y "ax" por el valor especificado en "origen" y almacena el resultado en "ax" y el residuo en "dx". Por ejemplo, para dividir el valor de "ax" entre el valor de la posición de memoria apuntada por "bx" y almacenar el cociente en "ax" y el residuo en "dx", se puede utilizar la siguiente instrucción:

![image](https://user-images.githubusercontent.com/111895496/222530925-95a533e5-6220-477d-be1b-1ceaf731610a.png)

Al igual que en el caso de "mul", se utiliza la palabra clave "byte ptr" para indicar que se leerá un byte de la posición de memoria apuntada por "bx".

## **2.10 Manipulación de la pila**

La pila es una estructura de datos utilizada por la CPU para almacenar temporalmente valores y direcciones de retorno durante la ejecución de un programa. En lenguaje ensamblador, la manipulación de la pila se realiza mediante un conjunto de instrucciones específicas que permiten añadir o retirar elementos de la misma.

**Push:** la instrucción "push" se utiliza para añadir un valor o una dirección de retorno a la pila. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222531799-b5c96d22-e82c-4c08-afb0-527b45e08dcd.png)

**Pop:** la instrucción "pop" se utiliza para retirar un valor de la pila y almacenarlo en un registro o en una posición de memoria. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222531912-4eb5e8f7-c47a-449f-be15-beb9df5ef3d0.png)

Espacio de pila: la instrucción "sub" se utiliza para reservar un espacio en la pila. Su sintaxis es similar a la de "add":

![image](https://user-images.githubusercontent.com/111895496/222532100-ef59e7ed-00c8-4ada-a3ec-1309a64fca23.png)

Por ejemplo, para reservar un espacio de 16 bytes en la pila, se puede utilizar la siguiente instrucción:

![image](https://user-images.githubusercontent.com/111895496/222532174-652e4c10-8cf6-4ba2-9709-40849e89a6de.png)

Restaurar el espacio de la pila: la instrucción "add" se utiliza para restaurar el espacio de la pila. Su sintaxis es similar a la de "sub":

![image](https://user-images.githubusercontent.com/111895496/222532315-64b1dd2b-a803-4694-a4ac-a344a95feb65.png)

## **2.11 Obtención de cadena con representación decimal**

En lenguaje ensamblador, para obtener una cadena con la representación decimal de un número, se puede seguir el siguiente procedimiento:

1. Guardar el número en un registro o en la memoria.
2. Dividir el número por 10 y guardar el resto en un registro o en la memoria.
3. Dividir el número por 10 de nuevo y guardar el resto en otro registro o en la memoria.
4. Repetir el paso anterior hasta que el número se haya dividido completamente y se haya obtenido un resto de cero.
5. Convertir cada resto obtenido en el paso anterior en su correspondiente carácter ASCII de la representación decimal (por ejemplo, el resto 0 se convierte en el carácter '0', el resto 1 se convierte en el carácter '1', y así sucesivamente).
6. Concatenar los caracteres obtenidos en el paso anterior en una cadena, comenzando desde el último carácter obtenido hasta el primer carácter obtenido.
7. La cadena resultante es la representación decimal del número original.

A continuación se muestra un ejemplo de código en ensamblador x86 para obtener la representación decimal de un número en el registro eax y almacenarla en una cadena en la memoria:

![image](https://user-images.githubusercontent.com/111895496/222533254-9de9801f-8e8e-4d50-8884-6d5fcfea8afd.png)

En este ejemplo, la cadena resultante se almacena en la variable buffer en la sección de datos del programa. El puntero a esta cadena se carga en el registro ecx, y la posición actual en la cadena se mantiene en el registro edx. Cada vez que se divide el número en eax por 10, el resto se convierte en un carácter ASCII decimal y se almacena en la posición actual de la cadena en ecx+edx. Después de cada división, la posición actual se incrementa en 1 en edx. Cuando se ha obtenido un resto de cero, la cadena resultante se ha construido y se puede imprimir usando la syscall write. Finalmente, el programa

## **2.12 Instrucciones lógicas**

En lenguaje ensamblador, las instrucciones lógicas son aquellas que realizan operaciones lógicas bit a bit sobre los datos. Estas instrucciones se utilizan con frecuencia en programación de sistemas y programación de bajo nivel para manipular datos a nivel de bits. Las principales instrucciones lógicas son las siguientes:

AND: La instrucción AND realiza una operación lógica AND bit a bit entre dos operandos y almacena el resultado en el primer operando. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222533621-71f0f262-916d-4147-8d7a-1c6537449300.png)

OR: La instrucción OR realiza una operación lógica OR bit a bit entre dos operandos y almacena el resultado en el primer operando. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222533657-ce49b412-e61b-4491-92b2-df3a767e3fb9.png)

XOR: La instrucción XOR realiza una operación lógica XOR bit a bit entre dos operandos y almacena el resultado en el primer operando. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222533696-3b9d1a01-933f-40f0-b830-9744111aa22e.png)

NOT: La instrucción NOT realiza una operación lógica NOT bit a bit sobre un operando y almacena el resultado en el mismo operando. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222533736-6c6895d3-3b9b-4e15-b3a8-7ee08ca5f372.png)

TEST: La instrucción TEST realiza una operación lógica AND bit a bit entre dos operandos, pero no almacena el resultado. En su lugar, actualiza los bits de estado del procesador (el registro FLAGS) para indicar si los bits que se establecen en el segundo operando también están establecidos en el primer operando. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222533782-1a21bf52-7928-4907-9f8a-35b68e96736d.png)

Estas son las principales instrucciones lógicas en lenguaje ensamblador. Estas instrucciones se pueden combinar con otras instrucciones para realizar operaciones más complejas en los datos, y son muy útiles para trabajar con datos a nivel de bits.

## **2.13 Desplazamiento y rotación**

Las instrucciones de desplazamiento y rotación permiten mover los bits de una palabra de datos hacia la izquierda o hacia la derecha, o rotarlos hacia la izquierda o hacia la derecha. Estas instrucciones son útiles para trabajar con datos a nivel de bits y para realizar operaciones aritméticas y lógicas complejas.

Las instrucciones de desplazamiento desplazan los bits de una palabra de datos hacia la izquierda o hacia la derecha, rellenando los bits vacíos con ceros. Las instrucciones de rotación también desplazan los bits, pero en lugar de llenar los bits vacíos con ceros, mueven los bits que se desplazan al final de la palabra a la posición inicial de la palabra.

Las instrucciones de desplazamiento y rotación más comunes son las siguientes:

**Desplazamiento a la izquierda (SHL o SAL):** La instrucción SHL (o SAL) desplaza los bits de una palabra de datos hacia la izquierda y rellena los bits vacíos con ceros. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222534270-4bfda168-afa8-4f87-8522-ca307124726f.png)

Donde destino es el operando que se va a desplazar y count es la cantidad de bits que se van a desplazar. Por ejemplo, la instrucción SHL AX, 1 desplaza los bits del registro AX hacia la izquierda en una posición y rellena el bit vacío con cero.

**Desplazamiento a la derecha (SHR):** La instrucción SHR desplaza los bits de una palabra de datos hacia la derecha y rellena los bits vacíos con ceros. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222534334-f8c37612-fd1c-420a-829c-b724d7ea93dc.png)

Donde destino es el operando que se va a desplazar y count es la cantidad de bits que se van a desplazar. Por ejemplo, la instrucción SHR AX, 1 desplaza los bits del registro AX hacia la derecha en una posición y rellena el bit vacío con cero.

**Rotación a la izquierda (ROL):** La instrucción ROL rota los bits de una palabra de datos hacia la izquierda, moviendo los bits que se desplazan al final de la palabra a la posición inicial de la palabra. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222534466-b48ad738-bc8f-4912-8513-fe07fd6e5d0a.png)

Donde destino es el operando que se va a rotar y count es la cantidad de bits que se van a rotar. Por ejemplo, la instrucción ROL AX, 1 rota los bits del registro AX hacia la izquierda en una posición y mueve el bit que se desplaza al final de la palabra a la posición inicial de la palabra.

**Rotación a la derecha (ROR):** La instrucción ROR rota los bits de una palabra de datos hacia la derecha, moviendo los bits que se desplazan al final de la palabra a la posición inicial de la palabra. Su sintaxis es la siguiente:

![image](https://user-images.githubusercontent.com/111895496/222534600-da988432-7ba8-4aa0-9225-eba5e84ab92a.png)

Donde destino es el operando que se va a rotar y count es la cantidad de bits que se van a rotar.

## **2.14 Obtención de una cadena con la representación hexadecimal**

La obtención de una cadena con la representación hexadecimal de un valor numérico se puede realizar de diferentes maneras dependiendo de la arquitectura del procesador y del ensamblador utilizado.

A modo de ejemplo, en la arquitectura x86 y utilizando el ensamblador NASM, se podría realizar de la siguiente manera:

![image](https://user-images.githubusercontent.com/111895496/224381483-27c8651a-6722-4fef-bf9e-950054bf7d2b.png)

Este ejemplo toma un valor numérico de 16 bits definido en la sección .data y lo convierte a una cadena con la representación hexadecimal, utilizando operaciones aritméticas y la pila para almacenar los dígitos. Cabe destacar que esta es solo una posible implementación y puede variar según la arquitectura del procesador y el ensamblador utilizado.

## **2.15 Captura y almacenamiento de datos numéricos**

la captura y almacenamiento de datos numéricos puede variar según la arquitectura del procesador y el ensamblador utilizado. Se presentan algunos ejemplos de cómo se podría realizar en la arquitectura x86 y utilizando el ensamblador NASM:

Captura de un número entero de 16 bits desde el teclado y almacenamiento en una variable:

![image](https://user-images.githubusercontent.com/111895496/224382022-37450291-d9cb-4bd6-b00e-dc6b8c4f412b.png)

En este ejemplo, se utiliza la función de interrupción 0x10 con el valor 0x0A para leer una cadena desde el teclado y almacenarla en la dirección de memoria indicada por el registro dx, que contiene la dirección de memoria de la variable 'numero'. Posteriormente, se mueve el valor almacenado en la dirección de memoria de 'numero' a un registro de 16 bits para su posterior procesamiento.

* Captura de un número entero de 32 bits desde el teclado y almacenamiento en una variable:

![image](https://user-images.githubusercontent.com/111895496/224382210-ad248f52-6c52-43da-b52e-236ad09293d2.png)

En este ejemplo, se utiliza la función de interrupción 0x10 con el valor 0x0A para leer una cadena desde el teclado y almacenarla en la dirección de memoria indicada por el registro edx, que contiene la dirección de memoria de la variable 'numero'. Posteriormente, se mueve el valor almacenado en la dirección de memoria de 'numero' a un registro de 32 bits para su posterior procesamiento.

Cabe destacar que la captura y almacenamiento de datos numéricos puede variar según la arquitectura del procesador y el ensamblador utilizado, por lo que es importante consultar la documentación correspondiente para realizar la implementación adecuada.

## **2.16 Operaciones básicas sobre archivos de disco**

Las operaciones básicas sobre archivos de disco se realizan utilizando interrupciones del sistema operativo. Aquí hay algunas operaciones comunes:

**Abrir un archivo:**

Para abrir un archivo, se utiliza la interrupción 21h con el subfunción 3Dh. El nombre del archivo y el modo de acceso (lectura, escritura, etc.) se pasan como parámetros. El descriptor de archivo se devuelve en el registro AX.

**Leer desde un archivo:**

Para leer desde un archivo, se utiliza la interrupción 21h con el subfunción 3Fh. El descriptor de archivo y el búfer de destino se pasan como parámetros. El número de bytes leídos se devuelve en el registro AX.

**Escribir en un archivo:**

Para escribir en un archivo, se utiliza la interrupción 21h con el subfunción 40h. El descriptor de archivo y el búfer de origen se pasan como parámetros. El número de bytes escritos se devuelve en el registro AX.

**Cerrar un archivo:**

Para cerrar un archivo, se utiliza la interrupción 21h con el subfunción 3Eh. El descriptor de archivo se pasa como parámetro.

![image](https://user-images.githubusercontent.com/111895496/224604530-27c14358-d4b1-4273-b483-caa1031acbaa.png)

Este ejemplo abre el archivo "archivo.txt" en modo de lectura, lee hasta 100 bytes del archivo en el búfer "buffer", cierra el archivo y sale del programa.
