# TP AWS Free Tier : Déployer une base de données MySQL avec RDS

## Objectif

Créer une instance de base de données MySQL managée avec Amazon RDS, la sécuriser correctement avec Security Groups, s'y connecter depuis une instance EC2, et effectuer des opérations CRUD basiques. À la fin du TP, vous aurez une base de données MySQL opérationnelle et sécurisée.

## Compétences travaillées

- Création et configuration d'instances RDS
- Configuration de Security Groups pour bases de données
- Connexion à MySQL depuis EC2
- Gestion de bases de données relationnelles
- Bonnes pratiques de sécurité AWS
- Requêtes SQL basiques

## Architecture cible

```txt
Internet
    |
    | SSH
    v
EC2 t2.micro (client MySQL)
    |
    | MySQL port 3306 (privé)
    v
RDS MySQL db.t3.micro
    |
    +-- Base de données : entreprise
    +-- Tables : employes, departements
```

## Prérequis

- Un compte AWS actif
- Accès à AWS Console
- Connaissances SQL de base
- Un terminal SSH ou client SSH

## Durée estimée

45 minutes

## Coût

100% Free Tier compatible
- RDS MySQL db.t3.micro : 750 heures par mois gratuit
- Stockage : 20 GB inclus
- EC2 t2.micro : 750 heures par mois gratuit

# Étape 1 : Créer une instance EC2 (client)

Nous avons besoin d'une instance EC2 pour nous connecter à RDS car nous n'autoriserons pas les connexions depuis Internet.

## 1.1 Lancer une instance EC2

1. AWS Console puis EC2
2. Cliquez sur Launch instance

## 1.2 Configuration de base

Nom de l'instance :

```txt
RDS-MySQL-Client
```

Image AMI :

```txt
Amazon Linux 2023 AMI
```

Type d'instance :

```txt
t2.micro
```

## 1.3 Créer ou sélectionner une paire de clés

Option 1 : Créer une nouvelle clé

1. Cliquez sur Create new key pair
2. Nom : rds-tp-key
3. Type : RSA
4. Format : .pem
5. Téléchargez et sauvegardez la clé

Option 2 : Utiliser une clé existante

## 1.4 Configuration réseau

Network settings :

- VPC : (default)
- Subnet : No preference
- Auto-assign public IP : Enable

Security Group :

1. Create security group
2. Nom : rds-client-sg
3. Description : Security group pour client MySQL RDS

Règles :

| Type | Port | Source | Description |
|------|------|--------|-------------|
| SSH | 22 | My IP | Connexion SSH |

## 1.5 Lancer l'instance

1. Cliquez sur Launch instance
2. Attendez que l'état soit Running

## 1.6 Noter l'ID du Security Group

1. Sélectionnez votre instance EC2
2. Dans l'onglet Security, notez le Security group ID
3. Exemple : sg-0123456789abcdef0

IMPORTANT : Vous en aurez besoin pour configurer RDS.

# Étape 2 : Créer l'instance RDS MySQL

## 2.1 Accéder au service RDS

1. AWS Console
2. Recherchez RDS dans la barre de recherche
3. Cliquez sur RDS

## 2.2 Lancer la création

1. Dans le menu de gauche, cliquez sur Databases
2. Cliquez sur le bouton orange Create database

## 2.3 Choisir le moteur de base de données

Database creation method :

```txt
Standard create
```

Engine options :

```txt
MySQL
```

Version MySQL (choisissez la dernière version stable) :

```txt
MySQL 8.0.35
```

Ou la version la plus récente proposée.

## 2.4 Templates

IMPORTANT : Sélectionnez :

```txt
Free tier
```

Cette option pré-configure automatiquement plusieurs paramètres pour rester dans les limites gratuites.

## 2.5 Settings

DB instance identifier (nom unique de votre instance) :

```txt
tp-mysql-database
```

Credentials Settings :

Master username :

```txt
admin
```

Credentials management :

```txt
Self managed
```

Master password :

Choisissez un mot de passe fort. Exemple :

```txt
MotDePasse123!Secure
```

