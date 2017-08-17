# Objetivo:

**El sistema FIRtro debe autoarrancar al encendido de la máquina.**

# Introducción:

La gestión de servicios en **Linux Debian** se basa en **Systemd**.

La gestión de servicios en Linux se ha basado tradicionalmente en **System V**. Normalmente los servicios se defienen en scripts de cierta complejidad que se alojan en la carpeta `/etc/init.d/` y son ejecutados según un esquema llamado `runlevel`.

Hay un sencillo mecanismo soportado por un servicio especial que al arranque de la máquina ejecutará lo que se indique en el archivo **`/etc/rc.local`**. Este archivo está pensado para que de forma sencilla podamos indicar aquí los programas personales que queremos que nuestra máquina ejecute al arranque.

Recientemente, un nuevo sistema llamado **Systemd** se está estandarizando, y sustituyendo al tradicional System V, así es por ejemplo el caso de **Linux Debian se basa en Systemd**.

Las prestaciones de FIRtro son idénticas en cualquier caso.

Algunos Linux usan sistemas de transición en los que son válidos los comandos de gestión de servicios de los dos sistemas, por ejemplo Ubuntu, Raspbian, etc... Incluso es posible que el tradicional mecanismo de ejecución de `/etc/rc.local` esté habilitado en algunos Linux con Systemd.

Debemos conocer el sistema que tiene nuestro Linux, si tenemos Systemd obtendremos algo así:

    ~$ systemd --version
    systemd 229
    +PAM +AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ -LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD -IDN

Si lo anterior no funciona, es porque nuestro sistema tiene el tradiconal System V.

La gestion de servicios en System V se realiza con los comandos `update-rc.d` y `service`.

La gestion de servicios en Systemd se realiza con el comando `systemctl`.

Este asunto es complejo y excede esta introducción, pero podemos ver un ejemplo de gestión de servicios en el [apartado de instalación de MPD en FIRtro](https://github.com/AudioHumLab/FIRtro/wiki/04a-Instalación-de-Linux-y-paquetes-para-FIRtro#71-servidor-de-música-mpd-music-player-daemon).

# Configuración en una máquina dedicada sin escritorio (black box)

## Opción: arranqe indicado en `/etc/rc.local`

Editar el archivo `sudo nano /etc/rc.local` insertando la orden de arranque de FIRtro:

    su -l firtro -c "/home/firtro/bin/initfirtro.py all" 
    exit 0 

Nota: `exit 0` debe ser la última línea de `rc.local`.

Si el archivo no existía y lo acabamos de crear, deberemos asegurarnos que tiene permisos de ejecución:

    chmod +x /etc/rc.local
    ls -l /etc/rc.local
    -rwxr-xr-x 1 root root 306 jul 19  2016 /etc/rc.local

Nota: es necesario revisar la policy para realtime del comando `su`, editar `/etc/pam.d/su` y añadir (o descomentar) esta linea:

    session       required   pam_limits.so

Esto fuerza a aplicar los permisos realtime aunque no haya sesión iniciada.

### Pasos adicionales para Systemd

Si nuestro sistema es Debian con Systemd es posible que debamos activar la compatibilidad con /etc/rc.local.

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

Y activamos el servivio en Systemd usando el comando `sudo systemctl enable rc-local`

[En esta web se detallan los pasos a seguir](https://www.linuxbabe.com/linux-server/how-to-enable-etcrc-local-with-systemd)

## Opción: servicio de sistema (demonio)

En la **[wiki](https://github.com/AudioHumLab/FIRtro/wiki/850-firtro-como-daemon-del-sistema--(init.d))** se proporciona un anexo con el contenido del archivo `/etc/init.d/firtro`

Lo editamos y lo hacemos ejecutable: 

    sudo chmod 755 /etc/init.d/firtro 

Ahora lo podemos probar:

    sudo service firtro start 

Una vez comprobado que funciona, lo añadimos al boot: 

    sudo update-rc.d firtro defaults 


# Configuración en una máquina  con escritorio

Para autoarrancar FIRtro al inicio de la sesión de escritorio, consultar la documentación del gestor de escritorio de la máquina.

Por ejemplo para sistemas basados en Gnome se puede usar el cuadro de diálogo `gnome-session-properties` incluyendo una entrada llamada “FIRtro” que ejecute el comando `/home/firtro/bin/initfirtro.py all`.

Para (re)arrancar FIRtro manualmente desde una sesión de terminal usar el comando `initfirtro.py all`. NOTA: previamente habremos añadido el path de ejecutables de FIRtro en nuestro `.bashrc` , como se indica al inicio de esta guía.