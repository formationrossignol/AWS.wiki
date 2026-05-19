# TP AWS Free Tier : Créer des AMI personnalisées avec Packer

## Objectif

Maîtriser la création d'Amazon Machine Images (AMI) personnalisées et reproductibles avec HashiCorp Packer. À la fin du TP, vous saurez automatiser la création d'images préconfigurées contenant vos applications, configurations et dépendances, prêtes à être déployées instantanément.

## Compétences travaillées

- Installation et configuration de Packer
- Écriture de templates Packer HCL2
- Builders AWS pour AMI
- Provisioners (shell, file, ansible)
- Variables et gestion de configuration
- Validation de templates
- Build d'images automatisé
- Bonnes pratiques AMI
- Versioning d'images

## Architecture cible

```txt
Packer Build Process
    |
    +-- 1. Lance une instance EC2 temporaire
    |      (t2.micro depuis AMI de base)
    |
    +-- 2. Provisionne l'instance
    |      (install packages, config, app)
    |
    +-- 3. Crée une AMI depuis l'instance
    |
    +-- 4. Termine l'instance temporaire
    |
    v
AMI personnalisée prête à l'emploi
    |
    +-- LAMP stack préinstallé
    +-- Application web déployée
    +-- Configuration système optimisée
    +-- Prête pour Auto Scaling
```

## Prérequis

- Un compte AWS actif
- AWS CLI installé et configuré
- Packer installé localement
- Éditeur de texte (VS Code recommandé)
- Terminal (Bash, PowerShell, ou CMD)
- Connaissances de base Linux

## Durée estimée

1 heure 30 minutes

## Coût

Compatible Free Tier avec vigilance
- Instance EC2 t2.micro : Gratuit (750h/mois)
- Stockage AMI : Premier snapshot gratuit, puis 0,05 USD/GB/mois
- Attention : Chaque build consomme 10-15 minutes d'instance

# Étape 1 : Installer Packer

## 1.1 Télécharger Packer

### Linux / Mac

```bash
# Vérifier si déjà installé
packer version

# Si absent, installer via package manager

# Ubuntu/Debian
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install packer

# macOS avec Homebrew
brew tap hashicorp/tap
brew install hashicorp/tap/packer
```

### Windows

Téléchargez depuis : https://www.packer.io/downloads

Ou avec Chocolatey :

```powershell
choco install packer
```

## 1.2 Vérifier l'installation

```bash
packer version
```

Résultat attendu :

```txt
Packer v1.10.x
```

## 1.3 Configurer les credentials AWS

Packer utilise les mêmes credentials que AWS CLI.

Vérifier :

```bash
aws sts get-caller-identity
```

Résultat :

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/votre-user"
}
```

Si non configuré :

```bash
aws configure
```

Entrez vos credentials.

## 1.4 Créer un dossier de projet

```bash
mkdir packer-ami-tp
cd packer-ami-tp
```

# Étape 2 : Premier template Packer simple

## 2.1 Créer un template de base

Créez un fichier : ubuntu-base.pkr.hcl

```hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
  }
}

variable "aws_region" {
  type    = string
  default = "eu-west-3"
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

source "amazon-ebs" "ubuntu" {
  ami_name      = "tp-packer-ubuntu-{{timestamp}}"
  instance_type = var.instance_type
  region        = var.aws_region
  
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"]
  }
  
  ssh_username = "ubuntu"
  
  tags = {
    Name        = "TP Packer Ubuntu Base"
    Environment = "Formation"
    Created     = "{{timestamp}}"
    ManagedBy   = "Packer"
  }
}

