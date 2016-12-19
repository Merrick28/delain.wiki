L'installation est décrite sur un serveur Ubuntu 16.04 LTS. Si vous installez sur un autre distribution (RedHat, FreBSD), ou une autre plateforme (Windows), il vous faudra adapter les instructions. Sous Windows, la partie "cron" ne sera pas utilisable. De même, si vous voulez utiliser un autre serveur web qu'apache, il faudra modifier la configuration des virtualHosts.

Pour toutes la suite de la documentation, on suppose que le projet est installé dans /home/delain.
Si ce n'est pas le cas, il vous faudra adapter tous les chemins en fonction.

# Prérequis

## Dépendances

Installation des packages postgresql, apache2, php, postfix (pour les envois de mail)

```
sudo apt install apache2 php libapache2-mod-php php-pgsql postgresql postfix php-apcu git
sudo a2enmod rewrite
```

## Création d'un utilisateur dédié

```
adduser delain
```

# Récupération du code source

Ces actions se font en tant qu'utilisateur delain 

```
su - delain 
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
sudo systemctl restart postgresql
```

## Importation des données

Par défaut, on installe dans une base de données "delain". Si vous souhaitez utiliser un autre nom pour la base de données, adaptez le code ci dessous (pour la partie createdb et psql).

```
su - postgresql
createdb delain
psql delain < /home/delain/sql/initial_import.sql
exit
```

# Configuration apache

## Changement d'utilisateur apache

Il faut éditer le fichier **/etc/apache2/envvars** pour changer l'utilisateur qui lance les process apache :

```
export APACHE_RUN_USER=delain
export APACHE_RUN_GROUP=delain
```

## Configuration simple (machine de dev seulement)

Si vous n'utilisez qu'une machine, et qu'un nom de domain, vous pouvez faire pointer la racine par défaut du serveur web sur **/home/delain/delain/web/www**
Pour cela, il faut changer la ligne **DocumentRoot** du fichier **/etc/apache2/sites-available/000-default.conf** 

```
DocumentRoot /home/delain/delain/web/www
<Directory />
  Options FollowSymLinks
  AllowOverride All
  Require all granted
</Directory>
```

Puis redémarrer apache

```
sudo systemctl restart apache2
```
# Configuration projet

A partir d'ici, on ne travaille qu'avec l'utilisateur **delain**

## configuration générale

```
cd delain/web/www/includes/
cp conf_dist.php conf.php
```
Editez le nouveau fichier pour correspondre à vos besoins

## fichiers .htaccess

Dans le répertoire **/home/delain/delain/web/www**, créez le fichier **.htacess**

```
php_value error_log /home/delain/delain/web/www/debug/php.log
php_value include_path .:/home/delain/delain/web/phplib-7.4a/php:/home/delain/delain/web/www/includes
php_value auto_prepend_file  /home/delain/delain/web/www/includes/delain_header.php
php_value auto_append_file /home/delain/delain/web/www/includes/delain_footer.php 
```

Dans le **/home/delain/delain/web/www/api**, créez le fichier **.htacess**

```
RewriteRule ^linkrequest-([0-9]+)/([0-9]+).([a-z]+)$  /linkrequest.php?numappli=$1&numcompte=$2&extension=$3 [L]
RewriteRule ^getkey-([0-9]+)/([0-9]+).([a-z]+)$  /getkey.php?numappli=$1&numcompte=$2&extension=$3 [L]
RewriteRule ^login-([0-9]+)/([0-9]+)/([a-z0-9]+)/([a-z0-9]+).([a-z]+)$  /login.php?numappli=$1&numcompte=$2&id=$3&cle=$4&extension=$5 [L]
RewriteRule ^game/([a-z0-9]+)-([0-9]+)-([0-9]+)/([a-z0-9]+).([a-z]+)$  /game/$1.php?type_auth=externe&ext_appli=2&ext_perso_cod=$3&ext_session_id=$4&extension=$5 [L]
```
