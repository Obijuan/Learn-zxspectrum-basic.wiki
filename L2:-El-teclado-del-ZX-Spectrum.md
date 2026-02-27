![](https://github.com/Obijuan/Learn-zxspectrum-basic/raw/main/wiki/L2/teclado-zx%2B.svg)  

# L2: El teclado del ZX Spectrum+

* **Objetivos de la sesión**:   
* Entender el teclado del ZX Spectrum
* Aprender a escribir instrucciones y símbolos
* Realizar impresión de números y expresiones con la instrucción PRINT
* Practicar escribiendo símbolos e instrucciones con instrucción REM

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Acceso al teclado desde el emulador](#acceso-al-teclado-desde-el-emulador)  
* [Teclado de referencia](#teclado-de-referencia)  
* [Mapeo de teclas](#mapeo-de-teclas)  
* [Modos de funcionamiento](#modos-de-funcionamiento)  
* [Acceso a todos los elementos de una tecla](#acceso-a-todos-los-elementos-de-una-tecla)  
* [Acceso a todos los elementos de una tecla numérica](#acceso-a-todos-los-elementos-de-una-tecla-num%C3%A9rica)  
* [La instrucción PRINT](#la-instrucci%C3%B3n-print)  
  * [Escribiendo la instrucción PRINT](#escribiendo-la-instrucci%C3%B3n-print)  
  * [Tecleando una letra](#tecleando-una-letra)  
  * [Borrando una letra](#borrando-una-letra)  
  * [Borrando una instrucción](#borrando-una-instrucci%C3%B3n)  
* [PRINT: Imprimiendo números](#print-imprimiendo-n%C3%BAmeros)  
  * [Imprimiendo el número 1](#imprimiendo-el-n%C3%BAmero-1)  
  * [Imprimiendo el número 2](#imprimiendo-el-n%C3%BAmero-2)  
  * [Imprimiendo un número más grande](#imprimiendo-un-n%C3%BAmero-m%C3%A1s-grande)  
* [Números negativos](#n%C3%BAmeros-negativos)  
  * [Imprimiendo el número -1](#imprimiendo-el-n%C3%BAmero--1)  
  * [Imprimiendo un número negativo grande](#imprimiendo-un-n%C3%BAmero-negativo-grande)  
  * [Menos por menos es más](#menos-por-menos-es-m%C3%A1s)  
  * [Imprimiendo el número ---39](#imprimiendo-el-n%C3%BAmero----39)  
* [Sumando números](#sumando-n%C3%BAmeros)  
  * [Sumando 1+1](#sumando-11)  
  * [Sumando números más grandes](#sumando-numeros-m%C3%A1s-grandes)  
  * [Sumando números con signo](#sumando-n%C3%BAmeros-con-signo)  
* [Multiplicaciones](#multiplicaciones)  
  * [Operación 2*3](#operaci%C3%B3n-23)  
  * [Otras operaciones](#otras-operaciones)  
* [Poniendo paréntesis](#poni%C3%A9ndo-par%C3%A9ntesis)  
* [Error de sintáxis en la expresión](#error-de-sint%C3%A1xis-en-la-expresi%C3%B3n)  
* [Instrucción ABS: Obteniendo el valor absoluto](#instrucci%C3%B3n-abs-obteniendo-el-valor-absoluto)  
* [Instrucción REM: Escribiendo mensajes, símbolos e instrucciones](#instrucci%C3%B3n-rem-escribiendo-mensajes-s%C3%ADmbolos-e-instrucciones)  
* [Resumen de instrucciones y símbolos dominados](#resumen-de-instrucciones-y-s%C3%ADmbolos-dominados)   
* [Mapa del teclado conocido](#mapa-del-teclado-conocido)  
* [Conclusiones](#conclusiones)  
* [Autor](#autor)  
* [Licencia](#licencia)
* [Enlaces](#enlaces) 


# Introducción

Antes de empezar a **programar** el ZX Spectrum en **BASIC** hay que **dominar su teclado**. A diferencia del resto de ordenadores que tienen un teclado "normal" donde se escriben los comandos tecleando sus letras, el ZX Spectrum tiene **codificadas TODAS sus instrucciones** en el teclado. NO se escriben, sino que hay que pulsar la tecla correcta. **Cada tecla produce una o más instrucciones en BASIC**

Si estamos trabajando con un **Spectrum real**, esto no es un problema ya que en su teclado se pueden leer las instrucciones asociadas a cada tecla. Sin embargo, si estamos en **un emulador** que se ejecuta en **nuestro propio ordenador**, esto es un problema. Nuestro ordenador tiene un teclado QUE **NO** es el del spectrum, y por tanto no sabemos qué instrucción BASIC se corresponde con cada tecla

Para programa el spectrum tenemos que conocer **este mapeo** entre las teclas de nuestro ordenador y el propio Spectrum. Y también la **terminología** utilizada

Para practicar escribiremos números y expresiones, cuyo resultado veremos en la pantalla. El objetivo todavía NO es programar, sino aprender las combinaciones de teclas necesarias para escribir estas expresiones

# Acceso al teclado desde el emulador

Este curso es **muy práctico** por lo que iremos aprendiendo poco a poco, y practicando todo con el emulador. Así que lo primero es **abrir el emulador**, que ya tenemos configurado en la [sesión L1](https://github.com/Obijuan/Learn-zxspectrum-basic/wiki/L1:-Emulador-para-ZX%E2%80%90Spectrum). Para **ver el teclado** pinchamos en este icono de la barra de herramientas:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclado-01.png)  

La pantalla del spectrum se hace pequeña y se despliega en la esquina superior izquierda el **teclado de ZX Spectrum+**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclado-02.png)  

Si apretamos en este **icono** de la parte superior derecha, la ventana se **maximiza** y podemos ver mejor el teclado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclado-03.png) 

Volviendo a apretar en ese mismo icono la ventana vuelve a su tamaño anterior

# Teclado de referencia

Esta es la **imagen del teclado del ZX Spectrum+**, sacada directamente del emulador. Es la que utilizaremos de referncia para la nomenclatura de las teclas y su localización

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclado-zx%2B.svg)  

# Modos de funcionamiento

El comportamiento de una tecla depende **del modo** en el que se encuentre el **intérprete de BASIC**. Sabemos en qué modo estamos viendo la **letra** que aparece en el **cursor**: 

| Cursor | Modo de funcionamiento | Descripción |
|--------|------------------------|-------------|
|  `K`   |  Keyword               | Escritura de Instrucciones |
|  `L`   |  Letter                | Escritura de letras   |
|  `C`   |  Capital               | Escritura de letras en mayúsculas |
|  `E`   |  Modo extendido        | Escritura de elementos del modo extendido |
|  `G`   |  Modo grafico          | Escritura de caracteres gráficos (En los números del 1 al 9) |

Inicialmente el intérprete está en el modo `K`. Esto significa que lo que se mostrará en la pantalla al apretar una tecla será un instrucción. En concreto la instrucción indicada como **acceso directo**. Así por ejemplo, si en este modo apretamos la tecla `P`, lo que aparece en la pantalla es la instrucción **PRINT**

Tras este modo, el intérprete entra en el **modo letra**, donde se muestra la letra indicada por la teclas. Si pulsamos `P`, aparece la letra `p` (en minúsculas). Si estando en este modo apretamos **caps lock**, pasamos al modo **letras mayúsculas**. Al apretar `P` obtenemos la letra `P`

A los modos **extendido** y **gráfico** entramos explícitamente apretando la tecla **EXTEND MODE** (Alt gr) o **GRAPH** (`<`) respectivamente

# Mapeo de teclas

En esta figura se muestran **las teclas** que hay que apretar en el **PC** (en amarillo) para acceder a las teclas del **ZX Spectrum+**. El resto de teclas son las mismas en ambos teclados

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclado-mapeo.svg)  

En esta tabla se resumen las teclas

| Tecla ZX Spectrum+ |  Tecla PC    | Notas          |
|--------------------|--------------|----------------|
|  Symbol shift      | Control      |                |
|  Caps shift        | Shift        |                |
|  Caps Lock         | Bloq. Mayusc |                |
|  Extend Mode       | Alt gr.      |                |
|  Edit              | TAB          |                |
|  Graph             | `<`          | También `º`    |
|  Break             | ESC          |                |
|  True Video        | `'`          |                |
|  Inv Video         | `¡`          |                |
|  `;`               | `ñ`          | También Ctrl-O |
|  `"`               | `´`          | También Ctrl-P |

# Acceso a todos los elementos de una tecla

En cada tecla hay *5 elementos** que se pueden generar: Letra, símbolo, o palabra reservada. El elemento impreso en la pantalla depende del **estado del intérprete** y de la combinación de teclas apretada. En esta figura se muestra cómo generar todos los elementos de la tecla `Q`. En la parte superior se muestran las combinaciones de teclas del ZX-Spectrum. Y en la parte inferior las teclas equivalentes que hay que apretar en el PC

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/elementos-tecla.svg)  

# Acceso a todos los elementos de una tecla numérica

Las teclas numéricas se comportan ligeramente diferentes. El número en ella indicados se imprime tanto en el modo `K` como en el modo `L`. Es decir, que estas teclas NO tienen asociada una palabra reservada directa

El símbolo indicado a la izquierda del número, en la parte superior, se imprime sólo si estamos en el **modo gráfico**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/elementos-tecla-numerica.svg)  

Por lo demás estas teclas se comportan igual que el resto

# La instrucción PRINT

Comenzamos nuestro viaje por la programación en BASIC del ZX Spectrum. Lo primero que necesitamos es **practicar con el teclado**, para comprender los **modos de funcionamiento** y familiarizarnos con las combinaciones de teclas

Para ello vamos a introducir nuestra primera instrucción: **PRINT**, que nos permite mostrar información en la pantalla

## Escribiendo la instrucción PRINT

En los ordenadores actuales, los comandos los escribimos **carácter a carácter**. Si queremos escribir el comando **PRINT**, tenemos que pulsar las 5 teclas correspondientes a sus caracteres: `P`, `R`, `I`, `N` y por último `T`. Sin embargo, el ZX Spectrum funciona de manera diferente. La instrucción la escribe el intérprete de BASIC si pulsamos la tecla `P` CUANDO ESTAMOS EN EL MODO K

Si observamos la **tecla P**, vemos que efectivamente aparece la palabra **PRINT** en la parte superior del saliente:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-p-PRINT.svg)  

Tras hacer **un reset de la máquina**, el intérprete se encuentra en el modo `K`, aunque el cursor no está visible. Esto es lo que vemos:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-01.png)  

Si ahora apretamos la tecla `P`, aparece impresa la palabra reservada **PRINT** en la pantalla, y a la derecha el cursor parpadeante muestra la letra `L` para indicar que ahora está en **modo letras**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-02.png)  

¡Hemos impreso nuestra primera INSTRUCCIÓN!

## Tecleando una letra

Si ahora volvemos a apretar la tecla `P`, nos aparece la letra `p`, en minúsculas. NO vuelve a salir otro PRINT porque estamos ahora en el modo letras

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-03.png)  

Observamos que seguimos estando en el modo `L`, por lo que si apretásemos otra letra, como por ejemplo la `A`, aparece en pantalla (en minúsculas). El cursor avanza hacia la siguiente posición de la derecha y el cursor sigue mostrando la `L` para indicar que seguimos en el modo letras

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-04.png)  

## Borrando una letra

Si pulsamos la tecla **DEL** para borrar, el curso se desplaza un carácter la izquierda y borra la última letra. Si lo pulsamos dos veces borramos las dos letras `a` y `p` que habíamos tecleado antes

En esta **animación** se muestra el proceso completo de mostrar "PRINT pa" y luego borrar las dos letras:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-05.gif)  

## Borrando una instrucción

Si lo que está a la izquierda del cursor es **una instrucción**, al apretar la tecla DEL **se borra la instrucción completa**. El intérprete de BASIC sabe que es una palabra reservada y la borra completamente. Observa que al borrarla el cursor muestra una `K`, para indicar que estamos en el **modo de palabras reservadas** (keywords)

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-06.png)  

En esta **animación** se escribe la instrucción **PRINT** y luego se borra

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-07.gif)  

# PRINT: Imprimiendo números

Ya estamos listos para **ejecutar nuestra primera instrucción**, que será `PRINT`. Comenzamos **imprimiendo números**, para luego pasar a **expresiones**

## Imprimiendo el número 1

Comenzamos imprimiendo en la pantalla el **número 1**. Para ello usamos la instrucción `PRINT 1`

Lo primero que hacemos es mostrar la instrucción **PRINT** pulsando la tecla `P` en el modo `K`, como ya sabemos. A continuación pulsamos la tecla `1`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-01.png)  

Para **EJECUTAR** esta instrucción apretamos la tecla **ENTER**. Nos aparece el número 1 en la esquina superior izquierda de la pantalla

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-02.png)  

En la parte inferior vemos el mensaje `0 OK, 0:1`. Nos indique el comando introducido se ha ejecutado correctamente. Aunque en este modo NO vemos el cursor, estamos nuevamente en el modo `K`

En **esta animación** lo vemos en funcionamiento

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-03.gif)  

## Imprimiendo el número 2

Repetimos el experimento, pero ahora con el número `2`. Partimos del estado anterior, en el que habíamos impreso un `1` en la pantalla. Escribimos el comando `PRINT 2` como ya sabemos: Pulsamos la tecla `P` seguida del número `2`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-04.png)  

y ahora pulsamos **ENTER**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-05.png)  

Se imprime el **número 2** debajo del número 1. Decimos que el `2` está una línea por debajo de `1`. En la parte inferior aparece el mismo mensaje de confirmación de que la instrucción se ha **ejecutado correctamente**: `0 OK, 0:1`

La instrucción `PRINT`, por defecto, imprime el número en una línea nueva

En **esta animación** se muestra el funcionamiento

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-06.gif)  

## Imprimiendo un número más grande

Seguimos practicando. Ahora vamos a imprimir un número más grande, como por ejempolo `2026`. Pulsamos `P` para obtener `PRINT` y luego escribirmos el número **dígito a dígito**: `2`, `0`, `2` y `6`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-07.png)  

Y **Pulsamos ENTER**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-08.png)  

Se nos imprime el número `2026` debajo del `2` anterior, en una **nueva línea**

En **esta animación** lo vemos en funcionamiento:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-09.gif)  

# Números negativos

Ya sabemos teclear la instrucción **PRINT** así como números compuestos de muchos dígitos. Lo siguiente que vamos a aprender es a **escribir símbolos**. Para ello tenemos que utilizar la tecla **SYMBOL SHIFT** del ZX Spectrum, que se corresponde con la tecla **CONTROL** del PC

## Imprimiendo el número -1

Para escribir números negativos tenemos que colocar delante del número el símbolo `-` (menos). Se encuentra en la tecla `J`. 

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-j-menos.svg)  

Para escribirlo en el ZX SPECTRUM hay que apretar la tecla SYMBOL SHIFT y a la vez `J`. Desde el PC hay que apretar CONTROL+`J`

Partimos del **estado de reset**. Tecleamos `P`, CONTROL-`J` y `1`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-10.png)  

y **pulsamos ENTER**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-11.png)  

Lo vemos en **esta animación**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-12.gif)  

## Imprimiendo un número negativo grande

Para practicar, vamos a imprimir el número `-17528`. Utilizamos la instrucción `PRINT -17528`. La escribimos y pulsamos ENTER

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-13.png)  

## Menos por menos es más

Cuando colocamos el signo `-` delante de un número, en realidad lo que estamos es multiplicándolo por **-1**. Es decir, lo estamos convirtiendo en **su inverso** con respecto a la suma. Si aplicamos dos signos menos, uno a continuación del otro, en realidad lo que obtenemos es el número **positivo**

Vamos a probar la instrucción `PRINT --1`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-14.png)  

Se trata de una **instrucción válida**, que produce el resultado esperado de `1`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-15.png)  

## Imprimiendo el número ---39

Podemos añadir tantos signos menos como queramos. Si el número de signos menos es **impar** entonces el número resultante será **negativo**. Pero si hay un número par de signos menos, entonces será **positivo**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-16.png)  

Efectivamente, al ejecutar el comando `PRINT ---39` obtenemos -39 como resultado, porque hay un número impar de signos menos

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-number-17.png)  

# Sumando números

Seguimos practicando con el teclado y la escritura de símbolos. Ahora vamos a realizar **cálculos** muy sencillos: **suma de números**. Para realizar la suma tenemos que teclear el símbolo `+`, que se encuentra en la letra `K`. Hay que apretar **SYSMBOL SHIFT** (o CONTROL en el PC) junto con la tecla `K`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-k-mas.svg) 

## Sumando 1+1 

Para realizar la operación `1+1` ejecutamos la instrucción `PRINT 1+1`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-01.png)  

Nos devuelve el valor `2` en la pantalla

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-02.png)  

## Sumando numeros más grandes

Ejecutamos la instrucción `PRINT 12345+67890`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-03.png)  

Obtenemos el resultado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-04.png)  

## Sumando números con signo

Las restas en realidad son también sumas, pero lo que se suma es el inverso del número. Por eso no hace falta poner el signo + si el segundo operando es negativo. Como ejemplo vamos a probar la instrucción `PRINT 6-10`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-05.png)  