build {
  name = "ubuntu-base"
  
  sources = [
    "source.amazon-ebs.ubuntu"
  ]
  
  provisioner "shell" {
    inline = [
      "echo 'Mise à jour du système'",
      "sudo apt-get update",
      "sudo apt-get upgrade -y",
      "echo 'Installation terminée'"
    ]
  }
}
```

## 2.2 Comprendre le template

### Section packer

```hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
  }
}
```

Déclare les plugins requis. Packer les télécharge automatiquement.

### Variables

```hcl
variable "aws_region" {
  type    = string
  default = "eu-west-3"
}
```

Paramètres configurables. Peuvent être surchargés en ligne de commande.

### Source amazon-ebs

```hcl
source "amazon-ebs" "ubuntu" {
  ami_name      = "tp-packer-ubuntu-{{timestamp}}"
  instance_type = var.instance_type
  region        = var.aws_region
```

Définit comment créer l'AMI :
- amazon-ebs : Builder AWS EBS
- ami_name : Nom de l'AMI (doit être unique)
- {{timestamp}} : Fonction Packer (Unix timestamp)

### Source AMI Filter

```hcl
source_ami_filter {
  filters = {
    name = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
  }
  most_recent = true
  owners      = ["099720109477"]
}
```

Sélectionne l'AMI Ubuntu officielle la plus récente.
Owners 099720109477 = Canonical (éditeur Ubuntu).

### Build

```hcl
build {
  name = "ubuntu-base"
  sources = ["source.amazon-ebs.ubuntu"]
  
  provisioner "shell" {
    inline = [...]
  }
}
```

Orchestre le build avec les provisioners.

## 2.3 Initialiser Packer

```bash
packer init ubuntu-base.pkr.hcl
```

Résultat :

```txt
Installed plugin github.com/hashicorp/amazon v1.2.x
```

Packer télécharge le plugin AWS.

## 2.4 Valider le template

```bash
packer validate ubuntu-base.pkr.hcl
```

Résultat attendu :

```txt
The configuration is valid.
```

## 2.5 Formater le template (optionnel)

```bash
packer fmt ubuntu-base.pkr.hcl
```

Formate automatiquement le code HCL.

## 2.6 Inspecter le template

```bash
packer inspect ubuntu-base.pkr.hcl
```

Résultat :

```txt
Packer Inspect: ubuntu-base.pkr.hcl

Variables:
  aws_region    (string) = eu-west-3
  instance_type (string) = t2.micro

Builds:
  ubuntu-base
    sources:
      amazon-ebs.ubuntu
    provisioners:
      shell
```

# Étape 3 : Builder la première AMI

## 3.1 Lancer le build

```bash
packer build ubuntu-base.pkr.hcl
```

Sortie attendue :

```txt
amazon-ebs.ubuntu: output will be in this color.

==> amazon-ebs.ubuntu: Prevalidating any provided VPC information
==> amazon-ebs.ubuntu: Prevalidating AMI Name: tp-packer-ubuntu-1716131400
    amazon-ebs.ubuntu: Found Image ID: ami-0c55b159cbfafe1f0
==> amazon-ebs.ubuntu: Creating temporary keypair: packer_6645c3f8-xxxx
==> amazon-ebs.ubuntu: Creating temporary security group for this instance...
==> amazon-ebs.ubuntu: Authorizing access to port 22 on the temporary SG...
==> amazon-ebs.ubuntu: Launching a source AWS instance...
    amazon-ebs.ubuntu: Instance ID: i-0123456789abcdef0
==> amazon-ebs.ubuntu: Waiting for instance (i-0123456789abcdef0) to become ready...
==> amazon-ebs.ubuntu: Using SSH communicator to connect: 54.123.45.67
==> amazon-ebs.ubuntu: Waiting for SSH to become available...
==> amazon-ebs.ubuntu: Connected to SSH!
==> amazon-ebs.ubuntu: Provisioning with shell script: /tmp/packer-shell123456789
    amazon-ebs.ubuntu: Mise à jour du système
    amazon-ebs.ubuntu: Hit:1 http://eu-west-3.ec2.archive.ubuntu.com/ubuntu jammy InRelease
    amazon-ebs.ubuntu: Get:2 http://eu-west-3.ec2.archive.ubuntu.com/ubuntu jammy-updates InRelease
    amazon-ebs.ubuntu: ...
    amazon-ebs.ubuntu: Installation terminée
==> amazon-ebs.ubuntu: Stopping the source instance...
    amazon-ebs.ubuntu: Stopping instance
==> amazon-ebs.ubuntu: Waiting for the instance to stop...
==> amazon-ebs.ubuntu: Creating AMI tp-packer-ubuntu-1716131400 from instance i-0123456789abcdef0
    amazon-ebs.ubuntu: AMI: ami-0abcdef1234567890
==> amazon-ebs.ubuntu: Waiting for AMI to become ready...
==> amazon-ebs.ubuntu: Terminating the source AWS instance...
==> amazon-ebs.ubuntu: Cleaning up any extra volumes...
==> amazon-ebs.ubuntu: No volumes to clean up, skipping
==> amazon-ebs.ubuntu: Deleting temporary security group...
==> amazon-ebs.ubuntu: Deleting temporary keypair...
Build 'amazon-ebs.ubuntu' finished after 12 minutes 34 seconds.

==> Wait completed after 12 minutes 34 seconds

==> Builds finished. The artifacts of successful builds are:
--> amazon-ebs.ubuntu: AMIs were created:
eu-west-3: ami-0abcdef1234567890
```

Durée totale : 10-15 minutes

## 3.2 Comprendre le processus

1. Prévalidation : Vérifie les paramètres
2. Recherche AMI source : Trouve l'Ubuntu la plus récente
3. Création keypair temporaire : Pour SSH
4. Création Security Group temporaire : Autorise port 22
5. Lancement instance : Lance t2.micro
6. Attente SSH : Instance devient accessible
7. Provisioning : Exécute les scripts
8. Arrêt instance : Stop pour créer l'AMI
9. Création AMI : Snapshot de l'instance
10. Nettoyage : Supprime instance, SG, keypair

## 3.3 Vérifier l'AMI dans AWS Console

1. AWS Console
2. EC2
3. Menu gauche : AMIs
4. Vous devriez voir : tp-packer-ubuntu-TIMESTAMP

Détails :

| Attribut | Valeur |
|----------|--------|
| AMI ID | ami-0abcdef1234567890 |
| Name | tp-packer-ubuntu-1716131400 |
| Source | ami-0c55b159cbfafe1f0 |
| Architecture | x86_64 |
| Root device type | ebs |
| Virtualization | hvm |

Tags :

| Key | Value |
|-----|-------|
| Name | TP Packer Ubuntu Base |
| Environment | Formation |
| ManagedBy | Packer |

## 3.4 Tester l'AMI

Lancez une instance depuis cette AMI :

1. EC2 puis Launch instance
2. My AMIs
3. Sélectionnez tp-packer-ubuntu-TIMESTAMP
4. t2.micro
5. Créez une keypair
6. Launch

Connectez-vous en SSH et vérifiez que le système est à jour.

# Étape 4 : AMI avec LAMP stack complet

## 4.1 Créer un template avancé

Créez un fichier : lamp-stack.pkr.hcl

```hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
  }
}

