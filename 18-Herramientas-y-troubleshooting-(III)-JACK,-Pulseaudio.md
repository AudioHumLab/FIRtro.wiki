# Servidor de audio Pulseaudio

Pulseaudio es un sistema servidor de recursos de audio de amplio alcance, estandar de facto en Linux, principalmente en **sistemas con escritorio**. Normalmente es receptor de cualquier fuente de sonido que aparezca en el sistema, por ejemplo un navegador reproduciendo Youtube, un reproductor multimedia como VLC, sonidos del sistema (es recomendable desactivarlos), etc...

Pulseaudio accede por defecto a las tarjetas de sonido del sistema. Si queremos usar una tarjeta con el servidor de audio profesional JACK , deberemos inhibir su uso en Pulseadio, por ejemplo:

    # Listado de tarjetas en Pulseaudio:
    pactl list short cards
    0 alsa_card.pci-0000_02_04.0 module-alsa-card.c
    1 alsa_card.usb-miniDSP_miniStreamer-01 module-alsa-card.c

    # Inhibimos el uso de la(s) tarjeta(s) que usará FIRtro:
    pactl set-card-profile alsa_card.pci-0000_02_04.0 off
    pactl set-card-profile alsa_card.usb-miniDSP_miniStreamer-01 off

    # Lista de tarjetas ALSA:
    cat /proc/asound/cards
     0 [PCH            ]: HDA-Intel - HDA Intel PCH
                          HDA Intel PCH at 0xfbff4000 irq 34
     1 [miniStreamer   ]: USB-Audio - miniStreamer
                          miniDSP miniStreamer at usb-0000:00:1a.0-1.2.3, full speed

    # Arrancamos JACK sobre nuestra tarjeta ALSA
    jackd -dalsa -dhw:PCH,0 -r44100 & (or whatever sample rate you need)

En este momento JACK está disponible para recibir/enviar audio a/desde cualquier aplicación compatible con Jack.

Si deseamos recoger en JACK los sonidos del Escritorio que seguirán apuntando a Pulseadio, navegador, players, etc... basta con activar el módulo que conecta Pulseadio con JACK:

    # Instalamos el módulo de Pusleaudio a JACK:
    sudo apt-get install pulseaudio-module-jack
    # Carga el módulo y lo enlaza con JACK:
    pactl load-module module-jack-sink channels=2 client_name=pulse_sink connect=False
    # Configura a Pulseaudio para enrutar por defecto cualquier audio (p.ej Youtube) a Jack:
    pacmd set-default-sink jack_out

Todo lo anterior es a título informativo, el **script de arranque de FIRtro lo resuelve automáticamente si detecta Pulseadio en el sistema**.

# Servidor de audio JACK

Jack es un sound server de baja latencia que proporciona conectividad de audio entre aplicaciones de procesado de audio y una interfaz de audio (tarjeta de sonido). Es un servidor orientado al audio profesional, estándar de facto en el mundo del audio Linux (http://jackaudio.org/).

Ver uso con el comando `man jackd`.

Las utilidades de audio del ecosistema Linux vienen adaptadas para el uso de I/O vía Jack.

Jack dispone de comandos para hacer y listar conexiones entre sus puertos.

    jack_connect     puerto_source puerto_playback
    jack_disconnect  puerto_source puerto_playback
    jack_lsp -c      # listado de puertos con su conexión

El script `jack_conexiones.py`  muestra con flechitas las conexiones establecidas, bajo demanda.

Podemos operar dinámicamente sobre Jack, y ver cambios en las conexiones:

- En modo gráfico X windows con `qjackctl`. Nota: necesitaremos un escritorio X local, o conectarnos al FIRtro con `ssh -X firtro@IPdeFIRtro`
- En un terminal de texto, con la herramienta `njconnect` (http://www.jackaudio.org/applications/). Nota: no se distribuye en Debian, para poder compilar `njconnect` necesitaremos tener instalado el paquete `libncurses-dev.`

![Jack conexiones](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/jack-conex.png)
