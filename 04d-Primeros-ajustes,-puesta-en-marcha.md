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

**Nota:** Si hubiéramos usado el script de instalación automática descrito en la página anterior, ya dispondremos de los archivos de arriba, no es necesario que hagamos la copia indicada.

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

En un principio, no se usará la `system_card hw:0,0` indicada. **Cuando queramos usar el driver ALSA de nuestra tarjeta de sonido física**, deberemos comentar la línea:

`;jack_options = -d dummy -P 8 -C 2`

y descomentar:

`jack_options = -R -d alsa -p 128`

(*) La tarjeta de sonido preconfigurada es:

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

Con lo de arriba, vemos que nuestra tarjeta "Asus Xonar DX" sería la segunda (card 1, se empieza desde 0). En este caso el driver dispone del Device 0 para la sección analógica. El identificador completo (scard:device) que usaremos en el archivo `audio/config` _(o en cualquier comando relacionado con ALSA)_ sería `hw:DX,0`. Por tanto pondremos:

   `system_card = hw:DX,0`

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

Para que FIRtro pueda arrancar, este archivo debe ser coherente con alguna de las entradas del sistema, se entrega con la entrada `analog`, y con alguno de los presets disponibles en `presets.ini` de la carpeta del altavoz indicado en la sección `[loudspeaker]` del archivo `audio/config`:

    ...
    preset = plano
    ...
    input = analog


## Carpeta del altavoz `lspk/ejemplo2vias`

En principio usaremos una de las carpetas de ejemplo `lspk/ejemplo2vias`.

### Archivos `.pcm` de filtrado

Se proporcionan archivos de filtrado típicos `lp-lo_2KHz_LR24.pcm` y `lp-hi_2KHz_LR24.pcm` (también en versiones mp minimum phase) en la carpeta `/home/firtro/lspk/ejemplo2vias/44100`

### Archivo `lspk/ejemplo2vias/presets.ini`

Ajuste básico, ejemplo de 2 vías, usando los pcm de ejemplo proporcionados `mp-lo_2KHz_LR24.pcm` y `mp-hi_2KHz_LR24.pcm`:

    [plano]
                # atten delay   pcm filter
    lo          = 0.0   0.0     mp-lo_2KHz_LR24
    hi          = 0.0   0.0     mp-hi_2KHz_LR24
    peq         = off
    drc         = off
    balance     = 0

# Primera prueba

Abrimos un terminal y ejecutamos `initfirtro.py` el sistema debe arrancar y mostrar el estado. Cualquier cambio será mostrado aquí. Si hay errores podremos ver su motivo.

Abrimos otro terminal y podemos listar los puertos de JACK, también podemos dialogar con Brutefir:

    ~$ jack_lsp
    system:capture_1
    system:capture_2
    system:playback_1
    system:playback_2
    system:playback_3
    system:playback_4
    brutefir:input-0
    brutefir:input-1
    brutefir:hi_L
    brutefir:hi_R
    brutefir:lo_L
    brutefir:lo_R

    ~$ telnet localhost 3000      # o bien 'nc localhost 3000', o simplemente los alias de bin/ 'tb' o 'bt'
    Trying 127.0.0.1...
    Connected to localhost.
    Escape character is '^]'.
    Welcome to BruteFIR, type "help" for help.
    > lo
    Output channels:
      0: "hi_L" (delay: 0:0)
      1: "hi_R" (delay: 0:0)
      2: "lo_L" (delay: 0:0)
      3: "lo_R" (delay: 0:0)
    > quit
    Connection closed by foreign host.
    $ _

Para lanzar órdenes a FIRtro podemos probar por ejemplo lo siguiente, observando su resultado en el primer terminal (el que ejecutó initfirtro.py):

    $ control status

    $ control level -20


# Introducción a la configuración de nuestro altavoz

Cuando queramos definir nuestro altavoz, podemos copiar una de las carpetas de ejemplo para ubicar ahí los filtros pcm, etc ... :

    cp -r lspk/ejemplo2vias lspk/MiAltavoz

## Ajuste de filtrado `lspk/MiAltavoz`

Para el funcionamiento de **Brutefir**, debemos disponer de un archivo **`brutefir_config`** en la carpeta del altavoz, en concreto en la subcarpeta de la Fs de trabajo.

Las carpetas de altavoces de ejemplo que se proporcionan con filtros `.pcm` y archivo `brutefir_config` ya predefinidos.

### Archivo personalizado `lspk/MiAltavoz/44100/brutefir_config`

En este archivo se define la estructura de vías y los filtros `.pcm` que usará Brutefir para nuestro sistema.

`brutefir_config` debe ser coherente con **las vías** del sistema y con la **colección de filtros** `.pcm` disponibles. Su sintaxis debe ajustarse a ciertas convenciones de FIRtro, además de las propias de Brutefir. En los siguientes capítulos esta wiki de entra en detalles.

Ver [aquí](https://github.com/AudioHumLab/FIRtro/wiki/11-Configuraci%C3%B3n-de-FIRtro-(II)-brutefir_config#generaci%C3%B3n-autom%C3%A1tica-de-brutefir_config), [aquí](https://github.com/AudioHumLab/FIRtro/wiki/804a-ejemplo-brutefir_config-dos-vias), y [aquí](https://github.com/AudioHumLab/FIRtro/wiki/806-Brutefir:-Conceptos#anexo-brutefir-conceptos).

Es un archivo complejo, pero podemos generarlo automáticamente en dos fases:

1.- Copiamos una de las 'plantillas' de ejemplo para adaptarla a nuestra configuración de vías

    cp /home/firtro/custom/brutefir_ejemplo2vias.ini /home/firtro/custom/brutefir_MiAltavoz.ini

Y lo editamos `nano /home/firtro/custom/brutefir_MiAltavoz.ini`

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

2.- Usamos el script el script que generará automáticamnte el archivo brutefir_config adecuado:

Leer la ayuda del script:

    do_brutefir_config.py -h

Al usar el script con nuestra nueva 'plantilla', se mostrará el resultado en pantalla:

    do_brutefir_config.py /home/firtro/custom/brutefir_ejemplo2vias.ini

**Importante:** Revisar los mensajes.

Añadiendo la opción ` -w` escribiremos la configuración visualizada con el mapeo de vías y filtros a usar en el archivo de destino `lspk/MiAltavoz/44100/brutefir_config`.

    do_brutefir_config.py /home/firtro/custom/brutefir_ejemplo2vias.ini -w

## Uso de nuestro nuevo altavoz

Basta con indicarlo en `audio/config`

    loudspeaker = MiAltavoz

# Resto de configuraciones

Se explica en la siguientes secciones de esta **Wiki**.