variable "aws_region" {
  type    = string
  default = "eu-west-3"
}

variable "ami_name_prefix" {
  type    = string
  default = "lamp-stack"
}

variable "app_version" {
  type    = string
  default = "1.0.0"
}

locals {
  timestamp = regex_replace(timestamp(), "[- TZ:]", "")
  ami_name  = "${var.ami_name_prefix}-${var.app_version}-${local.timestamp}"
}

source "amazon-ebs" "lamp" {
  ami_name      = local.ami_name
  instance_type = "t2.micro"
  region        = var.aws_region
  
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"]
  }
  
  ssh_username = "ubuntu"
  
  # Augmenter le timeout pour installations longues
  ssh_timeout = "10m"
  
  # Tags sur l'AMI
  tags = {
    Name         = local.ami_name
    Version      = var.app_version
    Stack        = "LAMP"
    OS           = "Ubuntu 22.04"
    Environment  = "Production-Ready"
    Created      = local.timestamp
    ManagedBy    = "Packer"
  }
  
  # Tags sur le snapshot EBS
  snapshot_tags = {
    Name      = "${local.ami_name}-snapshot"
    ManagedBy = "Packer"
  }
  
  # Optionnel : Rendre l'AMI publique
  ami_groups = []
  
  # Optionnel : Partager avec d'autres comptes
  # ami_users = ["123456789012", "987654321098"]
}

