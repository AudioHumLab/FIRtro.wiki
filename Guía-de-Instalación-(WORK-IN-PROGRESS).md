# 1 S.O. Linux
Se recomienda la distro estable de Debian, u otra derivada de esta. Para una Raspberry Pi usaremos Raspbian.
FIRtro es un sistema en principio “black box”, una caja dedicada al filtrado de altavoces y servidor de música controlable por la LAN del usuario..
FIRtro no requiere escritorio X windows (servidor gráfico), pero si se desea tenerlo incluso una RPI moderna lo soporta sin penalizar el consumo de recursos.
En todo caso es posible dejar una máquina “headless” (sin escritorio gráfico) y usar algunas aplicaciones gráficas, como por ejemplo qjackctl y python-matplotlib sin necesidad de equipar la máquina FIRtro con un servidor gráfico de escritorio (GDM en la jerga). En este caso las aplicaciones gráficas podrán “proyectarse” en una máquina remota que se conecte a FIRtro, ver OpenSSH más abajo.
## 1.1 Instalación nueva
Se recomienda instalar el S.O. con un usuario personal. Por ejemplo Raspbian de Raspberry Pi se entrega con el usuario pi.
Una vez instalado el S.O., añadiremos un usuario llamado “firtro”, integrado en los grupos adecuados del S.O.:
sudo adduser firtro
sudo usermod -a -G cdrom,audio,video,plugdev firtro
sudo visudo
	firtro ALL=(ALL) ALL		-> Pide password
	firtro ALL=(ALL) NOPASSWD:ALL	-> No pide password
sudo nano /etc/hosts
        127.0.0.1	firtro
sudo nano /etc/hostname
        firtro

Añadimos el directorio de scripts de FIRtro al PATH del usuario firtro:
echo export "PATH=$HOME/bin_custom:$HOME/bin:$PATH" >> /home/firtro/.bashrc

Otras variables de entorno:
echo "# resaltado en color de codigo fuente con less" >> .bashrc
echo "# less source highlighting" >> .bashrc
echo "export LESSOPEN='| /usr/share/source-highlight/src-hilite-lesspipe.sh %s'" >> .bashrc
echo "export LESS=' -R '" >> .bashrc

echo "# esto evita la aparicion de archivos .pyc .pyo" >> .bashrc
echo "export PYTHONDONTWRITEBYTECODE=1" >> .bashrc

Ajuste para que el editor nano use 4 espacios al tabular (standard de Python):
echo "set tabsize 4"    >> .nanorc
echo "set tabstospaces" >> .nanorc

## 1.2 Usuarios Linux
Podemos considerar instalar FIRtro en una máquina Linux ya existente. En el apartado instalación del software de FIRtro se indica cómo.
Añadimos el directorio de scripts de FIRtro al PATH del usuario existente:
echo "export PATH=$PATH:/home/firtro/bin" >> /home/miusurioexistente/.bashrc

# 2 Actualizar el sistema de paquetes
Antes de empezar a instalar software, incluso en una instalación reciente del S.O., deberemos poner al día la base de datos de paquetes software:
sudo apt-get update
# 3 Paquetes de software de utilidad general
* Un monitor del sistema:  htop
* Un gestor de archivos: mc 
* La utilidad de descompresión unzip.
* El gestor de copias de seguridad  rsync 
* El entorno interactivo Python  ipython 
* La utilidad de automontaje de unidades USB  usbmount 
* sudo apt-get install htop mc unzip rsync ipython usbmount

