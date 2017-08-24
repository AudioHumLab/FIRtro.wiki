# Introducción al troubleshooting

(i) Se recomienda trabajar con varios terminales haciendo varias conexiones ssh desde un PC de trabajo, o con varios terminales abiertos en el escritorio del FIRtro si lo tuviera. Otra opción (menos cómoda) es usar las facilidades de múltiples consolas locales de Linux (Alt+F1, Alt+F2, etc).

# Carga de la CPU, de la memoria, y supervisión de procesos

Con la utilidad `htop` de Linux podemos ver todos los procesos, seleccionar los de un usuario, filtrar algún proceso en el que queramos fijarnos especialmente, etc. La tecla de función [F1] nos ayuda a usar la herramienta.

El comando `free -h` de Linux nos informa del consumo de memoria RAM y del uso del swap en disco.

El comando `rti` de Brutefir también nos informará de la carga de su procesado. Se ha preparado un script bash (`~/bin/rti`) directamente ejecutalble desde un terminal.

# Swap de memoria en disco

Brutefir recomienda desactivar el uso de swap. La instalación de FIRtro para Linux Debian lo deja desactivado.

https://www.ludd.ltu.se/~torger/brutefir.html#config_1

> If there is any sound card used for input or output (or any other sample-clock dependent device), BruteFIR will automatically set its delay-sensitive processes to realtime priority, thus you will typically need to run the program as root. To maintain realtime performance, it is important that there is no memory belonging to the program in the swapfile, thus all memory must be locked to RAM. This is done if lock_memory is set to true. Note that the memory is never locked when realtime priority is not set (that is when there are only files used for input and output). Warning: there seems to be a bug in the Linux kernel which makes the shared memory to be locked one time for each process, meaning that when lock_memory is set to true, BruteFIR will seem to consume a lot more memory than it should. Also, it makes of course no sense to lock memory if your system does not have a swap activated. Due to this issue, the best thing to do is to have a system with no swap and avoid locking the memory.

El usuario avanzado por ejemplo de una máquina rápida con Desktop podrá evaluar si quiere activar la memoria “swap” de su sistema. 
# Algunos errores conocidos:
## Al inicio aparece:
    Audio device got stuck!
    Audio device got stuck!
    Audio device got stuck!
Solución:  `killall -KILL mplayer`
