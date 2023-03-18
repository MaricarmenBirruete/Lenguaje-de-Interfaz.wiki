## **PRACTICA No 1**

https://youtu.be/y8MG8ZsPxcA

[PRACTICA 1 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10964423/PRACTICA.1.U2.pdf)

**Resumen**

Se realizó un medio sumador simulando compuertas lógicas en Minecraft con redstone y antorchas del mismo material y comprobando su funcionamiento con una tabla de verdad.

**Objetivo**

El objetivo de esta práctica es conocer el funcionamiento de las compuertas lógicas construyendo un medio sumador en Minecraft.

**Introducción**

Un medio sumador es un tipo de sumador, un circuito electrónico que realiza la suma de números. La mitad del sumador es capaz de sumar dos dígitos binarios simples y proporcionar el resultado más un valor de acarreo. Tiene dos entradas, llamadas A y B, y dos salidas S (sum) y C (carry). La representación común utiliza una puerta lógica XOR y una puerta lógica AND. Para comprender mejor su funcionamiento, en la presente practica se construirá el medio sumador utilizando componentes de Minecraft para simular las compuertas y salidas de este circuito.

**Metodología**

**Compuerta XOR**

![image](https://user-images.githubusercontent.com/111895496/224905106-56e6bb8a-fc39-4cf2-af73-719b0b479029.png)
 
**Compuerta AND**

![image](https://user-images.githubusercontent.com/111895496/224905139-313d53bd-302b-41eb-acb8-f97f9ed402bb.png)

Materiales y componentes utilizados:

•	Polvo de redstone, repetidores de redstone y antorchas de redstone.

•	Dos palancas.

•	Bloques de cualquier tipo.

•	1 compuerta XOR

•	1 compuerta AND.

Una vez construidas las compuertas utilizando los materiales y componentes que involucran al redstone, nos apoyamos con las palancas para simular la entrada de 1's y 0's en nuestro medio sumador. Al ir introduciendo estos valores podremos ver las salidas como "sum" y "carry" al ver la reacción en los componentes utilizados como salidas (un pistón y lámparas de redstone en este caso). Siguiendo la guía de la tabla de verdad en la siguiente imagen, el pistón se activará cuando se introduzca POR LO MENOS un 1 en las entradas del sumador. Por otro lado, la lampará de redstone se activará SOLAMENTE si se introducen dos 1's en ambas entradas del sistema, de lo contrario no encenderá. Si tenemos dos 0's como entrada ninguna de las salidas mostrará cambios. Su explicación es bastante sencilla guiándonos con la tabla de verdad, para analizar más a fondo el funcionamiento puedes checar el vídeo explicativo anexado en las referencias de esta práctica.

![image](https://user-images.githubusercontent.com/111895496/224905186-3fffe6c6-8340-4693-a84e-32da8502f1ca.png)
 
**Resultados**

![image](https://user-images.githubusercontent.com/111895496/224905276-a6a20d23-93f0-4a81-93f4-04d0097d4677.png)

**Análisis**

La práctica resulto ser exitosa al comprobar su correcto funcionamiento con la tabla de verdad perteneciente al medio sumador. 

**Conclusion**

En conclusión, esta practica fue un algo interesante ya que no había echo algo igual antes, se tuvo la oportunidad de conocer nuevas herramientas de apoyo para la creación del medio sumador.

**Referencias**

•	[Vídeo explicativo medio sumador](https://www.youtube.com/watch?v=D_j32KnxJsw)

•	Teja, R. (2021, 20 abril). Binary Adder and Subtractor. Electronics Hub. https://www.electronicshub.org/binary-adder-and-subtractor/

## **PRACTICA No 2 "HOLA MUNDO"**

[PRACTICA 2 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925354/PRACTICA.2.U2.pdf)

**RESUMEN**

Para esta práctica instalaremos la paquetería de ensamblador en Linux y crearemos nuestro primer “Hola Mundo” paso a paso usando este mismo lenguaje ensamblador.

**OBJETIVO**

El objetivo de esta práctica es conocer y ver cómo funciona el lenguaje Ensamblador, poder crear un “Hola Mundo” y explicar cómo se creó.

**INTRODUCCIÓN**

El programa "Hola Mundo" en ensamblador es un ejemplo básico de cómo imprimir un mensaje en la terminal de Linux utilizando llamadas al sistema. En este programa se utilizan varios registros para almacenar los argumentos necesarios para las llamadas al sistema. Es importante entender cada una de las instrucciones utilizadas para poder comprender cómo funciona el programa.

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/223852245-6bbe37d9-c6c4-4bc9-9993-ce5d63695ec3.png)

Podemos observar el código terminado y cada línea explica su funcionamiento.

![image](https://user-images.githubusercontent.com/111895496/223852343-e6e44b47-8863-4f4b-9888-63adf957b30c.png)
 
Buscamos el archivo creado y lo ejecutamos.

En cuanto a los registros utilizados

•**eax** se utiliza para almacenar el número de la llamada al sistema.
 
•**ebx** se utiliza para almacenar el descriptor de archivo y, en este caso, se utiliza para especificar la salida estándar. 

•**ecx** se utiliza para almacenar la dirección de memoria donde está almacenado el mensaje. 
•**edx** se utiliza para almacenar la longitud del mensaje.


**RESULTADOS**

Podemos observar que al teclear ./hola se ejecuta correctamente en “Hola Mundo!”

![image](https://user-images.githubusercontent.com/111895496/223852383-54be4694-668b-458c-8b57-b881cf40eeb5.png)

**ANÁLISIS**

Se observa que la practica termino satisfactoriamente al ver como se ejecuta el Hola Mundo en consola, así como decir que se hizo un excelente trabajo.

**CONCLUSIONES**

En conclusión, puedo decir que un programa tan sencillo nos deja gran sabor de boca ya que aprendí a utilizar un nuevo lenguaje.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## **PRACTICA No 3 "SUMA"**

[PRACTICA 3 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925410/PRACTICA.3.U2.pdf)

**RESUMEN**

Veremos operaciones en este caso una suma de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

**OBJETIVO**

El objetivo de esta practica es seguir conociendo el lenguaje ensamblador, realizar una suma de dos números y explicar el procedimiento.

**INTRODUCCIÓN**

En esta práctica, presentaremos un código en ensamblador para sumar dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la operación de suma. 

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/223854304-a8f1876b-bac8-4d35-b2b5-254f0344b2fd.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/111895496/223854350-67699c3f-44c0-4a1b-92ee-e75124456992.png)
 
Se crear el archivo y se ejecuta.

**RESULTADOS**

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.
 
![image](https://user-images.githubusercontent.com/111895496/223854436-621ca140-e54f-41fb-8759-554ba3bf89f0.png)

**ANÁLISIS**

La práctica finalizo correctamente. Como resultado, obtenemos la suma de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código

**CONCLUSIONES**

En conclusión, fue un poco complicado ya que está subiendo de nivel este lenguaje, pero en mi opinión vamos bien con el aprendizaje.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## **PRACTICA No 4 "RESTA"**

[PRACTICA 4 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925438/PRACTICA.4.U2.pdf)

**RESUMEN**

Veremos operaciones en este caso una resta de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

**OBJETIVO**

El objetivo de esta práctica es seguir conociendo el lenguaje ensamblador, realizar una resta de dos números y explicar el procedimiento.

**INTRODUCCIÓN**

En esta práctica, presentaremos un código en ensamblador para restar dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la operación de resta. 

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/223855263-f25fcb92-c749-46bb-955e-bc14ed46576f.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/111895496/223855163-4e47a31c-566a-41db-9ba6-0002724e269a.png)
 
Se crear el archivo y se ejecuta.

**RESULTADOS**

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/111895496/223855228-7f84cd1a-3821-4e68-96c5-de1998dae4d1.png)

**ANÁLISIS**

La práctica finalizo correctamente. Como resultado, obtenemos la resta de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código.

**CONCLUSIONES**

En conclusión, fue un poco complicado ya que está subiendo de nivel este lenguaje, pero en mi opinión vamos bien con el aprendizaje.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## **PRACTICA No 5 "MULTIPLICACION"**

[PRACTICA 5 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925504/PRACTICA.5.U2.pdf)

**RESUMEN**

Veremos operaciones en este caso una multiplicación de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

**OBJETIVO**

El objetivo de esta práctica es seguir conociendo el lenguaje ensamblador, realizar una multiplicación de dos números y explicar el procedimiento.

**INTRODUCCIÓN**

En esta práctica, presentaremos un código en ensamblador para multiplicar dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la multiplicación. 

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/223857304-3d3da8cb-dd48-4c8a-a485-a5f1e602f403.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/111895496/223857284-7d377506-4f41-4de0-af93-334de677f29f.png)

Se crear el archivo y se ejecuta.

**RESULTADOS**

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.
 
![image](https://user-images.githubusercontent.com/111895496/223857253-57819d21-9cb9-4095-9ea5-568c8d9dd802.png)

**ANÁLISIS**

La práctica finalizo correctamente. Como resultado, obtenemos la multiplicación de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código

**CONCLUSIONES**

En conclusión, fue un poco complicado ya que está subiendo de nivel este lenguaje, pero en mi opinión vamos bien con el aprendizaje, ha subido más las dificultad, pero esto esta interesante.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm



## **PRACTICA No 6 "DIVISION"**

[PRACTICA 6 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925533/PRACTICA.6.U2.pdf)

**RESUMEN**

Veremos operaciones en este caso una división de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

**OBJETIVO**

El objetivo de esta práctica es seguir conociendo el lenguaje ensamblador, realizar una división de dos números y explicar el procedimiento.

**INTRODUCCIÓN**

En esta práctica, presentaremos un código en ensamblador para dividir dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la división. 

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/223858333-e298dcb1-f80d-4fc1-8bae-825d8616491e.png)
 
Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/111895496/223858287-b7c558bf-099e-4b69-b581-4ce1396c46ff.png)

Se crear el archivo y se ejecuta.

**RESULTADOS**

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/111895496/223858233-19b93ee9-9e74-439b-ba7e-c5d8f8c74ebd.png)

**ANÁLISIS**

La práctica finalizo correctamente. Como resultado, obtenemos la división de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código.

**CONCLUSIONES**

En conclusión, fue un poco complicado ya que está subiendo de nivel este lenguaje, pero en mi opinión vamos bien con el aprendizaje, ha subido más las dificultad, pero esto está interesante.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## **PRACTICA No 7 "DESPLAZAMIENTO IZQUIERDA**

[PRACTICA 7 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925550/PRACTICA.7.U2.pdf)

**RESUMEN**

Esta práctica describe el procedimiento para crear un programa en ensamblador para desplazar un conjunto de datos hacia la izquierda. Se utilizo el comando **shl** para el desplazamiento hacia la izquierda.

**OBJETIVO**

El objetivo de esta práctica es explicar el proceso de cómo crear un programa en ensamblador para realizar un desplazamiento de conjuntos de datos hacia la izquierda.

**INTRODUCCIÓN**

El desplazamiento a la izquierda es una operación común en la programación de microcontroladores. Es una técnica que se utiliza para mover bits en una dirección determinada en la memoria.

**METODOLOGÍA**
  
![image](https://user-images.githubusercontent.com/111895496/223858869-38879f39-da9b-4fd0-8682-53122c377553.png)

Se observa el código finalizado.

![image](https://user-images.githubusercontent.com/111895496/223858886-7f1681b4-cfde-40c6-a717-006411ba80ba.png)

Se crea el archivo y se ejecuta. 

**RESULTADOS**

Al ejecutar correctamente el comando podemos observar que se ejecuta correctamente el código.
 
![image](https://user-images.githubusercontent.com/111895496/223858709-38c4073f-d02c-4264-b17e-af2c9ad4fc32.png)

**ANÁLISIS**

El análisis de los resultados mostró que el programa funciona correctamente y cumple con los requisitos establecidos.

**CONCLUSIONES**

En conclusión, el proceso de creación de un programa en ensamblador para desplazar los datos hacia la izquierda fue correctamente, con estas prácticas va subiendo mucho más el nivel y se puede aprender mucho más. 

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## **PRACTICA No 8 "DESPLAZAMIENTO DERECHA"**

[PRACTICA 8 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925576/PRACTICA.8.U2.pdf)

**RESUMEN**

En esta práctica hacemos uso del comando **shr** para realizar un desplazamiento hacia la derecha y así poder visualizar la impresión en consola.

**OBJETIVO**

El objetivo de esta practica es entender y comprender el funcionamiento de las operaciones de desplazamiento en lenguaje ensamblador para obtener valores con el comando **shr**.

**INTRODUCCIÓN**

El comando **shr** en Ensamblador es una instrucción que realiza un desplazamiento lógico hacia la derecha de los bits de un operando. Esto significa que los bits se mueven una cierta cantidad de posiciones hacia la derecha, y los bits menos significativos se pierden mientras que los más significativos se rellenan con ceros. El comando shr puede ser útil para realizar operaciones aritméticas como multiplicaciones o divisiones por potencias de dos.
Para comprender un poco mejor lo mencionado, en esta práctica vamos a hacer un programa en Ensamblador que desplace los bits hacia la derecha haciendo uso de un operando a desplazar y nuestro contador.

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/223859604-4c36418f-6075-447b-aeec-a177d0cb23f5.png)

Observamos el código terminado.

![image](https://user-images.githubusercontent.com/111895496/223859350-b1d4e63e-1d7f-4843-8a0b-1ff05850a566.png)

Se crea el código y se ejecuta.

**RESULTADOS**

Al ejecutar el comando correctamente se observa que se ejecuta a la perfección. 

![image](https://user-images.githubusercontent.com/111895496/223859290-ba810229-19f5-4caf-8e42-a71a96cca2fb.png)

**ANÁLISIS**

El análisis de esta práctica mostró que el programa funciona correctamente.

**CONCLUSIONES**

En conclusión, esta practica tuvo como finalidad la creación de un programa en ensamblador donde se hace un desplazamiento hacia la derecha y tuvimos un excelente resultado.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm



## **PRACTICA No 9 "ROTACION A LA IZQUIERDA"**

[PRACTICA 9 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925598/PRACTICA.9.U2.pdf)

**RESUMEN**

En esta práctica se hará uso del comando **rol** para realizar una rotación a la izquierda y así poder imprimir en consola.

**OBJETIVO**

El objetivo de esta practica en seguir conociendo el funcionamiento del lenguaje ensamblador.

**INTRODUCCIÓN**

El comando **rol** es una instrucción que realiza un desplazamiento rotatorio hacia la izquierda de los bits de un operador. Esto significa que los bits se mueven una cierta cantidad de posiciones hacia la izquierda, y el bit más significativo se desplaza al flag C y al bit menos significativo del operando.

**METODOLOGÍA**

![image](https://user-images.githubusercontent.com/111895496/226068655-28ba8ccc-eb75-4d20-82dc-02db991edec5.png)

![image](https://user-images.githubusercontent.com/111895496/226068668-c07dc955-59fc-45bb-b1ba-338122902f00.png)

**Section .data**

Definimos las variables a utilizar para la ejecución de este programa. En este caso solo definimos nuestras variables para realizar un salto de línea.

**Section .bss**

Definimos la variable resultada. AL definirla en esta sección almacenamos un byte en memoria para el almacenamiento de la variable.

**Section .text**

Definimos el punto de entrada al programa e iniciamos la ejecución. Con la instrucción mov bl, 128 movemos el numero 128 al registro BL. Acto seguido, con la instrucción rol bl, 1 realizamos una rotación circular a la izquierda en dicho registro. Después, sumamos 48 al registro bl después de realizar la rotación para poder convertirlo al valor correcto de acuerdo con la tabla ASCII.

![image](https://user-images.githubusercontent.com/111895496/223860686-628cfd72-ce68-403f-872e-bb4c48baa284.png)

**RESULTADOS**

Podemos observar como al ejecutar correctamente los comandos nos imprime el resultado satisfactoriamente.
 
![image](https://user-images.githubusercontent.com/111895496/223860542-1777c051-9781-4120-bd2a-84183e410776.png)

**ANÁLISIS**

Se puede observar que la ejecución fue correcta y los resultados muy satisfactorios y así podemos decir que la práctica fue exitosa.

**CONCLUSIONES**

Las practicas han subido de nivel y así nuestro nivel de aprendizaje crece, podemos decir que con esta practica queda un poco más claro el lenguaje ensamblador.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## **PRACTICA No 10 "ROTACION A LA DERECHA"**

[PRACTICA 10 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/10925611/PRACTICA.10.U2.pdf)

**RESUMEN**

En esta práctica se hará uso del comando **ror** para realizar una rotación a la derecha y así poder imprimir en consola.

**OBJETIVO**

El objetivo de esta práctica en seguir conociendo el funcionamiento del lenguaje ensamblador.

**INTRODUCCIÓN**

El comando **ror** es una instrucción que realiza un desplazamiento rotatorio hacia la derecha de los bits de un operador. Esto significa que los bits se mueven una cierta cantidad de posiciones hacia la derecha, y el bit más significativo se desplaza al flag C y al bit menos significativo del operando.

**METODOLOGÍA**

**Section .data**

Definimos las variables a utilizar para la ejecución de este programa. En este caso solo definimos nuestras variables para realizar un salto de línea.

**Section .bss**

Definimos la variable resultada. AL definirla en esta sección almacenamos un byte en memoria para el almacenamiento de la variable.

**Section .text**

Definimos el punto de entrada al programa e iniciamos la ejecución. Con la instrucción mov bl, 128 movemos el numero 128 al registro BL. Acto seguido, con la instrucción rol bl, 1 realizamos una rotación circular a la izquierda en dicho registro. Después, sumamos 48 al registro bl después de realizar la rotación para poder convertirlo al valor correcto de acuerdo con la tabla ASCII.
 
![image](https://user-images.githubusercontent.com/111895496/223861077-bdf5c504-bb81-4564-ad28-cb629307d803.png)

**RESULTADOS**

Podemos observar cómo al ejecutar correctamente los comandos nos imprime el resultado satisfactoriamente.

![image](https://user-images.githubusercontent.com/111895496/223861069-25959ed2-4027-4853-82d0-3117d2a5234e.png)

**ANÁLISIS**

Se puede observar que la ejecución fue correcta y los resultados muy satisfactorios y así podemos decir que la práctica fue exitosa.

**CONCLUSIONES**

Las practicas han subido de nivel y así nuestro nivel de aprendizaje crece, podemos decir que con esta práctica queda un poco más claro el lenguaje ensamblador.

**REFERENCIAS**

Lenguaje Ensamblador. (n.d.). Uson.mx. https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm

### **PRACTICA 11 "ENTRADA DE DATOS EN CONSOLA"**

[PRACTICA 11 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11006956/PRACTICA.11.U2.pdf)

**RESUMEN**

En esta practica se desarrollará un programa que permita al usuario a ingresar un numero y que este mismo aparezca en consola.

**OBJETIVO**

Leer datos ingresados por el teclado y mostrarlos en consola.

**INTRODUCCIÓN**

En esta práctica hacemos uso del teclado para leer y guardar datos en variables. Para ello, se ejecutará el programa en la consola y se utilizaran llamadas al sistema para realizar operaciones de E/S.

**METODOLOGIA**
  
![image](https://user-images.githubusercontent.com/111895496/226068800-61843190-668f-40c6-af85-3c581a145266.png)

![image](https://user-images.githubusercontent.com/111895496/226068819-259f6b5c-34dc-476c-bc79-2777863d7661.png)

Section .data

Definimos las variables a utilizar para la ejecución de este programa. A continuación, se explica a continuación que y que fue definido en esta sección:

Msg1: Es una cadena de caracteres que fue definida para contener el mensaje "Introducir un numero" y un carácter de salto de línea (representado por 10 en código ASCII).

Msg1Len: Es una constante que definimos haciendo uso del operador equ, fue hecha para almacenar la longitud de la cadena Msg1.

Msg2: Es una cadena de caracteres que fue definida para contener el mensaje "El número que ingresaste es: ".

Msg2Len: Es una constante que definimos haciendo uso del operador equ, fue hecha para almacenar la longitud de la cadena Msg2.

Msg3: Es un carácter para definir un salto de línea.

numero: Es una variable que se utiliza para almacenar el número ingresado por el usuario.

**RESULTADOS**

Observamos en consola el resultado de ingresar un número.

![image](https://user-images.githubusercontent.com/111895496/226068403-4b3899fd-ffa4-4333-b9ba-4a135ef91e7c.png)
 
**ANALISIS**

La práctica fue simple y muy fácil de realizar. Se observo que el código estaba bien realizado y así se ejecutó correctamente.

**CONCLUSION**

En conclusión, esta práctica subió un poco de nivel comparada con las anteriores así mismo vamos aprendiendo mucho más de este lenguaje y se comprende lo que se está haciendo.

**REFERENCIAS**

Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm

### **PRACTICA 12 "SALTOS INCONDICIONALES"**

[PRACTICA 12 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11007007/PRACTICA.12.U2.pdf)

**Resumen**

En esta práctica realizaremos un programa en Ensamblador en el que haremos uso por primera vez de los saltos incondicionales.

**Objetivo**

El objetivo de esta práctica es conocer a fondo la instrucción jmp y como utilizarla para nuestros programas en Ensamblador haciendo saltos.

**Introducción**

Los saltos incondicionales se realizan siempre que se ejecuta la instrucción y no depende de ninguna condición como su nombre lo indica. Estos hacen que el programa salte a una nueva dirección y son utilizados para creas bucles, subrutinas, estructuras de selección múltiple.

**Metodología**
 
![image](https://user-images.githubusercontent.com/111895496/226071077-fddcf4bc-a9ad-4509-9bde-d5ea837540e4.png)

Iniciamos definiendo nuestra sección de datos, donde vamos a definir dos cadenas de texto que contienen "Etiqueta 1" y "Etiqueta 2" seguidas de los caracteres 10 y 13 para realizar un salto de línea y finalizar la línea. Después de ello, definimos dos constantes lonmsg1 y lonmsg2 usando equ, con ellas determinamos la longitud de nuestras cadenas en líneas más adelante. Adicionalmente definimos una sección bss para reservar memoria para datos no inicializados, aunque en esta ocasión no estamos haciendo uso de ella.

Definimos el punto de entrada al programa con _start, empezamos ejecutando la primera instrucción para hacer un salto incondicional a la sección etiqueta2, esta función imprime la cadena "etiqueta 2" al igual que la sección etiqueta1 que en su lugar solamente imprime "etiqueta 1".

**Resultados**

Al ejecutar correctamente las instrucciones nos damos cuenta de que el código está bien creado y se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/111895496/226071061-0ad745e4-72d9-424e-8032-e4629096b302.png)
 
**Análisis**

La práctica pudo completarse de manera exitosa y obteniendo los resultados esperados demostrando la funcionalidad que podemos tener en nuestro código al implementar los saltos incondicionales.

**Conclusión**

En conclusión, la practica fue todo un éxito y nos damos cuenta de cómo va subiendo nuestro nivel de aprendizaje.

**Bibliográficas**

NA.


### **PRACTICA 13 "SALTOS CONDICIONALES"**

[PRACTICA 13 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11007029/PRACTICA.13.U2.pdf)

**Resumen**

En esta práctica realizaremos un programa en Ensamblador en el que haremos uso por primera vez de los saltos condicionales.

**Objetivo**

El objetivo de esta práctica es conocer a fondo la instrucción je y como utilizarla para nuestros programas en Ensamblador haciendo saltos.

**Introducción**

Los saltos condicionales son instrucciones que hacen que el programa salte a una dirección nueva solo si se cumple determinada condición. Se usan para crear estructuras de selección simple o múltiple, como IF o SWITCH. 

**Metodología**
 
![image](https://user-images.githubusercontent.com/111895496/226071855-c0d7b680-23ad-4f2b-bc46-d0575d1ec1e2.png)

section .data: nos indica en qué parte de la sección se van a guardar los datos

 section . bss : en esta parte definimos una variable para reservar un byte

 section . text : definimos nuestra función global donde va iniciar nuestro proceso

global _start: Variable global de nuestra función 

_start: Es la función que hará todas las instrucciones en los registros

**Resultados**

Se corre el programa y se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/111895496/226071837-cd477c90-8e5b-4f63-8381-0273fe309d69.png)
 
**Análisis**

La práctica pudo completarse de manera exitosa y obteniendo los resultados esperados.

**Conclusiones**

En conclusión, la practica fue todo un éxito y nos damos cuenta de cómo va subiendo nuestro nivel de aprendizaje.

**Bibliografías**

NA.

### **PRACTICA 14 "DIVISION CON ENTRADA DE TECLADO"**

[PRACTICA 14 U2.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11007068/PRACTICA.14.U2.pdf)

**Resumen**

Esta práctica es un pequeño programa en lenguaje ensamblador que muestra cómo solicitar al usuario un dividendo, realizar una división y mostrar el resultado. 

**Objetivo**

El objetivo es solicitar al usuario un dividendo, realizar una división y mostrar el resultado en pantalla.

**Introducción**

El programa deberá solicitar al usuario un dividendo, realizar una división y mostrar el resultado. Además, debe manejar la situación en la que el divisor es cero, mostrando un mensaje de error al usuario. 

**Metodología**

![image](https://user-images.githubusercontent.com/111895496/226072899-f129221c-77f3-4ae2-bfbd-626afdb6f35a.png)
 
La sección .bss define dos variables de memoria llamadas Numero y resultado.
 
Estas variables se utilizan para almacenar los números ingresados por el usuario y el resultado de la división.

En la sección .text, el punto de entrada del programa está marcado con la etiqueta _start.

El programa muestra un mensaje pidiendo al usuario que ingrese un número utilizando la llamada al sistema 4 de Linux, que escribe en la salida estándar.

El programa luego lee un solo carácter del usuario utilizando la llamada al sistema 3 de Linux, que lee desde la entrada estándar.

El programa almacena el número ingresado por el usuario en el registro eax.

Luego, el programa resta 48 del número ingresado para convertir el carácter ASCII del número en su valor entero correspondiente.

El programa compara el número ingresado con cero para asegurarse de que no se intente dividir por cero.

**Resultados**

El programa se ejecutó correctamente. 
 
![image](https://user-images.githubusercontent.com/111895496/226072870-bc4411d1-20a5-4658-bba4-e19e0e994f27.png)

**Análisis**

Esta practica tiene su nivel de complejidad, pero es sencilla de comprender y ejecutar.

**Conclusión**

En conclusión, la practica fue todo un éxito y nos damos cuenta de cómo va subiendo nuestro nivel de aprendizaje. Esta práctica fue exitosa y satisfactoria.

**Referencias**

•	NA
