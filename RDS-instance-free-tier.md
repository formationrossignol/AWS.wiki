# TP AWS Free Tier : Déployer une base de données RDS MySQL

# Objectif

Déployer une base de données MySQL sur AWS RDS en utilisant uniquement les ressources compatibles Free Tier.

---

# Prérequis

- Un compte AWS
- Être connecté à la console AWS
- Posséder une instance EC2 Linux accessible en SSH (optionnel mais recommandé)

---

# Étape 1 : Ouvrir le service RDS

1. Aller dans :
   - AWS Console
   - Services
   - RDS

2. Cliquer sur :
   - **Create database**

---

# Étape 2 : Choisir la méthode de création

1. Sélectionner :
   - **Standard create**

---

# Étape 3 : Choisir le moteur de base de données

1. Sélectionner :
   - **MySQL**

2. Choisir une version récente compatible Free Tier.

---

# Étape 4 : Choisir le template Free Tier

1. Sélectionner :
   - **Free tier**

---

# Étape 5 : Configurer l’instance

## DB instance identifier

Exemple :
```txt
tp-mysql-rds