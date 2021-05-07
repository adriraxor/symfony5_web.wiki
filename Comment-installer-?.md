# Installation

**1)** Récupérez le code source ici : https://github.com/adriraxor/symfony5_web

**2)** Créer un serveur web avec docker (Recommandé) sous Linux Debian 9 : https://github.com/cnadal/machine_docker 

**3)** Créer un projet Symfony : https://symfony.com/doc/current/setup.html qui sera hébergé sur votre serveur WEB puis remplacez tous les fichiers qui ont 
été créer par symfony par mon code source. (Recommandé d'utiliser un outil d'acccès FTP / SFTP : FileZilla, WinSCP ou autres... pour effectué le transfert du code sur votre serveur) 

**4)** Pour que le site fonctionne n'oubliez pas de modifier le code du fichier .env au niveau de la ligne ci-dessous : 
       `DATABASE_URL="mysql://USERMYSQL:USERSQL@YOURIP:3306/bts-app" `
