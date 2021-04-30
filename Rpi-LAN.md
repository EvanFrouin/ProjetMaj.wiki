# Configuration d'un Hotspot Wifi sur Raspberry Pi
##  Prérequis
* Raspberry Pi Zero W, 3 ou 4 / WiFi natif
* Autres Raspberry Pi via un dongle WiFi
* Raspbian

Il est conseillé de mettre à jour les paquets au préalable:

`sudo apt-get update`

`sudo apt-get upgrade`

Il est aussi conseillé de sauvegarder le fichier de configuration WiFi dans _wpa_supplicant.conf_ :

`sudo mv /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/BUwpa`

## Configuration de RaspAP

RaspAP n'est pas disponible via apt, nous l'installerons donc via le repo git de RaspAP:

`wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap`

Le script d'installation vous proposera d'installer des packages supplémentaires, libre à vous de choisir.
Il vous demandera ensuite de redémarrer le pi.

Vous devriez donc maintenant avoir accès au réseau WiFi du pi via ces identifiants:
* SSID: **raspi-webgui**
* PSK: **ChangeMe**

Le pi sera donc disponible via son adresse IP:
* **10.3.141.1**

Il vous attribuera automatiquement une adresse IP comprise dans la plage DHCP:
* **10.3.141.50**-**10.3.141.255**

Vous devez maintenant avoir accès à la GUI de configuration via ces identifiants
* login: ** admin**
* password: **secret**

![](https://github.com/EvanFrouin/ProjetMaj/blob/main/wiki/raspap_gui.png?raw=true)

Si vous n'avez pas accès à la GUI, le hotspot est configurable via ces fichiers de configuration:

`/etc/hostapd/hostapd.conf`

`/etc/dhcpcd.conf`
