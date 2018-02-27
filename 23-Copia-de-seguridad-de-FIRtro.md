# Copia de seguridad de FIRtro

## backupfirtro.py

El script `backupfirtro.py` permite hacer una réplica (opción `-mirror`) de los archivos del sistema FIRtro en un soporte definido por el usuario, normalmente un medio externo USB. También permite generar una copia que contendrá la configuración actual fechada, para poder recuperarla en un futuro (opción `-dated`)

Debemos definir los directorios de destino en el archivo `custom/userconfig.ini`. También podemos definir patrones que servirán para excluir arhivos o directorios a la hora de hacer la copia.

La manera más sencilla de conseguir un medio externo es “pinchar” un pendrive USB en la máquina FIRtro, que normalmente será automontado en `/media/sda1`.

## saveFIRtro.sh

Script para guardar los archivos importantes de FIRtro. Los archivos y directorios a guardar deben estar definidos en `saveFIRtro.cfg`, por ejemplo:

    /etc/rc.local
    /etc/fstab
    /lib/firmware/dvb_nova_12mhz_b0.inp
    /home/firtro/.bashrc
    /home/firtro/.profile
    /home/firtro/.nanorc
    /home/firtro/.asoundrc
    /home/firtro/.mpdconf
    /home/firtro/.mplayer/
    /home/firtro/www/config/config.ini
    /home/firtro/bin_custom/
    /home/firtro/custom/
    /home/firtro/lspk
    /home/firtro/bin/webcustombutton_*.sh


