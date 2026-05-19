# TP AWS Free Tier : Automatiser le déploiement d'un serveur web avec EC2 User Data

## Objectif

Lancer une instance EC2 qui se configure automatiquement au démarrage grâce à un script User Data. À la fin du TP, vous aurez un serveur web Apache opérationnel sans aucune intervention manuelle après le lancement.

## Compétences travaillées

- Lancement d'instances EC2
- Scripts d'initialisation (User Data)
- Installation automatique de packages
- Configuration système Linux
- Security Groups
- Déploiement automatisé

## Architecture cible

```txt
Internet
    |
    | HTTP (port 80)
    v
EC2 t2.micro (Amazon Linux 2023)
    |
    | User Data exécuté au boot
    v
Apache + PHP installés automatiquement
Page web de démonstration
```

## Prérequis

- Un compte AWS actif
- Accès à AWS Console
- Navigateur web

## Durée estimée

45 minutes

## Coût

100% Free Tier compatible
- EC2 t2.micro : 750 heures/mois gratuit
- Pas de stockage additionnel

# Étape 1 : Préparer le script User Data

Avant de lancer l'instance, préparez ce script dans un éditeur de texte.

## Script User Data complet

```bash
#!/bin/bash

# Mise à jour du système
dnf update -y

# Installation Apache et PHP
dnf install -y httpd php

# Démarrage automatique d'Apache
systemctl start httpd
systemctl enable httpd

# Création de la page web de démonstration
cat > /var/www/html/index.php << 'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TP AWS EC2 User Data</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .container {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            padding: 40px;
            max-width: 800px;
            width: 100%;
        }
        
        h1 {
            color: #667eea;
            margin-bottom: 30px;
            text-align: center;
            font-size: 2.5em;
        }
        
        .status {
            background: #d4edda;
            border: 2px solid #28a745;
            border-radius: 10px;
            padding: 20px;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .status h2 {
            color: #155724;
            margin-bottom: 10px;
        }
        
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        
        .info-card {
            background: #f8f9fa;
            border-left: 4px solid #667eea;
            padding: 20px;
            border-radius: 8px;
        }
        
        .info-card h3 {
            color: #667eea;
            margin-bottom: 10px;
            font-size: 1.1em;
        }
        
        .info-card p {
            color: #495057;
            font-size: 0.95em;
            line-height: 1.6;
        }
        
        .badge {
            display: inline-block;
            background: #667eea;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9em;
            margin-top: 10px;
        }
        
        footer {
            text-align: center;
            margin-top: 30px;
            color: #6c757d;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>TP AWS EC2 User Data</h1>
        
        <div class="status">
            <h2>Serveur déployé avec succès</h2>
            <p>Le script User Data s'est exécuté correctement au démarrage de l'instance.</p>
        </div>
        
        <div class="info-grid">
            <div class="info-card">
                <h3>Système d'exploitation</h3>
                <p><?php echo php_uname('s') . ' ' . php_uname('r'); ?></p>
                <span class="badge"><?php echo php_uname('m'); ?></span>
            </div>
            
            <div class="info-card">
                <h3>Serveur Web</h3>
                <p><?php echo apache_get_version(); ?></p>
                <span class="badge">Apache</span>
            </div>
            
            <div class="info-card">
                <h3>Version PHP</h3>
                <p>PHP <?php echo phpversion(); ?></p>
                <span class="badge">Actif</span>
            </div>
            
            <div class="info-card">
                <h3>Date et heure serveur</h3>
                <p><?php echo date('d/m/Y H:i:s'); ?></p>
                <span class="badge">UTC</span>
            </div>
            
            <div class="info-card">
                <h3>Adresse IP du serveur</h3>
                <p><?php echo $_SERVER['SERVER_ADDR']; ?></p>
                <span class="badge">Privée</span>
            </div>
            
            <div class="info-card">
                <h3>Votre adresse IP</h3>
                <p><?php echo $_SERVER['REMOTE_ADDR']; ?></p>
                <span class="badge">Publique</span>
            </div>
        </div>
        
        <footer>
            <p><strong>Instance EC2 provisionnée automatiquement</strong></p>
            <p>Formation AWS - Free Tier Compatible</p>
        </footer>
    </div>
</body>
</html>
EOF

# Permissions correctes
chown -R apache:apache /var/www/html/
chmod -R 755 /var/www/html/

# Créer un fichier de log pour confirmer l'exécution
echo "User Data exécuté avec succès le $(date)" > /var/log/userdata-success.log
```

