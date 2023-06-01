# **4.1 El buffer de video en modo texto**

Un buffer (o búfer en español) es un espacio de memoria dedicado al almacenamiento temporal de información, en el cual se guardan datos durante el tiempo de espera antes de ser procesados. El ejemplo más común de un buffer es el streaming, que es la ejecución de audio o video sin descargarlo a la computadora o dispositivo en el que se quiere utilizar, ya que de no utilizar un búfer de video la posibilidad de que se corte la reproducción por un problema en el ancho de banda es mayor.

El modo texto es un modo de video en el cual el contenido de la pantalla se representa por medio de caracteres en vez de pixeles individuales. La pantalla se muestra como un plano el cual contiene celdas de caracteres, cada una de las cuales almacena un carácter para desplegarlo. Generalmente los caracteres de los que se dispone al utilizar el modo texto son los caracteres ASCII.

El uso del modo texto se extendió mayormente durante los 70’s cuando las terminales de texto orientados a video empezaron a extenderse  volverse el estándar.

El uso del modo texto respecto al grafico permite un menor consumo de memoria, una manipulación de pantalla más rápida y requisitos de ancho de banda menores en uso remoto, aunque tiene la desventaja de que solo puede desplegar los caracteres predefinidos que posee, lo que es el mayor limitante para su uso.

Ensamblador utiliza el modo texto para desplegar en pantalla, por lo que aunque puede ser muy eficiente para el manejo de recursos, no puede tener interfaces amigables con el usuario.

# **4.2 Acceso a discos en lenguaje ensamblador**

El acceso a discos en lenguaje ensamblador se realiza a través de interrupciones de software o llamadas al sistema operativo. El método exacto puede variar según la plataforma y el sistema operativo específico que estés utilizando. A continuación, te proporcionaré un ejemplo de cómo se puede acceder a un disco en lenguaje ensamblador x86 utilizando las interrupciones de software en MS-DOS:

![Captura de pantalla (49)](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/assets/111895496/677c27bf-9f36-4919-81e0-1f42ce2a1c2b)

En este ejemplo, se utiliza la interrupción de software 13h (INT 13h) para acceder al disco. El código establece los registros adecuados para especificar la función, el número de sectores, el cilindro, el sector, la unidad de disco y el destino del buffer. Después de llamar a la interrupción 13h, el disco lee los datos y los almacena en el buffer especificado.

Ten en cuenta que el acceso a discos en sistemas modernos y en otros sistemas operativos puede requerir diferentes enfoques. Es posible que se deba utilizar una API del sistema operativo o una biblioteca específica para acceder a los discos de manera adecuada. Además, es importante tener en cuenta las restricciones y los permisos del sistema operativo para acceder a los discos correctamente.

# **4.3 Programación del puerto serial**

La programación del puerto serial en lenguaje ensamblador puede variar según la arquitectura y la plataforma específica que estés utilizando. Un ejemplo de cómo programar el puerto serial en lenguaje ensamblador x86 utilizando las interrupciones de software en MS-DOS:

![Captura de pantalla (50)](https://github.com/MaricarmenBirruete/Lenguaje-de-Interfaz/assets/111895496/c805d6bb-ba8e-4ea0-9750-682af785d9cd)

En este ejemplo, se utiliza la dirección base del puerto serial COM1 (0x3F8) y se carga en el registro DX. A continuación, se configura la velocidad de transmisión del puerto serial enviando los valores del divisor al puerto serial a través de la instrucción OUT. Luego, se pueden configurar otros parámetros del puerto serial según sea necesario.

Para enviar un carácter a través del puerto serial, se carga el carácter en el registro AL y se envía al registro de datos del puerto serial mediante la instrucción OUT.

# **4.4 Programación del puerto paralelo**

En lenguaje ensamblador, se puede leer un dato del puerto mediante la instrucción IN ó escribir un dato en el puerto con la instrución OUT , en ambos casos el registro AL debe participar activamente en la instrucción, bien sea como fuente (en operaciones de escritura) o destino (en operaciones de lectura) del dato, como en los siguientes casos:

out DX, AL ;lleva al puerto DX el contenido del registro AL

in AL,DX ;lleva al registro AL, el contenido del puerto DX

Otra, exigencia, es que el número del puerto sobre el que se va a realizar la transferencia de datos debe estar señalado por le registro DX, a excepción de los casos en los cuales el número del puerto es inferior a 255 (FFh), en cuyo caso la instrucción que lee o escribe puede señalar directamente el puerto. 

# **4.5 Programación híbrida**

La compilación hibrida es utilizada en lo que es conocida como programación hibrida (válgase la redundancia).
La programación hibrida es utilizada en los casos en donde el código en ensamblador dificulta la estructuración del programa. La programación híbrida
proporciona un mecanismo por medio del cual podemos aprovechar las ventajas del lenguaje ensamblador y los lenguajes de alto nivel, todo esto con el fin escribir programas más rápidos y eficientes.

Ejemplo: la red es el siguiente donde utilizamos código en ensamblador y código pascal. El siguiente código sirve para limpiar pantalla, está escrito en ensamblador dentro de una función en pascal, lo que es lo mismo a la función ClrScr en pascal.

# **4.6 Programación de puerto usb**

El Bus Universal en Serie o USB por sus siglas en inglés, es un bus estándar industrial que define los cables, conectores y protocolos utilizados en bus para conectar, comunicar y proveer de alimentación eléctrica a dispositivos y periféricos.

Fue creado por las empresas que buscaban unificar la forma de conectar periféricos a los equipos, y aunque su versión 1.0 se publicó en 1996, no fue sino hasta 1998 con la especificación 1.1 que se comenzó a utilizar de forma masiva.

La utilización del puerto USB en ensamblador es con los objetivos principales de reorientar la utilización de los periféricos para que tengan mejor rendimiento y utilizar al máximo sus capacidades, así como poder crear nuevos periféricos.