Ver también [la página sobre el consumo de CPU de Brutefir](https://github.com/AudioHumLab/FIRtro/wiki/910-Brutefir-consumo-de-CPU).

## Algunas pruebas de versiones de Brutefir.

### 2016-12-27

Hasta la fecha se estaba usando Brutefir **1.0l**, compilado de las fuentes.

Al actualizar el SO, se ha instalado la del repositorio, que es la version **1.0m**. Se pueden tener ambas versiones simultaneamente (la compilada y la del repositorio, cada una en su directorio).

Bien, se encuentra que la version **1.0l** consume un 36% de CPU mientras que la **1.0m**, un **62%** !! Entonces, se decide compilar la **1.0m** para comparar resultados, y se encuentra disponible una versión nueva, la **1.0o**, de noviembre de este año. Se compila, y se observa que el consumo es sobre el 40%. Bien, algo más pero no es el desfase del ejecutable **1.0m** del repositorio.

No se sabe a que se debe, si es un bug de la **1.0m**, o bien de como esta compilada en el repositorio Debian, pero hay que tenerlo en cuenta sobre todo en maquinas poco potentes: para salir de dudas se ha **compilado** la **1.0m** y el consumo es como el resto, sobre el 40%.

Todas las pruebas se han realizado sobre una misma configuración de 3 vias + drc, muy exigente con filtros de 32K en 64 particiones de 512 bytes al objeto de llegar al límite del menor delay I/O posible.


    BruteFIR v1.0o                                                    August 9, 2016
         * Applied some minor fixes reported by Debian package maintainer.
    
    BruteFIR v1.0n                                                    August 9, 2016
         * Minor code cleanups, no functional change.
         * Don't set the executable flag of bfio and bflogic modules (security).
    
    BruteFIR v1.0m                                                 November 27, 2013
         * Fixed SSE2 bug introduced in 1.0l.
         * Added safety_limit feature to protect speakers.
         * Fixed a rare race condition on multi-core.
         * More sample format fixing, removed S16_4*, changed S24_4* to
           represent low bits in sample, so it matches ALSA formats. If
           you used S24_4LE in earlier versions you should now use S32_LE.
    
    BruteFIR v1.0l                                                   October 6, 2013
         * Made the code compile well on x86-64.
         * Replaced legacy assembler code with new SSE/SSE2 C code,
           3DNow support dropped.
         * Fixed filter indexing bug in the 'cffa' CLI command.
         * S24_LE now maps to Alsa SND_PCM_FORMAT_S24_3LE and S24_4LE to
           SND_PCM_FORMAT_S24_LE (same for BE of course). Also added possibility
           to use Alsa syntax "S24_3LE" in config file (means same as the old
           "S24_LE").
         * Refreshed JACK I/O module to make up to date with current API
           versions.


## Compilar Brutefir

#### Instalar las herramientas necesarias (siendo root)

    $ sudo apt-get install build-essential flex libasound2-dev libjack-jackd2-dev libfftw3-dev

Nota: Si usásemos jackd1 (version 0.xxx.xxx) habría que averigüar la libjack adecuada

#### Crear un directorio de compilación, por ejemplo

    $ mkdir ~/tmp
    $ cd tmp

#### Bajar el archivo del código de la versión vigente de Brutefir:

El enlace está en: http://www.ludd.luth.se/~torger/brutefir.html#download

Para ver el nombre del archivo a descargar:

    $ curl -s  http://www.ludd.luth.se/~torger/brutefir.html | grep "tar.gz"
    You are free to <a href="files/brutefir-1.0m.tar.gz">download version

Entonces lo descargaremos así:

    $ wget http://www.ludd.luth.se/~torger/files/brutefir-1.0o.tar.gz
    $ tar xvzf brutefir-1.0o.tar.gz

#### Compilar:

    $ cd brutefir-1.0o
    $ make

Esto tarda un poco ...

#### Instalar en el sistema (siendo root)

    $ sudo make install

El resultado será:

    install -d /usr/local/bin /usr/local/lib/brutefir
    install brutefir /usr/local/bin
    install cli.bflogic eq.bflogic file.bfio alsa.bfio oss.bfio jack.bfio /usr/local/lib/brutefir
    
#### Finalmente podemos borrar el código fuente Brutefir descargado

    $ cd ~
    $ rm -r tmp/brutefir*

#### Para usar la nueva versión

ajustaremos en `audio/config`

    brutefir_path: /usr/local/bin/brutefir
