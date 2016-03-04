## Modèle pour les informations DoYouBuzz et OpenBadges : accounts.js
Ce document va enregistrer les informations de l'utilisateur liés à ces comptes (DoYouBuzz, OpenBadges). On peut imaginer plus tard l'utilisation d'autres API dont les clés peuvent être enregistrées ici.

* __openBadgesEmail__ (String): Email du compte BackPack OpenBadges pour récupérer les badges (fourni par l'utilisateur via l'application)
* __openBadgesUserId__ (Number): Identifiant utilisateur résultant de l'email fourni par l'utilisateur et récupéré de OpenBadges
* __doYouBuzzAPIKey__ (String): Clé API du compte de l'utilisateur (compte développeur gratuit enregistré)
* __doYouBuzzAPISecret__ (String): Clé API secrète de l'utilisateur (compte développeur gratuit enregistré)
* __doYouBuzzOauthVerifierToken__ (String): Token obtenu de l'authentification de l'utilisateur pour connecter son compte DoYouBuzz à son Cozy Cloud
* __doYouBuzzOauthVerifierTokenSecret__ (String): Token secret obtenu de l'authentification de l'utilisateur pour connecter son compte DoYouBuzz à son Cozy Cloud
* __doYouBuzzOldTokenSecret__ (String): Premier token obtenu lors des premières étapes de l'authentification DoYouBuzz avant d'obtenir les tokens finaux (OauthVerifierToken)

## Modèle pour le profil utilisateur : user.js
Ce document va enregistré les informations lié au profil de l'utilisateur. La majorité des elements de ce document possèdent deux propriétés : une valeure ainsi qu'un booléen pour la préférence de l'utilisateur concernant sa visibilité (afficher sur le portfolio public ou pas). Bien sûre aucune information n'est obligatoire pour le bon fonctionnement de l'application.

* __firstName__ ({String value, Boolean visibility}): Prénom
* __lastName__ ({String value, Boolean visibility}): Nom
* __birthdayDate__ ({String value, Boolean visibility}): Date d'anniversaire (utilisé pour avoir l'age uniquement)
* __email__ ({String value, Boolean visibility}): E-mail
* __description__ ({String value, Boolean visibility}): Description de l'utilisateur ou biographie
* __status__ ({String value, Boolean visibility}): Statut actuel de l'utilisateur (job,etudiant...)
* __localisation__ ({String value, Boolean visibility}): Localisation
* __resumes__ (NoSchema): Ici seront enregistrés tous les objets avec les informations concernant les différents CV provenant de DoYouBuzz (structure suivant l'API de DoYouBuzz : [{id, title, others..}])
* __activeResumeId__ (String): CV DoYouBuzz selectionné par l'utilisateur dans son profil (car plusieurs CV sont possibles à partir d'un seul compte DoYouBuzz)
* __hobbies__ ({String value, Boolean visibility}): Liste des hobbies de l'utilisateur séparés par une virgule
* __keywords__ ({String value, Boolean visibility}): Liste des mot-clés enregistrés par l'utilisateur, séparés par une virgule

## Modèle pour les groupes de badges OpenBadges : badgesGroup.js
Représentation des groupes de badges récupérés depuis le BackPack OpenBadges grâce à l'email du compte associé fourni par l'utilisateur. Chaque groupe de badges (_badgesGroup_) va contenir un certains nombre de badges (_badge_):

### _badgesGroup_:
* __groupId__ (Number): Identifiant associé à ce groupe dans le backpack OpenBadges
* __name__ (String): Nom du groupe
* __totalBadges__ (Number): Nombre total de badges dans ce groupe
* __badges__ ([_badge_]): Tableau contenant tous les badges

### _badge_:
* __lastValidated__ (String): Date de la dernière validation du badge
* __hostedUrl__ (String): URL de l'origine du badge (objet raw)
* __name__ (String): Nom du badge
* __description__ (String): Description associé au badge
* __imageUrl__ (String): URL de l'image du badge
* __criteria__ (String): URL d'origine du badge (affiché sur le site du délivreur)
* __issuerName__ (String): Nom du délivreur du badge
* __issuerUrl__ (String): URL/website du délivreur du badge
* __issuedOn__ (String): Data de l'obtention du badge
* __visibility__ (Boolean): Préférence de visibilité associée à ce badge

## Modèle pour les documents : portfolioDocument.js
 Représentation des documents du portfolio (ajoutés par l'utilisateur ou récupérés de DoYouBuzz).

* __title__ (String): Titre du document
* __url__ (String): URL du document
* __relatedWebsite__ (String): Site web associé à ce document
* __description__ (String): Description du document
* __creationDate__ (String): Date de création/réalisation du document
* __source__ (String): Source du document (vide si créé par l'utilisateur avec l'application Portfolio sur son Cozy Cloud)
* __idSource__ (Number): Identifiant associé à la source du document (id du document chez DoYouBuzz si c'est un document DoYouBuzz par exemple)
* __category__ (String): Catégorie du document
* __visibility__ (Boolean): Préférence de visibilité associée à ce document
