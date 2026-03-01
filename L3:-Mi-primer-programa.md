![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/portada.svg)   

# L3: Mi primer programa

* **Objetivos de la sesión**:   
  * Crear un programa con pocas instrucciones
  * Editar programas: añadir, quitar y editar instrucciones
  * Ejecutar programas
  * Grabar programas en cintas
  * Leer programas de cintas
  * Escribir programas en el PC y ejecutarlos en el emulador

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Instrucción CLS: Borrando la pantalla](#instrucci%C3%B3n-cls-borrando-la-pantalla)  
* [Primer programa: Imprimiendo los números 1 y 2](#primer-programa-imprimiendo-los-numeros-1-y-2)  
  * [Números de línea](#n%C3%BAmeros-de-l%C3%ADnea)  
  * [Añadiendo la segunda instrucción](#a%C3%B1adiendo-la-segunda-instrucci%C3%B3n)  
  * [Completando el programa](#completando-el-programa)  
  * [Instrucción RUN: Ejecutando el programa](#instrucci%C3%B3n-run-ejecutando-el-programa)  
* [Instrucción LIST: Mostrando el programa](#instrucci%C3%B3n-list-mostrando-el-programa)  
* [Guardando el estado de la máquina](#guardando-el-estado-de-la-m%C3%A1quina)  
* [Ficheros .tap: Imágenes de cinta](#ficheros-tap-im%C3%A1genes-de-cinta)  
  * [Grabando un programa basic en un fichero .tap](#grabando-un-programa-basic-en-un-fichero-tap)   
  * [Cargando un programa BASIC desde un fichero .tap](#cargando-un-programa-basic-desde-fichero-tap)  
* [Ejemplo 2: Prog-02-bas: Líneas 10, 20 y 30](#ejemplo-2-prog-02-bas-l%C3%ADneas-10-20-y-30)  
* [Ejemplo 3: Prog-03-bas: Añadiendo comentarios](#ejemplo-3-prog-03-bas-a%C3%B1adiendo-comentarios)  
* [Editando los programas](#editando-los-programas)  
  * [Editando los programas](#a%C3%B1adiendo-l%C3%ADneas)  
  * [Modificando una línea](#modificando-una-l%C3%ADnea)  
  * [Borrando una línea](#borrando-una-l%C3%ADnea)  
* [Programando en BASIC desde el PC](#programando-en-basic-desde-el-pc)  
  * [Editando con el VSCODE](#editando-con-el-vscode)  
  * [Convertir el .BAS a .TAP](#convertir-el-bas-a-tap)  
  * [Conversión mediante la utilidad bas2tap](#conversi%C3%B3n-mediante-la-utilidad-bas2tap)  
  * [Carga del fichero .TAP desde el emulador](#carga-del-fichero-tap-desde-el-emulador)  
* [Resumen de instrucciones y símbolos dominados](#resumen-de-instrucciones-y-s%C3%ADmbolos-dominados)   
* [Mapa del teclado conocido](#mapa-del-teclado-conocido)  
* [Conclusiones](#conclusiones)  
* [Autor](#autor)  
* [Licencia](#licencia)
* [Enlaces](#enlaces)  


# Introducción

Como ya tenemos dominado el teclado, es el momento de **escribir nuestro primer programa** en **BASIC**, que consta de varias instrucciones. Aprenderemos a introducirlo y ejecutarlo. Aprovecharemos también para aprender la instrucción **CLS**, que borra la pantalla

Una vez creado un programa, necesitamos **un mecanismo** para volver a cargarlo si arrancamos el ZX Spectrum o hacemos un reset. Lo que haremos será guardar el programa en una **cinta** (tape), materializada en un archivo con extensión `.tap`. Esta cinta la podemos cargar en cualquier momento para recuperar el programa. Así es como se trabajaba en los años 80

Sin embargo, ahora tenemos herramientas más potentes. Es posible **guardar el estado** de la máquina en un archivo `*.rvmstate` y abrirlo en cualquier momento. Así tenemos **acceso instantáneo** a los programas. El único inconveniente es que estos **ficheros de estado** sólo se pueden abrir con el **Retro Virtual Machine**. Cada **emulador** tiene **su propio formato** y no son compatibles. Para intercambiar programas entre ellos es necesario usar fichero `*.tap`

Por último, veremos cómo es posible meter programas en BASIC sin necesidad de teclearlos en el ZX Spectrum. Los escribimos en **un archivo de texto en el PC**, los convertimos a fichero `*.tap` y los cargamos. Este flujo de trabajo es mejor, ya que no hace falta conocer todos los detalles del teclado del ZX Spectrum

# Instrucción CLS: Borrando la pantalla

Cuando **ejecutamos un programa**, normalmente queremos que empiece imprimiendo la información en la parte superior, con la **pantalla limpia**, para que los datos mostrados no se mezclen con los del programa anterior

Para borrar la pantalla utilizamos la **INSTRUCCIÓN CLS** (Clear Screen), que se encuentra en la tecla `V`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Tecla-v-cls.svg)   

Supongamos que hemos impreso los números 1 y 2 en la pantalla, como hemos hecho en la sesión anterior:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/cls-01.png)  

Ahora queremos borrar la pantalla. Pulsamos la tecla `V` para que aparezca la instrucción **CLS**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/cls-02.png)  

Pulsamos **ENTER**, se ejecuta el comando y **la pantalla se borra**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/cls-03.png)  

# Primer programa: Imprimiendo los numeros 1 y 2

Vamos a construir nuestro **primer programa**, que hace automáticamente lo que hemos hecho en el apartado anterior: **imprimir los números 1 y 2** en líneas diferentes. Sabemos cómo hacerlo comando a comando:

1. Borramos la pantalla para empezar en una pantalla limpia: `CLS`
2. Imprimimos el número 1: `PRINT 1`
3. Imprimimos el número 2: `PRINT 2`

## Números de línea

Los programas son un conjunto de instrucciones, que se ejecutan secuencialmente, una detrás de otra. Es decir, que **están ordenadas**. Primero se hace una cosa, luego otra, luego otra...

En el lenguaje BASIC este orden se indica escribiendo un **número** delante de la **instrucción**. Siguiendo las instrucciones que hemos puesto, la primera instrucción es `CLS`. La ponemos en la **línea 1**, porque es **la primera instrucción**. Escribimos este comando: `1 CLS`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-01.png)  

Pulsamos **ENTER**. La instrucción CLS **NO SE EJECUTA**, sino que se **ALMACENA** y se muestra en la parte superior de la pantalla. Lo que vemos es un programa que consta de una única instrucción

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-02.png)  

En la izquierda vemos el **Número de línea**. A continuación el símbolo `>` que indica que es la **instrucción actual**. Es decir, es la última que se acaba de introducir. Es una **flecha** que nos permite señalar una instrucción concreta de nuestro programa. La llamamos **CURSOR**. Para diferenciarla del otro Cursor, a veces usaremos el término **CURSOR VERTICAL**. Y por último tenemos la instrucción **CLS**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-03.png)  

El cursor de la parte inferior muestra una `K` para indicar que estamos en **modo instrucción**: listos para introducir la siguiente instrucción

## Añadiendo la segunda instrucción

Vamos a introducir la segunda instrucción, que imprime el número 1. Como la queremos poner a continuación de la instrucción 1, usamos la **linea 2**. Escribimos: `2 PRINT 1`, y pulsamos **ENTER**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-04.png)  

La nueva instrucción se coloca debajo de la anterior, porque hemos puesto un número de línea mayor. El programa **SIEMPRE** se muestra de forma ordenada, de la líneas menores a las mayores

Observamos cómo el **CURSOR VERTICAL** ahora está señalando a **la instrucción 2** que es la última que hemos introducido

## Completando el programa

Para terminar el programa introducimos la última instrucción, para imprimir el número 2. La situamos debajo de la anterior, en la **línea 3**. Tecleamos: `3 PRINT 2`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-05.png)  

¡Ya tenemos el programa listo!

## Instrucción RUN: Ejecutando el programa

Para que nuestro programa se ejecute hay que utilizar la instrucción **RUN**, que se encuentra en la tecla `R`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Tecla-R-run.svg)  

 Esta instrucción NO forma parte de nuestro programa. Es la instrucción que utilizamos para decirle al intérprete de BASIC que debe ejectar nuestro programa

Pulsamos la tecla `R` para que aparezca **RUN**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-06.png)  

Al apretar **ENTER** se ejecuta el programa. Se borra la pantalla, se muestran los números 1 y 2 y termina

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/prog-07.png)  

En la parte inferior vemos el mensaje `0 OK, 3:1`, que indica que el programa se ha terminado de ejecutar, sin ningún error. El `0 OK` indica que NO hay errores. El número `3` nos dice que la última instrucción que se ha ejecutado es la de la **línea 3**. El `:1` que hay tras el `3` indica que es la primera instrucción de la línea 3. Veremos más adelante que en una línea podemos situar **varias instrucciones** 

¡Hemos ejecutado nuestro primero programa!

# Instrucción LIST: Mostrando el programa

Al ejecutar el programa la pantalla se ha borrado y se ha mostrado nueva información. En nuestro caso los números 1 y 2. El listado del programa **ha desaparecido**. Si queremos volver a verlo hay que ejecutar la instrucción **LIST**, que se encuentra en la tecla `K`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Tecla-K-list.svg)  

Pulsamos la tecla `K` para obtener el comando **LIST**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/list-01.png)  

y pulsamos **ENTER**. Se nos imprime el listado del programa, con sus 3 instrucciones. Pero se hace en la posición actual de la pantalla. La instrucción LIST **NO BORRA LA PANTALLA**, sino que muestra el programa a partir de la línea actual de la pantalla

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/list-02.png)  

Por eso, normalmente, para mostrar programas cortos primero hacemos un **CLS** y luego un **LIST**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/list-03.png)  

# Guardando el estado de la máquina

Para guardar nuestro programa en un fichero y así poder recuperarlo más tarde para continuarlo o modificarlo, lo que hacemos es **grabar el estado de la máquina**. Nos vamos al **menú** de Retro Virtual machine y pinchamos en la opción **Save state**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-state-01.png)  

Escribimos el nombre del programa. En nuestro caso es `prog-01-bas.rvmstate`. Es importante poner la extensión `.rvmstate`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-state-02.png)  

Ahora ya podemos, en cualquier momento, **cargar este estado** y continuar exactamente en el mismo punto donde lo habíamos dejado

# Ficheros .tap: Imágenes de cinta

En el ZX Spectrum original, los programas se guardan en una **cinta** de cassette. Estas cintas contiene varios bloques: el nombre del programa, el dibujo de la pantalla, el código máquina, el programa en basic...

Los ficheros con extensión `.tap` representan una **cinta virtual**. Contienen los mismo bloques y la misma información que la cinta, pero directamente en **digital** (no hay sonido grabados en ellas). Esto nos permite grabar nuestros programas en un archivo .tap, y luego leerlos, de manera **muy rápida**

La ventaja de los ficheros **.tap** es que son **estándares**, y que se pueden utilizar **con cualquier emulador**

## Grabando un programa BASIC en un fichero .tap

Vamos a **grabar** nuestro primero programa en una cinta, con el nombre de `prog-01-bas.tap`. Para que el spectrum envíe los datos a la cinta, a través del **cable de audio**, se utiliza la instrucción `SAVE`, que se encuentra en la tecla `S`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Tecla-S-save.svg)  

En el ZX Spectrum escribimos esta instrucción: `SAVE "Prog01"`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-01.png)  

El nombre `Prog01` es el que se va a grabar dentro de la cinta. NO es el nombre del fichero en el PC  
Pulsamos **ENTER**. El Spectrum se queda esperando a que preparemos la cinta. Cuando estemos listo hay que apretar cualquier tecla

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-02.png)  

El siguiente paso es **Preparar la cinta**. En la barra de herramientas pinchamos en el icono de la cinta

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-03.png)  

En la parte derecha aparece el **reproductor de cintas**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-04.png)  

Con el ratón pinchamos en la tecla de **PAUSE**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-05.png)  

Se nos abre una nueva ventana con más opciones. Ahora pulsamos en **NEW** para crear una **cinta nueva**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-06.png)  

Elegimos el formato. Queremos crear un fichero **.tap**, por lo que pinchamos en la cinta que pone **TAP**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-07.png)  

Se nos abre un navegador de archivo donde vamos a directorio donde guardar el fichero .tap. Escribimos su nombre: `Prog-01-bas.tap` y pinchamos en **SAVE**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-08.png)  

Nos aparece la nueva cinta creada. Pinchamos en **CLOSE**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-09.png)  

