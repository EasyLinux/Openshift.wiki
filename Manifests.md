# Manifests

## Introduction

A partir d'images fonctionnelles, nous allons créer les fichiers nécessaire à la mise en production de l'application.

![Manifests](https://github.com/EasyLinux/Openshift/blob/master/Images/Manifests.png)

## Analysons l'application.

Première chose à faire, isoler l'application dans une 'bulle'

![Project](https://github.com/EasyLinux/Openshift/blob/master/Images/Create-Project.png)

## Base de données

Nous avons besoin d'une base de données, nous utiliserons MariaDB. Afin d'assurer la persistence des données, il nous faut un volume. 

> **NB**: MariaDB est un moteur de base de données, le programme suppose un accès exclusif aux fichiers. Il n'est pas possible d'utiliser plusieurs moteurs en parallèle sur les mêmes fichiers. S'il est nécessaire d'avoir de la haute disponibilité, il faut se diriger vers **Galera** (objet d'un autre dossier).
La réponse à notre problématique est le **statefullset**. Cet objet crée un volume par réplicat. 

Dans le projet créé, on ajoute un **statefullset**

```yaml
kind: StatefulSet
apiVersion: apps/v1
metadata:
  name: glpi-db
  namespace: glpi
spec:
  replicas: 1
  selector:
    matchLabels:
      app: glpi-db
  template:
    metadata:
      labels:
        app: glpi-db
    spec:
      containers:
        - name: glpi-db
          image: 'localrepos.infra.asten:5000/asten/mariadb:10.5.9-07'
          resources: {}
          env:
            - name: ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: glpi-secret
                  key: ROOT_PASSWORD
            - name: DB_PASS
              valueFrom:
                secretKeyRef:
                  name: glpi-secret
                  key: DB_PASS
            - name: DATABASE
              value: Glpi
            - name: DB_USER
              value: Glpi
          ports:
            - name: mysql
              containerPort: 3306
              protocol: TCP
          volumeMounts:
            - name: db-pvc
              mountPath: /var/lib/mysql

  volumeClaimTemplates:
    - kind: PersistentVolumeClaim
      apiVersion: v1
      metadata:
        name: db-pvc
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
        storageClassName: managed-nfs-storage
        volumeMode: Filesystem
```

Dans la définition ci-dessus, nous utilisons un mot de passe contenu dans un **secret**

### Création du secret 

Pour obtenir la valeur à saisir : `echo -n "Password" | base64`

> **NB**: l'encodage base64 n'assure **aucune** protection. La raison pour laquelle on utilise un encodage 64 est de permettre l'utilisation de caractères spéciaux

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: glpi-secret
  namespace: glpi
type: Opaque
Data:
  ROOT_PASSWORD: U2VjcjN0
  DB_PASS: U2VjcjN0
```
Stockage

![Stockage DBB](https://github.com/EasyLinux/Openshift/blob/master/Images/DB-Storage.png)

Ceci ajoute les lignes suivantes dans la définition du deployment

```yaml
...
          volumeMounts:
            - name: glpi-db
              mountPath: /var/lib/glpi

      volumes:
        - name: glpi-db
          persistentVolumeClaim:
            claimName: glpi-db
 ```

Pour accéder à la BDD, nous allons créer un service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: glpi-db
  namespace: glpi
spec:
  selector:
    app: glpi-db
  type: ClusterIP
  ports:
    - name: mysql
      protocol: TCP
      port: 3306
      targetPort: 3306
```