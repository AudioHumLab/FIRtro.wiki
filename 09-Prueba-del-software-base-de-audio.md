Los componentes básicos son JACK y BRUTEFIR. El usuario no configurará nada a nivel ALSA (la capa de drivers de tarjetas de sonido).

(i) Debemos tener presente el esquema funcional presentado al inicio de la guía.

JACK descubre automágicamente los canales disponibles de una tarjeta ALSA y abre los puertos de “capture” y “playback” correspondientes.

BRUTEFIR debe tener un mapeo I/O coherente de entradas y salidas de filtrado con los puertos disponibles en Jack.

# Prueba del software usando el backend ficticio “dummy” de Jack

Para probar Jack y Brutefir, podemos abrir dos terminales y lanzar primero jack con los mismos parámetros del archivo audio/config “de fábrica”.

    firtro@firtro:~ $ **jackd -R -d dummy** -C2 -P6 -r 44100 &
    [1] 2420
    firtro@firtro:~ $ jackdmp 1.9.10
    Copyright 2001-2005 Paul Davis and others.
    Copyright 2004-2014 Grame.
    jackdmp comes with ABSOLUTELY NO WARRANTY
    This is free software, and you are welcome to redistribute it
    under certain conditions; see the file COPYING for details
    JACK server starting in realtime mode with priority 10
    self-connect-mode is "Don't restrict self connect requests"
    
    firtro@firtro:~ $ jack_lsp  # con este comando vemos los puertos
    system:capture_1
    system:capture_2
    system:playback_1
    system:playback_2
    system:playback_3
    system:playback_4
    system:playback_5
    system:playback_6
    
Si no hay errores lanzamos Brutefir en el segundo terminal:

    firtro@firtro:~ $ brutefir lspk/ejemplo3vias/44100/brutefir_config &
    [2] 15752
    firtro@firtro:~ $ 
    BruteFIR v1.0m (November 2013)                                (c) Anders Torger
    
    Internal resolution is 32 bit floating point.
    SSE capability detected -- optimisation enabled.
    Creating 4 FFTW plans of size 4096...finished.
    Loading 21 coefficient sets...finished.
    JACK I/O: Warning: JACK is not running with SCHED_FIFO or SCHED_RR (realtime).
    Realtime priorities are min = 4, usermax = 3, mid = 5 and max = 6.
    Estimated CPU clock rate is 3292.468 MHz. CPU count is 4.
    Filters in process 0: 0 1 2 3 4 5 6 7 8 9 
    Realtime priority 5 set for callback process (pid 15753)
    Realtime priority 3 set for cli process (pid 15758)
    Realtime priority 6 set for filter process (pid 15757)
    Audio processing starts now
    
    firtro@firtro:~$ jack_lsp -c
    system:capture_1
    system:capture_2
    system:playback_1
       brutefir:hi_L
    system:playback_2
       brutefir:hi_R
    system:playback_3
       brutefir:mi_L
    system:playback_4
       brutefir:mi_R
    system:playback_5
       brutefir:lo_L
    system:playback_6
       brutefir:lo_R
    brutefir:input-0
    brutefir:input-1
    brutefir:hi_L
       system:playback_1
    brutefir:hi_R
       system:playback_2
    brutefir:mi_L
       system:playback_3
    brutefir:mi_R
       system:playback_4
    brutefir:lo_L
       system:playback_5
    brutefir:lo_R
       system:playback_6


Este listado de puertos se corresponde con el presentado en el esquema funcional del inicio de esta guía.

Ver la sección Herramientas y troubleshooting para resolver posibles incidencias.

Ahora podemos detener los procesos:

    firtro@firtro:~$ killall brutefir
    firtro@firtro:~$ killall jackd

# Prueba del software con la tarjeta física (ALSA)

**MUY IMPORTANTE: APAGAR LOS AMPLIFICADORES.**

Ahora arrancaremos Jack usando nuestra tarjeta ALSA física:

    jackd -R -d alsa -d hw:MiTarjeta -r 44100 &

Si no hay errores lanzamos Brutefir como hicimos arriba.

    brutefir lspk/ejemplo3via/44100/brutefir_config &

NOTA: si MiTarjeta solo dispone de dos canales stereo, obtendremos un error. Pero podemos planear  filtrar un altavoz pasivo usando la configuracón de ejemplo de 1 vía:

    brutefir lspk/ejemplo1via/44100/brutefir_config &

Podemos detener los procesos como se indica arriba.