Vemos el reproductor de cintas con la nueva cinta dentro

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-10.png)  

Pulsamos en la tecla de **RECORD** para comenzar la grabación

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-11.png)  

El botón de **RECORD** se queda pulsado, la cinta comienza a **moverse** y en la parte superior veremos el mensaje **Tape recording...**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-12.png)  

Desde el Spectrum pulsamos cualquier tecla. Empieza la grabación. En los bordes veremos las típicas líneas características de la carga y grabación de programas en el Spectrum

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-13.png)  

Cuando termina el proceso veremos el mensaje de **OK** en la parte inferior, indicando que la grabación se ha realizado con éxito. Pulsamos el botón de **STOP** en la grabadora

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/save-14.png)  

¡Hemos grabado nuestro programa en formato .tap! Ahora lo podemos abrir con cualquier emulador

## Cargando un programa BASIC desde fichero .tap

Ahora vamos a realizar el proceso inverso. Partimos de un ZX Spectrum recién **arrancado** y queremos cargar el programa BASIC que se encuentra en el fichero `Prog01-bas.tap`. La carga se realiza con la instrucción `LOAD` que se encuentra en la letra `J`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Tecla-J-load.svg)  

Partimos de ZX Spectrum recién **arancado**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-01.png)  

Escribimos el comando `LOAD ""`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-02.png)  

