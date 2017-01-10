Les développements demandées.
=============================

Dans le cadre de ce projet, les fonctionnalités demandées sont:

* Proposer une méthode de création de utilisateur à partir des sources externes : JSON, CSV.  
* Proposer une méthode de création de groupe à partir des sources externes : JSON, CSV.  
* Implémenter la gestion des types MIME dans Seafile. 

Import des utilisateurs
==================
la fonction import utilisateurs permet d'importer à partir d'un fichier Json ou CSV ayant une structure bien défini:  

###  - Structure du fichier CSV pour importer des utilisateurs: 

    emailUser1,motDePasse  
    emailUser2,motDePasse  
    emailUser3,motDePasse  

**Exemple**

    email@email.com,123456

###  - Structure du fichier Json:

    {"users" : [{  
    "email":"userEmail",  
    "password": motDepasse  
    }]}

**Exemple**

    {"users" : [{  
    "email": "email@email.com",  
    "password": 123456  
    }]}

Création des groupes
==================
   
 La fonction de l'import des groupes permet de créer de nouveaux groupes en leurs affectant une liste d'utilisateurs de la plateforme SeaFile.
 l'import peut être fait en utilisant un fichier Json ou CSV qui doit respecter une structure bien défini.  

### - Structure du fichier Json pour créer des groupes: 
    {"groups":[{  
                "nom": "NomDuGroup",  
                "users": [{  
                           "email": "email@email.com"  
                           }]  
               }
               ]}

### - Structure du fichier CSV:
    NomDuGroup1,emailUser1,emailUser2,emailUser3,....  
    NomDuGroup2,emailUser1,emailUser2,emailUser3,....  
    NomDuGroup3,emailUser1,emailUser2,emailUser3,....

Dans le cas ou le groupe existe déjà dans la plateforme l'import des membres sera fait en important un fichier CSV/JSON qui contient la liste des membres.

### -Structure du fichier Json pour importer des membres dans un groupe sélectionné:

    {"members": [
                 {"email": "emailUser1"}, 
                 {"email": "emailUser2"}
                 ]}
### -Structure du fichier CSV:  

    emailUser1  
    emailUser2  
    emailUser3
 

Type MIME 
=========

Après une investigation dans la manière de traiter le sujet pour intégrer la gestion des types MIME , il apparait qu'une mise à jour de dépôt Seafile qui date 28 jours de ce jour.

Seafile de Github contient déja la gestion et par conséquent notre intervention se limite d'alimenter le tableau du fichier avec les autre type-mime qu'on suppose encore utile.

    /project/seafile-server/server/access-file.c

Pour référence des type-mimes merci de rendre au site officiel de mozilla. 

[https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types](https://developer.mozilla.org/fr/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types)