build {
  name = "lamp-stack-build"
  
  sources = [
    "source.amazon-ebs.lamp"
  ]
  
  # Provisioner 1 : Mise à jour système
  provisioner "shell" {
    inline = [
      "echo '=== Mise à jour du système ==='",
      "sudo apt-get update",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y",
      "echo '=== Système mis à jour ==='",
    ]
  }
  
  # Provisioner 2 : Installation Apache
  provisioner "shell" {
    inline = [
      "echo '=== Installation Apache2 ==='",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y apache2",
      "sudo systemctl enable apache2",
      "echo '=== Apache2 installé ==='",
    ]
  }
  
  # Provisioner 3 : Installation MySQL
  provisioner "shell" {
    inline = [
      "echo '=== Installation MySQL ==='",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y mysql-server",
      "sudo systemctl enable mysql",
      "echo '=== MySQL installé ==='",
    ]
  }
  
  # Provisioner 4 : Installation PHP
  provisioner "shell" {
    inline = [
      "echo '=== Installation PHP 8.1 ==='",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y php8.1 php8.1-mysql php8.1-curl php8.1-gd php8.1-mbstring php8.1-xml php8.1-zip libapache2-mod-php8.1",
      "sudo a2enmod php8.1",
      "echo '=== PHP installé ==='",
    ]
  }
  
  # Provisioner 5 : Configuration Apache
  provisioner "shell" {
    inline = [
      "echo '=== Configuration Apache ==='",
      "sudo a2enmod rewrite",
      "sudo a2enmod ssl",
      "sudo a2enmod headers",
      "echo '=== Apache configuré ==='",
    ]
  }
  
  # Provisioner 6 : Installation outils supplémentaires
  provisioner "shell" {
    inline = [
      "echo '=== Installation outils supplémentaires ==='",
      "sudo apt-get install -y git curl wget unzip vim htop",
      "echo '=== Outils installés ==='",
    ]
  }
  
  # Provisioner 7 : Créer une page de test
  provisioner "shell" {
    inline = [
      "echo '=== Création page de test ==='",
      "sudo tee /var/www/html/index.php > /dev/null <<'EOF'",
      "<?php",
      "phpinfo();",
      "?>",
      "EOF",
      "sudo chown www-data:www-data /var/www/html/index.php",
      "echo '=== Page de test créée ==='",
    ]
  }
  
  # Provisioner 8 : Nettoyage
  provisioner "shell" {
    inline = [
      "echo '=== Nettoyage système ==='",
      "sudo apt-get clean",
      "sudo apt-get autoremove -y",
      "sudo rm -rf /tmp/*",
      "sudo rm -rf /var/tmp/*",
      "echo '=== Nettoyage terminé ==='",
    ]
  }
  
  # Provisioner 9 : Informations de build
  provisioner "shell" {
    inline = [
      "echo '=== Informations de build ==='",
      "echo 'AMI Name: ${local.ami_name}' | sudo tee /etc/ami-info.txt",
      "echo 'Version: ${var.app_version}' | sudo tee -a /etc/ami-info.txt",
      "echo 'Build Date: ${local.timestamp}' | sudo tee -a /etc/ami-info.txt",
      "echo 'Apache Version:' | sudo tee -a /etc/ami-info.txt",
      "apache2 -v | sudo tee -a /etc/ami-info.txt",
      "echo 'PHP Version:' | sudo tee -a /etc/ami-info.txt",
      "php -v | sudo tee -a /etc/ami-info.txt",
      "echo 'MySQL Version:' | sudo tee -a /etc/ami-info.txt",
      "mysql --version | sudo tee -a /etc/ami-info.txt",
      "cat /etc/ami-info.txt",
      "echo '=== Build info saved ==='",
    ]
  }
  
  # Post-processor : Manifest
  post-processor "manifest" {
    output     = "manifest.json"
    strip_path = true
  }
}
```

## 4.2 Valider le template

```bash
packer validate lamp-stack.pkr.hcl
```

## 4.3 Builder l'AMI LAMP

```bash
packer build lamp-stack.pkr.hcl
```

Avec variables personnalisées :

```bash
packer build -var 'app_version=2.0.0' lamp-stack.pkr.hcl
```

Durée : environ 15-20 minutes

Sortie :

```txt
=== Mise à jour du système ===
=== Installation Apache2 ===
=== Installation MySQL ===
=== Installation PHP 8.1 ===
=== Configuration Apache ===
=== Installation outils supplémentaires ===
=== Création page de test ===
=== Nettoyage système ===
=== Informations de build ===
AMI Name: lamp-stack-1.0.0-20260519143000
...
Build 'amazon-ebs.lamp' finished after 18 minutes 23 seconds.

==> Builds finished. The artifacts of successful builds are:
--> amazon-ebs.lamp: AMIs were created:
eu-west-3: ami-0xyz789abc123def4
```

## 4.4 Vérifier le fichier manifest

```bash
cat manifest.json
```

Contenu :

```json
{
  "builds": [
    {
      "name": "lamp-stack-build",
      "builder_type": "amazon-ebs",
      "build_time": 1103,
      "files": null,
      "artifact_id": "eu-west-3:ami-0xyz789abc123def4",
      "packer_run_uuid": "uuid-here",
      "custom_data": null
    }
  ],
  "last_run_uuid": "uuid-here"
}
```

Ce fichier peut être utilisé dans des pipelines CI/CD.

# Étape 5 : Utiliser des fichiers externes

## 5.1 Créer un script d'installation

Créez un fichier : scripts/install-lamp.sh

```bash
#!/bin/bash
set -e

echo "==================================="
echo "Installation LAMP Stack"
echo "==================================="

# Mise à jour
echo "Mise à jour du système..."
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y

# Apache
echo "Installation Apache2..."
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y apache2
sudo systemctl enable apache2

# MySQL
echo "Installation MySQL..."
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y mysql-server
sudo systemctl enable mysql

# PHP
echo "Installation PHP..."
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
    php8.1 \
    php8.1-mysql \
    php8.1-curl \
    php8.1-gd \
    php8.1-mbstring \
    php8.1-xml \
    php8.1-zip \
    libapache2-mod-php8.1

# Configuration Apache
echo "Configuration Apache..."
sudo a2enmod php8.1
sudo a2enmod rewrite
sudo a2enmod ssl
sudo a2enmod headers

# Outils
echo "Installation outils..."
sudo apt-get install -y git curl wget unzip vim htop

# Nettoyage
echo "Nettoyage..."
sudo apt-get clean
sudo apt-get autoremove -y

