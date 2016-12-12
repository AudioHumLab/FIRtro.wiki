# Anexo. Tareas Programadas

Las tareas programadas en Linux se basan en el demonio **`cron`**. El usuario puede gestionar tareas con el comando **`crontab`** (ver la `man crontab` para más información).

## Tareas programadas en `custom/firtro.ini`

La sección `[tasks]` del archivo `custom/firtro.ini` es de ayuda para definir tareas programadas. Ejemplo:

    [tasks]
    #   HH:MM  DoWeek   DoMonth   Month    COMMAND (if more than one please use a script)
    1 = 03:00  1        *         *        /home/firtro/bin_custom/otracosa.sh
    2 = 07:30  1-5      *         *        /home/firtro/bin_custom/alarmclock.sh

El script `firtroTasks.py` permite volcar a `crontab` las tareas definidas en dicha sección.

## Tarea de despertador: `alarmclock.py`

El script `alarmclock.py` permite gestionar fácilmente las alarmas de despertador. Ejecutar `alarmclock.py --help` para ver su uso.

El script de usuario `custom/alarmclock.sh` contendrá la secuencia de órdenes a ejecutar cuando se cumpla el horario de la alarma de despertador. Por ejemplo encencer los amplificadores y reproducir música:

    #!/bin/bash
    # script used in firtro's crontab
    /home/firtro/bin_custom/reles.py 2 on
    /home/firtro/bin/control level -24
    mpc clear; mpc load despertador; mpc random on; mpc play
