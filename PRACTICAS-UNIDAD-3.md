# **PRACTICA 1 "IF"**

[Practica1U3MBM.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11358196/Practica1U3MBM.pdf)


**Resumen**

Esta práctica será de la comparación de dos números y mostrará el resultado en la terminal.

**Objetivo**

Conocer y aplicar las estructuras de control en lenguaje ensamblado de manera similar a otros lenguajes de programación.

**Introducción**

Los saltos condicionales en ensamblador son instrucciones que permiten al programa to-mar diferentes caminos o "saltar" a diferentes secciones de código, dependiendo de una condición específica. Estas condiciones se basan en el estado de los registros o indicado-res del procesador, que se modifican por instrucciones previas.

**Metodología**

![image](https://user-images.githubusercontent.com/111895496/235279613-0b39f326-927f-41b4-ab9c-fd43848b695e.png)

El código muestra las funciones y cada línea tiene una función, se hace una comparación de dos números.

**Resultado**

![image](https://user-images.githubusercontent.com/111895496/235279623-9869fd4e-3007-46ea-bd86-374d9f1e61ba.png)

**Análisis**

Se obtuvo los resultados deseados.

**Conclusión**

En conclusión, la practica fue algo sencilla y entendible, se aprendió a usas los saltos y las condiciones.

# **PRACTICA 2 "FOR"**

[Practica2U3MBM.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11358207/Practica2U3MBM.pdf)

**Resumen**

Esta practica es un programa que utiliza un bucle para hacer algunas operaciones matemáticas simples y luego mostrara los resultados en la terminal. El programa muestra cómo se pueden utilizar las instrucciones básicas de ensamblado para realizar operaciones matemáticas y mostrar los resultados en la pantalla.

**objetivo**

Conocer y aplicar las estructuras de control en lenguaje ensamblado de manera similar a  otros lenguajes de programación.

**Introducción**

La instrucción "loop" es una instrucción de control de flujo en lenguaje ensamblado que se utiliza para crear bucles. La instrucción loop se utiliza a menudo junto con la instrucción cmp para comparar el contador con un valor límite y controlar así el número de veces que se ejecuta el bucle

**metodología**

![image](https://user-images.githubusercontent.com/111895496/235280034-b9b62e0e-f9bb-4dfa-a116-a72683bd8642.png)

•	El programa define una sección de datos y declara una variable llamada "resultado".
El programa entra en un bucle para que realice varias operaciones aritméticas con los valores de "ecx" y "ebx", con el objetivo de sumar solo los números impares (1 y 3).
•	En cada iteración del bucle, se comprueba si "ecx" y "ebx" tienen algún bit en común utilizando la operación "and", y si es así, se resta 2 de "ebx".
•	Luego, se agrega el valor de "ecx" a "eax", y se utiliza la instrucción "loop" para repe-tir el bucle hasta que "ecx" se vuelve cero.
•	Después de salir del bucle, el programa agrega el valor ASCII correspondiente a "eax", lo mueve a la variable "resultado", y lo imprime en la consola utilizando una llamada al sistema "int 0x80".
•	Finalmente, el programa se vende mediante otra llamada al sistema "int 0x80".

**Resultados**
 
![image](https://user-images.githubusercontent.com/111895496/235280052-d6104f4f-e892-4076-8153-08e8750f8a2d.png)

**Análisis**

Se obtuvieron los resultados deseados.

**Conclusiones**

La practica fue exitosa, se alcanzo el objetivo y se aprendió mucho mas sobre el lenguaje de alto nivel.


# **PRACTICA 3 "PROCEDIMIENTO"**


