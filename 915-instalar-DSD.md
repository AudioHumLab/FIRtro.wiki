DSD necesita del lenguage de programación científico Octave. 

En realidad, DSD es un conjunto de scripts escritos en Octave, lo que significa que para "ejecutar" DSD, en definitiva deberemos entrar en el entorno de Octave y usar alguno de los scripts de DSD, por ejemplo:

    ~ $ octave --no-gui
    GNU Octave, version 4.2.1
    
    octave:1> RRxof wo 44100 lp
    
    RRxof
    RR Loudspeaker Crossover and Equalizer designer
    (C) 2012 Roberto Ripio
    Running from /Users/rafaelsanchez/DSD
    GSFs =  44100
    FSOutPrefix = lp-wo
    Calculado en:1.4445 s
    
    octave:2> exit
    
    ~ $ 
    
![filtro](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/dsd%20ej1.png)

## Octave en Linux

Paquetes a instalar, mediante apt en Debian:

    sudo apt install octave octave-signal octave-statistics octave-plot gnuplot ghostscript

Nota: parece que recientemente octave-plot no está disponible

Editamos `/Users/miusuario/.octaverc` para que cargue signal al arranque:

    pkg load signal

### Octave en la máquina FIRtro

La máquina FIRtro (incluso una pequeña SoC como Raspberry Pi) puede calcular los filtros con DSD, simplemente siguiendo estas instrucciones. Para poder ver las gráficas al momento necesitaremos conectarnos a ella mediante ssh con capacidades XForwarding ssh -X firtro@IPdeFIRtro desde una máquina con un Xserver (Xquartz en MacOS, X11 en Linux, Exceed o Xming en Windows).

## Octave en Mac OS

Instalar XCode desde la Apple store

Instalar las “XCode command line tools” de Apple

    xcode-select --install

Nos apoyamos en Homebrew, que es un gestor de paquetes de sw libre para MacOS.

Instalar homebrew según se indica aquí:

    https://brew.sh/

Activar los paquetes científicos en Homebrew:

    brew tap homebrew/science

Instalar Aquaterm para MacOS (necesario para el uso que hace DSD de gnuplot)

    http://sourceforge.net/projects/aquaterm/

Instalar gnuplot (necesario para Octave)

    brew install --build-from-source --with-aquaterm gnuplot

Instalamos Octave:

    brew install --build-from-source octave

_brew cask install gfortran (esto creo que no es necesario)_

Como hay que instalar y compilar paquetes dentro de Octave, comprobamos las Dependencies del sistema Octave  e instalaremos lo que nos pudiera faltar para hacer builds:

    brew info octave
    … … … 
    ==> Dependencies
    Build: automake , autoconf , gnu-sed ✔, pkg-config ✔
    … … … 

Vemos que nos faltan dos, los instalamos:

    brew install automake autoconf

Luego necesitaremos dos packages de Octave-Forge: Signal y Control. Nos bajamos los tar, y estando en Octave, los instalamos:

    octave: > pkg install /path/to/Downloads/control-3.0.0.tar
    octave: > pkg install /path/to/Downloads/signal-1.3.2.tar

OjO también es posible bajarlos e instalarlos automágicamente:

    octave: > pkg install -forge control
    octave: > pkg install -forge signal

Editamos `/Users/miusuario/.octaverc` para que cargue signal al arranque:

    pkg load signal

## Octave en Windows

https://www.gnu.org/software/octave/

https://sourceforge.net/projects/octave/

# Instalación de DSD

Consultar https://github.com/rripio/DSD/blob/master/doc/octave-install_es.pdf

En resumen, descargamos en nuestra carpeta home de trabajo el zip del paquete DSD. Se descomprimirá en su propia carpeta.
 
    wget https://github.com/rripio/DSD/archive/master.zip
    unzip master.zip
    rm master.zip
    mv DSD-master DSD

Entramos en Octave y ordenamos lo siguiente para que reconozca los scripts de DSD:

    firtro@firtro:~$ octave
    GNU Octave, version 4.2.1
    Copyright (C) 2017 John W. Eaton and others.
    ... .. .
    octave: > addpath ('/home/usuario/DSD')
    octave: > savepath
    octave: > exit
    firtro@firtro:~$ _

Editamos el archivo `/home/usuario/.octaverc` para añadir lo siguiente:

    warning off Octave:possible-matlab-short-circuit-operator;
    more on;
    graphics_toolkit ('gnuplot');

NOTAS:
Para usar gnuplot en Octave + MacOS se necesita Aquaterm (Sourceforge).
En mi instalación, prefiero no activar gnuplot porque las lineas de las gráficas se pintan demasiado finas.


Ya.