que da como resultado **-4**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-07.png)  

# Multiplicaciones

La multiplicación de dos números se realiza con el símbolo `*` (asterisco) que se encuentra en la tecla `B`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-b-producto.svg)  

## Operación 2*3

Realizamos la operación `2*3` con la instrucción `PRINT 2*3`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-08.png)  

Este es el resultado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-09.png)  

## Otras operaciones

Realizamos dos multiplicaciones más, de forma independiente. Ejecutamos estas insrucciones:

* `PRINT 1500*2000`
* `PRINT 2 * -3`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-10.png)  

Este es el resultado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-11.png)  

# Poniéndo paréntesis

Para cambiar la prioridad de las operaciones utilizamos paréntesis, que se encuentran en las teclas `8` y `9`. Obtenemos los paréntesis pulsando la tecla **SYMBOL SHIFT** (o CONTROL en el PC)  

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclas-8-9-parentesis.svg)  

Como ejemplo realizamos estas tres operaciones:

* `PRINT (2+3)*10`
* `PRINT -(10+2)`
* `PRINT ((5))`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-12.svg)  

Este es el resultado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/print-expr-13.png)  

Como observamos con la operación 3, se pueden poner todos los paréntesis que se quieran, siempre y cuando haya tantos de apertura como de cierre, o de lo contrario se produce un error