y pulsamos **ENTER**. La pantalla se pone en **blanco**. Pinchamos en el icono del reproductor de cassetes en la barra de herramientas y pulsamos el botón de **STOP/EJ**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-03.png)  

Ahora seleccionamos el fichero a cargar: `Prog01-bas.tap` y pichamos en **OPEN**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-04.png)  

Vemos la cinta dentro del reproductor. Pulsamos el botón de **PLAY**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-05.png)  

Y se empieza a cargar el programa:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-06.png)  

Cuando termina vemos el nombre del programa en la parte superior y el mensaje de `0 OK, 0:1` en la parte inferior

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-07.png)  

Si usamos el comando **LIST** vemos el listado del programa, para verificar que la carga se ha completado

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/load-08.png)  

¡Ya hemos cargado nuestro primer programa!

# Ejemplo 2: Prog-02-bas: Líneas 10, 20 y 30

Esta es la pinta que tiene nuestro **primer programa**:

```basic
1 CLS
2 PRINT 1
3 PRINT 2
```

Pero tiene un **problema**. Si ahora quisiéramos añadir una instrucción nueva entre la que está en la línea 1 y la línea 2... ¿Qué número de línea le asignamos?. Los números de línea tienen que ser **número enteros**. Por tanto no podemos usar como número de línea 1.5

