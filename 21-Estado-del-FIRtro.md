# Estado de FIRtro

El comando **`status`** printa el archivo de estado de FIRtro (`~/audio/status`)

La **consola de FIRtro** proporciona información del procesamiento de comandos y algunos parámetros del estado de FIRtro. Es muy útil visualizar la consola en un terminal rearrancando el server:

    pkill -f server.py; sleep 0.5; server.py &

La página web de control de FIRtro muestra los ajustes del preamplificador.

# Frecuencia de trabajo del sistema FIRtro

El valor de `fs` en el archivo de estado determina la Fs a la que arranca FIRtro. El script de arranque `initfirtro.py` arrancará los programas de procesamiento de señal ajustados a dicha Fs (jackd, brutefir, ecasound).

# Cambio de la Fs del sistema

El cambio de la Fs del sistema puede establecerse:

- Manualmente mediante la edición del archivo de estado como se describe arriba, y la ejecucución del script  `initfirtro.py audio`.
- Con el comando `control clock nuevaFs [nuevaRef]`.
- Con un comando `control input nuevaFuente`, para una fuente que especifique en `~audio/config` una `fs` distinta de la actual

Los comandos referidos implican el rearranque de los procesos jackd, brutefir y ecasound.

La opción `nuevaRef` es viable solo con **tarjetas profesionales** (ver apartado Ajustes de la tarjeta de sonido).
