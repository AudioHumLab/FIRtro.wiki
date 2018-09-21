# Anexo. El archivo auxiliar ~/custom/brutefir.ini

Este archivo es opcional y sirve de ayuda para confeccionar automáticamente el archivo `brutefir_config` en el directorio de nuestro altavoz con la [herramienta](https://github.com/AudioHumLab/FIRtro/wiki/11-Configuraci%C3%B3n-de-FIRtro-%28II%29-brutefir_config#generaci%C3%B3n-autom%C3%A1tica-de-brutefir_config) `do_brutefir_config.py`.

Ejemplo:

    # Configuracion básica de Brutefir definida  por el usuario.
    # Jackd I/O version.
    
    [general]
    fs: 44100;
    dither: true;               # applies uncorrelated dither per output channel 
    float_bits: 32;             # internal floating point precision
    overflow_warnings: true;    # echo warnings to stderr if overflow occurs
    allow_poll_mode: false;     # allow use of input poll mode
    monitor_rate: true;         # monitor sample rate
    powersave: -80;             # pause filtering when input is zero
    lock_memory: true;          # try to lock memory if realtime prio is set
    show_progress: false;       # echo RTI filtering progress periodically to stderr
    filter_length: 2048,16;     # 32k length of filters
    
    [inputs]
    in_L = system:capture_1
    in_R = system:capture_2
    
    [outputs]
    ; Los nombres de las vías deben ser 'vv_c'
    ;   vv (via):       'lo' | 'mi' | 'hi' | 'fr' (full range)
    ;   c  (canal):     'l'  | 'r'  
    ; El nombre del (los) subwoofer sería sw_N (con N >= 1) 
    
    ; via  = jack-port                   levelAtten  polarity   delay(ms)
    lo_l   = system:playback_1               0.0       1          0
    lo_r   = system:playback_2               0.0       1          0
    hi_l   = system:playback_3              14.0      -1          0
    hi_r   = system:playback_4              14.0      -1          0
    sw_1   = system:playback_5              12.0      -1          7.3
    
    ; (!) NOTA para subwoofers: con levelAtten se puede compensar aquí la ganancia estimada por su ubicación en la sala:
    ; floor_2pi +6dB | wall_floor_pi +12dB | corner_pi/2 +18dB

