# Copia de seguridad de FIRtro

El script `backupfirtro.py` permite hacer una réplica (opción `-mirror`) de los archivos del sistema FIRtro en un soporte definido por el usuario, normalmente un medio externo USB. También permite generar una copia que contendrá la configuración actual fechada, para poder recuperarla en un futuro (opción `-dated`)

Debemos definir los directorios de destino en el archivo `custom/userconfig.ini`. También podemos definir patrones que servirán para excluir arhivos o directorios a la hora de hacer la copia.

La manera más sencilla de conseguir un medio externo es “pinchar” un pendrive USB en la máquina FIRtro, que normalmente será automontado en `/media/sda1`.