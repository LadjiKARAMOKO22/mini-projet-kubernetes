# Mini-projet Kubernetes : WordPress et MySQL

Déploiement d'un site WordPress relié à une base de données MySQL, sur un cluster Kubernetes local (minikube).

## Architecture

```
Navigateur -> wp-service (NodePort 30001) -> WordPress -> mysql-service (ClusterIP 3306) -> MySQL
```

- **MySQL** n'est accessible que depuis l'intérieur du cluster.
- **WordPress** est exposé à l'extérieur par un service NodePort.
- Les données des deux applications sont conservées en dehors des pods.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `k8s-manifest/mysql/mysql-secret.yml` | Identifiants de la base |
| `k8s-manifest/mysql/mysql-pv.yml` | Volume persistant de 10 Gi |
| `k8s-manifest/mysql/mysql-pvc.yml` | Demande de stockage liée au volume |
| `k8s-manifest/mysql/mysql-deploy.yml` | Déploiement de MySQL 5.7 |
| `k8s-manifest/mysql/mysql-service.yml` | Service interne sur le port 3306 |
| `k8s-manifest/wordpress/wp-secret.yml` | Identifiants utilisés par WordPress |
| `k8s-manifest/wordpress/wp-deploy.yml` | Déploiement de WordPress 4.8 |
| `k8s-manifest/wordpress/wp-service.yml` | Service NodePort sur le port 30001 |
| `vagrantfile`, `install_minikube.sh` | Environnement Vagrant d'origine (facultatif) |

## Prérequis

- Docker Desktop
- minikube
- kubectl

## Déploiement

```bash
minikube start --driver=docker --cpus=4 --memory=4096
kubectl apply -f k8s-manifest/mysql -f k8s-manifest/wordpress
kubectl get all
```

Les deux pods doivent être en `Running`.


## Déploiement avec Kustomize

Le dossier `kustomize-wordpress` contient une base commune et trois versions :

| Version | Pods WordPress | NodePort |
|---|---|---|
| `dev` | 3 | 30001 |
| `staging` | 2 | 30001 |
| `prod` | 3 | 30002 |

```bash
kubectl apply -k kustomize-wordpress/overlays/dev
```

Déployer une seule version à la fois : elles utilisent les mêmes noms d'objets.

## Accès au site

```bash
kubectl port-forward service/wp-service 30001:80
```

Ouvrir ensuite http://localhost:30001 en laissant le terminal ouvert.

## Nettoyage

```bash
kubectl delete -f k8s-manifest/wordpress -f k8s-manifest/mysql
minikube stop
```

## Remarques

- Les Secrets contiennent des valeurs d'exemple, réservées à cet exercice. Le base64 n'est pas un chiffrement : en production, il ne faut pas les publier dans un dépôt.
- Le projet a d'abord été testé dans une VM Vagrant, puis déployé avec le driver Docker de minikube, plus stable sur mon PC Windows.

## Auteur

Ladji Karamoko