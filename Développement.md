Les développements demandées.
=============================

Dans le cadre de ce projet, les fonctionnalités demandées sont:

* Proposer une méthode de création de utilisateur à partir des sources externes : JSON, CSV.
* Proposer une méthode de création de groupe à partir des sources externes : JSON, CSV.
* Implémenter la gestion des types MIME dans seafile. 

Ajout utilisateurs
==================
la fonction import utilisateurs permet d'importer à partir d'un fichier Json ou CSV ayant une structure bien définit:
 -###  Structure du fichier CSV pour importer les utilisateurs: 
 email,motDePasse
 email,motDePasse
**Exemple**
email@email.com,123456
###  - Structure du fichier Json:
{"email":"userEmail" ,"password": motDepasse}
**Example**
 {"email": "email@email.com", "password": 123456}

Création de groupes
==================
La fonction de l'import des groupes permet d'importer 
  solar@gmail.com,azerty
 {"groups":[{
             "nom": "NomDuGroup",
             "users": [{"email": "email@email.com"}]}
             ]}

la création des groupes fonctionne avec l'importation de plusieurs types de fichiers:
CSV file:
 

Type MIME 
=========

Après une investigation dans la manière de traiter le sujet pour intégrer la gestion des types MIME , il apparait qu'une mise à jour de dépôt Seafile qui date 28 jours de ce jour.

Seafile de Github contient déja la gestion et par conséquent notre intervention se limite d'alimenter le tableau du fichier avec les autre type-mime qu'on suppose encore utile.

    /project/seafile-server/server/access-file.c

Pour référence des type-mimes merci de rendre au site officiel de mozilla. 

[https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types](https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types)