echo "==================================="
echo "Installation terminée"
echo "==================================="
```

Rendre exécutable :

```bash
chmod +x scripts/install-lamp.sh
```

## 5.2 Créer une application web

Créez un fichier : files/app/index.php

```php
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AMI LAMP Stack - Packer</title>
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
        }
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        .info-card {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            border-left: 4px solid #667eea;
        }
        .info-card h3 {
            color: #667eea;
            margin-bottom: 10px;
        }
        .info-card p {
            color: #495057;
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
    </style>
</head>
<body>
    <div class="container">
        <h1>AMI créée avec Packer</h1>
        
        <div class="info-grid">
            <div class="info-card">
                <h3>Serveur Web</h3>
                <p><?php echo apache_get_version(); ?></p>
                <span class="badge">Apache</span>
            </div>
            
            <div class="info-card">
                <h3>PHP</h3>
                <p>Version <?php echo phpversion(); ?></p>
                <span class="badge">PHP 8.1</span>
            </div>
            
            <div class="info-card">
                <h3>Système</h3>
                <p><?php echo php_uname('s') . ' ' . php_uname('r'); ?></p>
                <span class="badge">Ubuntu</span>
            </div>
            
            <div class="info-card">
                <h3>Instance ID</h3>
                <p><?php 
                    $instanceId = @file_get_contents('http://169.254.169.254/latest/meta-data/instance-id');
                    echo $instanceId ? $instanceId : 'N/A';
                ?></p>
                <span class="badge">EC2</span>
            </div>
            
            <div class="info-card">
                <h3>Date serveur</h3>
                <p><?php echo date('d/m/Y H:i:s'); ?></p>
                <span class="badge">Live</span>
            </div>
            
            <div class="info-card">
                <h3>AMI Info</h3>
                <p><?php
                    if (file_exists('/etc/ami-info.txt')) {
                        $info = file_get_contents('/etc/ami-info.txt');
                        $lines = explode("\n", $info);
                        echo htmlspecialchars($lines[0]);
                    } else {
                        echo 'AMI standard';
                    }
                ?></p>
                <span class="badge">Packer</span>
            </div>
        </div>
    </div>
</body>
</html>
```

## 5.3 Template avec fichiers externes

Créez un fichier : lamp-with-app.pkr.hcl

```hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
  }
}

variable "aws_region" {
  type    = string
  default = "eu-west-3"
}

variable "app_version" {
  type    = string
  default = "1.0.0"
}

locals {
  timestamp = regex_replace(timestamp(), "[- TZ:]", "")
  ami_name  = "lamp-app-${var.app_version}-${local.timestamp}"
}

source "amazon-ebs" "lamp-app" {
  ami_name      = local.ami_name
  instance_type = "t2.micro"
  region        = var.aws_region
  
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"]
  }
  
  ssh_username = "ubuntu"
  
  tags = {
    Name      = local.ami_name
    Version   = var.app_version
    ManagedBy = "Packer"
  }
}

build {
  sources = ["source.amazon-ebs.lamp-app"]
  
  # Upload du script d'installation
  provisioner "file" {
    source      = "scripts/install-lamp.sh"
    destination = "/tmp/install-lamp.sh"
  }
  
  # Exécution du script
  provisioner "shell" {
    inline = [
      "chmod +x /tmp/install-lamp.sh",
      "sudo /tmp/install-lamp.sh",
    ]
  }
  
  # Upload de l'application
  provisioner "file" {
    source      = "files/app/"
    destination = "/tmp/app"
  }
  
  # Déploiement de l'application
  provisioner "shell" {
    inline = [
      "sudo cp -r /tmp/app/* /var/www/html/",
      "sudo chown -R www-data:www-data /var/www/html/",
      "sudo chmod -R 755 /var/www/html/",
      "sudo rm /var/www/html/index.html",
    ]
  }
  
  # Sauvegarde des infos
  provisioner "shell" {
    inline = [
      "echo 'AMI Name: ${local.ami_name}' | sudo tee /etc/ami-info.txt",
      "echo 'Version: ${var.app_version}' | sudo tee -a /etc/ami-info.txt",
      "echo 'Build Date: ${local.timestamp}' | sudo tee -a /etc/ami-info.txt",
    ]
  }
  
  post-processor "manifest" {
    output = "manifest-app.json"
  }
}
```

## 5.4 Builder avec fichiers

```bash
packer build lamp-with-app.pkr.hcl
```

# Étape 6 : Variables et fichiers de configuration

## 6.1 Créer un fichier de variables

Créez un fichier : variables.pkrvars.hcl

```hcl
aws_region  = "eu-west-3"
app_version = "2.1.0"
ami_name_prefix = "production-lamp"
```

## 6.2 Utiliser le fichier de variables

```bash
packer build -var-file="variables.pkrvars.hcl" lamp-stack.pkr.hcl
```

## 6.3 Variables d'environnement

```bash
export PKR_VAR_aws_region="us-east-1"
export PKR_VAR_app_version="3.0.0"

