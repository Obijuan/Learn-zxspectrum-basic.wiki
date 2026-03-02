![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/Portada.png)  

# L1: Emulador para ZX-Spectrum

* **Objetivos de la sesión**: 
  * Poner el marcha el emulador de zx-spectrum: **Retro Virtual Machine**
  * Crear una máquina virtual de tipo ZX-Spectrum+
  * Añadir/quitar máquinas al escritorio de Retro Virtual Machine
  * Configurar la pantalla

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Instalación](#instalaci%C3%B3n)  
* [Arranque](#arranque)  
* [Creando máquinas virtuales: ZX Spectrum+](#creando-m%C3%A1quinas-virtuales-zx-spectrum)  
* [Borrando máquinas](#borrando-m%C3%A1quinas)  
* [Añadiendo máquinas ya creadas](#a%C3%B1adiendo-m%C3%A1quinas-ya-creadas)  
* [Arrancando la máquina](#arrancando-la-m%C3%A1quina)  
* [Reiniciando la máquina](#reiniciando-la-m%C3%A1quina)  
* [Configurando la pantalla](#configurando-la-pantalla)  
* [Conclusiones](#conclusiones)  
* [Autor](#autor)  
* [Licencia](#licencia)
* [Enlaces](#enlaces) 

# Introducción

Vamos a aprender el [lenguaje BASIC](https://es.wikipedia.org/wiki/BASIC) del ordenador retro [ZX-spectrum](https://es.wikipedia.org/wiki/Sinclair_ZX_Spectrum). Lo podemos hacer bien usando el propio ZX-Spectrum, si disponemos de uno, bien utilizando [ZX-Spectrum-Next](https://es.wikipedia.org/wiki/ZX_Spectrum_Next), que es una versión compatible, pero moderna o bien utilizando **un emulador**

La opción más cómoda es esta última: utilizar un emulador. Hay muchos. Y todos muy buenos. El que he elegido para hacer este curso es el [Retro Virtual Machine](https://www.retrovirtualmachine.org/), por su simplicidad. Más adelante migraremos a uno Libre, el ZESARUX    

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/Intro-01.png)  

En esta primera sesión lo vamos a **poner en marcha** y dejarlo **configurado**

# Instalación

Para instalar **RetroVirtualMachine** nos vamos a [la sección de descargas](https://www.retrovirtualmachine.org/download/)  y pinchamos en la máquina donde la queremos instalar. En mi caso tengo un **Linux Ubuntu 24.04.4 LTS**. Pincho en **Linux X64 .deb**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/Install-01.png)  

La versión a instalar es la **V2.1.20**

Nos descargamos el fichero `RetroVirtualMachine.2.1.20.Linux.x64.deb` y lo instalamos como un paquete Debian:

```bash
dpkg -i RetroVirtualMachine.2.1.20.Linux.x64.deb
```
# Arranque

Una vez instalado el paquete Debian, tenemos acceso a RetroVirtual Machine como cualquier otra aplicación de escritorio. Desde ubuntu nos vamos a la parte superior izquierda y buscamos **RetroVirtual**...

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/retroVM-exec-01.png)  

Pinchamos en el icono superior donde pone **Retro Virtual Machine**, y se nos abre la aplicación

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/retroVM-exec-02.png)  

Obtenemos el mismo resultado si ejecutamos desde la consola el comando `RetroVirtualMachine`. Esto es lo que aparece en la línea de comandos

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/retroVM-exec-03.png)  

y a continuación se nos abre la aplicación (mismo pantallazo anterior)

# Creando máquinas virtuales: ZX Spectrum+

Lo primero que vamos a hacer es **crear** la **máquina virtual** que vamos a utilizar, que será un **ZX Spectrum+**. He elegido este porque fue el primer ordenador que tuve yo. Me lo compraron mis padres en el 1984, y justo el que acababa de salir era el ZX-Spectrum+. En el interior es exactamente igual que el ZX-Spectrum 48K, pero cambia la estética exterior: tiene un teclado negro más profesional que su antecesor, que tenía teclas de goma

Para crearlo nos vamos al **menú** de la parte superior izquierda del Retro Virtual machine:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-01.png)  

Se despliega el menú donde aparecen nuevas opciones. Pinchamos en **Create machine**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-02.png)  

Nos aparecen todas las máquinas que se pueden emular. Seleccionamos el **ZX Spectrum** y pinchamos en **NEXT**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-03.png)  

Ahora seleccionamos el **tipo** de ZX Spectrum. En nuestro caso es el **ZX Specrum 48K**. Luego pinchamos en **NEXT**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-04.png)  

Por último seleccionamos **el modelo**. El que vamos a usar es el **ZX Spectrum+**. ¡OJO! Hay dos versiones, la normal y la que está en español. El primero que sacaron en españa fue el inglés, que es el que tuve yo, y es el que vamos a elegir. Es importante elegir exactamente este mismo modelo para poder **reutilizar** las imágenes generadas en este curso. No serán válidas para otra máquina distinta de esta. Por ello, **NO elijas la que está en español**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-05.png)  

Pinchamos en el botón **Create**. Se nos abre un explorar de ficheros para **grabar** la máquina actual. El nombre que le he puesto es **zx-spectrum+.rvm**. La **extensión .rvm** es la que utiliza la aplicación para reconocer que se trata de una **máquina**. ¡NO LA CAMBIES!

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-06.png)  

Ahora ya nos aparece la nueva máquina creada, dentro del **escritorio** de Retro Virtual machine

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-creation-07.png)  

Podemos crear todas las máquinas que queramos, y de cualquier tipo. Sólo hay que tener la precaución de que **para este curso**, la máquina que usaremos el el **ZX SPECTRUM+ (En inglés)**

# Borrando máquinas

Igual que hemos creado una máquina y la hemos añadido en nuestro **Desktop**, también la podemo **BORRAR**. Basta con situar el ratón encima de la máquina y pulsar el **botón derecho**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-remove-01.png)  

Nos aparece un menú contextual. Si pinchamos en **X CLOSE** la máquina desaparece de nuestro escritorio. PERO el fichero que hemos creado NO SE BORRA. En cualquier momento lo podemos volver a añadir

# Añadiendo máquinas ya creadas

En cualquier momento podemos añadir a nuestro escritorio **máquinas previamente creadas**. Puedes ser máquinas creadas por nosotros o por otras personas. Simplemente hay que tener el fichero **.rvm** en nuestro ordenador y abrirlo desde el Retro Virtual Machine

Entramos en el **Menú** y pinchamos en **Open Machine...**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-open-01.png)  

Ahora seleccionamos el archivo **.rvm** con la máquina que queremos añadir

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-open-02.png)  

Y se nos añade al escritorio, como teníamos originalmente:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-open-03.png)  

