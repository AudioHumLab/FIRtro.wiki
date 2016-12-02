# FIR

Los filtros empleados en FIRtro son FIR.

En FIRtro los FIR están materializados en archivos .pcm que contienen una secuencia de “taps” que conforma una IR (Impulse Response) finita (de cierta longitud o “taps”).

La señal de entrada, muestreada y codificada también en PCM, será alterada (filtrada) con la secuencia FIR, por el mecanismo de convolución. La longitud de la secuencia (p.ej 32K o  64K) define la resolución en bajas frecuencias (graves) y la demanda de procesado %CPU.

El encargado de convolver la señal  con los FIR es **Brutefir**. Normalmente diseñaremos los filtros FIR con [**DSD**](https://github.com/rripio/DSD).

# IIR

También se dispone la posiblidad de usar filtros IIR (Infinite Impulse Response) en el bloque funcional PEQ (ecualizador paramétrico). Los filtros IIR responden a modelos analógicos. Los ajustes de un IIR se pueden anotar en un sencillo archivo de texto que da valor a cada parámetro como en el mundo analógico (p.ej.: frecuencia central Fo, ancho de banda BW ó Q, y ganancia G). 

Un filtro IIR se materializa en un cálculo matemático que puede hacer un chip especializado en DSP o un plugin DSP para un PC de uso general, como es el caso de FIRtro. Por su naturaleza infinita, no cabe implementar filtro IIR en una secuencia digital (un archivo binario) como el caso de los FIR.

El encargado de procesar la señal con un filtrado IIR es el plugin de audio filter del paquete **fil-plugins de Fons Adriaensen** \*. El procesador de audio **Ecasound** se encarga de acoger este plugin (plugin host) e integrarlo en la cadena de audio gestionada por JACK.

*: http://kokkinizita.linuxaudio.org/linuxaudio/index.html. Este plugin se ha elegido tras superar pruebas exigentes frente a otros plugins.
