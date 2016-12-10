# El archivo de estado ( y de arranque del sistema)

    /home/firtro/audio/status

Este archivo contiene parte de la i**nformación con la que se iniciará FIRtro**:

    [recording EQ]
    treble = 0.0
    bass = 0.0
    
    [level]
    replaygain_track = False
    level = -26.0
    headroom = 27.0
    balance = 0
    
    [general]
    muted = False
    polarity = +
    fs = 44100
    peq = c5
    drc_eq = 0
    filter_type = lp
    preset = c5
    clock = card
    
    [loudness EQ]
    loudness_track = True
    loudness_ref = -10.0
    
    [inputs]
    radio_prev = 3
    radio = 2
    input = analog
    resampled = no
    mono = off
    
**`fs = xxxx`**  establece la frecuencia de muestreo a la que se iniciará el sistema. En este caso se cargará la estructura correspondiente del directorio `/home/firtro/lspk/mialtavoz/44100`

**`input = xxxx`** indica la entrada de inicio. Hace referencia a las entradas definidas en `/home/firtro/audio/inputs`. En éste caso es la entrada analogica de la tarjeta, que normalmente aparece en Jack como `system:capture_1 y system:capture_2`.

**`preset = xxxx`**  indica el preset de usuario con el que se configura el sistema al arranque.

# El archivo de configuración de FIRtro

    /home/firtro/audio/config

Nos centramos en tres líneas:

    jack_options = -R -dalsa -p1024
    ip_address = 192.168.1.xxx
    loudspeaker = mialtavoz

- En la línea de jack options se deja sin especificar la frecuencia de muestreo (-r 44100), ni la tarjeta del sistema (-d hw:MiTarjeta,0) que serán incorporadas por el script de arranque.
- Ajustar la línea de `jack_options =` ... con `-S` solo si usamos Jack2. También conviene ajustar `-p1024`, se puede experimentar con otros valores. Para tarjetas USB suele ir bien -n3. Para máquinas lentas como las primeras versiones de `RPi` podemos usar `-P16 -t2000` como opciones generales para limitar las posibles conexiones y aumentar el timeout de arranque,  y poner `-P -o2` en las opciones para activar solo canales de salida estereo en un sistema sin xover (de altavoces pasivos o full range).
- Revisaremos el resto de líneas dejando las cargas opcionales `load_XXX = False`, salvo que nos interesen (True)
- Usuarios avanzados: si hubiéramos compilado alguna versión especial de Jack, Brutefir, Mpd, etc  hay que adecuar los **path** que definen la ubicación de los binarios ejecutables.

# Primera prueba de arranque de FIRtro

**IMPORTANTE: SE DEBEN APAGAR LOS AMPLIFICADORES.**

Si todo va bien, en un terminal introducir la orden:

    initfirtro.py all

Partimos de la base de tener ya la configuración deseada según se describe arriba.

### (!) Atención: 

Proceder con cautela, primero enchufar solo la vía de bajos, y cuando funcione, la de medios, y por último los tweeter. Se recomienda usar condensadores en los tweeters y medios, hasta asegurarse de que todo funciona.

### ¡Enhorabuena!

Tienes un sistema de filtrado activo de última generación con posibilidades impensables hasta ahora con las técnicas de filtrado tradicionales :-)