IMPORTANT : Notez ce mot de passe dans un endroit sûr, vous en aurez besoin.

Confirm password :

Retapez le même mot de passe.

## 2.6 Instance configuration

Avec le template Free tier, ces options sont déjà configurées :

DB instance class :

```txt
db.t3.micro (2 vCPUs, 1 GB RAM)
```

IMPORTANT : Ne changez pas cette valeur, c'est la seule classe éligible au Free Tier.

## 2.7 Storage

Storage type :

```txt
General Purpose SSD (gp3)
```

Allocated storage :

```txt
20 GiB
```

IMPORTANT : Ne dépassez pas 20 GB pour rester dans le Free Tier.

Storage autoscaling :

DÉCOCHEZ Enable storage autoscaling

Raison : L'autoscaling pourrait dépasser 20 GB et générer des frais.

## 2.8 Connectivity

CETTE SECTION EST CRITIQUE POUR LA SÉCURITÉ.

Virtual private cloud (VPC) :

```txt
Default VPC
```

DB subnet group :

```txt
default
```

Public access :

SÉLECTIONNEZ :

```txt
No
```

IMPORTANT : Ne jamais exposer une base de données directement sur Internet.

VPC security group :

Option 1 : Créer un nouveau Security Group

1. Sélectionnez Create new
2. New VPC security group name :

```txt
rds-mysql-sg
```

Option 2 : Utiliser un existant (si vous en avez déjà un)

Availability Zone :

```txt
No preference
```

## 2.9 Database authentication

Laissez :

```txt
Password authentication
```

## 2.10 Monitoring

Enhanced monitoring :

DÉCOCHEZ Enable Enhanced monitoring

Raison : Cette option génère des coûts supplémentaires via CloudWatch.

## 2.11 Additional configuration

Développez cette section.

Initial database name :

```txt
entreprise
```

IMPORTANT : Si vous ne spécifiez pas ce nom, aucune base par défaut ne sera créée.

DB parameter group :

```txt
default.mysql8.0
```

Backup :

Enable automated backups : COCHEZ (recommandé)

Backup retention period :

```txt
7 days
```

Backup window :

```txt
No preference
```

Maintenance :

Enable auto minor version upgrade : COCHEZ (recommandé)

Maintenance window :

```txt
No preference
```

Deletion protection :

DÉCOCHEZ Enable deletion protection

Raison : Pour faciliter le nettoyage après le TP.

## 2.12 Estimation des coûts

Vérifiez en bas de page :

```txt
Estimated monthly costs: $0.00 USD (Free tier)
```

Si un coût apparaît, vérifiez :
- Instance class : db.t3.micro
- Storage : 20 GB maximum
- Enhanced monitoring : désactivé

## 2.13 Créer la base de données

1. Cliquez sur Create database

2. Vous verrez un message :

```txt
Creating database tp-mysql-database
```

3. Attendez que le statut passe à Available

Temps d'attente : 5 à 10 minutes

Vous pouvez suivre la progression dans la liste des bases de données.

# Étape 3 : Configurer les Security Groups

Pendant que RDS se crée, configurons la sécurité.

## 3.1 Identifier le Security Group RDS

1. Dans RDS, cliquez sur votre base de données tp-mysql-database
2. Dans l'onglet Connectivity & security
3. Notez le Security group

Exemple : rds-mysql-sg (sg-0987654321fedcba0)

## 3.2 Modifier le Security Group RDS

1. AWS Console puis EC2
2. Menu de gauche : Security Groups
3. Cherchez et cliquez sur rds-mysql-sg

## 3.3 Ajouter une règle entrante

1. Onglet Inbound rules
2. Cliquez sur Edit inbound rules
3. Cliquez sur Add rule

Configuration de la règle :

| Type | Protocol | Port range | Source | Description |
|------|----------|------------|--------|-------------|
| MySQL/Aurora | TCP | 3306 | Custom | Accès depuis EC2 |

Pour le champ Source, IMPORTANT :

