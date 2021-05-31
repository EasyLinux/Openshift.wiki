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

La création d'une image se fait à partir d'un Dockerfile. Il faut prendre en compte, le fait que lors du lancement du conteneur, Openshift créera un utilisateur unique pour lancer le programme.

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