# Error de sintáxis en la expresión

Puede ocurrir que al escribir un comando cometamos un error de sintásis, y se genere una **expresión incorrecta**. Un caso típico es cuando el número de paréntesis de apertura es diferente a los de cierres

Como ejemplo vamos a probar esta **instrucción incorrecta**: `PRINT ((2+3)`. Es incorrecta porque falta un paréntesis de cierror (o sobra uno de apertura). Al pulsar **ENTER** el intérprete detecta el error y muestra el carácter `?` parpadeando junto al lugar donde se ha encontrado el error:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/error-01.png)  

Si volvemos a pulsar ENTER el error persiste. Hasta que no se resuelva no se procesa la instrucción

En esta **animación** lo vemos en funcionamiento

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/error-02.gif)  

Se produce el error al darle al ENTER. Luego se corrige y la instrucción se ejecuta correctamente

# Instrucción ABS: Obteniendo el valor absoluto

La instrucción **ABS** es la función matemática de obtención del **valor absoluto**. Se encuentra en la tecla `G`, y para obtenerla es preciso pasar al **modo extendido**, pulsando la tecla **ALT GR** en el PC. Estamos probando precisamente esta instrucción para practicar la obtención de instrucciones en modo extendido

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-g-abs.svg)  

Para calcular el valor absoluto del valor `-10` utlizamos la instrucción `PRINT ABS -10`. Para obtenerla hay que apretar las siguientes teclas: `P`, `ALT-GR`, `G`, `CONTROL`-`J`, `1` y `0`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/abs-01.png)  

