# Progressive Web App (PWA)
## Qu'est ce qu'une PWA ?
Une progressive Web App (PWA) est une application Web qui utilise les dernières technologies du Web pour permettre à l'utilisateur d'avoir une application disponible sur toute les plateformes sans passer par les différents stores, installer sur l'écran d'accueil de son périphérique, et utilisant des fonctionnalités de son périphérique comme la caméra, le GPS, les notifications, etc..
## Comment ça fonctionne ?
Il suffit de créer un site web standard (html, CSS, javascript), et d'y ajouter un fichier manifest.json qui reprend:
*  Le nom de l'application Web
*  Liens vers les icônes d'application Web ou les objets d'image
*  L'URL préférée pour lancer ou ouvrir l'application Web
*  L'orientation par défaut de l'application Web
*  La couleur de base de l'application, cette couleur sera appliquée sur la barre d'état des smartphones et tablettes compatibles.

Et également un service workers, qui est un ficher javascript, et qui permet de rendre l'application disponible hors connexion avec l'utilisation de caches, et qui permet d'utiliser les fonctionnalités natives du périphérique.
Plus d'info [ICI](https://developers.google.com/web/progressive-web-apps/)
## La version PWA de notre projet
 - Le code est [ICI](https://github.com/AlexiGhost/lp_crossplatform_break-it/tree/master/docs)
 - Pour la visualiser c'est [ICI](https://alexighost.github.io/lp_crossplatform_break-it/)
## Conclusion
Pour notre projet, faire une PWA n'est pas la meilleure solution, en effet, le jeu nécessite des graphismes 3D et les langages du Web ne permettent pas de le faire rapidement et simplement.