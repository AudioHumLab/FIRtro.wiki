# El ecualizador paramétrico

FIRtro dispone de un ecualizador paramétrico stereo de 12 bandas (se pueden adaptar más) por canal, proporcionado por el plugin `filter` del paquete `fil-plugins` de Fons Adriaensen *. El procesador de audio `Ecasound` sirve como host del referido plugin.

\*: http://kokkinizita.linuxaudio.org/linuxaudio/index.html

El ecualizador paramétrico se configura en archivos de texto **`xxxx.peq`** (con estructura “.ini”) en la carpeta del altavoz. El sistema dispone de archivos de configuración de Ecasound `~/audio/PEQxNN_defeat_FFFF.ecs` para cargar una configuración “plana” de NN filtros paramétricos por canal (FFFF es la Fs para Jack).

El comando **`control peq_reload`** carga el ecualizador con los ajustes del preset en curso.

El comando **`control peq_defeat`** pone “a cero” los ajustes el ecualizador.

El uso del PEQ es discreccional. Por ejemplo podemos indicar `drc=off` en un **preset** y conseguir el drc mediante los filtros paramétricos que ajustemos en un archivo `xxxx.peq`. 

La opción `drc=` en el arhivo de prestes se refiere a la etapa drc FIR en Brutefir.

# Comprobar Ecasound

Ecasound se controla por un puerto tcpip (telnet, netcat). Para comodidad, el script **`peq_control.py`** es ejecutable desde la línea de comando, admite como parámetros:

- Comandos especiales:
    - `peq_control.py PEQbypass` hace bypass en las chain left y right de ecasound.
    - `peq_control.py PEQgain nn` cambia la ganacia del ecualizador a nn dBs (el cambio no es persistente)
    - `peq_control.py PEQdump` printa la tabla de filtros paramétricos en curso en formato “ini”.
    - `peq_control.py PEQdump2ecs` printa la tabla de filtros paramétricos en curso, en formato .ecs (ecasound chain setup).
    - `peq_control.py PEQplot` muestra la gráfica dB/frecuencia de el EQ paramétrico en curso, también se guarda en archivos .PNG en la cerpeta del altavoz.
- Comandos EIAM (ver la man de ecasound-iam) que se lanzarán al servidor Ecasound, se mostrará la respuesta recibida. Por ejemplo, podemos comprobar los parámetros en ejecución:
    - `peq_control.py "cs-status" "aio-status"`
