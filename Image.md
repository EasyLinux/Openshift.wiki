# Image

La création d'une image pour Openshift impose la prise en compte de plusieurs points.

* Openshift crée un utilisateur avec des droits restreints
* Le container peut être créé avec Docker/Podman même si Openshift ne les utilise pas
* La création de l'image doit être faite en fonction de la cible (Amd64, PPC64le, ARM, ...)
* Il faut utiliser scc si des droits élevés sont nécessaires
* La mise en oeuvre d'un registre externe est conseillé 
> **NB**: Le registre intégré à Openshift est mono-architecture

## Préparation

Pour créer une image, le plus simple est de disposer d'une machine avec Podman / Docker.
> **NB**: `podman` est le produit qui remplace `docker` chez Redhat. Podman apporte un gain en matière de sécurité

## Dockerfile

La création d'une image se fait à partir d'un Dockerfile. Il faut prendre en compte, le fait que lors du lancement du conteneur, Openshift créera un utilisateur unique pour lancer le programme. C'est une mesure de sécurité.

> **NB** : Vous pouvez vous inspirer des Dockerfiles présents ici : [Github/EasyLinux/Openshift](https://github.com/EasyLinux/Openshift)

```Dockerfile
FROM alpine:3.12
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
  if [ "$MYSQL_ROOT_PASS" = "" ]; then
   echo "No database present please :"
   echo "   1- go inside container"
   echo "   2- type 'installdb' and follow instructions"
   echo "   3- restart container"
   echo ""
   echo 
   echo "Aucune base de donnée !"
   echo "   1- entrer dans le conteneur"
   echo "   2- lancer 'installdb' et suivre les instructions"
   echo "   3- relancer le conteneur"
   sleep 3600
   exit 1
  fi

fi

echo "Starting Mariadb server..."
exec mysqld --user=mysql --datadir=/var/lib/mysql/mysql --console
```

Lors du lancement du conteneur, c'est le script qui est exécuté. On commence par tester l'existence du répertoire `/var/lib/mysql/mysql/mysql`. Si ce répertoire existe, on peut lancer mysqld

> **NB**: mysqld est lancé par un `exec`. Le système de conteneurisation surveille le PID du processus qu'il a lancé, en cas d'arrèt, c'est à ce PID que le message TERM ou KILL est envoyé. Pour que le message TERM parvienne à mysqld il faut le lancer avec un exec. Ceci permet un arrêt propre via l'orchestrateur `oc delete pod ... `
> --console  Le système de gestion de conteneur récupère la console et traite le résultat en tant que journal. Cette option permet d'afficher les logs sur la console

S'il n'ya pas de base sur le volume, le script passe en pause et demande une intervention de l'administrateur (installdb)

```bash
#!/bin/sh

clear
echo "Creation de la base"
echo -n "Mot de passe root : "
read ROOTPASS
echo -n "Nom de la base : "
read DB
echo -n "Utilisateur de la base : "
read USER
echo -n "Mot de passe : "
read PASS

# Créer les tables 
mysql_install_db --datadir=/var/lib/mysql/mysql
echo "Install User Database"
echo -n "  Launch mariadb server ...  "

mkdir -p /var/lib/mysql/run/mysqld
exec mysqld_safe --datadir=/var/lib/mysql/mysql --skip-grant-tables & 2> /dev/null
sleep 2
echo "OK"

echo -n "  Assigning $HOSTNAME ($ROOTPASS) as mysql_root_password  "
echo "FLUSH PRIVILEGES;"| mysql 
echo "ALTER USER 'root'@'localhost' IDENTIFIED BY '$ROOTPASS';"| mysql 
echo "OK"

echo -n "  Creating Database $DB     "
echo "CREATE DATABASE $DB;" | mysql -u root --password="$ROOTPASS"
echo "OK"  
echo -n "  Granting full rights on $USER with password ($PASS) on $DB  "
echo "GRANT ALL PRIVILEGES ON $DB.* TO '$USER'@'%' IDENTIFIED BY '$PASS';" | mysql -u root --password="$ROOTPASS"
echo "OK"
echo -n "  Dropping test database    "
echo "DROP DATABASE test;" | mysql -u root --password="$ROOTPASS"
echo "OK"

echo -n "  Cleaning                  "
unset $ROOTPASS
unset $PASS
unset $USER
unset $DB
kill -TERM $(pidof mysqld)
echo "OK"

echo "La base est prête"
exec mysqld_safe --datadir=/var/lib/mysql/mysql --console
```

Créer l'image

La création de l'image est faite par la commande : 
```bash
<docker|podman> image build -t <image> . 
```
Avec image sous la forme `<serveur>:<port>/<vendor>/<image>:<tag>`

