# Anexo: shairplay - receptor Airplay

Permite que FIRtro emule un receptor compatible con Airplay para poder recibir audio desde un dispositivo Apple iOS o Mac OSX. Cualquier dispositivo Apple autodescubrirá FIRtro como un receptor Airplay disponible.

## Instalación:

Se necesita el servicio de Apple "avahi", herramientas de conectividad SSL y plugins de alsa:

    sudo apt-get install avahi-daemon libavahi-client-dev libssl-dev libasound2-plugins

Descargamos **[shairport](https://github.com/abrasive/shairport)** y lo compilamos:

    # lo siguiente se ejecutará desde un usuarioX con privilegios sudo:
    mk dir ~/tmp
    cd ~/tmp
    wget https://github.com/abrasive/shairport/archive/master.zip
    unzip master
    cd shairport-master
    ./configure    # estar atento a los avisos
    make

    # si todo ha ido bien, desde un terminal del usuario firtro copiamos el ejecutable:
    cp /home/usuarioX/tmp/shairport-master/shairport /home/firtro/bin_custom/shairport

    # desde el terminal del usuarioX podemos borrar la descarga de shairport
    rm -r -f ~/tmp/shairport*

Hay una versión mejorada llamada **[shairport-sync](https://github.com/mikebrady/shairport-sync)**.

### Instalación alternativa desde los paquetes Debian

Algunas distribucions de Linux como Debian scratch (testing) o Ubuntu 16.04 ya incluyen el paquete shairport y/o el más reciente shairport-sync:

    $ apt list shairport*
    Listing... Done
    shairport-sync/stable,now 2.8.6-1 armhf                                   

Podemos instalarlo:

    sudo apt install shairport-sync

#### IMPORTANTE:

Si optamos por instalarlo desde los paquetes Debian, debemos desactivar el servicio (demonio) que se instala por defecto, ya que deseamos ejecuar shairport en la sesión del usuario que ejecuta FIRtro, al objeto de que shairport dirija el audio al servidor de audio propio de la sesión.

    sudo service shairport-sync stop
    sudo update-rc.d shairport-sync remove
    sudo systemctl disable shairport-sync.service # para máquinas con systemd

## Configuración en FIRtro

### FIRtro sin Pulseaudio (*black box*)

El audio recibido se encamina al plugin *jack* de ALSA, ya que shairport solo dispone de drivers de salida con Alsa, con Pulseaudio y con 'pipes'. El routing de audio será:

    iOS/Mac -->> WiFi -->> FIRtro: shairport -> alsa -> jack

Editamos  `~/audio/config`

    ; Shairport - Opcional
    load_shairport = True
    shairport_path = /path/to/shairport_o_shairport-sync
    shairport_options = -a FIRtro -o alsa -- -d jack

Habilitamos el plugin de ALSA indicando el puerto de JACK al que se conectará, editando `/home/usuarioQueEjecutaFIRtro/.asoundrc`:

    pcm.rawjack {
        type jack
        playback_ports {
            0 ecasound:in_1  # (i) o brutefir:input-0/1 si no usamos Ecasound
            1 ecasound:in_2
        }
        capture_ports {
            0 system:capture_1
            1 system:capture_2
        }
    }

    pcm.jack {
        type plug
        slave { pcm "rawjack" }
        hint { description "JACK Audio Connection Kit" }
    }

    pcm.!default {
        type plug
        slave { pcm "rawjack" }
    }

### FIRtro con Pulseadio (con escritorio)

El audio recibido se encamina a Pulseaudio como cualquier otra fuente de audio del sistema de escritorio. El routing de audio será:

    iOS/Mac -->> WiFi -->> FIRtro: shairport -> pulseaudio -> jack

Editamos  `~/audio/config`

    ; Shairport - Opcional
    load_shairport = True
    shairport_path = /path/to/shairport_o_shairport-sync
    shairport_options = -a FIRtro -o pulse (OjO en shairport-sync es '-o pa')
