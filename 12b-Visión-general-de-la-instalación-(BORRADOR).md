# El directorio /home/firtro

Recordemos que el sistema FIRtro consiste en una estructura de carpetas y archivos alojados en el directorio home del usuario firtro.

Los archivos y carpetas los debemos descargar de la rama `master` del repo de GitHub, usaremos una carpeta temporal y después los copiaremos a `/home/firtro`

    $ mkdir /home/firtro/tmp
    $ cd /home/firtro/tmp
    $ wget https://github.com/AudioHumLab/FIRtro/archive/master.zip
    $ cp -R FIRtro-master/* /home/firtro
    $ cd /home/firtro

# Veamos la estructura
    /home/firtro
    |
    ├── audio        archivo **status**, archivos de configuración modular, entradas de señal.
    ├── bin          ejecutables del sistema FIRtro.
    ├── bin_custom   ejecutables auxiliares adhoc definidos por el usuario.
    ├── custom       archivos auxiliares adhoc
    ├── doc
    ├── LICENSE
    ├── lspk         carpetas para cada altavoz: presets, brutefir_config, filtros FIR y opcionales IIR (PEQ)
    ├── README.md
    ├── tmp
    └── www          página web de control de FIRtro

# Archivos importantes que debemos ajustar

Se proporcionan archivos de ejemplo, como `config.example`, que nos servirán de base para nuestra instalación.

Podemos copiar dichos archivos para luego poder editarlos al objeto de ajustarlos a nuestro sistema, por ejemplo:

    cp audio/config.example audio/config
    cp audio/status.example audio/status
    cp audio/inputs.example audio/inputs
    (... etc ...)

Para averiguar el identificardor ALSA de nuestra tarjeta usamos el comando `aplay -l`, ejemplo:

    card 0: M1010LT [M Audio Delta 1010LT], device 0: ICE1712 multi [ICE1712 multi]

## Archivo `audio/config`

Ajustes iniciales relevantes:

    [cards]
    system_card = hw:M1010LT,0
    ...
    [path]
    ...
    load_xxxxx = False     (No cargar ecasound, mpd, mplayer, etc...)
    ...
    [speakers]
    loudspeaker = mialtavoz

## Archivo `audio/inputs`

Preparar un archivo básico:

    [analog]
    in_ports:   system:capture_1 system:capture_2
    fs:         
    clock:      card
    gain:       0
    xo:         lp
    lirc_event:	
    resampled:  no

    [mpd]
    in_ports:   mpd_jack:left mpd_jack:right
    fs:
    clock:      card
    gain:       0
    xo:         lp
    resampled:  no

## Archivo `audio/status`

Este archivo debe ser coherente con alguna de las entradas del sistema para que el sistema pueda arrancar.

    ...
    [inputs]
    input = analog
    ...

## Carpeta del altavoz `lspk/mialtavoz`

Podemos copiar una de las carpetas de ejemplo:

    cp lspk/ejemplo2vias lspk/mialtavoz

### Archivo de presets `lspk/mialtavoz/presets.ini`

Ajuste básico, ejemplo de dos vías, se entiende que disponemos de archivos de filtrado `mp-lo_2KHz_LR24.pcm` y `mp-hi_2KHz_LR24`:

    [preset1]
    lo          = 0.0   0.0     lp-lo_2KHz_LR24
    hi          = 0.0   0.0     lp-hi_2KHz_LR24
    peq         = off
    drc         = off
    balance     = 0

Ajuste básico, ejemplo de 1 vía, de momento no usamos filtros:

    [preset1]
    fr          = 0.0   0.0     dirac_pulse
    peq         = off
    drc         = off
    balance     = 0

# Primera prueba (solo Jack)

Si ejecutamos initfirtro.py core el sistema debe arrancar hasta la ejecución de Jack, pero ocurrirá un error al intentar arrancar Brutefir.

Podemos ver si Jack trabaja sobre la tarjeta:

    jack_lsp -c

# Archivos del convolver 

Para el funcionamiento de Brutefir, debemos disponer de un archivo **`brutefir_config`** en la carpeta del altavoz, en concreo en la subcarpeta de la Fs de trabajo.

`brutefir_config` debe ser coherente con **las vías** del sistema y con la **colección de filtros** `.pcm` disponibles.

## Archivo `lspk/mialtavoz/44100/brutefir_config`

Ver aquí: https://github.com/AudioHumLab/FIRtro/wiki/11-Configuraci%C3%B3n-de-FIRtro-(II)-brutefir_config#generaci%C3%B3n-autom%C3%A1tica-de-brutefir_config


...
...
...
...
**( EN CONSTRUCCION )**