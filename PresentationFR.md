# Présentation, fonctionnalités et mode d'emploi
L'application cozy-portfolio, comme son nom l'indique, permet la réalisation son propre portfolio dans son cloud personnel Cozy Cloud. L'application est composée de quatre vues :
* Mon profil : vue vous permettant d'entrer vos informations de profil (nom, prénom, ...), pour chaque information l'utilisateur peut choisir de l'afficher ou pas sur son portfolio publique
* Vue publique du portfolio ("Voir mon Portfolio") : vue publique du portfolio de l'utilisateur générée en fonction des différents choix d'affichage des documents effectués par l'utilisateur (si aucun choix -> aucun documents à afficher -> page 404 not found)
* Mes choix : vue regroupant tous les documents de l'utilisateur avec la possibilités de les supprimer, modifier et bien sure de pouvoir choisir de les afficher ou pas sur la vue publique. Il est possible d'y ajouter ses propres documents directement depuis cette page.
* Paramètres : Vue de configuration des comptes notamment ici pour DoYouBuzz et OpenBadges

## Manuel d'utilisation
Pour chaque informations de profil ou pour chaque document/badge, l'utilisateur dispose d'un bouton pour afficher ou pas le document concerné sur la vue publique. Si le bouton est désactivé ![Bouton désactivé](ButtonOff.png), cela signifie que le document ne sera pas affiché sur la vue publique et dans le cas contraire ![Bouton activé](ButtonOn.png), le document y sera affiché.

Dans le cas des documents, l'utilisateur peur également modifier le document via le bouton ![Bouton modifier](EditDoc.png), ou bien le supprimer via le bouton ![Bouton supprimer](RemoveDoc.png).


### Ajouter des documents DoYouBuzz
Pour récupérer vos documents de votre compte DoYouBuzz :
  * Vous devez disposer tout d'abord d'un compte DoYouBuzz avec un CV contenant au moins un document de portfolio.
  * Puis vous devez vous rendre sur la [page développeur de DoYouBuzz](https://www.doyoubuzz.com/us/user/developer) (gratuit) et vous authentifier.
  * Une fois connectée, vous devez ajouter une "application" via le bouton "Add an app", vous entrer un nom (par exemple "Cozy de <votre_nom>") et deux éléments vous serons donnés : une _API Key_ ainsi qu'une _API Secret_.
  * De retour dans l'application cozy-portfolio, dans la vue "Paramètres", il vous faut entrer ces deux éléments que vous venez d'obtenir (API Key et API Secret)
  * Puis cliquer sur le bouton "(Re)connecter mon compte DoYouBuzz" et une nouvelle page s'ouvrira vous demandant de vous authentifier, authentifiez-vous.
  * De retour dans votre Cozy, dans la vue "Mon profil", synchronisez vos informations de DoYouBuzz. Vous récupèrerez quelques informations dont maintenant (en bas de page) un ou plusieurs blocs représentations votre ou vos CV de DoYouBuzz. Il vous faut choisir un puis valider.
  * Enfin, dans la vue "Mes choix", vous pouvez synchroniser vos documents via le bouton "Synchroniser mes documents DoYouBuzz" et vous devriez voir apparaitre vos différents documents une fois la synchronisation terminée.

### Ajouter vos badges de votre compte OpenBadges
Pour ajouter vos badges OpenBadges à votre portfolio, il suffit de suivre les étapes suivantes :
  * La première chose à faire est de se connecter à compte OpenBadges et d'y créer une collection de badges publique (la case "public" doit être cochée)
  * Puis, dans l'application cozy-portfolio, dans la vue "Paramètres", il vous faut entrer l'adresse e-mail associé à votre compte OpenBadges puis de valider (bouton "Valider les changements")
  * Enfin, dans la vue "Mes Choix", un onglet "Badges" est déjà mis en place. Il vous suffit de cliquer sur le bouton "Récupérer de mon Backpack (OpenBadges)".
  * Il vous reste plus qu'à faire vos choix d'affichage et de valider.

__Pour supprimer/ajouter un badge__ : Il faut supprimer/ajouter le badge de la collection dans votre compte OpenBadges puis re-synchroniser au niveau de votre Cozy.

## Structure de l'application
L'application dispose d'une partie _server_ et d'une partie _client_ distinctes. La partie _server_ permet les relations avec la base de données tandis que la partie _client_ représente l'application affichée chez l'utilisateur incluant la vue publique du portfolio.

### Partie _Server_
* server/
  * controllers/
    * accountsInfos.js
    * badgesGroups.js
    * init.js
    * portfolioDocuments.js
    * routes.js
    * userInfos.js
  * models/
    * accounts.js
    * badgesGroup.js
    * portfolioDocument.js
    * requests.js
    * user.js
  * config.js

### Partie _Client_
* client/
  * app/
    * lib/
    * styles/
    * views/
      * templates/
        * accountSettings.jade
        * accountSettings.css
        * choices.jade
        * choices.css
        * home.jade
        * home.css
        * main.css
      * accountSettings_view.js
      * choices_view.js
      * home_view.js
      * view.js
    * initialize.js
    * application.js
  * public/
  * vendor/
  * config.coffee
  * index.jade
  * package.json
  * public.css
  * public.jade