Este es el resultado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/abs-02.png)  

Ahora probamos con un número positivo. Esta es la instrucción `PRINT ABS 12345`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/abs-03.png)  

Este es el resultado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/abs-04.png)  

# Instrucción REM: escribiendo mensajes, símbolos e instrucciones

Para terminar de practicar, vamos a usar la instrucción **REM**, que sirve para poner **comentarios**. El intérprete de BASIC en realidad **ignora** esta instrucción: no hace nada. Tras la palabra reservada **REM** podemos escribir LO QUE QUERAMOS. Y por eso nos va a servir para **practicar** con la escritura de instrucciones y símbolos

La instrucción **REM** es accesible mediante la tecla `E`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-e-rem.svg)  

Escribimos nuestra primera instrucción REM junto con un mensaje y unos símbolos:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/REM-01.png)  

Al pulsar **ENTER** se ejecuta, aunque el intérprete no hace nada, salvo informar de que la instrucción se ha ejecutado con éxito

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/REM-02.png)  

Para practicar, vamos a poner en una instrucción REM TODOS los símbolos e instrucciones asociados a la tecla `A`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/tecla-A.svg):

Esta es la instrucción a generar: `REM STOP READ ~aaaAAA`. La palabra reservada **NEW** no la podemos poner porque es de acceso directo y sólo aparece en el modo K

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/REM-03.png)   