1. Sélectionnez Custom
2. Dans le champ texte, entrez le Security Group ID de votre EC2

Exemple :

```txt
sg-0123456789abcdef0
```

Ou tapez les premiers caractères et sélectionnez dans la liste.

Description :

```txt
MySQL access from EC2 client
```

3. Cliquez sur Save rules

## 3.4 Vérification de sécurité

Le Security Group RDS doit avoir :

Inbound rules :

```txt
Type: MySQL/Aurora
Port: 3306
Source: sg-XXXXXXXXX (Security Group de votre EC2)
```

Outbound rules :

```txt
Type: All traffic
Destination: 0.0.0.0/0
```

IMPORTANT : JAMAIS de règle MySQL avec source 0.0.0.0/0 dans les inbound rules.

# Étape 4 : Récupérer l'endpoint RDS

## 4.1 Vérifier que RDS est disponible

1. AWS Console puis RDS puis Databases
2. Attendez que le statut soit :

```txt
Available
```

## 4.2 Récupérer l'endpoint

1. Cliquez sur tp-mysql-database
2. Dans l'onglet Connectivity & security
3. Copiez l'Endpoint

Exemple :

```txt
tp-mysql-database.c9abc1d2efgh.eu-west-3.rds.amazonaws.com
```

IMPORTANT : Notez cet endpoint, vous en aurez besoin pour la connexion.

Port :

```txt
3306
```

# Étape 5 : Se connecter à l'instance EC2

## 5.1 Récupérer l'IP publique de EC2

1. AWS Console puis EC2 puis Instances
2. Sélectionnez RDS-MySQL-Client
3. Copiez Public IPv4 address

Exemple :

```txt
54.123.45.67
```

## 5.2 Se connecter en SSH

Depuis votre terminal local :

```bash
ssh -i rds-tp-key.pem ec2-user@54.123.45.67
```

Remplacez :
- rds-tp-key.pem par le chemin vers votre clé
- 54.123.45.67 par votre IP publique

Si erreur de permissions sur la clé :

```bash
chmod 400 rds-tp-key.pem
```

Première connexion :

```txt
Are you sure you want to continue connecting (yes/no)?
```

Tapez : yes

# Étape 6 : Installer le client MySQL sur EC2

## 6.1 Mettre à jour le système

```bash
sudo dnf update -y
```

## 6.2 Installer MySQL client

```bash
sudo dnf install mariadb105 -y
```

Note : Sur Amazon Linux 2023, le package mariadb105 fournit le client mysql compatible.

## 6.3 Vérifier l'installation

```bash
mysql --version
```

Résultat attendu :

```txt
mysql  Ver 15.1 Distrib 10.5.x-MariaDB
```

# Étape 7 : Se connecter à RDS MySQL

## 7.1 Commande de connexion

```bash
mysql -h ENDPOINT_RDS -P 3306 -u admin -p
```

Remplacez ENDPOINT_RDS par votre endpoint complet.

Exemple complet :

```bash
mysql -h tp-mysql-database.c9abc1d2efgh.eu-west-3.rds.amazonaws.com -P 3306 -u admin -p
```

Détail des paramètres :
- -h : hostname (endpoint RDS)
- -P : port (3306)
- -u : username (admin)
- -p : demande le mot de passe

## 7.2 Entrer le mot de passe

```txt
Enter password:
```

Tapez le mot de passe que vous avez défini à l'étape 2.5.

## 7.3 Connexion réussie

Vous devriez voir :

```txt
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 10
Server version: 8.0.35 Source distribution

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]>
```

Si vous voyez le prompt MySQL [(none)]>, c'est bon !

## 7.4 Problèmes de connexion possibles

### Erreur : Can't connect to MySQL server

Causes :
1. Endpoint incorrect
2. Security Group mal configuré
3. RDS pas encore disponible

Solutions :
1. Vérifiez l'endpoint
2. Vérifiez les Security Groups (étape 3)
3. Attendez que RDS soit "Available"

### Erreur : Access denied for user

Cause : Mauvais mot de passe

Solution : Vérifiez le mot de passe

