# Conexión SSH
En OSX o Linux ya viene integrado, simplemente abrir un terminal y conectarse mediante el comando:

	ssh ip_firtro

o bien

	ssh usuario@ip_firtro

En windows se puede usar la utilidad [Putty](http://www.putty.org/).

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

A continuacion teclear en un terminal o bien hacer un script:

	xhost +127.0.0.1; ssh usuario@ip_firtro -R 6000/127.0.0.1/6000

xhost -> Autoriza la maquina a usar X11

ssh -> Abre una conexion SSH. Se redirecciona el trafico del puerto 6000 del firtro en la IP local (que es el que se usa para enlazar con el servidor X) al PC de control por el tunel SSH, tenga la IP que tenga el PC de control

Notas:

Para conexiones lentas, por ejemplo si se accede desde fuera de LAN, se puede habilitar compresion en la conexión SSH con el parámetro (-C):

	ssh -C usuario@ip_firtro