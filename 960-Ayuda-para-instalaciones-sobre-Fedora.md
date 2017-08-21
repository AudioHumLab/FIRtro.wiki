# Ayuda para instalaciones sobre Fedora (borrador)

Ayuda para poder seguir la [guía de instalación](https://github.com/AudioHumLab/FIRtro/wiki/04-Instalaci%C3%B3n-del-sistema-FIRtro) (Debian) en una máquina basada en la distro Fedora, derivada de Red Hat y por tanto basada en paquetes .rpm, es decir que no podemos usar la orden `apt-get install ...` propia de Debian/Ubuntu/etc...

**¡¡¡ IMPORTANTE !!!** work in progress, es posible que algo no esté anotado aquí, o el orden no sea correcto :-/

## Repositorios adicionales:

https://fedoraproject.org/wiki/Third_party_repositories

https://rpmfusion.org/FedoraThirdPartyRepos

[Gestion de repositorios](https://docs.fedoraproject.org/en-US/Fedora/23/html/System_Administrators_Guide/sec-Managing_DNF_Repositories.html)

Añadir repositorios adicionales a los básicos de Fedora:

### RPMFusion
https://rpmfusion.org

### CCRMA
https://fedora.pkgs.org/25/planet-ccrma-x86_64/

    sudo rpm -Uvh http://ccrma.stanford.edu/planetccrma/mirror/fedora/linux/planetccrma/25/x86_64/planetccrma-repo-1.1-3.fc25.ccrma.noarch.rpm

### Spotify

Negativo17 es un repositorio aparentemente aceptado en la comunidad Fedora. 

No obstante hay una advertencia de posible incompatibilidad con RPMfusion https://rpmfusion.org/FedoraThirdPartyRepos

En todo caso, podemos añadir solamente la sección de Spotify.

    sudo dnf config-manager --add-repo=http://negativo17.org/repos/fedora-spotify.repo

## Paquetes:

    sudo dnf install
    
    redhat-rpm-config flex
    nano htop mc unzip rsync ipython
    fftw3
    alsa-firmware alsa-lib alsa-lib-devel alsa-utils alsa-firmware
    python-devel
    python2-scipy
    jack-audio-connection-kit
    jack-audio-connection-kit-devel
    alsa-plugins-jack
    pulseaudio-module-jack
    ecasound
    ladspa-fil-plugins
    
## Módulos para Python

    sudo pip install python-mpd2 py-jack

## Brutefir

PlanetCCRMA dispone del paquete Brutefir 1.0k. También podemos compilar la última versión 1.0o "a mano".

Bajar la última versión desde https://www.ludd.ltu.se/~torger/brutefir.html#download y descomprimirla, en un directorio temporal:

    wget https://www.ludd.ltu.se/~torger/files/brutefir-1.0o.tar.gz
    tar -zxvf brutefir-1.0o.tar.gz
    cd brutefir-1.0o

Compilar: `make`
  
Instalar: `sudo make install`
  
Ajustar **`audio/config`**: `brutefir_path = /usr/local/bin/brutefir`

(habitualmente en caso de un paquete estaría en /usr/bin/brutefir)
  
## Servidor para la página web de control de FIRtro

La implementación de Apache en Fedora es el servicio **httpd**.

https://fedoraproject.org/wiki/Apache_HTTP_Server

    systemctl enable httpd.service

#### PHP para Apache

    sudo dnf install php

#### Carga de la página web de FIRtro con acceso desde la RED LOCAL

    nano /etc/httpd/conf.d/aaa_FIRtro.conf

```
DocumentRoot /home/firtro/www

<Directory />
        Options FollowSymLinks
        AllowOverride None
</Directory>

<Directory /home/firtro/www>
    <IfModule mod_authz_core.c>
        # Apache 2.4
        Require local
        Require ip 192.168.1
    </IfModule>
    <IfModule !mod_authz_core.c>
        # Apache 2.2
        Order Deny,Allow
        Deny from all
        Allow from 127.0.0.1
        Allow from ::1
        Allow from 192.168.1
    </IfModule>
</Directory>
```
NOTA: si queremos dar acceso desde Internet, consultar https://fedoraproject.org/wiki/Apache_HTTP_Server#Enabling_access_to_web_applications


#### Firewall: acceso al servidor HTTP

    sudo firewall-cmd --permanent --add-service=http


#### Reinicio de Apache

    systemctl restart httpd.service

#### Posibles errores debidos a políticas de Security Enhanced Linux (SELinux). 

##### 403 forbidden

Habilitamos los permisos SELinux tomando como referencia la carpeta estandar de alojamiento de páginas web de Fedora 
https://www.petefreitag.com/item/793.cfm

    sudo chcon -R --reference=/var/www /home/firtro/www

##### SELinux is preventing httpd from getattr access on the file /home/firtro/www/index.html.

Es posible que se nos notifique el error de arriba, o que lo podamos ver en el LOG de errores con la orden `journalctl -xe`

Para habilitar el acceso al fichero:

    sudo setsebool -P httpd_enable_homedirs 1

## Ejecución de FIRtro por un usuario distinto de `firtro`

Fedora limita el acceso a `/home/firtro` solo al usuario dueño, podemos dar acceso al resto de usuarios como ocurre con Debian:

    sudo chmod 755 /home/firtro

También es necesario acceder a `.brutefir_defaults` desde el home del usuario que ejecutará FIRtro:

    ln -s /home/firtro/.brutefir_defaults /home/USUARIO/