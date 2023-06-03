# **PRACTICA 1 "PANTALLA"** 

[PRACTICA 1 U4.pdf](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/files/11641591/PRACTICA.1.U4.pdf)

**RESUMEN**

En la siguiente practica podrá imprimir texto en la salida estándar, aplicando formatos y colores específicos en la terminal. Utilice una macro llamada "imprime" para configurar los registros necesarios y realizar las llamadas al sistema correspondientes a fin de imprimir el texto en pantalla. 

**OBJETIVO**

Realice impresiones en la salida estándar, aplicando formatos y colores específicos en la terminal.

**INTRODUCCIÓN**

Con esta práctica se aprendió sobre el lenguaje que se ah estado trabajando durante este semestre. El programa proporcionado se enfoca en imprimir texto en la salida estándar de manera personalizada, aprovechando los códigos de control de escape para aplicar formatos y colores específicos en la terminal.

**METODOLOGÍA**

Section .data

Definimos las variables a utilizar para la ejecución de este programa. 

Se define una macro llamada "imprime" que toma dos argumentos. Esta macro se utiliza para imprimir una cadena de texto en la salida estándar. Los valores de los argumentos se utilizan para configurar los registros necesarios para llamar a la interrupción del sistema "int 0x80" y realizar la llamada al sistema para imprimir el texto.

La cadena de texto "texto" contiene el texto que se imprimirá.

La variable "lontexto" se utiliza para calcular la longitud de la cadena "texto".

"codigo" y "codigo2" son códigos de control de escape utilizados para cambiar el formato y el color de la salida en la terminal.

"loncodigo" y "loncodigo2" se utilizan para calcular la longitud de los códigos de control de escape.
 
![image](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/assets/111895496/471ca530-677d-4d73-9d80-a11d2709decb)

**RESULTADOS**

Se puede observar en la imagen el resultado obtenido del código realizado anteriormente.
 
![image](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/assets/111895496/7cd50292-5372-48b9-96e2-b4c56f75ee32)

**ANÁLISIS**

El propósito de la practica fue satisfactorio ya que se alcanzaron los resultados.

**CONCLUSIONES**

Con esta práctica se aprendió más sobre el lenguaje y el tema a analizar, se alcanzo el objetivo y se tuvo un resultado exitoso, aprendí un poco más sobre el lenguaje y a pesar de los problemas que se pudieron obtener se resolvieron y se llego al final de la práctica.

**REFERENCIAS**

N/A

