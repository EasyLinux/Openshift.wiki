# Image

La création d'une image pour Openshift impose la prise en compte de plusieurs points.

* Openshift crée un utilisateur avec des droits restreints
* Le container peut être créé avec Docker/Podman même si Openshift ne les utilise pas
* La création de l'image doit être faite en fonction de la cible (Amd64, PPC64le, ARM, ...)
* La mise en oeuvre d'un registre externe est conseillé 
> **NB**: Le registre intégré à Openshift est mono-architecture