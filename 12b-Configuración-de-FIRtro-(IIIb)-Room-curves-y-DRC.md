# Ecualización del sistema (system eq)

Podemos  aplicar curvas psicoacústicas, i.e. "room target curves", que son aconsejables para la respuesta "in room".

Estas curvas target consisten en una ganacia en graves (room gain), y un tramo de caida en agudos (house curve), como los target considerados en programas de EQ de sala como REW Room Eq Wizard.

En FIRtro, consideramos que estos ajustes forman parte del diseño integral de la caja dentro de la sala para la que se ha concebido, por tanto estos ajustes se pueden definir en el archivo:

    lspk/mialtavoz/speaker

        [equalization]
        system_eq = True
        room_gain = 6
        house_corner = 500
        house_atten = 3


Se entiende entonces que estas "room target curves" no han sido aplicadas a la hora de confeccionar los filtros para DRC.

Es posible controlar su activación con el botón [SysEQ] o con el comando equivalente 'syseq', lo que permite una flexibilidad extra en la fases de evaluación del impacto psicoacústico de estas curvas en la sala.

# DRC (Digital Room Correction)

En FIRtro podemos aplicar DRC con dos recursos alternativos filtros FIR o filtros IIR.

La elección de uno y otro queda a criterio del usuario.

Los filtros IIR consumen mucha menos CPU entonces son interesantes si la potencia disponible de CPU es limitada.

## DRC basado en FIR

FIRtro gestiona una etapa de convolución de Brutefir que carga FIRs para DRC, alternando entre distintos juegos de filtros `.pcm` (coeff)

## DRC basado en IIR (eq paramétrico 'peq')

Alternativamente se puede dejar desactivada la etapa de DRC FIR de Brutefir

    filter "f_drc_L" {
    ...
    coeff: -1;
    };

O incluso desdefinida, para entonces usar filtros IIR.

Se trata de la funcionalidad ['peq'](https://github.com/AudioHumLab/FIRtro/wiki/805-el-PEQ-ecualizador-param%C3%A9trico)

