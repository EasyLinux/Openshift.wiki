# Image

La création d'une image pour Openshift impose la prise en compte de plusieurs points.

* Openshift crée un utilisateur avec des **droits restreints**
* Le container peut être créé avec Docker/Podman même si Openshift ne les utilise pas
* La création de l'image doit être faite en fonction de la cible (Amd64, PPC64le, ARM, ...)
* Il faut utiliser scc si des droits élevés sont nécessaires
* La mise en oeuvre d'un registre externe est conseillé 

> **NB**: Le registre intégré à Openshift est mono-architecture

## Préparation

Pour créer une image, le plus simple est de disposer d'une machine avec Podman / Docker. Voir ce dossier

> **NB**: `podman` est le produit qui remplace `docker` chez Redhat. Podman apporte un gain en matière de sécurité

# Base de données

## Dockerfile

La création d'une image se fait à partir d'un Dockerfile. Il faut prendre en compte, le fait que lors du lancement du conteneur, Openshift créera un utilisateur unique pour lancer le programme. C'est une mesure de sécurité.

> **NB** : Vous pouvez vous inspirer des Dockerfiles présents ici : [Github/EasyLinux/Openshift](https://github.com/EasyLinux/Openshift)

```Dockerfile
FROM alpine:3.13
LABEL author="Serge NOEL <serge.noel@easylinux.fr>" 

RUN apk add mariadb mariadb-client \
    && sed -i "s/skip-networking/# skip-networking/g" /etc/my.cnf.d/mariadb-server.cnf \
    && sed -i "s/#bind-address=0.0.0.0 /bind-address=0.0.0.0/g" /etc/my.cnf.d/mariadb-server.cnf 
     
COPY Files/ /
EXPOSE 3306
VOLUME /var/lib/mysql

USER mysql
CMD ["/usr/local/bin/launch"]
```

Les fichiers dans Files sont les suivants:

```bash
├── Files
│   ├── run
│   │   └── mysqld -> ../var/lib/mysql/run/mysqld
│   └── usr
│       └── local
│           └── bin
│               ├── installdb
│               └── launch
``` 

> **NB**: Notez le lien run/mysqld qui pointe sur /var/lib/mysql/run/mysqld. La raison de son existence vient du fait que lors de l'exécution, mysqld sera lancé avec un compte sans pouvoir. Il ne pourrait donc pas créer son fichier .pid

Contenu des scripts:

**launch**
```bash
#!/bin/sh

if [ ! -d "/var/lib/mysql/mysql/mysql" ]; then
  # Si le répertoire n'existe pas, alors on est sur le premier lancement
  # Lancement d'installdb
  installdb
fi

echo "Starting Mariadb server..."
exec mysqld --user=mysql --datadir=/var/lib/mysql/mysql --console
```

Lors du lancement du conteneur, c'est le script qui est exécuté. On commence par tester l'existence du répertoire `/var/lib/mysql/mysql/mysql`. Si ce répertoire existe, on peut lancer mysqld

> **NB**: mysqld est lancé par un `exec`. Le système de conteneurisation surveille le PID du processus qu'il a lancé, en cas d'arrèt, c'est à ce PID que le message TERM ou KILL est envoyé. Pour que le message TERM parvienne à mysqld il faut le lancer avec un exec. Ceci permet un arrêt propre via l'orchestrateur `oc delete pod ... `

> --console  Le système de gestion de conteneur récupère la console et traite le résultat en tant que journal. Cette option permet d'afficher les logs sur la console

S'il n'ya pas de base sur le volume, le lance l'installation de la base.

> **NB**: Les variables d'environnement ne servent que lors du premier lancement !

**installdb**
```bash
#!/bin/sh

Errno=0
ErrMsg=""

clear
echo "Vérification des variables..."
echo -n "  Mot de passe root "
if [ "" = "$ROOT_PASSORD" ]
then
  Errno=1
  ErrMsg="La variable ROOT_PASSWORD n'est pas définie\n"
  echo "BAD"
else 
  echo "OK"
fi
echo -n "  Nom de la base "
if [ "" = "$DATABASE" ]
then
  Errno=1
  ErrMsg="La variable DATABASE n'est pas définie\n"
  echo "BAD"
else 
  echo "OK"
fi
echo -n "  Utilisateur  "
if [ "" = "$DB_USER" ]
then
  Errno=1
  ErrMsg="La variable DB_USER n'est pas définie\n"
  echo "BAD"
else 
  echo "OK"
fi
echo -n "  Mot de passe "
if [ "" = "$DB_PASS" ]
then
  Errno=1
  ErrMsg="La variable DB_PASS n'est pas définie\n"
  echo "BAD"
else 
  echo "OK"
fi
if [ Errno = 1 ]
then 
  echo -e "ERREUR\n"
  echo -e $ErrMsg
  exit 1
fi

# Créer les tables 
mysql_install_db --datadir=/var/lib/mysql/mysql
echo -e "\nInstall User Database"
echo -n "  Launch mariadb server ...  "

mkdir -p /var/lib/mysql/run/mysqld

exec mysqld_safe --datadir=/var/lib/mysql/mysql --skip-grant-tables & 2> /dev/null
sleep 2
echo "OK"

echo -n "  Assigning $HOSTNAME () as mysql_root_password  "
echo "FLUSH PRIVILEGES;"| mysql 
echo "ALTER USER 'root'@'localhost' IDENTIFIED BY '$ROOT_PASSWORD';"| mysql 
echo "OK"

echo -n "  Creating Database $DATABASE     "
echo "CREATE DATABASE $DATABASE;" | mysql
echo "OK"  
echo -n "  Granting full rights on $USER with password ($PASS) on $DB  "
echo "GRANT ALL PRIVILEGES ON $DATABASE.* TO '$DB_USER'@'%' IDENTIFIED BY '$DB_PASS';" | mysql
echo "OK"
echo -n "  Dropping test database    "
echo "DROP DATABASE test;" | mysql
echo "OK"

echo -n "  Cleaning                  "
unset $ROOT_PASSWORD
unset $DB_PASS
unset $DB_USER
unset $DATABASE
kill -TERM $(pidof mysqld)
echo "OK"

echo -n "La base est prête\n"

```

## Créer l'image

La création de l'image est faite par la commande : 
```bash
<docker|podman> image build -t <image> . 
```
Avec image sous la forme `<serveur>:<port>/<vendor>/<image>:<tag>`

Notre cible étant sur plate-forme PPC64le, nous allons nous connecter sur le serveur d'intégration PowerPC
```bash
ssh user@integration-ppc64.infra.asten
su -
cd /Data/Builds/Glpi
cd MariaDB
podman image build -t localrepos.infra.asten:5000/asten/mariadb:10.3.12-01 .
podman image push localrepos.infra.asten:5000/asten/mariadb:10.3.12-01
```
# GLPI
## Dockerfile

> **NB**: Nous partons d'une image vierge, il nous faudra installer tous les pré-requis

```Dockerfile
FROM alpine:3.13
LABEL author="Serge NOEL <serge.noel@easylinux.fr>"

# Installation des pré-requis
RUN apk add php7-apache2 php7-intl php7-openssl php7-pdo_mysql php7-mbstring php7-ldap php7-session php7-gd php7-xmlwriter php7-mysqli

# Ecoute sur le port 8080 (80 est un port réservé)
# Documents dans /var/www/html
# Renvoi des erreurs sur la console
RUN sed -i 's/Listen 80/Listen 8080/g' /etc/apache2/httpd.conf \
    && sed -i 's|/var/www/localhost/htdocs|/var/www/html|g' /etc/apache2/httpd.conf \
    && sed -i 's|logs/error.log|/dev/stderr|g' /etc/apache2/httpd.conf \
    && sed -i 's|logs/access.log|/dev/stdout|g' /etc/apache2/httpd.conf \
    && mkdir -p /run/apache2 \
    && chmod 777 /run/apache2 \
    && wget https://github.com/glpi-project/glpi/releases/download/9.5.5/glpi-9.5.5.tgz \
    && tar zxf glpi-9.5.5.tgz \
    && rm glpi-9.5.5.tgz \
    && chmod 777 /var/www/html/files \
    && chmod 777 /var/www/html/config

EXPOSE 8080
VOLUME /var/www/html/files /var/www/html/config
CMD ["/usr/sbin/httpd","-D","FOREGROUND"]     
```



