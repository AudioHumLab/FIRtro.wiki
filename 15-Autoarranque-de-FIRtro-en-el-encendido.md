# Objetivo:

**El sistema FIRtro debe autoarrancar al encendido de la máquina.**

# Introducción:

La gestión de servicios en **Linux Debian** se basa en **Systemd**.

La gestión de servicios en Linux se ha basado tradicionalmente en **System V**. Normalmente los servicios se definen en scripts de cierta complejidad que se alojan en la carpeta `/etc/init.d/` y son ejecutados según un esquema llamado `runlevel`.

Hay un sencillo mecanismo soportado por un servicio especial que al arranque de la máquina ejecutará lo que se indique en el archivo **`/etc/rc.local`**. Este archivo está pensado para que de forma sencilla podamos indicar aquí los programas personales que queremos que nuestra máquina ejecute al arranque.

Recientemente, un nuevo sistema llamado **Systemd** se está estandarizando, y sustituyendo al tradicional System V, así es por ejemplo el caso de **Linux Debian se basa en Systemd**.

Las prestaciones de FIRtro son idénticas en cualquier caso.

Algunos Linux usan sistemas de transición en los que son válidos los comandos de gestión de servicios de los dos sistemas, por ejemplo Ubuntu, Raspbian, etc... Incluso es posible que el tradicional mecanismo de ejecución de `/etc/rc.local` esté habilitado en algunos Linux con Systemd.

Debemos conocer el sistema que tiene nuestro Linux, si tenemos Systemd obtendremos algo así:

    ~$ systemd --version
    systemd 229
    +PAM +AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ -LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD -IDN

Si lo anterior no funciona, es porque nuestro sistema tiene el tradicional System V.

La gestion de servicios en System V se realiza con los comandos `update-rc.d` y `service`.

La gestion de servicios en Systemd se realiza con el comando `systemctl`.

