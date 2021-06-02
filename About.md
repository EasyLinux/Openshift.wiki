# Présentation

La mise en oeuvre de la solution CP4MCM autorise le déploiement automatisé d'une application sur Openshift. 

Le site sur lequel la solution a été déployée utilise PowerPC. Ces documents sont adapés sur les plate-formes Amd64 et PPC64le

## Implémentation

Openshift est déployé sur un ensemble de machines virtuelles. Ces machines sont gérées soit par PowerVC (Openstack), ou vmWare.

Le stockage est confié à SpectrumScale, une solution de stockage performante.

> **NB**: Spectrum scale est installé sur un cluster de machines Power séparé. Il est constitué de 3 machines et d'un GUI

# Fil d'arianne

Pour rendre concret les explications contenues dans ce dossier, nous utiliserons le cas de l'installation de GLPI sur Openshift comme exemple.

