# Anexo. Reproducir CD Audio

La reproducción de CDs puede realizarse con el servidor de música MPD.

Por ejemplo podemos ejecutar la siguiente secuencia de comandos para reproducir la segunda pista de un CD insertado en la unidad óptica de la máquina FIRtro:

    mpc add cdda:///2
    mpc play

El script **`mcd.py`** proporciona facilidades como la búsqueda automática de los nombres de las pistas en freecddb.

Si el CD está en la base de datos CDDB se genera una playlist con los nombres de las pistas y las duraciones, y se carga la playlist. De este modo se puede tocar el CD con MPD como cualquier otra playlist, con buena información en el cliente.

Se utiliza el archivo de base de datos local, si lo hay. Lo hay si se han usado programas de ripeo o players que escriben una cache local, normalmente en ~\.cddb.

Si uno ha corregido o completado pistas, de cara a mejorar las tags, o para mandar un archivo a freecddb, usará las del archivo local.

Al principio del script se deben configurar las rutas de las playlist y la cddb local, y algún detalle más. P.ej., "default_track_name" será el nombre de pista que se pondrá si no encuentra los nombres reales en ningún sitio.

Dependencias: Se añade dependencia a "configobj", para leer los archivos locales. Y depende por tanto de:
python-mpd, cddb-py y configobj

En Debian: `apt-get install python-mpd python-cddb  python-configobj` 


En .mpdconf hay que configurar:

    input {
            plugin "cdio_paranoia"
    }

Para configurar la velocidad de lectura del CD y hacerlo más silencioso, se puede usar la orden:

    eject -x N /dev/cdrom
    
    one can set the drive's speed to N (N should be a number which represents a speed setting supported by the drive, e.g. 4, 8, 32, 48 etc.).
    Using N equal to 0 resets the speed to maximum value supported by the drive.
    Ejecting the disk also has the effect of resetting drive speed to the default value.