packer build lamp-stack.pkr.hcl
```

## 6.4 Ordre de priorité des variables

1. Variables d'environnement PKR_VAR_*
2. Fichiers .pkrvars.hcl (dans l'ordre spécifié)
3. Flags -var en ligne de commande
4. Valeurs default dans le template

# Étape 7 : Multi-region builds

## 7.1 Template multi-région

Créez un fichier : multi-region.pkr.hcl

```hcl
packer {
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
  }
}

variable "ami_regions" {
  type    = list(string)
  default = ["eu-west-3", "eu-west-1", "us-east-1"]
}

variable "app_version" {
  type    = string
  default = "1.0.0"
}

locals {
  timestamp = regex_replace(timestamp(), "[- TZ:]", "")
  ami_name  = "multi-region-lamp-${var.app_version}-${local.timestamp}"
}

source "amazon-ebs" "multi-region" {
  ami_name      = local.ami_name
  instance_type = "t2.micro"
  region        = var.ami_regions[0]
  
  # Copier l'AMI dans d'autres régions
  ami_regions = var.ami_regions
  
  source_ami_filter {
    filters = {
      name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }
    most_recent = true
    owners      = ["099720109477"]
  }
  
  ssh_username = "ubuntu"
  
  tags = {
    Name    = local.ami_name
    Version = var.app_version
  }
}

build {
  sources = ["source.amazon-ebs.multi-region"]
  
  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y",
      "echo 'AMI créée dans plusieurs régions'",
    ]
  }
}
```

## 7.2 Builder dans plusieurs régions

```bash
packer build multi-region.pkr.hcl
```

Résultat :

```txt
==> Builds finished. The artifacts of successful builds are:
--> amazon-ebs.multi-region: AMIs were created:
eu-west-3: ami-0abc123def456
eu-west-1: ami-0xyz789ghi012
us-east-1: ami-0mno345pqr678
```

ATTENTION : Copier dans plusieurs régions prend du temps (5-10 min par région).

# Étape 8 : Bonnes pratiques et optimisations

## 8.1 Template avec toutes les bonnes pratiques

Créez un fichier : production-ready.pkr.hcl

```hcl
packer {
  required_version = ">= 1.9.0"
  
  required_plugins {
    amazon = {
      version = ">= 1.2.0"
      source  = "github.com/hashicorp/amazon"
    }
  }
}

variable "aws_region" {
  type        = string
  description = "Région AWS pour la création de l'AMI"
  default     = "eu-west-3"
  
  validation {
    condition     = can(regex("^(eu|us|ap|sa|ca|me|af)-[a-z]+-[0-9]$", var.aws_region))
    error_message = "La région AWS doit être valide (ex: eu-west-3)."
  }
}

variable "app_version" {
  type        = string
  description = "Version de l'application"
  default     = "1.0.0"
  
  validation {
    condition     = can(regex("^[0-9]+\\.[0-9]+\\.[0-9]+$", var.app_version))
    error_message = "La version doit suivre le format semver (ex: 1.0.0)."
  }
}

variable "environment" {
  type        = string
  description = "Environnement cible"
  default     = "production"
  
  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "L'environnement doit être dev, staging ou production."
  }
}

variable "vpc_id" {
  type        = string
  description = "VPC ID pour build (optionnel)"
  default     = ""
}

variable "subnet_id" {
  type        = string
  description = "Subnet ID pour build (optionnel)"
  default     = ""
}

locals {
  timestamp = regex_replace(timestamp(), "[- TZ:]", "")
  ami_name  = "${var.environment}-lamp-${var.app_version}-${local.timestamp}"
  
  common_tags = {
    Name        = local.ami_name
    Version     = var.app_version
    Environment = var.environment
    ManagedBy   = "Packer"
    BuildDate   = local.timestamp
    OS          = "Ubuntu 22.04"
    Stack       = "LAMP"
  }
}

data "amazon-ami" "ubuntu" {
  filters = {
    name                = "ubuntu/images/*ubuntu-jammy-22.04-amd64-server-*"
    root-device-type    = "ebs"
    virtualization-type = "hvm"
  }
  most_recent = true
  owners      = ["099720109477"]
  region      = var.aws_region
}

