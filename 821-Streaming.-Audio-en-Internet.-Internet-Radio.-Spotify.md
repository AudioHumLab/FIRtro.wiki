# Streaming. Audio en Internet. Internet Radio. Spotify

## MPD

MPD puede reproducir audio de internet, por ejemplo el siguiente podcast de Radio 3 (de Radio a la Carta):

    mpc add http://mvod.lvlt.rtve.es/resources/TE_SSIGLO/mp3/1/9/1503400911391.mp3

También puede reproducir una Radio de Internet, en vivo, por ejemplo Radio Clásica:

    mpc add http://radioclasica.rtveradio.cires21.com/radioclasica/mp3/icecast.audio

Podremos confeccionar una _**playlist**_ con las urls de nuestras emisoras de radio favoritas.


## Mopidy

Mopidy es un servidor basado en MPD que tiene, entre otros, un plugin de conexión a Spotify Premium. Mopidy funciona por tanto en una máquina de audio Linux "black box" sin escritorio. Mopidy es manejable con cualquier cliente compatible con MPD, en local o en remoto.

## Otros reproductores

Si tenemos FIRtro en un sistema con escritorio y usamos el navegador para ver videos de Youtube, o algún programa de Radio por Internet o el cliente gráfico de Spotify, podremos usar la entrada pulseaudio de FIRtro para poder escuchar cualquiera de ellos.

### Spotify connect

Los recientes clientes de Spotify, disponen de un mecanismo de interacción entre si, entre clientes conectados a la misma cuenta. Esta prestación es de especial interés, ya que permite gobernar un reproductor de Spotify desde cualquier otro.

Por ejemplo, podemos tener un reproductor de Spotify "oculto" embebido en una máquina de audio con altavoces(*), y manejarlo con la App Spotify de nuestro smartphone o tablet. Este es el mecanismo que ofrecen en la actualidad muchos equipos de música modernos "Spotify ready".

(*) La referida máquina de audio con altavoces puede ser nuestro FIRtro si dispone de escritorio y tiene la aplicación Spotify para Linux funcionando.

La ventaja de este mecanismo es que el flujo de audio no pasa por la máquina que controla la reproducción, es decir no pasa por el smartphone o tablet. Es la máquina que tiene los altavoces la que recibe directamente el streaming de audio de Spotify desde internet. 

Además, la aplicación de control (la que no suena) puede apagarse y la reproducción continuará en los altavoces. O bien, una aplicación de control Spotify puede 'tomar el mando' para seguir sonando en sus propios altavoces.





