> 
### 1.1 Importancia de la programación en lenguaje ensamblador.

**¿Qué es el lenguaje ensamblador?**

El lenguaje ensamblador expresa las instrucciones de una forma más natural al hombre a la vez que muy cerca al microcontrolador, ya que cada una de esas instrucciones se corresponden con otro código de máquina.

![](https://i0.wp.com/www.quobit.mx/wp-content/uploads/2021/09/E85C7A65-F4E8-4D14-81A2-E0554B6524C0-scaled.jpeg?fit=1024%2C640&ssl=1)

**¿Cómo funciona el lenguaje ensamblador?**

El lenguaje ensamblador está en un nivel intermedio entre estos dos tipos de lenguaje. Usa código mnemotécnico para formular instrucciones básicas que son interpretadas por los computadores, procesadores, controladores y cualquier circuito integrado que sea programable. En cuanto a los tiempos de ejecución, el lenguaje ensamblador es un poco más lento que el lenguaje máquina, ya que cada instrucción necesita ser traducida para que el procesador la entienda y lleve a cabo lo que se le indica.

### 1.2 El procesador y sus registros internos.
**Componentes principales de una computadora**

**Unidad Central de Procesamiento (CPU):** Es el cerebro de la computadora y se encarga de realizar cálculos y ejecutar programas.

**Tarjeta Madre:** Es el componente principal que conecta todos los componentes de la computadora y permite su comunicación.

**Memoria RAM:** Almacena los datos y programas que se están utilizando en el momento.

**Disco Duro:** Almacena los archivos y programas permanentemente de la computadora.

**Tarjeta de Video:** Se encarga de general la señal de video para la pantalla.

**Fuente de Poder:** Proporciona energía a todos los componentes de la computadora.

**Pantalla:** Muestra la información de la computadora.

**Teclado y Mouse:** Son los dispositivos de entrada principal para interactuar con la computadora.

**Tipos de registros**
Los registros del procesador se dividen o clasifican atendiendo al propósito que sirven o las instrucciones que les ordenan.

**Registros de datos**
Guardan valores de datos numéricos, como son los caracteres o pequeñas órdenes. Los procesadores antiguos tienen un registro especial de datos: el acumulador, el cual era usado para determinadas operaciones.

**Registro de datos de memoria (MDR)**
Es al que hacíamos referencia antes, se trata de un registro que se encuentra en el procesador y que está conectado al bus de datos. Tiene poca capacidad y una velocidad alta por la que escribe o lee los datos del bus que van dirigidos a la memoria o al puerto E/S, es decir, un periférico.

**Registros de direcciones**
Guardan direcciones que son usadas para acceder a la memoria principal o primaria, que solemos conocer como ROM o RAM. En este sentido, podemos ver procesadores con registros que se usan solo para guardar direcciones o valores numéricos.

**Registros de propósito general (GPRs)**
Son registros que sirven para almacenar direcciones o datos generales. Se trata de una especie de registros mixtos que, como su propio indica, no tienen una función específica.

**Registros de propósito específico (SPRs)**
En esta ocasión, estamos ante registros que guardan datos del estado del sistema, como puede ser el registro de estado o el puntero de instrucción. Pueden estar combinados con el PSW (Program Status Word).

**Registros de estado**
Sirven para guardar valores reales cuya función es determinar cuándo una instrucción debe ejecutarse o no. También se le conoce como CCR (Registro de Códigos de Condición). Dentro de este tipo de registros, encontramos el siguiente:
* Registro de bandera o «FLAGS«. Lo encontramos en los procesadores Intel con arquitectura X86. Estamos ante un registro con 16 bits de ancho. Pero, tiene 2 sucesores:
* EFLAGS, con 32 bits de ancho.
* RFLAGS, con 64 bits de ancho.

### 1.3 La memoria principal (RAM).
**¿Qué es la memoria RAM?**
La memoria RAM es la memoria principal de un dispositivo, esa donde se almacenan de forma temporal los datos de los programas que estás utilizando en este momento. Sus siglas significan Random Access Memory, lo que se convertiría al español sería Memoria de Acceso Aleatorio, y es un tipo de memoria que te puedes encontrar en cualquier dispositivo, desde ordenadores de sobremesa hasta teléfonos móviles.

La memoria RAM tiene dos características que la diferencian del resto de tipos de almacenamiento. Por una parte, tiene una enorme velocidad, y por otra los datos sólo se almacenan de forma temporal. Esto quiere decir que cada vez que reinicia o apaga su ordenador, lo normal es que los datos que haya almacenados en la RAM se pierdan.


![](https://st1.uvnimg.com/dims4/default/cf373c7/2147483647/thumbnail/1240x698/quality/75/?url=https%3A%2F%2Fuvn-brightspot.s3.amazonaws.com%2Fassets%2Fvixes%2Fbtg%2Ftech.batanga.com%2Ffiles%2FPorque-es-importante-la-memoria-RAM-2.jpg)

**Tipos de Memoria RAM**
**SRAM (Static Random Access Memory):** Se instalan sin necesidad de inclinarnos con respecto a la placa base. 
Se caracterizan por que el módulo tiene dos muescas.
El número total de contactos es de 168. Pueden ofrecer una velocidad entre 66 y 133MHZ.

![](https://www.areatecnologia.com/images/sdram.gif)

**DDR2 SDRAM:** Tiene 240 pines.
Los zócalos no son compatibles con la DDR RAM. La muesca está situada dos milímetros hacia la izquierda con respecto a la DDR RAM.
Se comercializan pares de módulos de 2Gb (2x2GB).
Pueden trabajar a velocidades entre 400 y 800MHz.

![](https://www.areatecnologia.com/images/ddr2-ram.gif)

**DDR3 SDRAM:** Es una progresión de las DDR, son las de tercera generación, lógicamente con mayor velocidad de transferencia de los datos que las otras DDR, pero también un menor consumo de energía.
Su velocidad puede llegar a ser 2 veces mayor que la DDR2.
La mejor de todas es la DDR3-2000 que puede transferir 2.000.000 de datos por segundo.

![](https://www.areatecnologia.com/images/memoria-ddr3.jpg)


### 1.4 El concepto de interrupciones.
Una interrupción es una instrucción que detiene la ejecución de un programa para darle tiempo de procesador a otro proceso más importante. El utilizar una interrupción en ensamblador permite al procesador llevar a cabo funciones especiales predefinidas por ensamblar llamadas de servicios, las cuales permiten entre otras cosas el desplegar información. Las interrupciones se separan en dos tipos, que son de DOS (dependientes del sistema operativo) y de BIOS (dependientes del hardware).

### 1.5 Llamadas a servicios del sistema.
Las llamadas a sistemas (system calls) son un mecanismo por el cual un programa solicita servicios al sistema operativo, permitiendo al programa interactuar con los recursos del sistema y el hardware. Estas llamadas se realizan a través de una interrupción especial y son el medio más común para que los programas obtengan acceso a servicios y funciones del sistema operativo.

**Algunos ejemplos de llamadas al sistema son:**
* open(): para abrir un archivo.
* read(): para leer datos de un archivo.
* write(): para escribir datos en un archivo.
* fork(): para crear un proceso hijo.
* execve(): para ejecutar un programa en el sistema.

### 1.6 Modos de direccionamiento.
Se les llama modos de direccionamiento a las distintas formas de combinar los operandos según el acceso que se hace a memoria.

Existen varios modos de direccionamiento en un procesador, cada uno de ellos tiene caracteristicas distintas y es usado en diferentes situaciones.

**El direccionamiento inmediato:** Es un modo de direccionamiento en el que el valor que se utiliza como operando esta directamente incluido en la instrucció.

**Direccionamiento Absoluto:** Este modo utiliza una dirección fija en la memoria para acceder a un dato.

**Direccionamiento Indirecto:** Este modo permite acceder a un dato a través de una dirección que se encuentra en otra ubicación en la memoria.

**Direccionamiento Relativo:** Este modo utiliza una dirección relativa a la posición actual del programa para acceder a un dato en la memoria.

**Direccionamiento de Desplazamiento:** Es un tipo de direccionamiento que utiliza una dirección base y un desplazamiento o offset para calcular la dirección final de una operación.

**Direccionamiento por Indexación:** Este modo permite acceder a una dirección en la memoria a través de una dirección que se encuentra en un registro específico y un desplazamiento adicional que es especificado por un índice.


### 1.7 Proceso de ensamblado y ligado.
El proceso de ensamblado es el mismo sin importar el ensamblador que se está utilizando, aunque para las explicaciones se utilizara la sintaxis del ensamblador Turbo Assembler el cual fue desarrollado por Borland y el enlazador Turbo Linker.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/img6.jpg)

**Ensamblado:** En esta etapa, el código fuente escrito en lenguaje ensamblado es traducido a código objeto, que es un archivo binario compuesto de instrucciones y direcciones en formato de baja representación.

**Ligado (Linker):** En esta etapa, el código objeto generado en la etapa de ensamblado se combina con otros archivos objeto y bibliotecas para crear un programa ejecutable completo. El ligador resuelve las referencias externas, como las llamadas a funciones de biblioteca, y las reemplaza con los valores correctos. También agrupa los archivos objeto en secciones y asigna direcciones a cada una para crear un archivo ejecutable completo.

**ENSAMBLADO**

**1. Ensamblado de bajo nivel:**  Este tipo de ensamblado trabaja directamente con el código máquina y es más rapido y eficiente en términos de recursos que los ensambladores de alto nivel. 

**2. Ensamblado de nivel medio:**  Este tipo de ensamblador permite al programador escribir código en una sintaxis más fácil de leer y entender, sin embargo, los programas generados por el ensamblador de nivel medio aún deben ser traduciodos a una representación binaria antes de ser ejecutados por la CPU.

**3. Ensamblador de alto nivel:** Este tipo de ensamblador proporciona una sintaxis más fácil de leer y escribir que los ensambladores de bajo nivel, lo que loshace más accesibles para programadores que no tienen un conocimiento profundo de la arquitectura de la computadora. Sin embargo, estos ensamblados suelen ser más lentos y requieren más recursos que los ensambladores de bajo nivel.

**LIGADO (Linker)**

**Ligadores estáticos:** Son aquellos que crean un archivo ejecutable independiente que contiene todas las secciones necesarias y los recursos necesarios para su ejecución. Este archivo ejecutable puede ser ejecutado en cualquier sistema que cumpla con los requisitos necesarios, sin la necesidad de ningún otro archivo o biblioteca.

**Ligadores dinámicos:** son aquellos que crean un archivo ejecutable que depende de bibliotecas externas para su ejecución. El archivo ejecutable contiene las direcciones de las bibliotecas requeridas, pero no las incluye directamente. 


![ensamblador](https://user-images.githubusercontent.com/111895496/217975140-4cea0ccf-0f07-4569-8320-6343599d5965.png)

### 1.8 Desplegado de mensajes en el monitor.

Todos los gráficos y el texto que se muestran en el monitor se escriben en la RAM de visualización de video, para después enviarlos al monitor mediante el controlador de video. El controlador de video es en sí un microprocesador de propósito especial, que libera a la CPU principal del trabajo de controlar el hardware de video.
Un monitor de pantalla de cristal líquido (LCD) digital directo recibe un flujo de bits digitales directamente desde el controlador de video, y no requiere del barrido de trama.


![](https://static.wixstatic.com/media/426554_5a26356a008f42959d90243ed4191936.jpg/v1/fill/w_910,h_571,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/426554_5a26356a008f42959d90243ed4191936.jpg)


