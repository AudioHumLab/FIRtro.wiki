# Introducción

En general, una máquina FIRtro de cierta capacidad es capaz de implementar un cliente Spotify internamente, pero si se trata de un FIRtro con una CPU modesta (por ejemplo una RPI 2), es interesante que el proceso reproductor de Spotify resida en otra máquina.

Al final en el apartado 2 veremos también como incorporar el reproductor Spotify Connect en un FIRtro blackbox.

# 1. Spotify Connect en un mini ordenador dedicado

El proyecto consiste en dedicar un mini ordenador por ejemplo una Raspberry Pi a la reproducción de Spotify.

Actualmente, la facilidad 'Spotify Connect' permite disponer de dispositivos 'esclavos' capaces de ser autodetectados por una aplicación cliente Spotify bien sea de escritorio, o de un dispositivo móvil, o de la web play.spotify.com.

Si el cliente detecta el dispositivo, podrá establecerse que el audio sea reproducido en los recursos de dicho dispositivo. Así funcionan muchos equipos modernos de audio comercializados.

En este proyecto usaremos una Raspberry Pi que correrá **`librespot`**, que es un agente Spotify Connect publicado en GitHub: **[https://github.com/plietar/librespot](https://github.com/plietar/librespot)**.

El audio de `librespot` sale a un backend de audio que puede ser:
    portaudio, alsa, pulse

El routing de audio en este proyecto será en el emisor:

    librespot > alsa > alsa2jack_plugin > jack > zita-j2n > LAN (multicast UDP)

Y el routing en el receptor será el inverso, en concreto en un FIRtro será así:

    LAN > zitan2j > jack ---> FIRtro

**NOTA:**

En este experimento hemos elegido **multicast** (uno-a-varios) para poder recibir en varios receptores conectados a nuestra LAN. También es posible usar zita-njbridge en modo uno-a-uno, ver la man de ayuda.

    Modo uno-a-uno:
    zita-j2n --chan 2 --16bit destIPaddr udpPort
    Modo multi-cast uno-a-muchos:
    zita-j2n --chan 2 --16bit 224.0.0.1 udpPort eth0


## Configuración en el emisor

1. Instalar `librespot` en `/usr/local/bin/`. El binario se puede obtener precompilado para Raspberry Pi en [https://github.com/dtcooper/raspotify](https://github.com/dtcooper/raspotify). El original está en [https://github.com/plietar/librespot](https://github.com/plietar/librespot).

2. Paquetes a instalar: `jackd zita-njbridge libasound2 libasound2-plugins`

3. Configuraremos `~/.asoundrc` con jack como device alsa por defecto. Ver cómo en http://jackaudio.org/faq/routing_alsa.html

    Nota: es obligatorio un destino en los puertos del plugin Jack en `.asoundrc`, en nuestro caso elegimos los puertos de zita:

    ```
    pcm.rawjack {
        type jack
        playback_ports {
            0 zita-j2n:in_1
            1 zita-j2n:in_2
        }
        capture_ports {
            0 system:capture_1
            1 system:capture_2
        }
    }
    
    pcm.jack {
        type plug
        slave { pcm "rawjack" }
        hint {
        description "JACK Audio Connection Kit"
        }
    }
    
    pcm.!default {
        type plug
        slave { pcm "rawjack" }
    }
    ```

4)  Preparar un script llamado por ejemplo 'spoconn_zita_j2n.sh'

        #!/bin/bash

        killall librespot
        killall zita-j2n
        killall jackd
        sleep 5

        # Arranca Jack a 44100 :
        jackd -ddummy -r44100 &
        sleep 3

        # Arranca zita-njbridge para enviar el audio de Jack por UDP,
        # elegimos el puerto 9203 (puede ser cualquier otro)
        zita-j2n --16bit 224.0.0.1 9203 eth0 &
        sleep 1

        # Se debe disponer de  ~/.asoundrc con el plugin de Jack para
        # que las aplicaciones Alsa aparezcan en Jack, en nuestro caso
        # se definirá para que se autoconecten en los puertos de zita-j2n 

        # Arranca 'librespot' (reproductor Spotify Connect) 
        # sobre el backend Alsa (que aparecerá en Jack)
        /usr/local/bin/librespot --name $(hostname) --backend alsa --device jack --bitrate 320 --disable-audio-cache &


5)  Para autoarranque al encendido, podemos ponerlo en `/etc/rc.local`:

        su -c "/home/spoti/bin/spoconn_zita_j2n.sh" -l spoti

    En este ejemplo el usuario de la RPI es `spoti`, nótese que tendrá que pertenecer al grupo `audio`.


## Configuración en el receptor

El receptor será un sistema corriendo Jack sobre una tarjeta de sonido y unos altavoces.

Por ejemplo en un sistema sencillo (no FIRtro) bastará con arrancar `zita-n2j` y conectar convenientemente los puertos para que el audio sea reproducido por los altavoces, por ejemplo:

    $ zita-n2j --jname udp9203 --buff 10 224.0.0.1 9201 eth0 &

    $ jack_connect udp9203:out_1 system:playback-1
    $ jack_connect udp9203:out_2 system:playback-2


**IMPORTANTE:**

El receptor es el encargado de hacer resampling para adecuar el stream 
UDP recibido al reloj y Fs de Jack. En máquinas receptoras lentas, conviene 
elevar el valor de --buff para asegurar que no ocurran interrupciones.

### FIRtro como receptor

En el caso de ser un receptor FIRtro (branch testing), bastará con:

1.  Habilitar en `audio/config` la carga de zita-n2j

        load_zita_n2j       = True
        zita_n2j_path       = /usr/bin/zita-n2j
        zita_n2j_options    = --jname udp9203 --buff 10 224.0.0.1 9203 eth0

2.  Definir una entrada en `audio/inputs` cuyo nombre contenga la palabra 'spotify' (esto permitirá la reanudación automática opcional de la reproducción) y con los puertos adecuados, por ejemplo:

        [spotify_RPI]
        in_ports:   udp9203:out_1 udp9203:out_2
        fs:         44100
        clock:      card
        gain:       0.0
        xo:         lp
        lirc_event: 
        resampled:  no

# 2. Spotify Connect en un FIRtro

Si la capacidad de CPU lo permite, podemos hacer correr el proceso `librespot` en la máquina FIRtro. Por ejemplo con un script `/home/firtro/bin_custom/librespot_alsa.sh`:

```
#!/bin/bash
killall librespot
sleep 3

# ALSA:
# Se debe tener .asoundrc con el plugin de Jack para que las aplicaiones Alsa aparezcan en Jack
# Arranca librespot (reproductor de spotify connect) sobre Alsa (jack plugin)
/usr/local/bin/librespot --name $(hostname) --backend alsa --device jack --bitrate 320 --disable-audio-cache &

# PULSEAUDIO: NO FUNCIONA, quizás pq no se ha compilado con el backend pulseaudio :-/
# /usr/local/bin/librespot --name $(hostname) --backend pulseaudio --bitrate 320 --disable-audio-cache &
```

El archivo `/home/firtro/.asoundrc` sería como el de arriba, pero apuntando hacia los puertos de FIRtro:

    ...
    pcm.rawjack {
        type jack
        playback_ports {
            0 brutefir:input-0
            1 brutefir:input-1
        }
    ...

El routing de audio de Spotify sería:

    librespot > alsa > alsa2jack_plugin > jack ---> FIRtro