En el repositorio de este curso puedes encontrar la **máquina ZX Spectrum+** ya creada y configurada para trabajar. Bájate este fichero: [zx-spectrum+.rvm](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/Machines/zx-spectrum%2B.rvm?raw=true) y añade la máquina al escritorio, como hemos visto

# Arrancando la máquina

Arrancar la máquina virtual es **muy sencillo**. Sólo hay que situarse sobre la máquina y hacer **doble click** con el botón izquierdo del ratón. También podemos darle al botón derecho y pinchar en la opción **RUN**

Al hacerlo se nos **abre una nueva ventana** con un monitor que inicialmente está apagado

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-run-01.png)  

Para encenderlo situamos el cursor dentro de la nueva ventana, y en la parte superior se desplegará automáticamente una **barra de herramientas**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-run-02.png)  

Pinchamos en el **botón de encendido** de la barra de herramientas, que está situado justo en el extermo izquierdo. y ¡La máquina arranca!. Tenemos nuestro flamante ZX Spectrum+ funcionando!

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-run-03.png)  

> [!IMPORTANT]  
> ¡Información importante! La máquina **mantiene su estado** cuando se cierra. Por ello, al arrancarla, NO EMPIEZA COMO SI LA HUBIESEMOS encendido, sino como la hemos dejado en la sesión anterior