## Ce que fait ce script

1. Met à jour tous les packages système
2. Installe Apache (httpd) et PHP
3. Configure Apache pour démarrer automatiquement au boot
4. Crée une page web PHP dynamique qui affiche les infos système
5. Définit les permissions correctes
6. Crée un log de confirmation

# Étape 2 : Lancer l'instance EC2

## 2.1 Accéder à la console EC2

1. Connectez-vous à AWS Console
2. Recherchez EC2 dans la barre de recherche
3. Cliquez sur EC2

## 2.2 Lancer une nouvelle instance

1. Cliquez sur le bouton orange Launch instance

## 2.3 Configurer les paramètres de base

### Nom de l'instance

```txt
TP-UserData-WebServer
```

### Image (AMI)

Sélectionnez :

```txt
Amazon Linux 2023 AMI
```

IMPORTANT : Vérifiez que "Free tier eligible" est affiché.

### Type d'instance

Sélectionnez :

```txt
t2.micro
```

Free Tier : 750 heures/mois

## 2.4 Configurer la paire de clés

### Option 1 : Créer une nouvelle clé

1. Cliquez sur Create new key pair
2. Nom de la clé :

```txt
tp-userdata-key
```

3. Type de clé : RSA
4. Format : .pem (Linux/Mac) ou .ppk (Windows/PuTTY)
5. Cliquez sur Create key pair
6. Sauvegardez le fichier téléchargé en lieu sûr

### Option 2 : Utiliser une clé existante

Sélectionnez une paire de clés existante dans la liste.

Note : La clé n'est pas nécessaire pour ce TP car on n'accédera pas en SSH, mais AWS l'exige.

## 2.5 Configurer le Security Group

### Paramètres réseau

1. Cliquez sur Edit à côté de "Network settings"

2. Laissez les valeurs par défaut pour :
   - VPC : (default)
   - Subnet : No preference
   - Auto-assign public IP : Enable

3. Firewall (security groups) : Create security group

### Nom du Security Group

```txt
tp-userdata-sg
```

### Description

```txt
Security group pour TP User Data - HTTP uniquement
```

### Règles de sécurité

Configurez 2 règles :

| Type | Protocole | Port | Source | Description |
|------|-----------|------|---------|-------------|
| SSH | TCP | 22 | My IP | Connexion SSH (optionnel) |
| HTTP | TCP | 80 | 0.0.0.0/0 | Accès web public |

Explication :
- SSH (22) : Pour vous connecter si besoin (optionnel pour ce TP)
- HTTP (80) : Obligatoire pour accéder au serveur web depuis Internet

## 2.6 Configurer le stockage

Laissez les valeurs par défaut :

```txt
Volume 1 (root) : 8 GiB gp3
```

Free Tier : 30 GB de stockage EBS inclus

## 2.7 ÉTAPE CRITIQUE : Ajouter le User Data

1. Développez la section Advanced details (tout en bas)

2. Scrollez jusqu'à trouver User data

