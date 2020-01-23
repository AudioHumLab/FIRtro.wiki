# 1 S.O. Linux

El proyecto FIRtro siempre ha sido hacer un aparato autónomo, una caja negra sin pantalla ni escritorio, dedicada al filtrado de altavoces y a ser un servidor de música.

Se recomienda la distribución estable de Debian, u otra derivada de esta, preferiblemente sin escritorio. Para una Raspberry Pi usaremos Raspbian preferiblemente Lite (sin escritorio).

FIRtro no requiere escritorio X windows (servidor gráfico), pero si se desea tenerlo, FIRtro puede estar "dentro" de un ordenador de uso general.

Los criterios para instalar Linux en un ordenador con o sin otro S.O. exceden esta guía, no obstante **[aquí](https://github.com/AudioHumLab/FIRtro/wiki/950-FAQ:-Particiones-de-disco-y-SWAP)** comentamos algunas cosas sobre el particionado del disco duro.

A continuación se detallan los pasos a seguir una vez instalada una **distribución basada en Debian**.

## 1.1 Nueva instalación Linux

Las labores de configuración del S.O. y de instalación de paquetes necesitan de un usuario autorizado (administrador). El administrador estandar es `root`. Su directorio 'home' es `/etc/root`.

Pero se recomienda instalar en el S.O. al menos un usuario personal. Por ejemplo Raspbian de Raspberry Pi se entrega con el usuario `pi`. Su directorio 'home' es `/home/pi`.

El programa `sudo` permite otorgar permisos para labores de administración a un usuario 'normal', como por ejemplo `pi`.

Ubuntu y Raspbian ya disponen del mecanismo **sudo** que permite que un usuario autorizado pueda ejecutar labores administrativas como por ejemplo instalar paquetes sin necesidad de hacer un login como root en la máquina.

Podemos verificar si nuestro S.O. dispone del mecanismo `sudo`:

    ~$ sudo

Si no funciona, por ejemplo por que hemos optado por un sistema **Debian** puro, deberemos incorporar el paquete **`sudo`** manualmente:

    firtro@miusuario:~$ su    <<-- entramos como administrador
    password:                 <<-- la password de root que indicamos en la instalación del S.O.
    firtro@root:/home/miusuario$ apt-get install sudo
    ....
    ....
    firtro@root:/home/miusuario$ adduser miusuario sudo   <<-- autorizamos a 'misuario' (*)
    firtro@root:/home/miusuario$ exit
    firtro@miusuario:~$

    (*) NOTA: 'miusuario' puede ser 'firtro' si lo deseamos.

### Nombre de la máquina

Si queremos que la máquina (host) se llame firtro editamos con el comando `sudo nano /etc/hostname`:

    firtro

Tanbién debemos ejustar otro archivo con el comando `sudo nano /etc/hosts` ajustando la siguiente línea:

    127.0.1.1    firtro

### Usuario `firtro`

Una vez instalado el S.O., si no lo hemos hecho ya, añadiremos un usuario llamado “firtro”

    sudo adduser firtro

IMPORTANTE: para lo que sigue (visudo), se recomienda disponer del editor nano:

    sudo apt install nano

Si queremos que el usuario firtro pueda instalar software:

    EDITOR=nano sudo visudo  

Se abrirá el editor nano y añadimos al final UNA de las siguientes lineas

        firtro ALL=(ALL) ALL            #  -> Pide password

        firtro ALL=(ALL) NOPASSWD:ALL   #  -> No pide password

#### Permiso especial para que 'firtro' pueda reiniciar la máquina sin password:

        # 'firtro' user can reboot the machine:
        firtro          ALL=NOPASSWD:/sbin/reboot


#### Ajuste automatizado del entorno del usuario `firtro`:

El script `entornoFIRtro.sh` automatiza los ajustes del siguiente apartado. 

Podemos disponer de este script si descargamos FIRtro como se explica en el [siguiente capítulo de la Wiki](https://github.com/AudioHumLab/FIRtro/wiki/04c-Instalaci%C3%B3n-automatizada#instalaci%C3%B3n-automatizada-de-firtro)

Para ejecutarlo:

    sh tmp/entornoFIRtro.sh

#### Ajuste manual del entorno del usuario `firtro`:

Un vez creado el usuario, comprobamos que podamos iniciar sesion. 

Integración en los grupos adecuados del S.O.:

    sudo usermod -a -G cdrom,audio,video,plugdev firtro

A continuación añadimos el directorio de scripts de FIRtro al PATH del usuario firtro:

    echo export PATH=\$HOME/bin_custom:\$HOME/bin:\$PATH >> /home/firtro/.bashrc

Otras variables de entorno:

    echo "# resaltado en color de codigo fuente con less" >> /home/firtro/.bashrc
    echo "# less source highlighting" >> /home/firtro/.bashrc
    echo "export LESSOPEN='| /usr/share/source-highlight/src-hilite-lesspipe.sh %s'" >> /home/firtro/.bashrc
    echo "export LESS=' -R '" >> /home/firtro/.bashrc
    echo "# esto evita la aparicion de archivos .pyc .pyo" >> /home/firtro/.bashrc
    echo "export PYTHONDONTWRITEBYTECODE=1" >> /home/firtro/.bashrc

Ajuste para que el editor nano use 4 espacios al tabular (standard de Python):

    echo "set tabsize 4"    >> /home/firtro/.nanorc
    echo "set tabstospaces" >> /home/firtro/.nanorc

## 1.2 Otros usuarios Linux

Podemos considerar instalar FIRtro en una máquina Linux ya existente.

Por ejemplo si vamos a usar una sesión de escritorio con otro `USUARIO` distinto de `firtro`, es posible que deseemos que el audio de dicha sesión (por ejemplo un navegador, Spotify, etc) sea procesado por FIRtro. En este caso, `initfirtro.py` deberá ser ejecutado por `USUARIO` en lugar de por `firtro`. Ver la sección [15 Autoarranque de FIRtro en el encendido - otro usuarios](https://github.com/AudioHumLab/FIRtro/wiki/15-Autoarranque-de-FIRtro-en-el-encendido#uso-de-firtro-desde-otros-usuarios-ajustes-adicionales)

# 2 Actualizar la BD del catálogo de paquetes del SO

Antes de empezar a instalar software, incluso en una instalación reciente del S.O., deberemos poner al día la base de datos de paquetes software:

    sudo apt-get update

### Instalacion automatizada de paquetes SW

El script `paquetesFIRtro.sh` automatiza la instalación de las principales secciones de SW descritas a continuación: **3, 4, 6, 7.1 y 7.2**. Las secciones no incluidas sólo son necesarias para una configuración avanzada.

Podemos disponer de este script si descargamos FIRtro como se explica en el [siguiente capítulo de la Wiki](https://github.com/AudioHumLab/FIRtro/wiki/04c-Instalaci%C3%B3n-automatizada#instalaci%C3%B3n-automatizada-de-firtro)

Para ejecutarlo debemos disponer de permisos de administrador del sistema:

    sh tmp/paquetesFIRtro.sh

A continuación se describe la instalación manual del SW:

# 3 Paquetes de software de utilidad general

* Un monitor del sistema:  htop
* Un gestor de archivos: mc 
* La utilidad de descompresión unzip.
* El gestor de copias de seguridad: rsync 
* El entorno interactivo Python ipython 
* La utilidad de automontaje de unidades USB usbmount

    `sudo apt-get install htop mc unzip rsync ipython usbmount`

# 4 Paquetes de software necesarios para FIRtro

## 4.0 ALSA

Viene instalado el sistema base ALSA, añadiremos `alsa-utils`:

    sudo apt-get install alsa-utils

### Control de volumen enlazado con MPD

Debemos activar el modulo `snd_dummy` para la funcionalidad del control de volumen ficticio en MPD enlazado con FIRtro, que se basa en una tarjeta alsa virtual.

Editamos el archivo **`/etc/modules`** con el comando `sudo nano /etc/modules` e insertamos la siguiente línea:

    snd_dummy

## 4.1 ssh (OpenSSH)

El servidor seguro para conectarse a FIRtro.

Habitualmente  ya viene incluido en Linux, o bien se nos consulta si queremos activarlo en la fase de instalación del S.O.. Si fuera necesario lo podemos instalar manualmente:

    sudo apt-get install openssh-server

Probemos que accedemos a la máquina FIRtro desde nuestro PC de trabajo, por ejemplo un portátil Linux:

    ssh -X usuarioFIRtro@IPdeFIRtro

**NOTA:**

Conviene comprobar que cuando accedemos a FIRtro desde otra máquina, que es lo más usual, dicha máquina sea capaz de proporcionar un X server para que las aplicaciones gráficas de FIRtro puedan visualizarse en ella. Por ejemplo qjackctl o las gráficas de un ecualizador paramétrico.

Desde un portátil Linux basta conectarse a FIRtro con `ssh -X firtro@IP_FIRtro`, así se usará el escritorio del portátil como X server.

Desde un Mac OS X, previamente deberemos instalar XQuartz, que es el sistema X server autorizado por Apple.

Desde entornos Windows podemos conectarnos a FIRtro usando PuTTY, configurado para admitir X-Forwarding (Connection > SSH > X11 [x]Enable X11 forwarding)

## 4.2 Python 2.7

Python es un lenguaje de programación interpretado standard, usado en ámbitos como ciencias e ingeniería, que viene integrado en la mayoría de los entornos *nix (Linux, Mac OS, etc). FIRtro está programado en Python.

Python viene de serie en Linux, aquí añadiremos los siguientes paquetes:

    sudo apt-get install python-numpy python-scipy python-matplotlib python-mpd

## 4.3 Jack

Jack es el core de conectividad de flujos de audio en FIRtro.

    sudo apt-get install jackd2

(i) Al instalar JACK nos preguntará si debe activarse el “real time”, responderemos afirmativamente.

Para poder usar JACK con privilegios “real time audio” añadimos al usuario firtro (o el que usemos) al grupo audio:

    sudo adduser firtro audio

**NOTA para máquinas sin servidor X (sin escritorio):**

Se prefiere JACK2 (jackd2) por la mejora de uso de su módulo de audio por la red. Pero JACK2 requiere que el perfil de la sesión desde la que se arranca jackd indique a DBUS que se dispone de un X display con acceso al recurso (la tarjeta). En una máquina sin servidor X obtendremos un error al intentar arrancar Jack2:

    Failed to connect to session bus for device reservation
    Unable to autolaunch a dbus-daemon without a $DISPLAY for X11

En una máquina sin servidor X será necesario ajustar lo siguiente:

1.- Declarar varibles de entorno del usuario firtro, añadimos lo siguiente en el archivo `/home/firtro/.profile`:

    export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/dbus/system_bus_socket

2.- Crear un archivo:  `sudo nano /etc/dbus-1/system-local.conf` (ver notas) con el siguiente contenido:

    <busconfig>
      <!-- FIRtro -->
        <policy user="firtro">
          <allow own="org.freedesktop.ReserveDevice1.Audio0"/>
          <allow own="org.freedesktop.ReserveDevice1.Audio1"/>
          <allow own="org.freedesktop.ReserveDevice1.Audio2"/>
          <allow own="org.freedesktop.ReserveDevice1.Audio3"/>
        </policy>
    </busconfig>

**Nota1:** Audio0....Audio4 cubre hasta cuatro posibles tarjetas automágicamente descubiertas por el servicio DBUS)

**Nota2:** En caso de que el archivo ya existiera y tuviera una sección `<busconfig> ... </busconfig>`, insertaremos en dicha sección la líneas de arriba.


3.- Reiniciar el servicio:

    sudo service dbus restart

4.- Iniciar un nuevo login del usuario firtro y comprobar que jackd arranca sobre una tarjeta ALSA:

    firtro@firtro:~ $ jackd -dalsa &
    firtro@firtro:~ $ killall jackd   # para interrumpirlo

### Nota para Desktops
Si el sistema FIRtro va a ser ejecutado en un sistema con escritorio por un `usuario` distinto de `firtro`, deberemos aplicar también los puntos anteriores a dicho `usuario`.

## 4.4 Brutefir

Brutefir es el convolver que posibilita el filtrado FIR para el corte de vías (xover), para DRC, el ajuste de niveles y delays y la ecualización básica de loudness y “room curves”.

    sudo apt-get install brutefir

(i)  Brutefir es el proceso más exigente con el PC, se recomienda desactivar el swap de memoria a disco. Ver la guía del usuario: herramientas y troubleshooting.

Para descativar swap en el sistema, podemos editar **`sudo nano /etc/fstab`** anteponiendo un `#` en la línea correspondiente, ejemplo:

    ...
    #UUID=<UUID> none swap defaults 0 0
    ...

Otra alternativa es ordenar su desactivación en **`/etc/rc.local`**, pero algunos usuarios de Debian 9.1 han reportado que no tiene efecto:

    ...
    swapoff -a
    exit 0


Una primera ejecución de brutefir es necesaria para que genere algunos archivos en `/home/firtro`

    brutefir

Editamos `/home/firtro/.brutefir_defaults` incluyendo lo siguiente:

    # modulo "cli" para puerto tct/ip para consultas y cambios al vuelo
    # y modulo "eq" para el EQ del preamplificador de FIRtro

    logic:

    "cli" { port: 3000; },

    "eq"  {
        #debug_dump_filter: "/home/firtro/.brutefir/rendered-%d";
        {
         coeff: "c_eq0", "c_eq1";
         bands: 18.0, 20.0, 22.4, 25.0, 28.0, 32.0, 36.0, 40.0, 44.8, 50.0, 56.0, 63.0, 71.0, 80.0, 90.0, 100.0, 112.0, 126.0, 142.0, 160.0, 180.0, 200.0, 224.0, 250.0, 280.0, 320.0, 360.0, 400.0, 448.0, 500.0, 560.0, 630.0, 710.0, 800.0, 900.0, 1000.0, 1120.0, 1260.0, 1420.0, 1600.0, 1800.0, 2000.0, 2240.0, 2500.0, 2800.0, 3200.0, 3600.0, 4000.0, 4480.0, 5000.0, 5600.0, 6300.0, 7100.0, 8000.0, 9000.0, 10000.0, 11200.0, 12600.0, 14200.0, 16000.0, 18000.0, 20000.0, 22040.0;
         };
    };

**NOTA:** Si Brutefir (FIRtro) va a ser ejecutado por otro usuario, deberá poder acceder a este archivo de configuración:

    ln -s /home/firtro/.brutefir_defaults /home/USUARIO/


## 4.5 Ecasound
Ecasound proporciona la facilidad de EQ paramétrico en FIRtro.

    sudo apt-get install ecasound ecatools python-ecasound

(i) En entornos Desktop p.ej. Gnome, el script initfirtro.py se ejecutará en un "non-login shell", tal que al intentar lanzar ecasound se produce un error:  "TERM environment variable not set.", y ecasound no arranca. El error es capturable si redirigimos a un archivo los errores stderr de Ecasound. Se soluciona incluyendo lo siguiente en ~/.bashrc (.bashrc se toma en cuenta en un non login shell).

    echo 'export TERM=xterm-256color' >> /home/firtro/.bashrc

Software accesorio para los scripts relacionados con Ecasound:

    sudo apt-get install ladspa-sdk

Plugins de filtros paramétricos de Fons Adriaensen:

    sudo apt-get install fil-plugins

## 4.6 Para máquinas con eXcritorio (Pulseaudio)

Pulseaudio es el estándar de gestión del audio en escritorios Linux.

El script de inicio de FIRtro se ocupa de que Pulseaudio se inhiba en el uso de nuestra tarjeta de audio que será tomada por Jack.

Lo siguiente nos servirá para que el audio que se manda a Pulseadio, p.ej. un video de YouTube, llegue a JACK que es el core de FIRtro:

    sudo apt-get install pulseaudio-module-jack

## 4.7 Otro software

Sox es la navaja suiza del audio:

    sudo apt-get install sox libsox-dev libsoxr-dev libsoxr-lsr0

Complemento para lectura resaltada de códigos de programa (como Python):

    sudo apt-get install source-highlight

Librerias para los programas que usan Jack y ALSA:

    sudo apt-get install libjack-jackd2-dev # (o libjack-dev si usamos JACK1)
    sudo apt-get install libasound2-dev libasound2-plugins

Utilidades para enlazar jackd con tarjetas de sonido adicionales y con la red:

    sudo apt-get install zita-ajbridge zita-njbridge

Librerias de Python, herramientas de compilación gcc y flex:

    sudo apt-get install python-dev 
    sudo apt-get install gcc flex

Y la librería Python para interactuar con Jack:

Opc.1)  

    sudo apt-get install python-pip         # pip es el gestor de paketes de python
    sudo pip install --upgrade python-pip   # actualizamos pip a la version más reciente
    sudo pip install setuptools             # accesorio para poder instalar algunos paketes python
    sudo pip install py-jack

Opc.2) 

    wget https://netix.dl.sourceforge.net/project/py-jack/py-jack/0.5.2/pyjack-0.5.2.tar.gz
    tar xvzf pyjack-0.5.2.tar.gz

Ver el README para su instalación (sudo)

# 5 Control por IR infrarrojos (LIRC)

Es posible gobernar el sistema con un mando IR gracias a las utilidades estandar LIRC

**-TO DO-**

# 6 Página web de control remoto (opcional pero recomendable)

Instalar el servidor web apache2:

    sudo apt-get install apache2

Instalar el módulo php para apache:

    sudo apt-get install libapache2-mod-php

Si lo anterior no funciona, buscar la versión más alta de la disribución que será la que instalaremos, ejemplo:

        aptitude search libapache2-mod-php
          - o bien - 
        apt list libapache2-mod-php*

        p   libapache2-mod-php        - server-side, HTML-embedded …
        p   libapache2-mod-php:i386   -                             
        p   libapache2-mod-php7.0     - server-side, HTML-embedded …
        p   libapache2-mod-php7.0:i386

Eligiremos la version 7 de php en este caso:

    sudo apt-get install libapache2-mod-php7

Preparar el archivo que cargará el sitio web:

`sudo nano /etc/apache2/sites-available/FIRtro.conf`

        DocumentRoot /home/firtro/www
        <Directory />
            Options FollowSymLinks
            AllowOverride None
        </Directory>
        <Directory /home/firtro/www/>
            # Apache ver < 2.4
            #Options Indexes FollowSymLinks MultiViews All
            # Apache ver >=2.4
            Options All Indexes FollowSymLinks MultiViews
            # Apache version < 2.4
            #AllowOverride None
            # Apache version < 2.4
            #Order allow,deny
            # Apache version >=2.4
            Require all granted
            allow from all
        </Directory>

Activar el sitio web:

    sudo a2ensite FIRtro.conf
    sudo a2dissite 000-default.conf
    sudo service apache2 reload


# 7 Software para reproducción

## 7.1 Servidor de música MPD (Music Player Daemon)

En FIRtro, el servicio MPD se configura para ser ejecutado “per user”.

Algunas distribuciones Linux instalarán el servicio (demonio) MPD en modo “wide system”, es decir al arranque de la máquina y a cargo de un usuario llamado mpd. FIRtro se ha diseñado para que el servicio MPD corra a cargo del usuario firtro.

Instalamos MPD y desactivamos el servicio “sistem wide” que viene de fábrica:

`sudo apt-get install mpd mpc`

Desactivamos el servicio “system wide” al arranque:

        sudo service  mpd stop
        sudo update-rc.d mpd remove
        #
        # En sistemas modernos con systemd necesitaremos también desactivar el socket
        # de autoarranque de mpd bajo demanda de un posible cliente (p.ej gmpc)
        # ver con sudo systemctl list-unit-files | grep mpd
        #
        sudo systemctl stop mpd.service
        sudo systemctl disable mpd.service
        sudo systemctl stop mpd.socket
        sudo systemctl disable mpd.socket
 
Habitualmente el servidor MPD es un servicio del sistema y queda configurado en `/etc/mpd.conf`.

En el caso de FIRtro el proceso MPD es de usuario y queda configurado en el archivo **`/home/firtro/.mpdconf`**, que viene con el software de FIRtro. 

**NOTA:** para ver los detalles de cómo configurarlo consultar **`man mpd.conf`**

En `~/.mpdconf` se declara principalmente lo siguiente:

La localización de la biblioteca musical:

     music_directory      "/home/firtro/music"

La localización de los archivos de “playlist”:

    playlist_directory   "/home/firtro/.config/mpd/playlists"

La salida del audio desde aquí al servidor de audio (ejemplo):

    # Salida a FIRtro (JACK)
    audio_output {
        enabled     "yes"
        type        "jack"
        name        "mpd_jack"
        client_name "mpd_jack"
        always_on   "yes"
        # MUY IMPORTANTE: debemos declarar destination_ports para evitar que MPD
        #                 se conecte directamente a una via (system:playback_1/2)
        destination_ports    "ecasound:input-0,ecasound:input-1"
        # forzado opcional del formarto "fs:bits:channels", admite asteriscos.
        #format          "*:*:2"
        # Control de volumen ficticio para enlazar FIRtro con el control de volumen de MPD:
        mixer_type "null"
    }

Si ya dispusiéramos de otras carpetas con archivos musicales, deberemos enlazarlas a /home/firtro/music para que MPD las incorpore en su base de datos, ejemplo:

    ln -s /path/to/MyMusic /home/firtro/music

Si nuestra biblioteca musical estuviera localizada en un disco de red, deberemos tener el recurso montado (ver más abajo Carpetas de Red) y enlazarlo también, ejemplo:

    ln -s /mnt/nas_music /home/firtro/music/nas_music

Si optamos por alguna de las soluciones mencionadas que en definitiva introducen un symlink dentro del music_directory de mpd, debermos habilitar el seguimiento de symlinks externos en .mpdconf:

    follow_outside_symlinks "yes"

Preparamos el directorio para uso interno del servidor MPD del usuario firtro, con una carpeta para playlists:

    mkdir -p /home/firtro/.config/mpd/playlists


NOTA: Configuración alternativa para usuarios avanzados: 

También podemos compartir las playlists entre varios servidores MPD que pudiéramos tener en otros PCs (al margen de FIRtro), enlazando a un directorio de "playlists" alojado en nuestro disco de red de música. Para esto usaremos otro enlace, por ejemplo:

    ln -s /home/firtro/.config/mpd/playlists  /mnt/nas_music/mpd_playlists

Si queremos que MPD actualize la biblioteca musical ahora:

    # arrancamos el servidor (advertirá que la salida de JACK no está disponile)
    mpd
    # actualizamos la BD
    mpc update

NOTA posible error confuso:

Se ha detectado que al iniciar MPD pudiera aparecer un error como:

    bind to '0.0.0.0:6600' failed: Address already in use

Sin embargo, el problema puede ser debido a que el directorio decarado en playlist_directory en .mpdconf no está disponible. Una vez corregido este problema, desaparece el mensaje de error mencionado. Entendemos que es un bug de MPD.

#### NOTA para otros usuarios en un sistema de escritorio:

Es posible que un `USUARIO` existente distinto de `firtro` pueda ejecutar FIRtro en su sesión, y también MPD.
Para ello el `USUARIO` debe disponer en su “home” de una copia del archivo original `.mpdconf` de `firtro`, y debidamente modificada apuntando a su propio directorio:

    cp /home/firtro/.mpdconf /home/USUARIO/.mpdconf
    # Modificamos el archivo reapuntando a nuestro 'home'
    sed -i -e 's/home\/firtro/home\/USUARIO/g' /home/USUARIO/.mpdconf
    # Y preparamos nuestro directorio para ser usado por mpd
    mkdir -p /home/USUARIO/.config/mpd/playlists

## 7.2 El reproductor multimedia Mplayer

Mplayer permite reproducir discos usando el lector CD de la máquina. También permite la recepción de canales DVB-T (TDT) equipando la máquina con una sintonizadora compatible.

Ver la [Wiki mplayer](https://github.com/AudioHumLab/FIRtro/wiki/815-DVB-T-Radio-(TDT)-con-mplayer) y la Guía del Usuario para más información.

(i) NOTA: También es posible reproducir CDs y Unidades USB automáticamente con el servidor de música MPD.

## 7.3 Mopidy

Es de interés para conectar con el servico Spotify de internet. _Solo es utilizable en el caso de disponer de cuenta Premium en Spotify_.

Mopidy es un servidor MPD que tiene un plugin de conexión a Spotify Premium. Mopidy funciona por tanto en una máquina de audio Linux "black box" sin escritorio. Mopidy es manejable con cualquier cliente compatible con MPD. 

## 7.4 Cliente Spotify de escritorio

Ver la información en:

https://www.spotify.com/es/download/other/

https://www.spotify.com/es/download/linux/

Que se reduce a:

1. Add the Spotify repository signing key to be able to verify downloaded packages

    `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys BBEBDCB318AD50EC6865090613B00F1FD2C19886`

2. Add the Spotify repository

    `echo deb http://repository.spotify.com stable non-free | sudo tee /etc/apt/sources.list.d/spotify.list`

3. Update list of available packages

    `sudo apt-get update`

4. Install Spotify

   `sudo apt-get install spotify-client`


# 8 Carpetas compartidas en red SMB (samba)

Para tener acceso a un disco compartido en red con archivos multimedia, normalmente usaremos el protocolo SMB que es un standard. Elegimos el paquete cifs-utils (también disponemos del paquete smb).

    sudo apt-get install cifs-utils

Ejemplo de montaje:

    sudo nano /etc/fstab

        //192.168.1.90/media/music /mnt/nas_music cifs _netdev,credentials=/root/.smbpasswd,sec=ntlm,noperm 0 0    

Las credenciales las guardamos en /root para ello debemos emular ser root (el administrador):

    sudo su
    cd
    echo username=my_username > .smbpasswd   # (the NAS user here)
    echo password=my_password >> .smbpasswd
    chmod 600 .smbpasswd
    exit

Preparamos el directorio de montaje del NAS, y lo montamos:

    sudo mkdir /mnt/nas_music
    sudo mount -a

Ahora tendremos acceso al disco en red en `/mnt/nas_music`

Para comodidad podemos "linkarlo" en nuestro directorio home:

    ln -s /mnt/nas_music /home/firtro/music/nas

Así tendremos acceso a la música del NAS en nuestra carpeta `/home/firtro/music/nas`