# Environnement de développement
Pour ajouter des fonctionnalités à l'application Cozy Portfolio, il vous sera nécessaire de mettre en place l'environnement de développement qui vous permettra de lancer une instance Cozy Cloud pour le développement et d'y déployer votre application. Vous retrouver ici toutes les étapes nécessaires,
 de la configuration de l'environnement jusqu'au déploiement de votre application Cozy Cloud.

## Installation et configuration
La configuration de l'environnement de développement en local est décrite dans un tutoriel dédié (en anglais) sur le site [Cozy Cloud](https://dev.cozy.io/#set-up-the-development-environment).

Voici la liste des éléments/logiciels indispensables pour l'environnement de développement :
* ```Git```
* ```NodeJS``` (>=4.3) ([Page officielle](https://nodejs.org/en/download/))
* ```Virtual Box``` ([Site web de Virtual Box](https://www.virtualbox.org/wiki/Downloads))
* ```Vagrant``` ([Site web de Vagrant](https://www.vagrantup.com/downloads.html))
* ```cozy-dev``` module NodeJS installé de manière globale ([Plus de details](https://www.npmjs.com/package/cozy-dev))

Pour le développement d'autres modules peuvent être nécessaires :
* ```brunch``` : pour construire l'application cliente à chaque modification ([Plus de details](https://www.npmjs.com/package/brunch))
* ```nodemon```: pour redemarrer le serveur à chaque modification (optionnel) ([Plus de details](https://www.npmjs.com/package/nodemon))


## Récupération du répertoire git
Vous pouvez récupérer le répertoire git (ou votre fork) en local grâce en utilisant ```git clone```. Par exemple pour récupérer le répertoire de Cozy Portfolio (dans un dossier nommé "cozy-portfolio"), voici la commande complète :
```
$ git clone https://github.com/CPatchane/cozy-portfolio.git cozy-portfolio
```

Puis il faut se placer dans le dossier correspondant, configurer et installer les dépendances de l'application via ```npm``` (installé normalement avec NodeJS) avec la commande suivante :
```
$ cd cozy-portfolio
$ npm install
```

Pour donner un peu plus de détails, l'application Cozy Portfolio utilise les modules suivants pour son bon fonctionnement (définis dans package.json) :
* [americano](https://www.npmjs.com/package/americano)
* [cozydb](https://www.npmjs.com/package/cozydb)
* [jade](https://www.npmjs.com/package/jade)
* [request](https://www.npmjs.com/package/request)

Vous pouvez dès à présent commencer à écrire du code et développer ce que vous voulez avec l'application Cozy Portfolio. Cependant, pour tester vos modifications ou tout simplement pour lancer l'application en locale, certaines étapes sont encore nécessaires pour démarrer l'environnement de développement avant de lancer l'application.


## Démarrage de l'environnement
La toute première chose à faire est de se placer (si ce n'est pas déjà fait) dans le dossier/répertoire de votre application (ici nommé cozy-portfolio) :
```
$ cd cozy-portfolio
```

Puis, si c'est la première fois que vous lancer l'application, il faut configurer, installer et lancer l'environnement ```cozy-dev``` :
```shell
#Télecharger l'Environnement
$ cozy-dev vm:init

#Démarrer l'environnement
$ cozy-dev vm:start

#Vérifier si l'environnement est correctement démarré
$ cozy-dev vm:status

#Si c'est le cas, on peut mettre à jour l'environnement (fortement recommandé)
$ cozy-dev vm:update
```

Pour les fois suivantes, pour démarrer votre environnement déjà installé, il suffira juste de faire les trois dernières étapes ( à savoir ```start```, ```status``` puis ```update```). A partir de maintenant, vous pouvez accéder au Cozy Cloud local de votre environnement via [localhost sur le port 9104](http://localhost:9104). Cepedant, votre application n'apparait pas car il faut maintenant la démarrer et la déployer.


## Démarrage du serveur
Dans un nouveau terminal, démarrons le serveur de l'application (ici c'est ```server.js```) :
```
$ cd cozy-portfolio
$ node server.js
```

> __Astuce :__ Pour le développement, vous pouvez utiliser le module ```nodemon``` qui va redemarrer le serveur à chaque modifications de code, ce qui peut faciliter grandement le développement. Pour cela, après avoir installé ```nodemon```, on lance le serveur en faisant :
```
$ nodemon server.js
```

Si tout s'est bien passé et qu'aucune erreur s'est produite, le serveur de l'application devrait être correctement démarré et en attente d'évènements. Il faut maintenant déployer l'application sur le Cozy Cloud local (environnement de développement).


## Déploiement de l'application dans le Cozy Cloud local
Maintenant que le serveur est lancé, il faut déployé l'application de portfolio en précisant un port (ici on utilisera le port 9250). Pour cela, il faut utiliser ```cozy-dev``` dans le répertoire de l'application (depuis un nouveau terminal, ou celui précédemment utilisé pour lancer les commandes ```cozy-dev```) :
```
$ cozy-dev deploy 9250
```

L'application de portfolio est maintenant correctement déployée et accessible en local, vous pouvez l'accéder au sein de votre Cozy Cloud local en [localhost sur le port 9104](http://localhost:9104/#apps/portfolio).


## Construction de l'application cliente
Concernant la partie client (les différentes vues de l'application développées ici en utilisant l'outil de template _jade_), lors des modifications de code, il faut systématiquement reconstruire l'application cliente pour que les changements prennet effet. Pour cela on utilise l'outil ```brunch``` dans le répertoire de l'application (on peut utiliser un nouveau terminal pour cette partie) qui va reconstruire à chaque nouveau changement :
```
$ brunch watch
```

Maintenant, vous pouvez recharger votre navigateur pour observer les changements au niveau de la partie client.

> __Attention :__ Le navigateur peut garder en cache l'application affichée et vous pouvez ne voir aucun changement même après avoir relancé _brunch_ et le serveur. Pour les phases de développement, il est recommandé de désactiver le cache de votre navigateur (ou d'utiliser la navigation privée).