3. Collez le script User Data préparé à l'étape 1 dans le champ de texte

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd php
# ... (le script complet)
```

IMPORTANT : 
- Ne modifiez pas le script
- Vérifiez que la première ligne est #!/bin/bash
- Assurez-vous qu'il n'y a pas d'espaces avant #!/bin/bash

## 2.8 Résumé et lancement

1. Dans le panneau de droite Summary, vérifiez :
   - Instance type : t2.micro
   - AMI : Amazon Linux 2023
   - Security groups : tp-userdata-sg (HTTP ouvert)
   - User data : Configuré

2. Cliquez sur Launch instance

# Étape 3 : Attendre le démarrage

## 3.1 Accéder à la liste des instances

1. Cliquez sur View all instances
2. Ou allez dans EC2 Dashboard puis Instances

## 3.2 Surveiller le statut

Attendez que l'instance passe par ces états :

```txt
Pending puis Running
```

Vérifiez également :

```txt
Instance state : Running
Status checks : 2/2 checks passed
```

Temps d'attente : 2-3 minutes

Astuce : Le User Data s'exécute après que l'instance soit "Running", donc attendez encore 1-2 minutes supplémentaires pour que Apache soit complètement installé et configuré.

# Étape 4 : Tester le serveur web

## 4.1 Récupérer l'IP publique

1. Sélectionnez votre instance dans la liste
2. Dans le panneau Details en bas, copiez :

```txt
Public IPv4 address
```

Exemple :

```txt
54.123.45.67
```

## 4.2 Accéder au serveur web

Ouvrez votre navigateur et accédez à :

```txt
http://VOTRE_IP_PUBLIQUE
```

Exemple complet :

```txt
http://54.123.45.67
```

IMPORTANT : Utilisez http:// et NON https://

## 4.3 Résultat attendu

Vous devriez voir une page web stylisée avec :
- Un titre "TP AWS EC2 User Data"
- Un message de succès en vert
- 6 cartes d'information affichant :
  - Système d'exploitation
  - Version Apache
  - Version PHP
  - Date/heure du serveur
  - IP privée du serveur
  - Votre IP publique

## 4.4 Que faire si ça ne fonctionne pas ?

### Problème 1 : "Site inaccessible"

Causes possibles :

1. L'instance n'est pas encore complètement démarrée
   - Solution : Attendez 2-3 minutes de plus
   
2. Security Group mal configuré
   - Solution : Vérifiez que le port 80 est ouvert pour 0.0.0.0/0

3. Mauvaise URL
   - Solution : Vérifiez que vous utilisez http:// et non https://

### Problème 2 : Page blanche ou erreur 403

Cause : Le script User Data n'a pas fini de s'exécuter

Solution : 
1. Connectez-vous en SSH (voir étape bonus)
2. Vérifiez les logs :

```bash
sudo cat /var/log/cloud-init-output.log
sudo cat /var/log/userdata-success.log
```

# Étape 5 : Vérifier l'exécution du User Data

## 5.1 Connexion SSH (optionnel)

Si vous voulez vérifier que le script s'est bien exécuté :

```bash
ssh -i tp-userdata-key.pem ec2-user@VOTRE_IP_PUBLIQUE
```

## 5.2 Vérifier les services

```bash
# Vérifier qu'Apache tourne
sudo systemctl status httpd

# Vérifier PHP
php -v

# Vérifier le log de confirmation
cat /var/log/userdata-success.log
```

Résultat attendu :

```txt
httpd.service - The Apache HTTP Server
   Loaded: loaded
   Active: active (running)

PHP 8.1.x

User Data exécuté avec succès le Mon May 19 10:23:45 UTC 2026
```

## 5.3 Consulter les logs complets du User Data

```bash
sudo cat /var/log/cloud-init-output.log
```

Ce fichier contient toute la sortie de votre script User Data.

# Récapitulatif

## Ce que vous avez appris

1. Automatiser le déploiement d'une instance EC2
2. Utiliser le User Data pour l'initialisation automatique
3. Installer et configurer Apache + PHP sans intervention manuelle
4. Configurer correctement les Security Groups
5. Déployer une application web complète en quelques clics

## Ressources créées

| Ressource | Nom | Type | Coût Free Tier |
|-----------|-----|------|----------------|
| Instance EC2 | TP-UserData-WebServer | t2.micro | 750h/mois |
| Security Group | tp-userdata-sg | Firewall | Gratuit |
| Volume EBS | - | 8 GB | 30 GB/mois |

# BONUS : Aller plus loin

## Bonus 1 : Installer WordPress automatiquement

Remplacez le User Data par ce script pour installer WordPress :

```bash
#!/bin/bash

# Mise à jour et installation packages
dnf update -y
dnf install -y httpd php php-mysqlnd mariadb105-server