Debido a esto, si ahora cerramos la máquina y la volvemos a abrir, **Ya no es necesario encenderla**. Nos aparecerá directamente en estado de reset, que es como la hemos dejado la última vez

# Reiniciando la máquina

El **reinicio** de la máquina se puede hacer de diferentes maneras. Por un lado podemos apretar el **botón de encendido/apagado**. Si tenemos la máquina encendida este botón aparecerá **en verde**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-reinicio-01.png)  

Si lo apretamos, la máquina se apaga y pasa a tener color **rojo**:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-reinicio-02.png)  

Si lo volvemos a apretar, la máquina arranca desde su estado inicial

Otra forma de reiniciar la máquina es directamente forzando un **reset**. Es como si apretásemos el **botón de reset** del espectrum. Supongamos que hemos apretado primero la tecla `P` (y por ello nos aparece en la parte inferior el texto PRINT). Hacemos un reset apretando el botón indicado:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-reinicio-03.png)   

Al hacerse se vuelve al estado inicial. En la parte superior derecha nos aparece un mensaje indicando que se ha hecho un reset

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-reinicio-04.png)  

# Configurando la pantalla

El **aspecto visual** de nuestra máquina lo podemos modificar. Por defecto aparece el spectrum conectado a un **monitor CRT**, donde se puede apreciar el "parpadeo" típico de estos monitores retro. Lo vamos a cambiar para tener una pantalla con colores más vivos y sin que se muestre el monitor

Pinchamos en el icono de la **televisión** en el panel superior:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-config-01.png) 

Al hacernos se nos depliegan muchísimas opciones para configurar la pantalla:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-config-02.png)  

🚧 DEBUG 🚧

Sólo vamos a **cambiar 2 opciones**. En el primer desplegable elegimos la opción **LCD-HDMI 240p**. Y un poco más abajo vamos a deshabilitar la opción **Overlay**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-config-03.png)  

Volvemos a pinchar en el icono de la **televisión** para salir del menú

Así es como nos queda la **máquina configurada**, tras hacer un reset:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L1/zxspectrum-config-04.png)  

Esta es la imagen que dejamos grabada en el fichero `zx-spectrum+.rvm` (y subida al repositorio). La configuración también se guarda con la máquina, por lo que a partir de ahora cada vez que la arranquemos nos aparecerá con ese aspecto

# Conclusiones

Ya sabemos cómo crear nuestra **máquina virtual** de tipo **ZX Spectrum+**, y dejarla lista para trabajar con ella. El emulador que estamos usando es el **Retro Virutal Machine**

Una gran ventaja de trabajar con el emulador es que recuerda su estado, por lo que podemos dejar un programa a medias, o un juego. Al abrir la máquina continuamos desde donde lo dejamos

# Autor  
* [Juan González-Gómez](https://obijuan.github.io/) (Obijuan)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-urjc-gsyc.svg)  

# Licencia

[![](https://github.com/myTeachingURJC/2019-20-LAB-AO/blob/master/wiki/Portada/Logo-cc-by-sa.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)  

# Enlaces
* [Ordenador ZX Spectrum](https://es.wikipedia.org/wiki/Sinclair_ZX_Spectrum) (Wikipedia) 
* [Lenguaje BASIC](https://es.wikipedia.org/wiki/BASIC) (Wikipedia)  
* [Emulador Retro Virtual Machine](https://www.retrovirtualmachine.org/)  
* [ZX Spectrum en FPGA](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/ZX%E2%80%90Spectrum#zx-spectrum). Sintetizado en la placa Alhambra-II con la Multimedia Shield
* [Learn ZX Spectrum ASM](https://github.com/Obijuan/Learn-zx-spectrum-asm/wiki). Mis notas y cursos realizados sobre la programación en ASM del Z80 y el Spectrum
  



