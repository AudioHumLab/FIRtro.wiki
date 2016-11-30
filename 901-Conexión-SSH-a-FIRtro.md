# Conexión SSH
ToDo

# ﻿Conexión SSH con soporte X
Con esta opción podremos ejecutar aplicaciones gráficas sin tener las X instaladas en el FIRtro

## Revisar SSH en la máquina FIRtro

1- Revisar la configuración SSH

	nano /etc/ssh/sshd_config
	X11Forwarding yes
	X11DisplayOffset 10

2- Verificar la variable DISPLAY
	echo $DISPLAY

Esta variable debe estar configurada como localhost. De no estarlo podemos cambiarlo con:

	export DISPLAY=127.0.0.1:0.0 (o localhost)

Para no tener que poner el export DISPLAY=... cada vez que se inicia sesión, se puede automatizar:

	editar el fichero '.bashrc'
	añadir la linea 'export DISPLAY=127.0.0.1:0.0'


## Configurar las X en la máquina cliente:

Básicamente debemos disponer de un servidor gráfico Xming en Windows o Xquartz en OSX.

### 2.1- Windows

http://blog.markusbordihn.de/2009/04/ssh-forwarding-with-putty-and-xming.html

### 2.2- Mac

Para versiones de OSX<10.8 (Mountain Lion) podemos usar el servidor X que trae integrado. Para 10.8 debemos instalarlo, ya que no viene incluido:

http://xquartz.macosforge.org/

Independientemente del que se use, hay que hacer un par de ajustes previos de seguridad:

    X11->Preferencias->Seguridad: Marcar autenticar conexiones y Permitir conexiones de clientes en red

A continuacion teclear en un terminal o bien hacer un script: xhost +127.0.0.1; ssh root@ip_firtro -R 6000/127.0.0.1/6000

Un poco de historia:

	1- Abrir un terminal o xterm
	2- xhost +ip_firtro (autoriza la maquina a usar X11)
	3- ssh  usuario@[IP_FIRtro]
	4- export DISPLAY=[IP_PC]:0.0

En teoría se podría hacer directamente:

	1- Abrir un terminal o xterm
	2- ssh -YC usuario@[IP_FIRtro] (ojo, según versión de SSH puede ser con -X.)
	3- export DISPLAY=[IP_PC]:0.0

Pero a mi sin el xhost no funciona, supongo que será por la configuración de seguridad.

Como hacer para que me pueda conectar desde un PC que tenga IP dinámica. Hay que hacer un tunel sobre el SSH. Suponiendo la IP del FIRtro 192.168.1.160:

	1- En el PC desde el que me voy a conectar hago un script que lance:
	1.1- xhost +127.0.0.1
	1.2- ssh root@192.168.1.160 -R 6000/127.0.0.1/6000

O todo en una orden, que es lo que uso:

	xhost +127.0.0.1; ssh root@192.168.1.160 -R 6000/127.0.0.1/6000

De esta manera redirecciono el trafico del puerto 6000 del firtro en la IP local (que es el que se usa para enlazar con el servidor X) al PC de control por el tunel SSH, tenga la IP que tenga el PC de control


Notas:

Para conexiones lentas, por ejemplo si se accede desde fuera de LAN, se puede habilitar compresion en la conexión SSH con el parámetro (-C):

	ssh -C usuario@ip