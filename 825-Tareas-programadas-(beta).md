# Anexo. Tareas Programadas

Las tareas programadas en Linux se basan en el demonio **`cron`**. El usuario puede gestionar tareas con el comando **`crontab`** (ver la `man crontab` para más información).

## Tareas programadas en `custom/userconfig.ini`

La sección `[tasks]` del archivo `custom/userconfig.ini` es de ayuda para definir tareas programadas. Ejemplo:

    [tasks]
    #   HH:MM  DoWeek   DoMonth   Month    COMMAND (if more than one please use a script)
    1 = 07:30  1-5      *         *        /home/firtro/bin_custom/alarmclock.sh
    2 = 08:30  1-5      *         *        /home/firtro/bin_custom/alarmclock_off.sh
    3 = 03:00  1        *         *        /home/firtro/bin_custom/otracosa.sh

El script **`firtroTasks.py`** permite volcar a `crontab` las tareas definidas en dicha sección.

Nota: "DoWeek" = day of week, "DoMonth" = day of month. Estos campos y "Month" pueden contener rangos: 1-5 equivale a del 1 al 5. También valores separados por comas: 1,15 indica el 1 y el 15. Ver la sintaxis en `man crontab`.

## Tarea de despertador: `alarmclock.py`

El script **`alarmclock.py`** permite gestionar fácilmente las alarmas de despertador para distintos días de la semana. Ejecutar `alarmclock.py --help` para ver su uso:

    alarmclock.py --help

    Use:
        alarmclock.py                  Print cron jobs for firtro
        alarmclock.py HH:MM [DoW]      Add an alarm clock on
        alarmclock.py HH:MM [DoW] off  Add an alarm clock off
        alarmclock.py -clear           Clear any 'alarmclock' entry job 
        alarmclock.py -edit            Edit userconfig.ini file 
        alarmclock.py --help           This help

La secuencia de órdenes a ejecutar cuando se cumpla el horario de la alarma de despertador estará definida en el script de usuario `custom/alarmclock.sh`. Por ejemplo encencer los amplificadores y reproducir música:

    #!/bin/bash
    # script used in firtro's crontab
    /home/firtro/bin_custom/reles.py 2 on
    /home/firtro/bin/control level -24
    mpc clear; mpc load despertador_playlist; mpc random on; mpc play

La secuencia de órdenes a ejecutar cuando se cumpla el horario de apagado de la alarma de despertador, estará definida en el script de usuario `custom/alarmclock_off.sh`. Por ejemplo apagar los amplificadores y la música.