### Erreur : Host is not allowed to connect

Cause : Security Group ne permet pas la connexion depuis EC2

Solution : Ajoutez le Security Group EC2 dans les inbound rules de RDS (étape 3.3)

# Étape 8 : Créer la structure de base de données

## 8.1 Vérifier la base de données existante

```sql
SHOW DATABASES;
```

Résultat :

```txt
+--------------------+
| Database           |
+--------------------+
| entreprise         |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
```

La base entreprise existe car nous l'avons spécifiée lors de la création.

## 8.2 Utiliser la base de données

```sql
USE entreprise;
```

Résultat :

```txt
Database changed
MySQL [entreprise]>
```

## 8.3 Créer la table departements

```sql
CREATE TABLE departements (
    id_departement INT PRIMARY KEY AUTO_INCREMENT,
    nom_departement VARCHAR(100) NOT NULL,
    localisation VARCHAR(100),
    budget DECIMAL(12, 2),
    date_creation DATE
);
```

Vérifier :

```sql
DESCRIBE departements;
```

Résultat :

```txt
+-----------------+---------------+------+-----+---------+----------------+
| Field           | Type          | Null | Key | Default | Extra          |
+-----------------+---------------+------+-----+---------+----------------+
| id_departement  | int           | NO   | PRI | NULL    | auto_increment |
| nom_departement | varchar(100)  | NO   |     | NULL    |                |
| localisation    | varchar(100)  | YES  |     | NULL    |                |
| budget          | decimal(12,2) | YES  |     | NULL    |                |
| date_creation   | date          | YES  |     | NULL    |                |
+-----------------+---------------+------+-----+---------+----------------+
```

## 8.4 Créer la table employes

```sql
CREATE TABLE employes (
    id_employe INT PRIMARY KEY AUTO_INCREMENT,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    telephone VARCHAR(20),
    date_embauche DATE NOT NULL,
    poste VARCHAR(100),
    salaire DECIMAL(10, 2),
    id_departement INT,
    FOREIGN KEY (id_departement) REFERENCES departements(id_departement)
);
```

Vérifier :

```sql
DESCRIBE employes;
```

Résultat :

```txt
+----------------+---------------+------+-----+---------+----------------+
| Field          | Type          | Null | Key | Default | Extra          |
+----------------+---------------+------+-----+---------+----------------+
| id_employe     | int           | NO   | PRI | NULL    | auto_increment |
| nom            | varchar(50)   | NO   |     | NULL    |                |
| prenom         | varchar(50)   | NO   |     | NULL    |                |
| email          | varchar(100)  | NO   | UNI | NULL    |                |
| telephone      | varchar(20)   | YES  |     | NULL    |                |
| date_embauche  | date          | NO   |     | NULL    |                |
| poste          | varchar(100)  | YES  |     | NULL    |                |
| salaire        | decimal(10,2) | YES  |     | NULL    |                |
| id_departement | int           | YES  | MUL | NULL    |                |
+----------------+---------------+------+-----+---------+----------------+
```

## 8.5 Vérifier les tables créées

```sql
SHOW TABLES;
```

Résultat :

```txt
+----------------------+
| Tables_in_entreprise |
+----------------------+
| departements         |
| employes             |
+----------------------+
```

# Étape 9 : Insérer des données

## 9.1 Insérer des départements

```sql
INSERT INTO departements (nom_departement, localisation, budget, date_creation) VALUES
('Informatique', 'Paris', 500000.00, '2020-01-15'),
('Ressources Humaines', 'Lyon', 250000.00, '2020-02-01'),
('Marketing', 'Marseille', 300000.00, '2020-03-10'),
('Finance', 'Paris', 450000.00, '2020-01-20'),
('Recherche et Développement', 'Toulouse', 600000.00, '2020-04-05');
```

Résultat :

```txt
Query OK, 5 rows affected (0.01 sec)
Records: 5  Duplicates: 0  Warnings: 0
```

## 9.2 Vérifier les départements

```sql
SELECT * FROM departements;
```

Résultat :

