# Manifests

## Introduction

A partir d'images fonctionnelles, nous allons créer les fichiers nécessaire à la mise en production de l'application.

![Manifests](https://github.com/EasyLinux/Openshift/blob/master/Images/Manifests.png)

## Analysons l'application.

Première chose à faire, isoler l'application dans une 'bulle'

![Project](https://github.com/EasyLinux/Openshift/blob/master/Images/Create-Project.png)

Nous avons besoin d'une base de données, nous utiliserons MariaDB. Afin d'assurer la persistence des données, il nous faut un volume. Nous créerons un PVC.

## Base de données

Dans le projet créé, on ajoute un déploiement

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: glpi-db
  namespace: glpi
spec:
  selector:
    matchLabels:
      app: glpi-db
  replicas: 1
  template:
    metadata:
      labels:
        app: glpi-db
    spec:
      containers:
        - name: glpi-db
          image: localrepos.infra.asten:5000/asten/mariadb:10.5.9-07
          ports:
            - name: mysql 
              containerPort: 3306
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
```

### Création du secret 

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: glpi-secret
  namespace: glpi
type: Opaque
stringData:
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