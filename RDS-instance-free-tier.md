# TP AWS Free Tier : Déployer une base de données RDS MySQL

# Objectif

Déployer une base de données MySQL sur AWS RDS en utilisant uniquement des ressources compatibles Free Tier.

# Prérequis

- Un compte AWS
- Être connecté à la console AWS
- Une instance EC2 Linux accessible en SSH (optionnel mais recommandé)

# Étape 1 : Ouvrir le service RDS

1. Aller dans :
   - AWS Console
   - Services
   - RDS

2. Cliquer sur :
   - Create database

# Étape 2 : Choisir la méthode de création

1. Sélectionner :
   - Standard create

# Étape 3 : Choisir le moteur de base de données

1. Sélectionner :
   - MySQL

2. Choisir une version récente compatible Free Tier.

# Étape 4 : Choisir le template Free Tier

1. Sélectionner :
   - Free tier

# Étape 5 : Configurer l’instance

## DB instance identifier

Exemple :

```txt
tp-mysql-rds
```

## Master username

Exemple :

```txt
admin
```

## Master password

Définir un mot de passe sécurisé.

# Étape 6 : Configurer l’instance EC2 sous-jacente

## DB instance class

Choisir :

```txt
db.t3.micro
```

ou :

```txt
db.t2.micro
```

selon disponibilité.

# Étape 7 : Configurer le stockage

1. Garder :
   - stockage SSD par défaut ;
   - taille compatible Free Tier.

2. Ne pas activer :
   - autoscaling stockage.

# Étape 8 : Configurer la connectivité

## VPC

Choisir :
- VPC par défaut.

## Public access

Choisir :

```txt
Yes
```

(pour simplifier le TP)

## VPC security group

Créer un nouveau Security Group.

# Étape 9 : Autoriser MySQL

1. Aller dans :
   - EC2
   - Security Groups

2. Ajouter une règle entrante :

| Type | Port | Source |
|---|---|---|
| MySQL/Aurora | 3306 | Votre IP |

⚠️ Ne jamais ouvrir `0.0.0.0/0` en production.

# Étape 10 : Créer la base

1. Cliquer sur :
   - Create database

2. Attendre le statut :

```txt
Available
```

# Étape 11 : Récupérer l’endpoint

1. Ouvrir la base RDS.

2. Copier :
   - endpoint ;
   - port.

Exemple :

```txt
tp-mysql-rds.xxxxxx.eu-west-3.rds.amazonaws.com
```

# Étape 12 : Installer le client MySQL

## Ubuntu / Debian

```bash
sudo apt update
sudo apt install mysql-client -y
```

# Étape 13 : Se connecter à la base

```bash
mysql -h ENDPOINT -P 3306 -u admin -p
```

Exemple :

```bash
mysql -h tp-mysql-rds.xxxxxx.eu-west-3.rds.amazonaws.com -P 3306 -u admin -p
```

# Étape 14 : Tester la base

## Afficher les bases

```sql
SHOW DATABASES;
```

## Créer une base

```sql
CREATE DATABASE demo;
```

## Utiliser la base

```sql
USE demo;
```

## Créer une table

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100)
);
```

## Ajouter des données

```sql
INSERT INTO users(name)
VALUES ('Alice');
```

## Lire les données

```sql
SELECT * FROM users;
```

# Étape 15 : Nettoyage

⚠️ Important pour éviter les coûts.

1. Aller dans :
   - RDS
   - Databases

2. Sélectionner la base.

3. Cliquer sur :
   - Delete

4. Désactiver :
   - snapshot final ;
   - rétention sauvegarde.

5. Confirmer la suppression.

# Résultat attendu

À la fin du TP :
- une base MySQL RDS fonctionne ;
- une connexion distante est opérationnelle ;
- des requêtes SQL ont été exécutées ;
- le fonctionnement managé de RDS est compris.

# Bonus possibles

- Connexion depuis une application Python
- Sauvegarde automatique
- Read replica
- Terraform RDS
- Monitoring CloudWatch
- Connexion privée via EC2
- Migration depuis Docker MySQL local

# Documentation officielle AWS

- AWS RDS :
  https://docs.aws.amazon.com/rds/

- MySQL sur RDS :
  https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MySQL.html