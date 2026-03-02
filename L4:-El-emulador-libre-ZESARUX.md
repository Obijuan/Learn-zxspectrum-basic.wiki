(portada)  
🚧 TODO 🚧  

# L4: El emulador libre ZESARUX

* **Objetivos de la sesión**:  
🚧 TODO 🚧  

# Contenido

* [Introducción](#introducci%C3%B3n)  
* [Puesta en marcha de ZESARUX](#puesta-en-marcha-de-zesarux)  
  * [Instalación](#instalaci%C3%B3n)  
  * [Arranque y configuración inicial](#arranque-y-configuraci%C3%B3n-inicial)  
  * [Selección de la máquina: ZX Spectrum+](#selecci%C3%B3n-de-la-m%C3%A1quina-zx-spectrum)  

🚧 TODO 🚧  

# Introducción

Este curso lo hemos empezado con el emulador **Retro Virtual Machine**, porque es muy fácil de utilizar y es visualmente muy atractivo. Esto hace que la curva de aprendizaje sea muy baja: es muy fácil empezar a usarlo

Una vez que ya lo sabemos manejar, y tenemos confianza, es el momento de migrar a uno más avanzado: [ZESARUX](https://github.com/chernandezba/zesarux). Este emulador tiene una gran ventana: es software libre. Y por tanto pertenece al **Patrimonio Tecnológico de la Humanidad**

ZESARUX es el emulador que utilizamos para programar en ensamblador el ZX Spectrum en este cuaderno técnico: [Libro: Ensamblador para ZX Spectrum](https://github.com/Obijuan/Learn-zx-spectrum-asm/wiki/Libro:-Ensamblador-para-ZX%E2%80%90Spectrum)  

# Puesta en marcha de ZESARUX

Primero lo vamos a instalar, y luego a configurar para tener un ZX SPECTRUM+

## Instalación

Para instalarlo nos vamos su página en Github: [ZESARUX en Github](https://github.com/chernandezba/zesarux)  

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/install-01.png)  

Pinchamos en **Releases** y bajamos hasta **ZEsarUX-12.1** que es la versión que vamos a instalar

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/install-02.png)  

En la parte inferior encontramos los archivos para todas las plataformas. Seleccionamos el nuestro. En mi caso, como tengo **UBUNTU LINUX**, descargo: [ZEsarUX_linux-12.1-ubuntu22_x86_64.tar.gz](https://github.com/chernandezba/zesarux/releases/download/ZEsarUX-12.1/ZEsarUX_linux-12.1-ubuntu22_x86_64.tar.gz)  

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/install-03.png)  

Descomprimimos el archivo en un **directorio temporal** y ejecutamos `sudo ./install.sh`

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/install-04.png)  

¡Ya está instalado!  

## Arranque y configuración inicial

Abrimos un terminal y lanzamos el emulador con este comando: `zesarux`. Esto es lo que aparece en el terminal:

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-01.png)  

Y se nos abre esta ventana, donde vemos el ZX Spectrum 48K. Automáticamente, como es la primera vez, se nos abre una ventana para la configuración de **idioma**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-02.png)  

Yo selecciono Español (aunque Inglés estaría bien también). Pinchamos con el **Botón izquierdo** del ratón

En esta siguiente opción no quitamos nada. Pulsamos **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-03.png)  

Ahora nos pregunta si queremos que se auto-grabe el estado de la máquina. Pinchamos en **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-04.png)  

La opción de los mensajes de ayuda **LOS DESHABILITAMOS**, y pinchamos en **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-05.png)  

Los **TOOLTIPS** los dejamos también desactivados (opción por defecto). Pinchamos en **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-06.png)  

Los atajos de teclado los dejamos activados (opción por defecot). Pinchamos en **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-07.png)  

**NO** activamos el **ZX DESKTOP**. Esto lo podemos hacer en cualquier momento, así que lo dejamos deshabilitado (por defecto viene activado). Pinchamos en **OK**

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-08.png)  

Y ya por fin llegamos a la última pantalla, que nos informa que ya se ha terminado. Para cerrar la ventana pinchamos en la **X** de la esquina superior izquierda de la ventana

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-09.png)  

Se nos abre la máquina por defecto: ZX Spectrum 48k. ¡Listos para trabajar!

![](https://github.com/Obijuan/Learn-zxspectrum-basic/blob/main/wiki/L4/config-10.png)  

## Selección de la máquina: ZX Spectrum+

🚧 TODO 🚧  



🚧 TODO 🚧  
* Comandos de prueba
* El teclado
* Cargando ficheros .tap
* Spectrum Next
* Carga de ficheros .tap en el next

