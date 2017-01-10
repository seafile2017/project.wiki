Introduction
==========

Dans le cadre de notre M2 Miage EVRY 2017, nous avons été amené à travailler sur le projet Seafile afin d'ajouter quelques fonctionnalités qui ne sont pas disponible dans la version libre.

La prise en main d'un projet tel que Seafile pour apporter des modifications est assez complexe à savoir que le projet est développé avec Python (Django) langage qu'on ne maîtrise pas...

La partie la plus complexe pour nous, consiste à démarrer le projet Seafile serveur dans une machine Linux pour pouvoir procéder aux changements.

Cette section vous permettra de gagner de temps pour les prochains développements.

Définition de Seafile :
======================

Seafile est une solution de synchronisation et de partage de fichiers bâtie sur trois composants :

* un serveur, Seafile (sous licence GPLv3) ;
* une interface web, SeaHub (sous licence Apache);
* un client de synchronisation.

Fonctionnement:

Seafile vous permet de synchroniser n'importe quel dossier de votre ordinateur avec le serveur distant. Pour ce logiciel, un dossier synchronisé est appelé une bibliothèque. Le fonctionnement ensuite est très facile, à chaque fois que vous ajoutez, supprimez ou modifiez un fichier dans une bibliothèque, il sera automatiquement synchronisé avec le serveur. Ainsi, la dernière version de se document apparaît dans les ordinateurs de chacun de vos collaborateurs avec qui vous avez partagé la bibliothèque.

![](http://wiki.kogite.fr/index.php/Fichier:Fonctionnement_seafile.png)

Deux éditions de Seafile sont disponibles :

* une édition communautaire, sous licence libre, qui est l'objet de cette dépêche ;
* une édition entreprise, payante, qui rajoute principalement la recherche plein texte, la visualisation des documents Microsoft Office et la prise en charge de la clusterisation.


INSTALLATION SEAFILE SERVEUR.
============================
Pour faciliter la tâche de la prise en main du projet Seafile nous avons procéder à créer un nouveau Repository de projet pour ne pas se noyer dans l'ensemble des différentes parties qui composent le projet.



https://github.com/seafile2017/project

Outils utilisés pour le développement : 
=======================================
* Machine virtuel avec Ubuntu.
* Sublime Text.
* python & framework Django

INSTALLATION Seafile serveur.
===========================

Cette procédure d’installation est faite en basant sur l’installation officielle 

https://manual.seafile.com/develop/env.html.

Installation des packages nécessaire :
===========================

Lancer dans le terminal la commande suivant :

    sudo apt install ssh libevent-dev libcurl4-openssl-dev libglib2.0-dev uuid-dev intltool libsqlite3-dev libmysqlclient-dev libarchive-dev libtool libjansson-dev valac libfuse-dev python-dateutil cmake re2c flex sqlite3 python-pip python-simplejson git libssl-dev libldap2-dev




Installation de libevhtp de la source
===========================


    cd ~/Downloads/ 
    wget https://github.com/haiwen/libevhtp.git 
    cd libevhtp/ cmake -DEVHTP_DISABLE_SSL=ON -DEVHTP_BUILD_SHARED=OFF . 
    make 
    sudo make install 
    sudo ldconfig


Clonage de projet.
==============

Créer un dossier ‘dev’ dans votre Ubuntu. 

    mkdir dev

Se positionner dans /dev et lancer la commande :

    git clone https://github.com/seafile2017/project

Cette commande permet de récupérer le projet dont vous aurez besoin pour se lancer dans le développement. (Replace les trois download de la documentation officiel)

Démarrage de ccnet-server et seaf-server.
===============================

Lancer les deux commandes dans deux terminaux différents:

ccnet-server :

    cd ~/dev/project/seafile-server/tests
    ccnet-server -c conf -f -


seaf-server:


    cd ~/dev/project/seafile-server/tests
    mkdir seafile-data
    touch seafile-data/seafile.conf
    seaf-server -c conf -d conf/seafile-data -f -l -

NB :  une erreur de type peut s’affiche :

    /usr/local/include/evhtp.h:11:23: fatal error: onigposix.h: No such file or directory compilation terminated.
 
Il suffit de lancer la commande suivante :
 
    sudo apt install libonig-dev

Une fois c’est fait retourne à exécuter la dernière ligne de seaf-server.

Démarrage de Seahub 
=================

Seahub est l’interface web de Seafile permettant de consulter les fichiers générés par Seafile directement via le web.

Lance les commandes suivantes:

    cd ~/dev/seahub/
    gedit setenv.sh


 Coller les lignes suivantes et enregistrer le ficher pour définir les liens des fichiers de conguration.
NB :  les chemins a modifier si l’arborescence n’est pas la même.

    export CCNET_CONF_DIR=~/dev/project/seafile-server/tests/conf
    export SEAFILE_CONF_DIR=~/dev/project/seafile-server/tests/conf/seafile-data
    export PYTHONPATH=/usr/local/lib/python2.7/dist-packages:thirdpart:\$PYTHONPATH

Après
 
    sudo chmod u+x setenv.sh

Installation des éléments requises :
====================================

    . setenv.sh
    cd ~/dev/seahub/
    sudo pip install -r requirements.txt

Création de la base de données a l’administrateur :
Créer votre user et mot de passe.

Par défaut un user existe déjà. (à remplacer )

    . setenv.sh
    python manage.py migrate    # Responsable de l'exécution ou de l'annulation des migrations
    python tools/seahub-admin.py # creation de compte admin



Lance seahub:
===============
 Se positionner dans le répertoire seahub et lancer la commande suivante.

    python manage.py runserver 0.0.0.0:8000


et à vous de jouer en accédant au http://127.0.0.1:8000.

ARCHITECTURE SEAFILE
===================

Pour comprendre l'architecture (composants) de Seafile server merci de rendre vers le site officiel:

     https://manual.seafile.com/overview/components.html
 