source "amazon-ebs" "production-lamp" {
  ami_name        = local.ami_name
  ami_description = "AMI LAMP ${var.environment} v${var.app_version}"
  instance_type   = "t2.micro"
  region          = var.aws_region
  source_ami      = data.amazon-ami.ubuntu.id
  
  # VPC et subnet optionnels
  vpc_id    = var.vpc_id != "" ? var.vpc_id : null
  subnet_id = var.subnet_id != "" ? var.subnet_id : null
  
  # Communication SSH
  ssh_username = "ubuntu"
  ssh_timeout  = "10m"
  
  # Optimisations EBS
  launch_block_device_mappings {
    device_name           = "/dev/sda1"
    volume_size           = 8
    volume_type           = "gp3"
    iops                  = 3000
    throughput            = 125
    delete_on_termination = true
    encrypted             = true
  }
  
  # Tags AMI
  tags = local.common_tags
  
  # Tags snapshot
  snapshot_tags = merge(
    local.common_tags,
    {
      Type = "AMI Snapshot"
    }
  )
  
  # Tags instance temporaire
  run_tags = {
    Name      = "Packer Builder - ${local.ami_name}"
    Temporary = "true"
  }
  
  # Deprecation automatique après 90 jours
  deprecate_at = timeadd(timestamp(), "2160h") # 90 jours
}

build {
  name = "production-lamp-build"
  
  sources = ["source.amazon-ebs.production-lamp"]
  
  # Provisioner avec pause pour stabilité
  provisioner "shell" {
    pause_before = "10s"
    inline = [
      "cloud-init status --wait",
      "echo 'Cloud-init terminé'",
    ]
  }
  
  # Script d'installation
  provisioner "file" {
    source      = "scripts/install-lamp.sh"
    destination = "/tmp/install-lamp.sh"
  }
  
  provisioner "shell" {
    inline = [
      "chmod +x /tmp/install-lamp.sh",
      "sudo /tmp/install-lamp.sh",
    ]
  }
  
  # Application
  provisioner "file" {
    source      = "files/app/"
    destination = "/tmp/app"
  }
  
  provisioner "shell" {
    inline = [
      "sudo cp -r /tmp/app/* /var/www/html/",
      "sudo chown -R www-data:www-data /var/www/html/",
    ]
  }
  
  # Metadata
  provisioner "shell" {
    environment_vars = [
      "AMI_NAME=${local.ami_name}",
      "APP_VERSION=${var.app_version}",
      "ENVIRONMENT=${var.environment}",
    ]
    inline = [
      "echo \"AMI Name: $AMI_NAME\" | sudo tee /etc/ami-info.txt",
      "echo \"Version: $APP_VERSION\" | sudo tee -a /etc/ami-info.txt",
      "echo \"Environment: $ENVIRONMENT\" | sudo tee -a /etc/ami-info.txt",
    ]
  }
  
  # Post-processors
  post-processor "manifest" {
    output     = "manifest-${var.environment}.json"
    strip_path = true
    custom_data = {
      ami_name    = local.ami_name
      version     = var.app_version
      environment = var.environment
    }
  }
  
  post-processor "shell-local" {
    inline = [
      "echo 'Build terminé : ${local.ami_name}'",
      "echo 'Region : ${var.aws_region}'",
      "echo 'Environment : ${var.environment}'",
    ]
  }
}
```

## 8.2 Bonnes pratiques appliquées

- Validation des variables
- Data source pour AMI source
- Encryption EBS activée
- Tags exhaustifs
- Deprecation automatique
- Pause avant provisioning
- Environment variables dans scripts
- Manifest avec custom data
- Post-processor shell-local pour logs

# Récapitulatif

## Ce que vous avez appris

1. Installer et configurer Packer
2. Écrire des templates HCL2
3. Utiliser le builder amazon-ebs
4. Provisionner avec shell et file
5. Gérer des variables et fichiers de configuration
6. Builder des AMI multi-région
7. Appliquer les bonnes pratiques
8. Optimiser les builds
9. Versionner et déprécier les AMI
10. Intégrer dans des pipelines CI/CD

## Ressources créées

| Ressource | Type | Coût |
|-----------|------|------|
| AMI Ubuntu base | Image | ~0,10 USD/mois |
| AMI LAMP stack | Image | ~0,15 USD/mois |
| AMI avec app | Image | ~0,15 USD/mois |
| Snapshots EBS | Stockage | ~0,05 USD/GB/mois |

## Templates créés

| Template | Description | Durée build |
|----------|-------------|-------------|
| ubuntu-base.pkr.hcl | AMI Ubuntu minimal | ~12 min |
| lamp-stack.pkr.hcl | LAMP complet | ~18 min |
| lamp-with-app.pkr.hcl | LAMP + application | ~20 min |
| production-ready.pkr.hcl | Production-ready | ~25 min |

# BONUS : Aller plus loin

## Bonus 1 : CI/CD avec GitHub Actions

Fichier : .github/workflows/build-ami.yml

```yaml
name: Build AMI with Packer

on:
  push:
    branches: [main]
    paths:
      - '**.pkr.hcl'
      - 'scripts/**'
      - 'files/**'

env:
  AWS_REGION: eu-west-3
  PACKER_VERSION: 1.10.0