```txt
+----------------+----------------------------+--------------+-----------+---------------+
| id_departement | nom_departement            | localisation | budget    | date_creation |
+----------------+----------------------------+--------------+-----------+---------------+
|              1 | Informatique               | Paris        | 500000.00 | 2020-01-15    |
|              2 | Ressources Humaines        | Lyon         | 250000.00 | 2020-02-01    |
|              3 | Marketing                  | Marseille    | 300000.00 | 2020-03-10    |
|              4 | Finance                    | Paris        | 450000.00 | 2020-01-20    |
|              5 | Recherche et Développement | Toulouse     | 600000.00 | 2020-04-05    |
+----------------+----------------------------+--------------+-----------+---------------+
```

## 9.3 Insérer des employés

```sql
INSERT INTO employes (nom, prenom, email, telephone, date_embauche, poste, salaire, id_departement) VALUES
('Dupont', 'Jean', 'jean.dupont@entreprise.com', '0601020304', '2021-03-15', 'Développeur Senior', 55000.00, 1),
('Martin', 'Sophie', 'sophie.martin@entreprise.com', '0602030405', '2021-06-01', 'Responsable RH', 48000.00, 2),
('Bernard', 'Luc', 'luc.bernard@entreprise.com', '0603040506', '2021-09-10', 'Chef de projet Marketing', 52000.00, 3),
('Dubois', 'Marie', 'marie.dubois@entreprise.com', '0604050607', '2022-01-20', 'Analyste Financier', 46000.00, 4),
('Thomas', 'Pierre', 'pierre.thomas@entreprise.com', '0605060708', '2022-04-05', 'Ingénieur R&D', 58000.00, 5),
('Petit', 'Claire', 'claire.petit@entreprise.com', '0606070809', '2022-07-15', 'Développeur Junior', 38000.00, 1),
('Robert', 'Paul', 'paul.robert@entreprise.com', '0607080910', '2022-10-01', 'Assistant RH', 32000.00, 2),
('Richard', 'Emma', 'emma.richard@entreprise.com', '0608091011', '2023-01-10', 'Community Manager', 36000.00, 3),
('Durand', 'Lucas', 'lucas.durand@entreprise.com', '0609101112', '2023-03-20', 'Contrôleur de Gestion', 42000.00, 4),
('Leroy', 'Julie', 'julie.leroy@entreprise.com', '0610111213', '2023-06-05', 'Chercheur', 54000.00, 5);
```

Résultat :

```txt
Query OK, 10 rows affected (0.01 sec)
Records: 10  Duplicates: 0  Warnings: 0
```

## 9.4 Vérifier les employés

```sql
SELECT * FROM employes;
```

Résultat : Une table avec 10 employés.

# Étape 10 : Requêtes SQL pratiques

## 10.1 Lister tous les employés avec leur département

```sql
SELECT 
    e.nom,
    e.prenom,
    e.poste,
    e.salaire,
    d.nom_departement
FROM employes e
INNER JOIN departements d ON e.id_departement = d.id_departement
ORDER BY e.nom;
```

## 10.2 Calculer le salaire moyen par département

```sql
SELECT 
    d.nom_departement,
    COUNT(e.id_employe) AS nombre_employes,
    AVG(e.salaire) AS salaire_moyen,
    MIN(e.salaire) AS salaire_min,
    MAX(e.salaire) AS salaire_max
FROM departements d
LEFT JOIN employes e ON d.id_departement = e.id_departement
GROUP BY d.nom_departement
ORDER BY salaire_moyen DESC;
```

## 10.3 Trouver les employés embauchés en 2023

```sql
SELECT nom, prenom, poste, date_embauche
FROM employes
WHERE YEAR(date_embauche) = 2023
ORDER BY date_embauche;
```

## 10.4 Employés gagnant plus de 50000 euros

```sql
SELECT nom, prenom, poste, salaire
FROM employes
WHERE salaire > 50000
ORDER BY salaire DESC;
```

## 10.5 Budget total par localisation

