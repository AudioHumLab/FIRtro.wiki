# Reproducción de CD Audio

Ajustar un perfil en el archivo de configuración de mplayer `~/.mplayer/config`:

    # Profile para el lector de CDs: 
    [cdda]
    ao=jack:name=mplayer_cdda:noconnect
    # nota: mplayer automáticamente resamplea si es necesario
    #af=lavcresample=44100:16:1:11 
    #af=resample=44100:0:2 
    # Dispositivo CD-ROM:
    cdrom-device=/dev/sr0 
    # PROBAR VALORES:
    cdda=speed=2
    cdda=paranoia=0 
    cache=4000
    cache-min=30
    # nota: cache-min indica percentage

Para reproducir un disco CD:

    mplayer cdda:// -profile cdda 
