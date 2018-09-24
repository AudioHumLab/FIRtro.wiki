# Anexo. El archivo auxiliar lspk/ALTAVOZ/brutefir_config.ini

Este archivo es opcional y sirve de ayuda para confeccionar automáticamente el archivo `brutefir_config` en el directorio de nuestro altavoz con la [herramienta](https://github.com/AudioHumLab/FIRtro/wiki/11-Configuraci%C3%B3n-de-FIRtro-%28II%29-brutefir_config#generaci%C3%B3n-autom%C3%A1tica-de-brutefir_config) `do_brutefir_config.py`.

Ejemplo:

    # Configuracion básica de Brutefir y mapeo de salidas JACK definida  por el usuario.
    #
    # Este archivo es leido por do_brutefir_config.py para generar el archivo
    # brutefir_config en la carpeta del altavoz.

    [general]
    dither: true;               # applies uncorrelated dither per output channel
    float_bits: 32;             # internal floating point precision
    overflow_warnings: true;    # echo warnings to stderr if overflow occurs
    allow_poll_mode: false;     # allow use of input poll mode
    monitor_rate: true;         # monitor sample rate
    powersave: -80;             # pause filtering when input is zero
    lock_memory: true;          # try to lock memory if realtime prio is set
    show_progress: false;       # echo RTI filtering progress periodically to stderr
    filter_length: 4096,8;      # 32k length of filters

    [inputs]
    # Solo se toma en cuenta la definicion de canales de entrada,
    # podemos dejar en blanco su asignación.
    in_L =
    in_R =

    [outputs]
    #
    # Nombrado de salidas para vías ordinarias (separadas en cada canal):
    #   vv_c
    #   vv (via):   'lo' | 'mi' | 'hi' | 'fr' (full range)
    #   c  (canal): 'l'  | 'r'
    #
    # Nombrado de salidas para subwoofer:
    #   sw_ID
    #   ID:         identidicador (preferiblemente breve)
    #
    # via  = jack-port                   levelAtten  polarity   delay(ms)
    hi_l   = system:playback_3              14.0      -1          0
    hi_r   = system:playback_4              14.0      -1          0
    lo_l   = system:playback_7              14.0       1          0.0
    lo_r   = system:playback_8              14.0       1          0.0
    sw_rel = system:playback_6               6.5       1          7.3