```sql
SELECT 
    localisation,
    COUNT(*) AS nombre_departements,
    SUM(budget) AS budget_total
FROM departements
GROUP BY localisation
ORDER BY budget_total DESC;
```

## 10.6 Rechercher un employé par email

```sql
SELECT * FROM employes
WHERE email = 'jean.dupont@entreprise.com';
```

## 10.7 Mettre à jour un salaire

```sql
UPDATE employes
SET salaire = 60000.00
WHERE email = 'jean.dupont@entreprise.com';
```

Vérifier :

```sql
SELECT nom, prenom, salaire 
FROM employes 
WHERE email = 'jean.dupont@entreprise.com';
```

## 10.8 Ajouter un nouvel employé

```sql
INSERT INTO employes (nom, prenom, email, telephone, date_embauche, poste, salaire, id_departement)
VALUES ('Nouveau', 'Stagiaire', 'stagiaire@entreprise.com', '0611121314', '2024-01-15', 'Stagiaire Dev', 25000.00, 1);
```

## 10.9 Supprimer un employé

```sql
DELETE FROM employes
WHERE email = 'stagiaire@entreprise.com';
```

## 10.10 Compter les employés par département

```sql
SELECT 
    d.nom_departement,
    COUNT(e.id_employe) AS nombre_employes
FROM departements d
LEFT JOIN employes e ON d.id_departement = e.id_departement
GROUP BY d.nom_departement
ORDER BY nombre_employes DESC;
```

# Étape 11 : Sauvegarder et exporter les données

## 11.1 Exporter la structure et les données

Depuis EC2, créez un dump de la base :

```bash
mysqldump -h ENDPOINT_RDS -P 3306 -u admin -p entreprise > backup_entreprise.sql
```

Entrez le mot de passe quand demandé.

## 11.2 Vérifier le fichier créé

```bash
ls -lh backup_entreprise.sql
```

Vous devriez voir un fichier de quelques Ko.

## 11.3 Consulter le contenu du dump

```bash
head -n 50 backup_entreprise.sql
```

Vous verrez les commandes SQL CREATE TABLE et INSERT.

## 11.4 Télécharger le backup localement (optionnel)

Depuis votre ordinateur local :

```bash
scp -i rds-tp-key.pem ec2-user@IP_PUBLIQUE_EC2:/home/ec2-user/backup_entreprise.sql .
```

# Étape 12 : Surveiller RDS

## 12.1 Métriques de base

1. AWS Console puis RDS puis Databases
2. Cliquez sur tp-mysql-database
3. Onglet Monitoring

Métriques disponibles :
- CPU Utilization
- Database Connections
- Free Storage Space
- Read IOPS / Write IOPS
- Network Throughput

## 12.2 CloudWatch Logs (optionnel)

Pour activer les logs :

1. Cliquez sur Modify
2. Section Log exports
3. Cochez :
   - Error log
   - Slow query log
   - General log
4. Cliquez sur Continue puis Modify DB instance

Les logs seront disponibles dans CloudWatch Logs.

# Récapitulatif

## Ce que vous avez appris

1. Créer une instance RDS MySQL en respectant le Free Tier
2. Configurer correctement les Security Groups pour sécuriser RDS
3. Se connecter à RDS depuis EC2 (et non depuis Internet)
4. Créer des tables avec contraintes et relations
5. Effectuer des opérations CRUD (Create, Read, Update, Delete)
6. Écrire des requêtes SQL avec jointures et agrégations
7. Exporter et sauvegarder une base de données
8. Surveiller les métriques RDS

## Ressources créées

| Ressource | Nom | Type | Coût Free Tier |
|-----------|-----|------|----------------|
| Instance RDS | tp-mysql-database | db.t3.micro | 750h/mois |
| Stockage RDS | 20 GB | gp3 | 20 GB inclus |
| Instance EC2 | RDS-MySQL-Client | t2.micro | 750h/mois |
| Security Groups | rds-mysql-sg, rds-client-sg | Gratuit | Inclus |

## Limites du Free Tier RDS

