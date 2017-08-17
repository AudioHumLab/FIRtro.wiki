El sistema FIRtro debe autoarrancar al encendido de la máquina.

# Máquina dedicada sin escritorio (black box)

## Opción: rc.local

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

## Opción: init.d como servicio de sistema (demonio)

En la **[wiki](https://github.com/AudioHumLab/FIRtro/wiki/850-firtro-como-daemon-del-sistema--(init.d))** se proporciona un anexo con el contenido del archivo `/etc/init.d/firtro`

Lo editamos y lo hacemos ejecutable: 

    sudo chmod 755 /etc/init.d/firtro 

Ahora lo podemos probar:

    sudo service firtro start 

Una vez comprobado que funciona, lo añadimos al boot: 

    sudo update-rc.d firtro defaults 

# Máquina  con escritorio

Para autoarrancar FIRtro al inicio de la sesión de escritorio, consultar la documentación del gestor de escritorio de la máquina.

Por ejemplo para sistemas basados en Gnome se puede usar el cuadro de diálogo `gnome-session-properties` incluyendo una entrada llamada “FIRtro” que ejecute el comando `/home/firtro/bin/initfirtro.py all`.

Para (re)arrancar FIRtro manualmente desde una sesión de terminal usar el comando `initfirtro.py all`. NOTA: previamente habremos añadido el path de ejecutables de FIRtro en nuestro `.bashrc` , como se indica al inicio de esta guía.
