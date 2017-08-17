# Archivos de configuración y de arranque de FIRtro

Los principales archivos son:
    
    audio/config (configuración general)
    audio/inputs (definición de entradas)
    audio/status (archivo que memoriza el estado actual del sistema)

    www/config/config.ini (configuracion de la página web de control)

Se proporcionan unos archivos de ejemplo, `xxxxx.example`, que nos servirán de base para nuestra instalación. Los archivos de ejemplo permiten arrancar FIRtro en una configuración de pruebas sobre un "falso" driver de audio `dummy`.

**Debemos** copiar dichos archivos eliminando el sufijo `.example` para luego poder editarlos al objeto de ajustarlos a nuestro sistema:

    cp audio/config.example audio/config
    cp audio/inputs.example audio/inputs
    cp audio/status.example audio/status
    cp www/config/config.ini.example www/config/config.ini

## Carpeta `audio`

### Archivo `audio/config`

La subsección de JACK en `audio/config` se entrega preconfigurada para usar un backend `dummy` en lugar del driver `alsa`. De esta manera el sistema podrá arrancar JACK sobre una "tarjeta ficticia".

El altavoz inicial previsto es `ejemplo2vias`

Ajustes iniciales relevantes, las subsecciones de cada componente opcional se entregan deshabiitadas:

    [cards]
    system_card = hw:0,0 (*)
    ...
    [path]
    ...
    load_xxxxx = False     (en principio no cargar ecasound, mpd, mplayer, etc...)
    ...
    load_xxxxx = False
    ...
    ...
    [speakers]
    loudspeaker = ejemplo2vias

En un principio, no se usará la `system_card hw:0,0` indicada. **Cuando queramos usar nuestra tarjeta de sonido**, deberemos descomentar la línea:

`jack_options = -R -d alsa -p 128`

y dejar comentada:

`;jack_options = -d dummy -P 8 -C 2`

La tarjeta de sonido preconfigurada es:

`system_card = hw:0,0`

es decir la primera de las tarjetas manejadas por ALSA. Pero conviene averiguar el identificardor ALSA de nuestra tarjeta ya que pudiera no ser la primera. Usemos el comando `aplay -l`, ejemplo:

    ~$ aplay -l
    **** Lista de PLAYBACK dispositivos hardware ****
    tarjeta 0: PCH [HDA Intel PCH], dispositivo 0: ALC889 Analog [ALC889 Analog]
      Subdispositivos: 1/1
      Subdispositivo #0: subdevice #0
    tarjeta 0: PCH [HDA Intel PCH], dispositivo 1: ALC889 Digital [ALC889 Digital]
      Subdispositivos: 1/1
      Subdispositivo #0: subdevice #0
    tarjeta 0: PCH [HDA Intel PCH], dispositivo 3: HDMI 0 [HDMI 0]
      Subdispositivos: 1/1
      Subdispositivo #0: subdevice #0
    tarjeta 1: DX [Xonar DX], dispositivo 0: Multichannel [Multichannel]
      Subdispositivos: 0/1
      Subdispositivo #0: subdevice #0
    tarjeta 1: DX [Xonar DX], dispositivo 1: Digital [Digital]
      Subdispositivos: 1/1
      Subdispositivo #0: subdevice #0

Con lo de arriba, vemos que nuestra tarjeta Asus Xonar sería la segunda (card 1, se empieza desde 0). En este caso el driver dispone del Device 0 para la sección analógica. El identificador completo (scard:device) que usaremos en el archivo `audio/config` _(o en cualquier comando de Linux)_ sería `hw:M1010LT,0`:

   `system_card = hw:M1010LT,0`

### Archivo `audio/inputs`

Archivo básico:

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

### Archivo `audio/status`

Para que FIRtro pueda arrancar, este archivo debe ser coherente con alguna de las entradas del sistema, se entrega con la entrada `analog`, y con alguno de los presets disponibles en `presets.ini` de la carpeta del altavoz indicado en `audio/config`:

    ...
    preset = plano
    ...
    input = analog


## Carpeta del altavoz `lspk/ejemplo2vias`

En principio usaremos una de las carpetas de ejemplo `lspk/ejemplo2vias`.