- Instance : db.t3.micro uniquement
- Heures : 750 heures par mois (1 instance 24/7)
- Stockage : 20 GB maximum
- Sauvegardes : 20 GB inclus
- Durée : 12 mois après inscription AWS

## Bonnes pratiques appliquées

1. RDS n'est PAS accessible depuis Internet (Public access: No)
2. Security Group restreint aux connexions depuis EC2 uniquement
3. Mot de passe fort pour l'utilisateur admin
4. Backups automatiques activés
5. Storage autoscaling désactivé pour contrôler les coûts
6. Enhanced monitoring désactivé (coûts supplémentaires)

# BONUS : Aller plus loin

## Bonus 1 : Créer un utilisateur applicatif

Ne jamais utiliser le compte admin en production. Créez un utilisateur avec privilèges limités :

```sql
CREATE USER 'app_user'@'%' IDENTIFIED BY 'MotDePasseApp123!';
GRANT SELECT, INSERT, UPDATE, DELETE ON entreprise.* TO 'app_user'@'%';
FLUSH PRIVILEGES;
```

Tester la connexion :

```bash
mysql -h ENDPOINT_RDS -u app_user -p entreprise
```

## Bonus 2 : Activer le chiffrement au repos

Pour une nouvelle instance RDS avec chiffrement :

1. Lors de la création, section Encryption
2. Enable encryption : COCHÉ
3. AWS KMS key : (default) aws/rds

Note : Impossible d'activer le chiffrement sur une instance existante. Il faut recréer.

## Bonus 3 : Configurer Multi-AZ (Hors Free Tier)

Pour la haute disponibilité :

1. Modify DB instance
2. Multi-AZ deployment : Enable
3. Apply immediately

ATTENTION : Multi-AZ double le coût car il crée une instance de secours.

## Bonus 4 : Créer un Read Replica (Hors Free Tier)

Pour répartir les lectures :

1. Sélectionnez votre instance
2. Actions puis Create read replica
3. Configurez la région et l'instance

ATTENTION : Les Read Replicas génèrent des coûts supplémentaires.

## Bonus 5 : Se connecter depuis une application

Exemple avec Python :

```python
import pymysql

connection = pymysql.connect(
    host='tp-mysql-database.c9abc1d2efgh.eu-west-3.rds.amazonaws.com',
    user='admin',
    password='MotDePasse123!Secure',
    database='entreprise',
    port=3306
)

try:
    with connection.cursor() as cursor:
        sql = "SELECT nom, prenom, poste FROM employes WHERE id_departement = %s"
        cursor.execute(sql, (1,))
        results = cursor.fetchall()
        
        for row in results:
            print(f"{row[0]} {row[1]} - {row[2]}")
finally:
    connection.close()
```

Exemple avec Node.js :

```javascript
const mysql = require('mysql2');

const connection = mysql.createConnection({
    host: 'tp-mysql-database.c9abc1d2efgh.eu-west-3.rds.amazonaws.com',
    user: 'admin',
    password: 'MotDePasse123!Secure',
    database: 'entreprise',
    port: 3306
});

connection.connect((err) => {
    if (err) {
        console.error('Erreur de connexion:', err);
        return;
    }
    
    console.log('Connecté à RDS MySQL');
    
    connection.query('SELECT * FROM employes LIMIT 5', (error, results) => {
        if (error) throw error;
        console.log(results);
        connection.end();
    });
});
```

## Bonus 6 : Restaurer depuis un snapshot

Pour créer une copie de votre base :

1. RDS puis Databases
2. Sélectionnez votre instance
3. Actions puis Take snapshot
4. Donnez un nom : tp-mysql-snapshot-2026-05-19
5. Attendez la création

Pour restaurer :

1. RDS puis Snapshots
2. Sélectionnez votre snapshot
3. Actions puis Restore snapshot
4. Configurez la nouvelle instance

## Bonus 7 : Paramètres MySQL personnalisés

Créer un Parameter Group personnalisé :

1. RDS puis Parameter groups
2. Create parameter group
3. Famille : mysql8.0
4. Nom : custom-mysql-params

