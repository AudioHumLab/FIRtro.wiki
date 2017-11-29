# Preamplificador: gestión de las fuentes de sonido

FIRtro admite múltiples fuentes de señal:

- Fuentes locales externas: analógicas y  digitales
- Fuentes locales internas: MPD, Pulseadio, CD, DVD-A, ¿SACD?
- Fuentes remotas: audio por la LAN.

La conmutación se realiza a nivel de puertos de captura en Jack. El usuario debe definir las fuentes en el archivo `/home/firtro/audio/inputs` , que tiene estructura de texto INI. Cada sección sirve para definir una posible fuente de señal. Las opciones admitidas son:

- **in_ports**: Los puertos “capture” de la fuente en Jack.
- **gain**: Ganancia en dB a añadir a la entrada, útil para equilibrar las fuentes analógicas.
- **xo**: [lp/mp] Tipo de crossover por defecto al conectar la entrada.
- **fs**: [44100|48000|…] Fs deseada (deben existir filtros en la carpeta del altavoz)
- **clock**: [card|word|spdif] Referencia para tarjetas con clock externo (ej:1010LT)
- **resampled**: [no|44100|48000|...] Si la entrada usa una tarjeta externa a jack “resampleada”.

La selección de una fuente de audio se consigue con la **página web de contro**l o mediante el comando `control input nombre_de_la_fuente`.

# Preamplificador: monitores de la fuente de FIRtro.

La fuente de FIRtro es la entrada seleccionada, que es procesada por Brutefir (o Ecasound). En `audio/config` se pueden definir "monitores" de esta señal fuente, para por ejemplo:

- Visualizar la fuente en un Level Meter o RTA
- Enviar la señal de la fuente por la LAN hacia otro equipo, por ejemplo con `zita-j2n` ([zita-njbridge](https://github.com/AudioHumLab/FIRtro/wiki/22-Funciones-de-preamplificador,-biblioteca-musical.#zita-njbridge)). 

# Servidor de la biblioteca musical del usuario.

FIRtro prevee la instalación del servidor musical MPD, que es la mejor solución para gestionar una biblioteca musical. MPD es un diseño cliente / servidor. En general el servidor corre en la misma máquina que tiene los altavoces (la de FIRtro en nuestro caso) y el cliente es la interfaz de usuario que puede estar en otra máquina (por ejemplo un portátil, una tablet, un smartphone).

Clientes típicos son mpc (command line), gmpc (GnomeMPC para cualquier escritorio Linux), Cantata (Linux/Windows), MPoD (iOS), MPDroid (Android), etc. Ver más en http://mpd.wikia.com/wiki/Clients.

El servidor MPD está enlazado a una biblioteca de música del usuario con archivos FLAC/MP3/etc. La biblioteca 
puede localizarse en red, en un disco usb o en un disco duro interno. MPD también puede usarse para escuchar streamings de Radio por internet, y las recientes versiones de MPD también permiten reproducir CDs de la unidad óptica instalada en la propia máquina si la hubiera.

Más información:

- Para configurar el servidor MPD ver la **Guia de Instalación**.
- La configuración del usuario que ejecuta MPD reside en **`~/.mpdconf`**
- Para ver las posibilidades de configuración ver la `man mpd.conf`.
- Para ver comandos típicos de un cliente ver la `man mpc`.
- Más información en https://www.musicpd.org.

Operativa:

La principal operativa es **actualizar la biblioteca de música**, este mecanismo hace que el servicio (demonio) mpd escanee los directorios de música que tenga declarados en `~/.mpdconf`. Esto se consigue con una función básica de cualquier cliente, por ejemplo con la orden `mpc update`. Esto puede tardar unos minutos si existieran miles de archivos musicales.

Futuros cambios (nuevos archivos o desaparición de archivos musicales) pueden ser automáticamente detectados si está habilitada la función `auto_update “yes”` en `.mpdconf`.

# Recepcíon de DVB-T

Es posible instalar en la máquina un tarjeta DVB-T para recibir las emisoras de radio de nuestra región. El software mplayer se ocupa de manejar la tarjeta. Ver la **Guía de instalación mplayer CD DVB**.

FIRtro dispone del script `radio_channel.py` para cambiar el canal sintonizado según los disponibles en `~/audio/radio`. El cambio de canal también puede ordenarse desde la web de control o con un mando a distancia IR.

# Audio por la LAN.

Algunas alternativas para enviar y recibir audio por la LAN:

## Netjack1 o Netjack2

La máquina master corre Jack sobre una tarjeta de sonido. Las máquinas slave corren Jack sobre el backend net mediante el cual envían y reciben audio con la master. Ejemplo: un portátil (slave) puede recibir o enviar audio con FIRtro.

## Zita-njbridge

Excelente solución de "cableado de audio" por la red entre varias máquinas corriendo JACK. Configuración flexible. Permite muli-cast (uno a muchos). Cada receptor es el responsable de hacer el resampling necesario, basado en la excelente biblioteca `zita-resampler`, un proceso exigente, pero que con un buffer suficiente (a costa de latencia) puede funcionar en CPUs pequeñas como Raspberry Pi.

## JackTrip

Permite habilitar puertos de audio por red en un servidor Jack que corre sobre tarjeta de sonido física. Por ejemplo para interconectar dos máquinas FIRtro. Se establecerán conexiones bidireccionales en cada extremo.

También es posible correr Jacktrip en una máquina sin JACK, el audio será derivado al "default sound system" del sistema.

**ALERTA**:la versión actual de JackTrip en Linux Debian/Ubuntu hace que el extremo cliente se autoconecte a system:playback_X, esto peligroso en FIRtro ya que ahí están las vías de los altavoces activos sin atenuación. SE RECOMIENDA instalar la última versión (https://github.com/jcacerec/jacktrip/archive/master.zip) y ejecutar jacktrip con la opción --nojackportsconnect . Será necesario disponer en nuestro sistema de los paquetes librtaudio-dev y qt4-default.

## Pulseaudio (habitualmente en máquinas con escritorio)

Permite enviar audio en broadacast RTP. Por ejemplo una máquina FIRtro con desktop autocarga el módulo `module-rtp-recv`, entonces si se recibe audio de una máquina remota, pulseaudio lo presentará en Jack de FIRtro como cualquier otra apliciación del escritorio. Para enviar audio, PA dispone del módulo `module-rtp-send`, y del módulo `module-jack-source` que presenta Jack como una fuente de sonido en PA.

Cabe destacar que con Netjack NO hay resampling, el mecanismo interno  asegura que master y slave funcionan sincronizados. En el resto de soluciones mencionadas se hace resampling, cada extremo tiene el reloj autónomo propio de su tarjeta de sonido.