La solución es **escribir** los programas usando **números de línea múltiplos de 10**. Así que el programa anterior lo reescribimos de esta otra manera:

```basic
10 CLS
20 PRINT 1
30 PRINT 2
```

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Prog02-bas.png)  

y lo guardamos como **Prog02-bas** en los dos formatos que conocemos:
* `Prog02-bas.tap`
* `Prog02-bas.rvmstate`

Ahora entre cada instrucción tenemos espacio para meter **10** instrucciones nuevas. Este es el estándar en el lenguaje BASIC. SIEMPRE escribieremos los programas utilizando esta nomenclatura de múltiplos de 10. Y al modificarlos añadiremos las líneas intermedias necesarias

# Ejemplo 3: Prog-03-bas: Añadiendo comentarios

Es importante añadir comentarios a nuestros programas. Se ponen con la instrucción **REM** que ya conocemos. Vamos a insertar un comentario al comienzo, en la **línea 5**, donde pondremos el nombre. Así queda el programa:

```basic
5 REM ==== Prog03-bas ====
10 CLS
20 PRINT 1
30 PRINT 2
```

Para añadir la línea 5 basta con escribirla en la parte inferior:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Prog03-bas-01.png)  

Al pulsar **ENTER** la instrucción se inserta en su posición correcta: en este caso en la primera línea

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Prog03-bas-02.png)  

Observa que el **cursor vertical** se coloca en la nueva línea insertada

# Editando los programas

Vamos a aprender a modificar los programas, añadiendo nuevas instrucciones, borrando líneas y editando líneas ya existentes. Partimos del programa `Prog04-bas` de la sección anterior y vamos a modificarlo

## Añadiendo líneas

Ya sabemos cómo añadir nuevas líneas. Basta con escribir el nuevo número de línea seguido de la instrucción. Vamos a añadir la línea 40 para imprimir la suma 1+2:  `40 PRINT 1+2`:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-01.png)  

Pulsamos **ENTER**. Se añade la nueva línea:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-02.png)  

## Modificando una línea

Supongamos que queremos modicar la **línea 5**, para cambiar el nombre del programa. Ahora es `Prog04-bas`. Pulsamos en la tecla de la flecha hacia arriba hasta situar el **cursor vertical** sobre la línea 5

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-03.png)  