# Démarrage services
systemctl start httpd mariadb
systemctl enable httpd mariadb

# Sécuriser MariaDB
mysql -e "CREATE DATABASE wordpress;"
mysql -e "CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'MotDePasseSecurise123!';"
mysql -e "GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';"
mysql -e "FLUSH PRIVILEGES;"

# Télécharger WordPress
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
cp -r wordpress/* /var/www/html/

# Configuration WordPress
cd /var/www/html
cp wp-config-sample.php wp-config.php
sed -i 's/database_name_here/wordpress/' wp-config.php
sed -i 's/username_here/wpuser/' wp-config.php
sed -i 's/password_here/MotDePasseSecurise123!/' wp-config.php

# Permissions
chown -R apache:apache /var/www/html/
chmod -R 755 /var/www/html/

# Supprimer index.html par défaut
rm -f /var/www/html/index.html
```

Accédez ensuite à :

```txt
http://VOTRE_IP_PUBLIQUE/wp-admin/install.php
```

## Bonus 2 : Ajouter un monitoring avec CloudWatch

Ajoutez à la fin de votre User Data :

```bash
# Installation CloudWatch Agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
rpm -U ./amazon-cloudwatch-agent.rpm

# Configuration basique
cat > /opt/aws/amazon-cloudwatch-agent/etc/config.json << 'EOF'
{
  "metrics": {
    "metrics_collected": {
      "mem": {
        "measurement": [
          {"name": "mem_used_percent", "unit": "Percent"}
        ]
      },
      "disk": {
        "measurement": [
          {"name": "used_percent", "unit": "Percent"}
        ]
      }
    }
  }
}
EOF

# Démarrage agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/config.json
```

Note : Nécessite un rôle IAM avec permissions CloudWatch sur l'instance.

## Bonus 3 : Installer Docker

```bash
#!/bin/bash

dnf update -y
dnf install -y docker

systemctl start docker
systemctl enable docker

usermod -a -G docker ec2-user

# Test Docker
docker run hello-world
```

## Bonus 4 : Déployer une app Node.js

```bash
#!/bin/bash

# Installation Node.js
dnf update -y
dnf install -y nodejs npm git

# Cloner une app exemple
cd /home/ec2-user
git clone https://github.com/vercel/next.js.git example-app
cd example-app/examples/hello-world

# Installer dépendances
npm install

# Installer PM2 pour gérer le process
npm install -g pm2

# Démarrer l'app
PORT=80 pm2 start npm --name "hello-app" -- start

# Sauvegarder la config PM2
pm2 save
pm2 startup systemd -u ec2-user --hp /home/ec2-user
```

# Nettoyage : Supprimer les ressources

Pour éviter des frais après expiration du Free Tier :

## 1. Terminer l'instance EC2

1. AWS Console puis EC2 puis Instances
2. Sélectionnez votre instance
3. Instance state puis Terminate instance
4. Confirmez

ATTENTION : La terminaison est irréversible. Les données seront perdues.

## 2. Supprimer le Security Group (optionnel)

1. EC2 puis Security Groups
2. Sélectionnez tp-userdata-sg
3. Actions puis Delete security group

Note : Vous ne pouvez supprimer un Security Group que si aucune instance ne l'utilise.

## 3. Supprimer la paire de clés (optionnel)

1. EC2 puis Key Pairs
2. Sélectionnez tp-userdata-key
3. Actions puis Delete

# Documentation officielle

- EC2 User Data :  
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html

- Amazon Linux 2023 :  
  https://docs.aws.amazon.com/linux/al2023/

- Apache sur Amazon Linux :  
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-lamp-amazon-linux-2023.html

# Points clés à retenir

1. User Data s'exécute une seule fois au premier démarrage
2. Les scripts User Data s'exécutent avec les privilèges root
3. Toujours commencer par #!/bin/bash
4. Les logs sont dans /var/log/cloud-init-output.log
5. Le User Data peut contenir jusqu'à 16 KB de données
6. Utilisable pour n'importe quel type d'initialisation (install packages, config, deploy apps)