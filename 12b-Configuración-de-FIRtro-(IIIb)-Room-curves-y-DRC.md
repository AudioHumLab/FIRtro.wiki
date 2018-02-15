# Ecualización del sistema (system eq)

## La estrategia de ecualización en FIRtro

FIRtro propone un modelo de filtrado que ecualiza a plano y luego permite aplicar curvas target generales a posteriori, denominadas **SysEQ**.

Ello permite separar las diferentes fases: por un lado las irregularidades de la respuesta in room y por otro lado modelar un target psicoacústico general.

Las curvas psicoacústicas se modelan separadas en dos tramos con parámetros ajustables: 

* **House Curve**: caída de la respuesta hacia los agudos
* **Room gain**: expectativa psicoacústica de que los graves van a sonar algo más llenos dentro de una habitación.

En FIRtro, consideramos que estos ajustes forman parte del diseño integral de la caja dentro de la sala para la que se ha concebido, por tanto estos ajustes se pueden definir en el archivo:

    lspk/mialtavoz/speaker

        [equalization]
        system_eq = True
        room_gain = 3
        house_corner = 500
        house_atten = 2


Se entiende entonces que estas "room target curves" no han sido aplicadas a la hora de confeccionar los filtros para DRC.

Se consideran estandar valores de room gain +6 dB y house att -3 dB, según el estudio de Brüel&Kjaer de los años 70.

Pero la curva idónea depende finalmente del tipo de altavoz y de la posición de escucha. En general, a menos importancia del campo semidifuso, menos caída en la "house curve": altavoces muy direccionales, habitación muy absorbente, escucha muy cercana... Y en general, a habitación más grande, menos ganancia en "room gain". 

Es posible controlar su activación con el botón **[SysEQ]** o con el comando equivalente **`syseq`**, lo que permite una flexibilidad extra en la fases de evaluación del impacto psicoacústico de estas curvas en la sala.

![SysEQ](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/SysEQ_small.png)

# DRC (Digital Room Correction)

En FIRtro podemos aplicar DRC con dos recursos alternativos filtros FIR o filtros IIR.

La elección de uno y otro queda a criterio del usuario.

Los filtros IIR consumen mucha menos CPU entonces son interesantes si la potencia disponible de CPU es limitada.

### Cambios al vuelo:

Hay dos caminos para cambiar los filtros DRC al vuelo:

* Comandos o botones de la web: Los FIR se pueden cambiar mediante comandos por ejemplo "control drc 1" o mediante los botones equivalentes de la web de control. Los IIR se pueden cambiar por comandos.

* Funcionalidad [Presets](https://github.com/AudioHumLab/FIRtro/wiki/08-Presets-de-usuario): Los presets permiten definir si se usarán las etapas **`drc`** (FIR) o/y **`peq`** (IIR)

## DRC basado en FIR

FIRtro gestiona una etapa de convolución en Brutefir que carga FIRs para DRC, pudiendo alternar entre distintos juegos de filtros `.pcm` (coeff)

## DRC basado en IIR (eq paramétrico 'peq')

Alternativamente se puede dejar sin efecto la etapa de DRC FIR de Brutefir

    filter "f_drc_L" {
    ...
    coeff: -1;
    };

O incluso desdefinida, para entonces usar filtros IIR.

Se trata de la funcionalidad ['peq'](https://github.com/AudioHumLab/FIRtro/wiki/805-el-PEQ-ecualizador-param%C3%A9trico)

