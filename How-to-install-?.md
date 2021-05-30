# Installation

**1)** Récupérez le code source ici : https://github.com/adriraxor/symfony5_web

**2)** Créer un serveur web avec docker (Recommandé) sous Linux Debian 9 : https://github.com/cnadal/machine_docker 

**3)** Créer un projet Symfony : https://symfony.com/doc/current/setup.html qui sera hébergé sur votre serveur WEB puis remplacez tous les fichiers qui ont 
été créer par symfony par mon code source. (Recommandé d'utiliser un outil d'acccès FTP / SFTP : FileZilla, WinSCP ou autres... pour effectué le transfert du code sur votre serveur) 

**4)** N'oubliez pas d'importer la base de données télécharger ici : https://github.com/adriraxor/symfony5_web/tree/main

**5)** Pour que le site fonctionne n'oubliez pas de modifier le code du fichier .env au niveau de la ligne ci-dessous en remplaçant par vos identifiants phpmyadmin/sql et votre adresse ip / port puis le nom de la base de donnée si vous l'avez modifier : 
       `DATABASE_URL="mysql://USERMYSQL:USERSQL@YOURIP:3306/bts-app" `

**6)** Étapes importantes pour que le site fonctionne correctement. Vous devez installez YARN pour ce faire rendez-vous sur la documentation technique de YARN : https://classic.yarnpkg.com/en/docs/install/#debian-stable

**7)** Lorsque YARN est installé correctement veuillez faire les commandes suivantes pour être sur que le manifest.json du webpack à été créer. 
       `yarn add --dev @symfony/webpack-encore

        yarn add webpack-notifier --dev
        
        yarn encore dev`

**6)** Si vous rencontrez un des soucis de visualisations côté css du site veuillez modifier les liens suivants dans les template .base de chaque page : 
       `<link rel="stylesheet" href="{{ asset('../build/app.css') }}">` en ajoutant `../public/build` le /public avant le /build 

