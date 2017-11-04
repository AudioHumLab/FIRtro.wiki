
# Qué es FIRtro.

FIRtro es un paquete de software de tipo 'black box' para filtrar y ecualizar altavoces activos, también para ecualización de sala (DRC).  Dispone de funciones de preamplificador (control de volumen calibrable con Loudness ISO 226:2003 y selección de fuentes analógicas y digitales).

El proyecto siempre ha sido hacer un aparato autónomo, una caja negra sin pantalla ni escritorio, dedicada al filtrado de altavoces y a ser un servidor de música.

Para informarse y debatir sobre FIRtro se recomienda el foro [www.che.es/uniforo](www.che.es/uniforo).

La instalación de FIRtro se hace sobre un [SO Linux](https://github.com/AudioHumLab/FIRtro/wiki/04a-Instalación-de-Linux-y-paquetes-de-SW). Los paquetes sw de audio y el sistema de scripts de FIRtro se instalan de forma automatizada y actualizable, como se detalla [aquí](https://github.com/AudioHumLab/FIRtro/wiki/04c-Instalación-automatizada).

FIRtro es un proyecto de audio HUM, diseñado inicialmente por Roberto Ripio, con la colaboración de otros aficionados. En su estado actual incorpora desarrollos de Alberto Miguélez y Rafael Sánchez. Su principal objetivo es beneficiarse de las técnicas digitales de procesamiento de señal (DSP) para el diseño y construcción de altavoces HUM.

El DSP se implementa en un PC o un microordenador a base de algortimos abiertos GPL. La infraestructura natural es un entorno Linux. RR proporciona unos algoritmos para DSP con FIRs de diseño propio (https://github.com/rripio/DSD). También se usan otras herramientas de audio disponibles con licencia GPL.

El sistema está basado principalmente en:

- El convolver de FIRs Brutefir (GPL https://www.ludd.ltu.se/~torger/brutefir.html). 
- Para la selección de entradas y algunas facilidades avanzadas usa el servidor de audio digital Jack (GLP http://www.jackaudio.org/). 
- Opcionalmente dispone de ecualización paramétrica (IIR) basada en el plugin filter del paquete fil-plugins (GPL http://kokkinizita.linuxaudio.org/linuxaudio), que es soportado en el host Ecasound (GPL http://nosignal.fi/ecasound/).

Como se ha comentado, FIRtro va ligado al software DSD (GPL https://github.com/rripio/DSD), que es una herramienta para diseñar filtros FIR para cruce de vías (xover) y para EQ de la respuesta anecoica del altavoz. Los filtros pueden ser de fase lineal o de fase mínima. La versión lp (lineal phase) consigue compensar el group delay que ocurre en un altavoz de graves, porque físicamente es un sistema pasa altos. Esta corrección proporciona un grave excepcional, coherente en el tiempo. Además se consiguen cruces de vía de altísima pendiente pudiendo extremar el rango de uso de los altavoces. Adicionalmente DSD también proporciona filtros FIR mp (minimun phase) que evitan el delay inherente a lineal phase. Los filtros para correción de sala (DRC) son minimun phase.

FIRtro también va ligado a MPD desde el inicio, que es software GPL (https://www.musicpd.org/) y es la mejor solución para gestionar una biblioteca musical. MPD es un diseño cliente / servidor. En general el servidor corre en la misma máquina que tiene los altavoces (el FIRtro en nuestro caso) y el cliente es la interfaz de usuario que puede estar en otra máquina (por ejemplo un portátil, una tablet, un smartphone).

FIRtro es un sistema cliente / servidor. Un programa servidor se ocupa de manejar todos los subsistemas y un programa cliente se comunica con él pasándole comandos. La comunicación es por socket tcp/ip lo que facilita una localización distribuida.

# La __interfaz del usuario de FIRtro__:

- Al tratarse de un proyecto HUM abierto, se sigue una filosofía “command line”, es decir todo se configura y se supervisa con comandos en un terminal.
- Los archivos de configuración son sencillos archivos de texto de tipo “.ini”.
- Los scripts que conforman el sistema FIRtro están escritos en Python.
- De cara al uso cotidiano, se dispone de herramientas gráficas y de un sistema de control **orientado a un usuario final** basado en una web cómodamente accesible desde cualquier navegador, por ejemplo un smartphone. También hay una interfaz basada en LIRC para mando a distancia IR (infrarojos).
- Como gestor de biblioteca de música, se ha elegido MPD por su universalidad. Cada usuario puede entonces usar su cliente mpd favorito, por ejemplo gmpc.

## La pantalla LCD:

![LCD](https://github.com/AudioHumLab/FIRtro/raw/master/doc/screenshots/LCD_status_p.jpg)

## La web de control:

![Web de control](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/control%20web.png)

## Clientes del servidor de música MPD

Ejemplo del cliente gmpc acceciendo a la **biblioteca musical del servidor mpd**:

![gmpc](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/gmpc.png)

Ejemplo de cliente MPDroid

![MPDroid](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/MPDroid.png)

Ejemplo de cliente MPoD

![MPod](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/MPoD.png)

Ejemplo de cliente MPaD

![MPaD](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/MPaD.png)

La documentación de [Mopidy](https://docs.mopidy.com/en/latest/clients/) es un buen sitio para buscar más información sobre posibles clientes MPD. [Mopidy](https://www.mopidy.com/) es un proyecto muy interesante, es un servidor musical MPD y HTTP escrito en python, con múltiples plug-in para usar diversos servicios como fuentes de música.

# Un poco de historia
FIRtro es un sistema inicialmente desarrollado por Roberto Ripio, aka RR en www.che.es/uniforo, y recientemente con la colaboración de otros aficionados al audio HUM. Destaca el diseño con espíritu HUM extremo: desde la modularización inicial del S.O. (Gentoo) para máquinas con CPU limitada hasta el diseño de algoritmos matemáticos en lenguaje Octave para la generación de los filtros de audio -paquete  DSD (c)RR-.

El FIRtro original se implementó sobre Linux Slax y Linux Gentoo por su modularidad, pero actualmente disponemos de PC con potencia suficiente para usar por ejemplo Linux Debian o Raspbian para Raspberry Pi.

El nombre FIRtro es elegido conjuntamente por RR y mentero, foreros de www.che.es, con la siguiente idea inicial:

## Documento histórico fundacional:
El proyecto se inició formalmente el 11 de diciembre de 2005 con un mensaje en el [foro de che](http://www.che.es/uniforo/viewtopic.php?t=153):

[http://www.che.es/uniforo/viewtopic.php?t=153](http://www.che.es/uniforo/viewtopic.php?t=153)

En ese mensaje se establecía lo siguiente:

_Sistema estéreo con posibilidad de utilización de FIR, IIR, ecualización, DCR, y básicamente cualquier cosa que se pueda  hacer por convolución._

_Programable desde un portátil externo, por conexión USB._

- _Hard: Caja negra_

    - _Tarjeta base Pentium (?) y sin ventilador_
    - _Fuente de alimentación_
    - _Tarjeta de sonido en condiciones (tal vez con su propia fuente)_
    - _Lector CD/DVD_

- _Soft:_

    - _Instalación minima de Linux y programa FIRtro(c)._

- _Entradas_

    - _USB_
    - _RCA analógica estéreo_
    - _SPDIF_

- _Salidas_

    - _Ocho canales configurables._

- _Futuribles fuera del proyecto_

    - _Disco duro_
    - _Biblioteca de filtros bajables de la red._