Modifier des paramètres :

1. Sélectionnez le parameter group
2. Edit parameters
3. Cherchez max_connections
4. Changez la valeur (ex: 200)
5. Save changes

Appliquer à l'instance :

1. Modify DB instance
2. DB parameter group : custom-mysql-params
3. Apply immediately

## Bonus 8 : Automatiser les backups vers S3

Export vers S3 (disponible pour MySQL 8.0.28+) :

1. Créez un bucket S3
2. Créez un rôle IAM avec permissions RDS et S3
3. RDS puis votre instance puis Actions
4. Export to Amazon S3
5. Choisissez le bucket

# Nettoyage : Supprimer les ressources

Pour éviter des frais après expiration du Free Tier :

## 1. Supprimer l'instance RDS

1. AWS Console puis RDS puis Databases
2. Sélectionnez tp-mysql-database
3. Actions puis Delete

Options importantes :

- Create final snapshot : NON (décochez)
- I acknowledge... : COCHEZ

4. Tapez delete me dans le champ de confirmation
5. Cliquez sur Delete

Temps de suppression : 5-10 minutes

## 2. Supprimer les snapshots (si existants)

1. RDS puis Snapshots
2. Sélectionnez tous les snapshots de tp-mysql-database
3. Actions puis Delete snapshot

## 3. Terminer l'instance EC2

1. AWS Console puis EC2 puis Instances
2. Sélectionnez RDS-MySQL-Client
3. Instance state puis Terminate instance
4. Confirmez

## 4. Supprimer les Security Groups

1. EC2 puis Security Groups
2. Sélectionnez rds-mysql-sg
3. Actions puis Delete security group
4. Confirmez

Répétez pour rds-client-sg

Note : Supprimez d'abord l'instance RDS, sinon le Security Group sera toujours utilisé.

## 5. Supprimer la paire de clés (optionnel)

1. EC2 puis Key Pairs
2. Sélectionnez rds-tp-key
3. Actions puis Delete

# Comparaison : RDS vs EC2 avec MySQL

| Critère | RDS MySQL | EC2 + MySQL manuel |
|---------|-----------|-------------------|
| Installation | Automatique | Manuelle |
| Backups | Automatiques | À configurer |
| Patches | Automatiques | Manuels |
| Haute dispo | Multi-AZ en 1 clic | Configuration complexe |
| Monitoring | CloudWatch intégré | À configurer |
| Scalabilité | Vertical facile | Redémarrage nécessaire |
| Coût | Légèrement plus cher | Moins cher |
| Maintenance | AWS s'en charge | Vous gérez tout |
| Free Tier | 750h db.t3.micro | 750h t2.micro |

## Quand utiliser RDS ?

- Applications en production
- Besoin de backups fiables
- Pas d'expertise DBA dans l'équipe
- Haute disponibilité requise
- Moins de contrôle acceptable

## Quand utiliser EC2 + MySQL ?

- Besoin de contrôle total
- Configurations MySQL très spécifiques
- Optimisations système nécessaires
- Budget très serré
- Expertise DBA disponible

# Documentation officielle

- RDS MySQL :
  https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MySQL.html

- RDS Security Groups :
  https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html

- RDS Backups :
  https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html

- RDS Free Tier :
  https://aws.amazon.com/rds/free/

# Points clés à retenir

1. RDS est un service managé : AWS gère l'infrastructure et la maintenance
2. db.t3.micro est la seule classe éligible au Free Tier
3. Ne JAMAIS exposer RDS sur Internet (Public access: No)
4. Toujours utiliser un Security Group restrictif (connexions depuis EC2 uniquement)
5. Les backups automatiques sont inclus dans le Free Tier
6. Storage autoscaling peut dépasser 20 GB et générer des frais
7. Enhanced monitoring génère des coûts CloudWatch supplémentaires
8. Multi-AZ et Read Replicas sont hors Free Tier
9. Les snapshots manuels persistent même après suppression de l'instance
10. Pour se connecter : mysql -h ENDPOINT -P 3306 -u admin -p