jobs:
  packer:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Setup Packer
        uses: hashicorp/setup-packer@main
        with:
          version: ${{ env.PACKER_VERSION }}
      
      - name: Initialize Packer
        run: packer init lamp-stack.pkr.hcl
      
      - name: Validate Packer Template
        run: packer validate lamp-stack.pkr.hcl
      
      - name: Build AMI
        run: packer build -var 'app_version=${{ github.sha }}' lamp-stack.pkr.hcl
      
      - name: Upload Manifest
        uses: actions/upload-artifact@v3
        with:
          name: packer-manifest
          path: manifest.json
```

## Bonus 2 : Testing avec Kitchen-Terraform

Installation :

```bash
gem install kitchen-terraform
```

Fichier : .kitchen.yml

```yaml
---
driver:
  name: terraform
  
provisioner:
  name: terraform

platforms:
  - name: aws

suites:
  - name: default
    verifier:
      name: terraform
      systems:
        - name: default
          backend: ssh
          controls:
            - operating_system
            - apache_installed
            - php_installed
```

## Bonus 3 : Packer avec Ansible

Template : lamp-ansible.pkr.hcl

```hcl
build {
  sources = ["source.amazon-ebs.lamp"]
  
  provisioner "ansible" {
    playbook_file = "ansible/playbook.yml"
    user          = "ubuntu"
  }
}
```

Playbook : ansible/playbook.yml

```yaml
---
- hosts: default
  become: yes
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
    
    - name: Install LAMP stack
      apt:
        name:
          - apache2
          - mysql-server
          - php8.1
          - libapache2-mod-php8.1
        state: present
```

## Bonus 4 : Build parallèles

```hcl
build {
  sources = [
    "source.amazon-ebs.ubuntu-eu-west-3",
    "source.amazon-ebs.ubuntu-us-east-1",
    "source.amazon-ebs.ubuntu-ap-southeast-1",
  ]
  
  provisioner "shell" {
    inline = ["echo 'Provisionning'"]
  }
}
```

Packer build les 3 en parallèle.

## Bonus 5 : Packer avec Vault

Stocker credentials dans Vault :

```hcl
variable "aws_access_key" {
  type    = string
  default = "${vault("secret/data/aws", "access_key")}"
}
```

## Bonus 6 : AMI avec Docker préinstallé

```hcl
provisioner "shell" {
  inline = [
    "curl -fsSL https://get.docker.com -o get-docker.sh",
    "sudo sh get-docker.sh",
    "sudo usermod -aG docker ubuntu",
    "sudo systemctl enable docker",
  ]
}
```

## Bonus 7 : Golden AMI pipeline

1. AMI de base (OS + hardening)
2. AMI middleware (base + LAMP/Docker/etc)
3. AMI application (middleware + app)

Chaque layer est un build Packer séparé.

# Nettoyage : Supprimer les ressources

## 1. Lister les AMI créées

```bash
aws ec2 describe-images --owners self --region eu-west-3
```

Ou via console :

1. EC2 puis AMIs
2. Owned by me

## 2. Deregister les AMI

Via CLI :

```bash
aws ec2 deregister-image --image-id ami-0abc123def456 --region eu-west-3
```

Via console :

1. Sélectionnez l'AMI
2. Actions puis Deregister AMI
3. Confirmez

## 3. Supprimer les snapshots

Les snapshots persistent après deregister.

Via CLI :

```bash
aws ec2 describe-snapshots --owner-ids self --region eu-west-3

aws ec2 delete-snapshot --snapshot-id snap-0xyz789 --region eu-west-3
```

Via console :

1. EC2 puis Snapshots
2. Sélectionnez les snapshots
3. Actions puis Delete snapshot

## 4. Supprimer les instances de test

Si vous avez lancé des instances depuis vos AMI :

1. EC2 puis Instances
2. Terminate les instances

# Documentation officielle

- Packer Documentation :
  https://www.packer.io/docs

- Amazon EBS Builder :
  https://www.packer.io/plugins/builders/amazon/ebs

- HCL2 Configuration :
  https://www.packer.io/guides/hcl

- AWS AMI Best Practices :
  https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html

# Points clés à retenir

1. Packer crée des images machines automatiquement et de façon reproductible
2. Templates HCL2 sont plus maintenables que JSON
3. Le builder amazon-ebs lance une instance temporaire, la provisionne, puis crée l'AMI
4. Provisioners : shell (scripts), file (upload), ansible (playbooks)
5. Variables permettent la réutilisation des templates
6. ami_regions copie l'AMI dans plusieurs régions
7. Toujours tagger les AMI pour organisation et coûts
8. Manifest.json permet l'intégration CI/CD
9. Deprecation automatique évite l'accumulation d'AMI
10. Golden AMI pattern : base > middleware > application