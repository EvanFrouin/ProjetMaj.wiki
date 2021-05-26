# Tools
-LOIC (Low Orbit Ion Cannon)

# Hardware
-Linux Kali

**Note 1: Pour cette attaque, on va utiliser une machine virtuelle avec un linux Kali.**

# Step 1 - Installer LOIC

root@kali:~# aptitude install git-core monodevelop

**Note 2: Création d'un répertoire LOIC.**

root@kali:~# cd /root/Desktop

root@kali:~/Desktop# mkdir loic

root@kali:~/Desktop# cd loic

**Note 3: importation du logiciel.**

root@kali:~/Desktop/loic# wget https://raw.github.com/nicolargo/loicinstaller/master/loic.sh

**Note 4: changement de permission.**

root@kali:~/Desktop/loic# chmod 777 loic.sh

**Note 5: installation.**

root@kali:~/Desktop/loic# ./loic.sh install

root@kali:~/Desktop/loic# ./loic.sh update

# Step 2 - List the network around you
We will launch the command:
