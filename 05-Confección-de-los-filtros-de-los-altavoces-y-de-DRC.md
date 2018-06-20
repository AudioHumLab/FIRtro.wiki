FIRtro se basa en filtros FIR. Para su confección disponemos de la herramienta DSD (c) Roberto Ripio **(https://github.com/rripio/DSD)**. DSD necesita un entorno Octave operativo, fácilmente disponible en Linux y en otros SOs.

DSD proporciona filtros de cualquier longitud según la resolución en graves que se quiera conseguir, por ejemplo para reducir el retardo de grupo GD en graves se necesitan FIR largos 32K o más.

DSD proporciona a FIRtro juegos de filtros lp y mp equivalentes en su respuesta en frecuencia, al objeto de poder usar la versión mp (sin el delay intrínseco de lp) cuando queremos reproducir un programa audiovisual, por ejemplo una película. Basta pulsar un botón en el control de FIRtro.

DSD también proporciona versiones a distintas Fs si queremos disponer de un FIRtro con la posibilidad de trabajar a distintas “sample rate”.

También podemos considerar algunas herramientas para confección de filtros:

| Filtering Software | Drivers: Xover / EQ | DRC | FIR | IIR |
|:------------------:|:-------------------:|:---:|:---:|:---:|
| DSD | yes / yes auto | yes | yes | no |
| rePhase | yes / yes man | yes | yes | no |
| Acourate | yes / yes | yes | yes | no |
| Room EQ Wizard | no / no | yes | yes | yes |
| DRC-fir de Denis Sbraigon | no / no | yes | yes | no |

## DSD 

DSD proporciona FIRs en formato .pcm (raw pcm) utilizable por Brutefir. **DSD ecualiza la respuesta del altavoz de forma automática a partir de una medida cuasi anecoica**.

Para el uso de DSD consultar la documentación del paquete en su sitio web https://github.com/rripio/DSD

Ayudas en esat Wiki:

Instalación de DSD: https://github.com/AudioHumLab/FIRtro/wiki/915-instalar-DSD

Uso del DSD para confeccionar filtros de xover y eq del altavoz: TO DO

Uso del DSD para confeccionar filtros DRC: https://github.com/AudioHumLab/FIRtro/wiki/810-DSD-para-DRC-digital-room-correction

## Room EQ Wizard

REW proporciona un archivo de filtros paramétricos de corrección de sala en formato .txt. 

FIRtro ofrece una utilidad para importar dicho .txt de paramétricos, que será traducido a un archivo de texto `xxxx.peq` de tipo “ini” utilizable por el módulo PEQ de FIRtro.

Si se desea, REW también proporciona la IR (impulse response) equivalente a dichos paramétricos de corrección de sala, en formato (.wav). 

Esta última IR es en definitiva un FIR que puede ser usado en FIRtro como filtro de DRC. Previamente hay que adaptar la longitud del impulso del wav de REW que es de 128K taps a una longitud empleada en Brutefir, típicamente 32K taps. DSD proporciona un script Octave `trimwav2pcm.m` para ello. 
## Traslado de los filtros confeccionados a la máquina FIRtro.

Es habitual que el PC de trabajo para confeccionar filtros FIR o cualquier programa como Room EQ Wizard sea externo al FIRtro. Para volcar los filtros elaborados, podemos usar un pendrive. Otra opción es subir los filtros a la máquina FIRtro estableciendo una sesión sftp desde la máquina de trabajo, bien desde línea de comandos o bien con la ayuda de un cliente gráfico como Filezilla o WinSCP.