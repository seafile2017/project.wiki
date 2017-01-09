Les développements demandées.
=============================

Dans le cadre de ce projet, les fonctionnalités demandées sont:

* Proposer une méthode de création de groupe à partir des sources externes : JSON, XLS,CSV.
* Implémenter la gestion des types MIME dans seafile.

Création de groupe
==================


A éditer par Zahir

Type MIME 
=========

Après une investigation dans la manière de traiter le sujet pour intégrer la gestion des types MIME , il apparait qu'une mise à jour de dépôt Seafile qui date 28 jours de ce jour.

Seafile de Github contient déja la gestion et par conséquent notre intervention se limite d'alimenter le tableau du fichier avec les autre type-mime qu'on suppose encore utile.

    /project/seafile-server/server/access-file.c

Pour référence des type-mimes merci de rendre au site officiel de mozilla. 

[https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types](https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types)