Cuando queramos definir nuestro altavoz, podemos copiar una de las carpetas de ejemplo para ubicar ahí los filtros pcm, etc ... :

    cp -r lspk/ejemplo2vias lspk/MiAltavoz

### Archivo de presets `lspk/ejemplo2vias/presets.ini`

Ajuste básico, ejemplo de 2 vías, se entiende que disponemos de archivos de filtrado `mp-lo_2KHz_LR24.pcm` y `mp-hi_2KHz_LR24.pcm` (se proporcionan en el zip del repositorio):

    [plano]
                # atten delay   pcm filter
    lo          = 0.0   0.0     lp-lo_2KHz_LR24
    hi          = 0.0   0.0     lp-hi_2KHz_LR24
    peq         = off
    drc         = off
    balance     = 0

# Primera prueba (solo Jack)

Si ejecutamos `initfirtro.py core` el sistema debe arrancar hasta la ejecución de Jack, pero ocurrirá un error al intentar arrancar Brutefir.

Podemos ver si Jack trabaja sobre la tarjeta:

    jack_lsp -c

# Ajuste de filtrado `lspk/mialtavoz`

Para el funcionamiento de **Brutefir**, debemos disponer de un archivo **`brutefir_config`** en la carpeta del altavoz, en concreto en la subcarpeta de la Fs de trabajo.

`brutefir_config` debe ser coherente con **las vías** del sistema y con la **colección de filtros** `.pcm` disponibles.

Las carpetas de altavoces de ejemplo que se proporcionan disponen de filtros `.pcm` predefinidos.

## Archivo `lspk/mialtavoz/44100/brutefir_config`

Este archivo define la estructura de vías y los filtros `.pcm` que usará Brutefir.

Ver [aquí](https://github.com/AudioHumLab/FIRtro/wiki/11-Configuraci%C3%B3n-de-FIRtro-(II)-brutefir_config#generaci%C3%B3n-autom%C3%A1tica-de-brutefir_config), [aquí](https://github.com/AudioHumLab/FIRtro/wiki/804a-ejemplo-brutefir_config-dos-vias), y [aquí](https://github.com/AudioHumLab/FIRtro/wiki/806-Brutefir:-Conceptos#anexo-brutefir-conceptos).

Es un archivo complejo, pero podemos generarlo automáticamente:

1.- 'Plantilla' con nuestra configuración de vías:

**`/home/firtro/custom/brutefir_ejemplo2vias.ini`**

    [general]
    ... ajustes generales incluyendo la Fs ...
    ...
    [inputs]
    ...
    [outputs]
    # via  = jack-port                   levelAtten  polarity   delay(ms)
    hi_l   = system:playback_1               0.0       1          0
    hi_r   = system:playback_2               0.0       1          0
    lo_l   = system:playback_3               0.0       1          0
    lo_r   = system:playback_4               0.0       1          0

ATENCIÓN al mapeo de vías en cada canal de la tarjeta. Si queremos simular un filtrado de dos vías mezclado sobre una única salida estéreo, podemos poner:

    hi_l   = system:playback_1
    hi_r   = system:playback_2
    lo_l   = system:playback_1
    lo_r   = system:playback_2   

Si queremos probar con un sistema full range (una vía):

    fr_l   = system:playback_1
    fr_r   = system:playback_2

2.- Usamos la 'plantilla' con el script que generará automáticamnte el archivo brutefir_config adecuado:

Leer la ayuda del script:

    brutefir_config.py -h

Usar el script con la 'plantilla', se mostrará el resultado en pantalla:

    brutefir_config.py /home/firtro/custom/brutefir_ejemplo2vias.ini

Revisar los mensajes.

Añadiendo la opción ` -w` escribiremos la configuración visualizada con el mapeo de vías y filtros a usar en el archivo de destino `lspk/mialtavoz/44100/brutefir_config`.

    brutefir_config.py /home/firtro/custom/brutefir_ejemplo2vias.ini -w

# Prueba del convolver

Con lo expuesto, los programas principales Jack y Brutefir deben arrancar :-)

# Configuración final

Se explica en la siguientes secciones de esta **Wiki**.