Este asunto es complejo y excede el propósito de esta introducción, pero podemos ver un ejemplo de gestión de servicios en el [apartado de instalación de MPD en FIRtro](https://github.com/AudioHumLab/FIRtro/wiki/04a-Instalación-de-Linux-y-paquetes-para-FIRtro#71-servidor-de-música-mpd-music-player-daemon).

# Autoarranque en una máquina dedicada sin escritorio (black box):

## Configuración recomendada: servicio de sistema (demonio)

En la **[wiki](https://github.com/AudioHumLab/FIRtro/wiki/850-firtro-como-daemon-del-sistema--(init.d))** se proporciona un anexo con el contenido del archivo del "servicio firtro" **`/etc/init.d/firtro`**.

Obsérvese que se lanzará el servicio emulando el perfil de usuario `firtro`:

    ....
    su -c "/home/firtro/bin/initfirtro.py all" -l firtro
    ....

Se proporciona un archivo en `.install/etc/init.d/` que podemos usar directamente copiándolo a la carpeta de arranque se servicios, y ajustando sus permisos:

    sudo cp /home/firtro/.install/etc/init.d/firtro /etc/init.d/
    sudo chmod 755 /etc/init.d/firtro
    sudo chown root:root /etc/init.d/firtro

Ahora lo podemos probar:

    sudo service firtro start

Una vez comprobado que funciona, lo añadimos al boot: 

    sudo update-rc.d firtro defaults

Y esto es todo lo necesario.

## Opción alternativa: arranqe indicado en `/etc/rc.local`

Si elegimos esta opción debemos considerar lo expuesto en la introducción.

Editar el archivo `sudo nano /etc/rc.local` insertando la orden de arranque de FIRtro, normalmente al final antes de `exit 0`:

    #!/bin/sh -e
    ...
    ...
    ...
    su -l firtro -c "/home/firtro/bin/initfirtro.py all" 
    exit 0 

Nota: `exit 0` debe ser la última línea de `rc.local`.

Si el archivo no existía y lo acabamos de crear, deberemos asegurarnos que tiene los permisos adecuados:

    chmod 755 /etc/rc.local
    chmown +x root:root
    ls -l /etc/rc.local
    -rwxr-xr-x 1 root root 306 jul 19  2016 /etc/rc.local

A partir de ahora en el arranque del sistema se ejecutará el comando `initfirtro.py all` con el perfil del usuario `firtro`.

Nota: es necesario revisar la policy para realtime del comando `su`, editar `/etc/pam.d/su` y añadir (o descomentar) esta linea:

    session       required   pam_limits.so

Esto fuerza a aplicar los permisos realtime aunque no haya sesión iniciada.

_**Pasos adicionales para Systemd**_

Si nuestro sistema es Debian con Systemd es posible que necesitemos emular la compatibilidad con el método tradicional `/etc/rc.local`, para que dicho archivo tenga efecto al arranque de la máquina.

Definimos un servicio llamado "rc-local", para ello editamos un nuevo archivo `sudo nano /etc/systemd/system/rc-local.service` con el siguiente contenido:

    [Unit]
    Description=/etc/rc.local Compatibility
    ConditionPathExists=/etc/rc.local
    
    [Service]
    Type=forking
    ExecStart=/etc/rc.local start
    TimeoutSec=0
    StandardOutput=tty
    RemainAfterExit=yes
    SysVStartPriority=99

    [Install]
    WantedBy=multi-user.target

Y habilitamos la carga del servicio al arranque usando el comando Systemd `sudo systemctl enable rc-local`.

[En esta web se detallan los pasos a seguir](https://www.linuxbabe.com/linux-server/how-to-enable-etcrc-local-with-systemd)

# Autoarranque en una máquina con escritorio:

Debemos consultar la documentación del gestor de escritorio de la máquina.

Por ejemplo para sistemas basados en Gnome se puede usar el cuadro de diálogo `gnome-session-properties` incluyendo una entrada llamada “FIRtro” que ejecute el comando `/home/firtro/bin/initfirtro.py all`.

También podemos generar manualmente un archivo llamado `initfirtro.py.desktop` en la carpeta  `/home/USUARIO/.config/autostart/` con el siguiente contenido:

    [Desktop Entry]
    Type=Application
    Exec=/home/firtro/bin/initfirtro.py all
    Hidden=false
    NoDisplay=false
    X-GNOME-Autostart-enabled=true
    Name=FIRtro
    Comment=

Es posible rearrancar (o iniciar) FIRtro manualmente abriendo un terminal y ejecutando el comando `initfirtro.py all`. 

### Uso de FIRtro desde otros usuarios: ajustes adicionales 

Para ejecución de FIRtro por parte de otro `USER` distinto de `firtro`:

1) Añadimos el directorio de scripts de FIRtro al PATH del usuario editando el archivo `/home/USER/.bashrc`:

        ...
        export PATH=$PATH:/home/firtro/bin:/home/firtro/bin_custom 

2) Hacer un enlace a los archivos de configuración de MPLAYER:

        mkdir -p /home/USER/.mplayer
        ln -s /home/firtro/.mplayer/config        /home/USER/.mplayer/
        ln -s /home/firtro/.mplayer/channels.conf /home/USER/.mplayer/

3) Preparar el directorio interno de MPD y tener una copia de `.mpdconf` modificada para que `USER` pueda ejecutar el servidor de música MPD.

        mkdir -p /home/USER/.config/mpd/playlists
        cp /home/firtro/.mpdconf /home/USER/
        sed -i -e 's/home\/firtro/home\/USER/g' /home/USER/.mpdconf

4) Copiar el archivo de configuración básica de Brutefir para ejecutar FIRtro:

        cp /home/firtro/.brutefir_defaults /home/USER/

5) Incluimos a 'USER' en los grupos de usuarios adecuados incluido 'firtro'

        sudo usermod -a -G cdrom,audio,video,plugdev,firtro USER

6) Permitimos al grupo 'firtro' la escritura de los archivos de configuracion de /home/firtro/audio/ 

        sudo chmod 664 /home/firtro/audio/*

7) Y preparamos un directorio temporal accesorio

        mkdir /home/USER/tmp