Ahora apretamos la tecla **EDIT**, que en el PC se corresponde con la tecla **TAB**. La línea 5 pasa a la zona inferior, donde la podemos modificar

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-04.png)  

Desplazamos el cursor hacia la derecha para llegar al nombre del programa

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-05.png)  

Realizamos el cambio:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-06.png)  

y pulsamos **ENTER**. La nueva línea queda modificada

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-07.png)  

## Borrando una línea

Para aprender a borrar líneas vamos a insertar primero una nueva línea, para luego borrarla. Escribimos: `35 REM Linea a borrar`. El programa nos queda así:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-08.png)  

Para borrar la línea sólo hay que **esribir su número**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-09.png)  

y pulsar **ENTER**. Ahora ya no existe la línea 35

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/edit-10.png)  

# Programando en BASIC desde el PC

El flujo de trabajo más cómodo es sin duda **escribir** los programas desde el PC, y luego cargarlos en el emulador para su ejecución. Los programas en basic se escriben en un archivo de texto con extensión `.bas`, usando cualquier editor, como por ejemplo el **VSCODE**

## Editando con el VSCODE

Desde el VSCODE podemos trabajar con fichero en BASIC de ZX Spectrum (.bas) utilizando la extensión **ZX-BASIC**. Lo único que incluye es resaltado de sintásis

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-01.png)  

Como experimento vamos a crear el programa `prog-05.bas`, que realiza algunas operaciones simples con números

```basic
10 REM  ==== Prog05.bas ====
20 CLS
30 PRINT 1
40 PRINT 2
50 PRINT 1+2
60 PRINT 3*4
```

Así es como queda en el VSCODE:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-02.png)  

## Convertir el .bas a .tap

Una vez que tenemos el fichero en BASIC en modo texto, hay que generar el fichero `.tap`. Esto lo podemos hacer de varias formas

### Conversión online

La forma más sencilla es utilizar un **conversor online**. Por ejemplo este: https://zx.remysharp.com/bas/  
Copiamos el programa en la página:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-03.png)  

y pulsamos el botón de **.TAP**. Escribimos el nombre del programa (sin extensión) y pulsamos **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-04.png)  

El fichero se descarga: `prog-05.tap`

### Conversión mediante la utilidad bas2tap

La otra alternativa es usar el programa [bas2tap](https://github.com/speccyorg/bas2tap), que convierte el **fichero de basic** en el **fichero de cinta**. En el respositorio están las fuentes, que tenemos que compilar. Nos descargamos el archivo **.zip** con el repositorio y ejecutamos **make** para compilar

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-05.png)  

Aparecen algunos Warnings pero se genera correctamente el ejecutable **bas2tap** que copiamos a un directorio del path, para que esté accesible. Yo lo dejo metido en `/home/obijuan/.local/bin/`, que lo tengo accesible desde el path

Así, desde cualquier otro directorio lo puedo invocar:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-06.png)  

Para hacer la conversión del programa `prog-05.bas` lo voy a lanzar desde el terminal del VSCODE:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-07.png)  

Se genera el fichero `prog-05.tap` correctamente

## Carga del fichero .tap desde el emulador

El último paso es cargar el fichero *.tap* en el emulador, que ya lo sabemos hacer

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-08.png)  

Ya tenemos el programa cargado. Lo ejecutamos para probarlo:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/PC-09.png)  

# Resumen de instrucciones y símbolos dominados

Estas son las instrucciones que hemos aprendido en esta sesión

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/Teclas-resumen.svg)  

# Mapa del teclado conocido

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L3/teclado-conocido.svg)  

# Conclusiones

Ya sabemos cómo crear programas, ejecutarlos, listarlos, modificarlos, grabarlos y cargarlos. Los sabemos crear dentro del emulador, como se hacía antaño, pero también sabemos cómo hacerlo desde el PC, usando un editor de textos moderno. A partir del archivo de texto en basic creamos el fichero de cinta *.tap* y lo cargamos en el emulador

Lo que queda por hacer es aprender el funcionamiento del resto de instrucciones BASIC, y cómo combinarlas astutamente para construir los programas que queramos

# Autor  
* [Juan González-Gómez](https://obijuan.github.io/) (Obijuan)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-urjc-gsyc.svg)  

# Licencia

[![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces
* [Conversor online de .bas a .tap](https://zx.remysharp.com/bas/)  
* [Programa bas2tap](https://github.com/speccyorg/bas2tap). Conversor de fichero en Basic (.bas) a .tap
