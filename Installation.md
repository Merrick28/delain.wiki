L'installation est décrite sur un serveur Ubuntu 16.04 LTS. Si vous installez sur un autre distribution (RedHat, FreBSD), ou une autre plateforme (Windows), il vous faudra adapter les instructions. Sous Windows, la partie "cron" ne sera pas utilisable. De même, si vous voulez utiliser un autre serveur web qu'apache, il faudra modifier la configuration des virtualHosts.

Pour toutes la suite de la documentation, on suppose que le projet est installé dans /home/delain.
Si ce n'est pas le cas, il vous faudra adapter tous les chemins en fonction.

# Prérequis

## Dépendances

Installation des packages postgresql, apache2, php

```
sudo apt install apache2 php libapache2-mod-php php-pgsql postgresql
```

## Création d'un utilisateur dédié

```
adduser delain
usermod -a -G www-data delain
```

# Récupération du code source

Mettez vous dans le répertoire désiré (/home/delain par défaut)  

```
git clone https://github.com/Merrick28/delain.git
chown -R delain:delain delain
chmod -R 777 delain/sql
```

Si vous avez fait un fork du projet, remplacez l'URL par celle de votre fork.

# Préparation de la base de données

## Droits d'accès

La base de données nécessite un groupe **delain** pour fonctionner, ainsi que d'un utilisateur **webdelain**. 
S'il n'est pas créé, vous devez le faire :

```
sudo su - postgres
psql
create group delain;
create role webdelain LOGIN INHERIT IN GROUP delain PASSWORD 'mypassword';
exit
exit
```

Il faut entrer les droits de connexion de l'utilisateur webdelain dans le fichier **/etc/postgresql/9.5/main/pg_hba.conf** en ajoutant la ligne

```
local   delain     webdelain md5
```
avant la ligne
```
local   all   all   peer
```
Puis redémarrer postgrels
```
systemctl restart postgresql
```

## Importation des données

Par défaut, on installe dans une base de données "delain". Si vous souhaitez utiliser un autre nom pour la base de données, adaptez le code ci dessous (pour la partie createdb et psql).

```
su - postgresql
createdb delain
psql delain < /home/delain/sql/initial_import.sql
exit
```