En este otro ejemplo escribimos la instrucción: `REM <> () [] {} \/ | ©`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/REM-04.png)   

# Resumen de instrucciones y símbolos dominados

Poco a poco vamos desbloqueando instrucciones y símbolos del BASIC del ZX Spectrum. Estos son los que ya tenemos dominados

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclas-resumen.svg)  

# Mapa del teclado conocido

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L2/teclado-conocido.svg)  

# Conclusiones

Ya tenemos dominado el teclado del ZX Spectrum, y podemos escribir cualquier instrucción o símbolo. En el camino hemos aprendido nuestra primera instrucción: **PRINT**, que nos ha servido para **imprimir números** y **expresiones matemáticas** en la pantalla. ¡Ya podemos usar el ZX Spectrum como una calculadora!

También hemos aprendido la instrucción **ABS** para calcular el valor absoluto, y la instrucción **REM** para poner comentarios, y que el intérprete de BASIC ignora. La hemos usado para practicar escribiendo instrucciones y símbolos

¡Ya está todo listo para empezar a programar!

# Autor  
* [Juan González-Gómez](https://obijuan.github.io/) (Obijuan)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-urjc-gsyc.svg)  

# Licencia

[![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces
* [Manual de usuario del ZX Spectrum+ (PDF)](https://trastero.speccy.org/cosas/manuales/ZXSpectrum+GuiaParaElEmpleo.pdf)  

