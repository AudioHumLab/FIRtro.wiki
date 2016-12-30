Ver también [la página relativa a las versiones de Brutefir](https://github.com/AudioHumLab/FIRtro/wiki/911-Brutefir---versiones).

Algunos escenarios de ejemplo:

## Ejemplo 1:
* Plataforma: PC miniITX
* CPU: Intel(R) Atom(TM) CPU D525   @ 1.80GHz
* Arquitectura Linux: x86
* Brutefir: float 32 bits, 44100 Hz, 3 vías + DRC: total 8 convoluciones con filtros de 32K taps en 64 particiones de 512B.
* Consumo de CPU aprox 40%
* Comentarios: el particionado de esta configuración es extremo muy exigente.

## Ejemplo 2:
* Plataforma: PC miniITX
* CPU: Intel(R) Core(TM) i3-3220 CPU @ 3.30GHz
* Arquitectura Linux: x86_64 bits
* Brutefir: float 32 bits, 44100 Hz, 1via + 2 vías + subwoofer + DRC: total 7 convoluciones con filtros de 32K taps en 16 particiones de 2K.
* Consumo de CPU aprox < 5%
* Comentarios: configuración experimental con 2 juegos de altavoces (unos full range y otros 2 vías activos con subwoofer). Ubuntu Desktop 16.04 con funciones de HTPC y cliente Spotify de escritorio.

## Ejemplo 3:
* Plataforma: Raspberry Pi 2, no overclock
* CPU: ARMv7
* Arquitectura Linux: armv7l
* Brutefir: float 32 bits, 44100 Hz, 2 vías: total 4 convoluciones con filtros de 32K taps en 2 particiones de 16K.
* Consumo de CPU aprox 30%, incluyendo mplayer con resampling 48k -> 44.1K
* Comentarios: servidor de audio black box con mpd, mplayer (dvb-t) y shairplay.


