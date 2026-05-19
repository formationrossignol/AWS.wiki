# TP AWS Free Tier : Créer un registry Docker privé avec Amazon ECR

## Objectif

Créer un registry Docker privé avec Amazon ECR (Elastic Container Registry), builder une image Docker localement, l'authentifier avec ECR, et pousser l'image vers le registry. À la fin du TP, vous aurez un registry Docker privé hébergé sur AWS avec vos propres images.

## Compétences travaillées

- Création et gestion de repositories ECR
- Build d'images Docker
- Authentification Docker avec AWS
- Push et pull d'images vers ECR
- Gestion des tags d'images
- AWS CLI
- Bonnes pratiques Docker et registries

## Architecture cible

```txt
Machine locale
    |
    | Docker build
    v
Image Docker locale
    |
    | docker login (authentification ECR)
    | docker push
    v
Amazon ECR Repository
    |
    +-- image:latest
    +-- image:v1.0.0
    +-- image:prod
```

## Prérequis

- Un compte AWS actif
- Docker installé localement
- AWS CLI installé et configuré
- Terminal (Bash, PowerShell, ou CMD)
- Connaissances de base Docker

## Durée estimée

45 minutes

## Coût

100% Free Tier compatible (12 premiers mois)
- ECR : 500 MB de stockage par mois
- Transfert sortant : 1 GB par mois vers Internet

# Étape 1 : Vérifier les prérequis locaux

## 1.1 Vérifier Docker

```bash
docker --version
```

Résultat attendu :

```txt
Docker version 24.0.x ou supérieur
```

Si Docker n'est pas installé :

Windows/Mac : https://www.docker.com/products/docker-desktop
Linux :

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

Déconnectez-vous et reconnectez-vous pour appliquer les permissions.

## 1.2 Vérifier AWS CLI

```bash
aws --version
```

Résultat attendu :

```txt
aws-cli/2.x.x ou supérieur
```

Si AWS CLI n'est pas installé :

Windows :

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

Mac :

```bash
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

Linux :

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

## 1.3 Configurer AWS CLI

Si ce n'est pas déjà fait :

```bash
aws configure
```

Entrez vos credentials :

```txt
AWS Access Key ID: VOTRE_ACCESS_KEY
AWS Secret Access Key: VOTRE_SECRET_KEY
Default region name: eu-west-3
Default output format: json
```

Pour obtenir vos credentials :

1. AWS Console
2. Cliquez sur votre nom en haut à droite
3. Security credentials
4. Access keys
5. Create access key

Vérifier la configuration :

```bash
aws sts get-caller-identity
```

Résultat attendu :

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/votre-user"
}
```

# Étape 2 : Créer un repository ECR

## 2.1 Via AWS CLI (méthode recommandée)

```bash
aws ecr create-repository \
    --repository-name tp-demo-app \
    --region eu-west-3
```

Résultat attendu :

```json
{
    "repository": {
        "repositoryArn": "arn:aws:ecr:eu-west-3:123456789012:repository/tp-demo-app",
        "registryId": "123456789012",
        "repositoryName": "tp-demo-app",
        "repositoryUri": "123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app",
        "createdAt": "2026-05-19T10:30:00+00:00"
    }
}
```

IMPORTANT : Notez le repositoryUri, vous en aurez besoin.

## 2.2 Via AWS Console (méthode alternative)

Si vous préférez l'interface graphique :

1. AWS Console
2. Recherchez ECR
3. Cliquez sur Elastic Container Registry
4. Cliquez sur Create repository

Configuration :

Visibility settings :

```txt
Private
```

Repository name :

```txt
tp-demo-app
```

Tag immutability :

```txt
Disabled
```

Raison : Pour ce TP, on veut pouvoir réutiliser les mêmes tags.

Scan on push :

```txt
Disabled
```

Raison : Le scan d'images génère des coûts supplémentaires.

Encryption settings :

```txt
AES-256
```

5. Cliquez sur Create repository

## 2.3 Vérifier le repository créé

```bash
aws ecr describe-repositories --region eu-west-3
```

Vous devriez voir votre repository tp-demo-app dans la liste.

# Étape 3 : Créer une application Docker simple

## 3.1 Créer un dossier de projet

```bash
mkdir tp-ecr-demo
cd tp-ecr-demo
```

## 3.2 Créer l'application Node.js

Créez un fichier : app.js

```javascript
const express = require('express');
const os = require('os');

const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
    res.json({
        message: 'Application déployée depuis Amazon ECR',
        hostname: os.hostname(),
        platform: os.platform(),
        uptime: process.uptime(),
        timestamp: new Date().toISOString(),
        version: '1.0.0'
    });
});

app.get('/health', (req, res) => {
    res.json({
        status: 'healthy',
        timestamp: new Date().toISOString()
    });
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
    console.log(`Application démarrée à ${new Date().toISOString()}`);
});
```

## 3.3 Créer package.json

Créez un fichier : package.json

```json
{
  "name": "tp-ecr-demo",
  "version": "1.0.0",
  "description": "Application de démonstration ECR",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "author": "Formation AWS",
  "license": "MIT"
}
```

## 3.4 Créer le Dockerfile

Créez un fichier : Dockerfile

```dockerfile
# Image de base Node.js officielle
FROM node:18-alpine

# Créer le répertoire de l'application
WORKDIR /usr/src/app

# Copier les fichiers de dépendances
COPY package*.json ./

# Installer les dépendances
RUN npm install --production

# Copier le code source
COPY . .

# Exposer le port
EXPOSE 3000

# Commande de démarrage
CMD ["npm", "start"]
```

## 3.5 Créer .dockerignore

Créez un fichier : .dockerignore

```txt
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.DS_Store
```

## 3.6 Vérifier la structure du projet

```bash
ls -la
```

Vous devriez avoir :

```txt
app.js
package.json
Dockerfile
.dockerignore
```

# Étape 4 : Builder l'image Docker localement

## 4.1 Builder l'image

```bash
docker build -t tp-demo-app:latest .
```

Sortie attendue :

```txt
[+] Building 15.2s (10/10) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 324B
 => [internal] load .dockerignore
 => => transferring context: 98B
 => [internal] load metadata for docker.io/library/node:18-alpine
 => [1/5] FROM docker.io/library/node:18-alpine
 => [internal] load build context
 => => transferring context: 1.23kB
 => [2/5] WORKDIR /usr/src/app
 => [3/5] COPY package*.json ./
 => [4/5] RUN npm install --production
 => [5/5] COPY . .
 => exporting to image
 => => exporting layers
 => => writing image sha256:abc123...
 => => naming to docker.io/library/tp-demo-app:latest
```

## 4.2 Vérifier l'image créée

```bash
docker images tp-demo-app
```

Résultat attendu :

```txt
REPOSITORY     TAG       IMAGE ID       CREATED          SIZE
tp-demo-app    latest    abc123def456   10 seconds ago   180MB
```

## 4.3 Tester l'image localement

```bash
docker run -d -p 3000:3000 --name test-app tp-demo-app:latest
```

Vérifier que le container tourne :

```bash
docker ps
```

Résultat :

```txt
CONTAINER ID   IMAGE                 COMMAND        CREATED         STATUS         PORTS                    NAMES
xyz789         tp-demo-app:latest    "npm start"    5 seconds ago   Up 4 seconds   0.0.0.0:3000->3000/tcp   test-app
```

Tester l'application :

```bash
curl http://localhost:3000
```

Résultat attendu :

```json
{
  "message": "Application déployée depuis Amazon ECR",
  "hostname": "xyz789abc123",
  "platform": "linux",
  "uptime": 2.345,
  "timestamp": "2026-05-19T10:45:00.000Z",
  "version": "1.0.0"
}
```

Si vous utilisez Windows PowerShell :

```powershell
Invoke-WebRequest -Uri http://localhost:3000 -UseBasicParsing | Select-Object -Expand Content
```

Ou ouvrez simplement http://localhost:3000 dans votre navigateur.

## 4.4 Arrêter et supprimer le container de test

```bash
docker stop test-app
docker rm test-app
```

# Étape 5 : S'authentifier auprès d'ECR

## 5.1 Récupérer le token d'authentification

AWS ECR nécessite une authentification avant de pouvoir push des images.

Pour Docker CLI moderne (Docker 20.10+) :

```bash
aws ecr get-login-password --region eu-west-3 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-west-3.amazonaws.com
```

IMPORTANT : Remplacez 123456789012 par votre numéro de compte AWS.

Pour trouver votre numéro de compte :

```bash
aws sts get-caller-identity --query Account --output text
```

Résultat attendu :

```txt
Login Succeeded
```

## 5.2 Vérification de l'authentification

Si vous voyez "Login Succeeded", l'authentification a réussi.

Le token est valide pendant 12 heures.

## 5.3 Problèmes d'authentification possibles

Erreur : "An error occurred (AccessDeniedException)"

Causes :
- AWS CLI mal configuré
- Credentials incorrectes
- Pas de permissions ECR

Solution :

```bash
aws sts get-caller-identity
```

Vérifiez que la commande retourne bien votre compte.

Erreur : "no basic auth credentials"

Cause : Commande mal formatée

Solution : Vérifiez que vous utilisez bien le pipe | et que l'URL du registry est correcte.

# Étape 6 : Tagger l'image pour ECR

## 6.1 Récupérer l'URI du repository

```bash
aws ecr describe-repositories \
    --repository-names tp-demo-app \
    --region eu-west-3 \
    --query 'repositories[0].repositoryUri' \
    --output text
```

Résultat exemple :

```txt
123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app
```

## 6.2 Tagger l'image avec l'URI ECR

```bash
docker tag tp-demo-app:latest 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
```

IMPORTANT : Remplacez 123456789012 par votre numéro de compte.

## 6.3 Vérifier les tags

```bash
docker images | grep tp-demo-app
```

Résultat :

```txt
tp-demo-app                                                latest    abc123def456   5 minutes ago   180MB
123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app   latest    abc123def456   5 minutes ago   180MB
```

Les deux lignes pointent vers la même image (même IMAGE ID).

## 6.4 Créer des tags supplémentaires

Bonnes pratiques : utiliser plusieurs tags

Tag avec version :

```bash
docker tag tp-demo-app:latest 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:v1.0.0
```

Tag avec environnement :

```bash
docker tag tp-demo-app:latest 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:prod
```

Tag avec date :

```bash
docker tag tp-demo-app:latest 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:2026-05-19
```

# Étape 7 : Pusher l'image vers ECR

## 7.1 Pusher l'image avec tag latest

```bash
docker push 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
```

Sortie attendue :

```txt
The push refers to repository [123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app]
abc123def456: Preparing
xyz789ghi012: Preparing
abc123def456: Pushed
xyz789ghi012: Pushed
latest: digest: sha256:fedcba987654... size: 1234
```

Temps : quelques secondes à quelques minutes selon votre connexion.

## 7.2 Pusher les autres tags

```bash
docker push 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:v1.0.0
docker push 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:prod
docker push 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:2026-05-19
```

Note : Les layers déjà pushées ne seront pas re-uploadées, c'est très rapide.

## 7.3 Vérifier les images dans ECR via CLI

```bash
aws ecr list-images --repository-name tp-demo-app --region eu-west-3
```

Résultat :

```json
{
    "imageIds": [
        {
            "imageDigest": "sha256:fedcba987654...",
            "imageTag": "latest"
        },
        {
            "imageDigest": "sha256:fedcba987654...",
            "imageTag": "v1.0.0"
        },
        {
            "imageDigest": "sha256:fedcba987654...",
            "imageTag": "prod"
        },
        {
            "imageDigest": "sha256:fedcba987654...",
            "imageTag": "2026-05-19"
        }
    ]
}
```

## 7.4 Vérifier via la console AWS

1. AWS Console
2. ECR
3. Repositories
4. Cliquez sur tp-demo-app

Vous devriez voir vos 4 tags avec :
- Tag name
- Pushed at (date)
- Image size
- Image digest

# Étape 8 : Tester le pull depuis ECR

## 8.1 Supprimer les images locales

Pour tester le pull, supprimons d'abord les images locales :

```bash
docker rmi tp-demo-app:latest
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:v1.0.0
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:prod
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:2026-05-19
```

Vérifier :

```bash
docker images | grep tp-demo-app
```

Ne devrait rien retourner.

## 8.2 Puller l'image depuis ECR

```bash
docker pull 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
```

Sortie :

```txt
latest: Pulling from tp-demo-app
abc123: Pull complete
xyz789: Pull complete
Digest: sha256:fedcba987654...
Status: Downloaded newer image for 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
```

## 8.3 Vérifier l'image pullée

```bash
docker images | grep tp-demo-app
```

Résultat :

```txt
123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app   latest    abc123def456   15 minutes ago   180MB
```

## 8.4 Tester l'image pullée

```bash
docker run -d -p 3000:3000 --name ecr-test 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
```

Tester :

```bash
curl http://localhost:3000
```

Vous devriez voir la même réponse JSON qu'avant.

Nettoyer :

```bash
docker stop ecr-test
docker rm ecr-test
```

# Étape 9 : Gérer les images dans ECR

## 9.1 Obtenir les détails d'une image

```bash
aws ecr describe-images \
    --repository-name tp-demo-app \
    --image-ids imageTag=latest \
    --region eu-west-3
```

Résultat détaillé avec taille, date de push, digest, etc.

## 9.2 Lister toutes les images avec détails

```bash
aws ecr describe-images \
    --repository-name tp-demo-app \
    --region eu-west-3 \
    --query 'sort_by(imageDetails,& imagePushedAt)[*].[imageTags[0],imageSizeInBytes,imagePushedAt]' \
    --output table
```

Résultat :

```txt
---------------------------------------------------------
|                   DescribeImages                      |
+----------------+------------+---------------------------+
|  latest        |  180000000 |  2026-05-19T10:45:00+00:00|
|  v1.0.0        |  180000000 |  2026-05-19T10:46:00+00:00|
|  prod          |  180000000 |  2026-05-19T10:47:00+00:00|
|  2026-05-19    |  180000000 |  2026-05-19T10:48:00+00:00|
+----------------+------------+---------------------------+
```

## 9.3 Supprimer une image spécifique

Pour supprimer uniquement le tag v1.0.0 :

```bash
aws ecr batch-delete-image \
    --repository-name tp-demo-app \
    --image-ids imageTag=v1.0.0 \
    --region eu-west-3
```

Résultat :

```json
{
    "imageIds": [
        {
            "imageDigest": "sha256:fedcba...",
            "imageTag": "v1.0.0"
        }
    ],
    "failures": []
}
```

Vérifier :

```bash
aws ecr list-images --repository-name tp-demo-app --region eu-west-3
```

Le tag v1.0.0 ne devrait plus apparaître.

## 9.4 Supprimer toutes les images

```bash
aws ecr batch-delete-image \
    --repository-name tp-demo-app \
    --image-ids "$(aws ecr list-images --repository-name tp-demo-app --region eu-west-3 --query 'imageIds[*]' --output json)" \
    --region eu-west-3
```

# Étape 10 : Configurer une lifecycle policy

Les lifecycle policies permettent de nettoyer automatiquement les anciennes images pour économiser de l'espace.

## 10.1 Créer une lifecycle policy

Créez un fichier : lifecycle-policy.json

```json
{
    "rules": [
        {
            "rulePriority": 1,
            "description": "Garder seulement les 3 dernières images",
            "selection": {
                "tagStatus": "any",
                "countType": "imageCountMoreThan",
                "countNumber": 3
            },
            "action": {
                "type": "expire"
            }
        }
    ]
}
```

## 10.2 Appliquer la policy

```bash
aws ecr put-lifecycle-policy \
    --repository-name tp-demo-app \
    --lifecycle-policy-text file://lifecycle-policy.json \
    --region eu-west-3
```

## 10.3 Tester la policy (dry run)

Avant d'appliquer réellement, testez ce qui serait supprimé :

```bash
aws ecr start-lifecycle-policy-preview \
    --repository-name tp-demo-app \
    --lifecycle-policy-text file://lifecycle-policy.json \
    --region eu-west-3
```

Puis récupérez les résultats :

```bash
aws ecr get-lifecycle-policy-preview \
    --repository-name tp-demo-app \
    --region eu-west-3
```

## 10.4 Exemples de policies avancées

Garder les images des 30 derniers jours :

```json
{
    "rules": [
        {
            "rulePriority": 1,
            "description": "Expire images older than 30 days",
            "selection": {
                "tagStatus": "any",
                "countType": "sinceImagePushed",
                "countUnit": "days",
                "countNumber": 30
            },
            "action": {
                "type": "expire"
            }
        }
    ]
}
```

Garder les tags prod/staging mais supprimer le reste :

```json
{
    "rules": [
        {
            "rulePriority": 1,
            "description": "Keep prod and staging tags",
            "selection": {
                "tagStatus": "tagged",
                "tagPrefixList": ["prod", "staging"],
                "countType": "imageCountMoreThan",
                "countNumber": 999
            },
            "action": {
                "type": "expire"
            }
        },
        {
            "rulePriority": 2,
            "description": "Expire untagged images after 1 day",
            "selection": {
                "tagStatus": "untagged",
                "countType": "sinceImagePushed",
                "countUnit": "days",
                "countNumber": 1
            },
            "action": {
                "type": "expire"
            }
        }
    ]
}
```

# Récapitulatif

## Ce que vous avez appris

1. Créer un repository ECR privé
2. Configurer AWS CLI pour ECR
3. S'authentifier auprès d'ECR avec Docker
4. Builder des images Docker localement
5. Tagger des images avec des conventions appropriées
6. Pusher des images vers ECR
7. Puller des images depuis ECR
8. Gérer les images (lister, supprimer)
9. Configurer des lifecycle policies pour automatiser le nettoyage
10. Bonnes pratiques de versioning d'images

## Ressources créées

| Ressource | Nom | Type | Coût Free Tier |
|-----------|-----|------|----------------|
| Repository ECR | tp-demo-app | Private | 500 MB/mois (12 mois) |
| Images Docker | 4 tags | Containers | Inclus dans 500 MB |

## Limites du Free Tier ECR

Offre Free Tier (12 premiers mois uniquement) :
- Stockage : 500 MB par mois
- Transfert sortant : 1 GB par mois vers Internet
- Transfert entrant : Gratuit et illimité

Après 12 mois ou dépassement :
- Stockage : 0,10 USD par GB/mois
- Transfert sortant : 0,09 USD par GB

## Tailles d'images typiques

- Image Alpine Node.js : 50-100 MB
- Image Ubuntu Node.js : 200-300 MB
- Image Python : 100-200 MB
- Image Java : 300-500 MB
- Image Go (compilée) : 10-30 MB

Avec 500 MB gratuits, vous pouvez stocker environ :
- 5 à 10 images Node.js Alpine
- 2 à 3 images Ubuntu
- 3 à 5 images Python

## Bonnes pratiques appliquées

1. Images Alpine pour réduire la taille
2. Multi-stage builds (non montré mais recommandé)
3. Tags multiples : latest, version, environnement, date
4. .dockerignore pour exclure fichiers inutiles
5. Lifecycle policies pour nettoyer automatiquement
6. Repository privé par défaut
7. Authentification sécurisée via AWS IAM

# BONUS : Aller plus loin

## Bonus 1 : Multi-stage build pour optimiser la taille

Remplacez votre Dockerfile par :

```dockerfile
# Stage 1: Build dependencies
FROM node:18-alpine AS builder

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install --production

# Stage 2: Runtime
FROM node:18-alpine

WORKDIR /usr/src/app

# Copier uniquement les node_modules et le code
COPY --from=builder /usr/src/app/node_modules ./node_modules
COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Avantage : Image finale plus petite car elle ne contient pas les outils de build.

## Bonus 2 : Scanner les vulnérabilités

Activer le scan automatique :

```bash
aws ecr put-image-scanning-configuration \
    --repository-name tp-demo-app \
    --image-scanning-configuration scanOnPush=true \
    --region eu-west-3
```

ATTENTION : Les scans génèrent des coûts supplémentaires après les 3 premiers mois.

Lancer un scan manuel :

```bash
aws ecr start-image-scan \
    --repository-name tp-demo-app \
    --image-id imageTag=latest \
    --region eu-west-3
```

Récupérer les résultats :

```bash
aws ecr describe-image-scan-findings \
    --repository-name tp-demo-app \
    --image-id imageTag=latest \
    --region eu-west-3
```

## Bonus 3 : Configurer la réplication cross-region

Pour répliquer vers une autre région (us-east-1 par exemple) :

Créez un fichier : replication-config.json

```json
{
    "rules": [
        {
            "destinations": [
                {
                    "region": "us-east-1",
                    "registryId": "123456789012"
                }
            ],
            "repositoryFilters": [
                {
                    "filter": "tp-demo-app",
                    "filterType": "PREFIX_MATCH"
                }
            ]
        }
    ]
}
```

Appliquer :

```bash
aws ecr put-replication-configuration \
    --replication-configuration file://replication-config.json \
    --region eu-west-3
```

ATTENTION : La réplication génère des coûts de transfert entre régions.

## Bonus 4 : Utiliser ECR avec Docker Compose

Fichier : docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    image: 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
```

Démarrer :

```bash
docker-compose up -d
```

## Bonus 5 : Déployer sur ECS depuis ECR

Créer une task definition ECS :

```json
{
  "family": "tp-demo-app",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest",
      "memory": 512,
      "cpu": 256,
      "essential": true,
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ]
    }
  ],
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "memory": "512",
  "cpu": "256"
}
```

Enregistrer la task :

```bash
aws ecs register-task-definition \
    --cli-input-json file://task-definition.json \
    --region eu-west-3
```

## Bonus 6 : CI/CD avec GitHub Actions

Fichier : .github/workflows/ecr-push.yml

```yaml
name: Build and Push to ECR

on:
  push:
    branches: [ main ]

env:
  AWS_REGION: eu-west-3
  ECR_REPOSITORY: tp-demo-app

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ env.AWS_REGION }}
    
    - name: Login to Amazon ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v1
    
    - name: Build, tag, and push image to Amazon ECR
      env:
        ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        IMAGE_TAG: ${{ github.sha }}
      run: |
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
        docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
```

## Bonus 7 : Permissions IAM minimales pour ECR

Créez une policy IAM pour un utilisateur CI/CD :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecr:GetAuthorizationToken"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage",
                "ecr:PutImage",
                "ecr:InitiateLayerUpload",
                "ecr:UploadLayerPart",
                "ecr:CompleteLayerUpload"
            ],
            "Resource": "arn:aws:ecr:eu-west-3:123456789012:repository/tp-demo-app"
        }
    ]
}
```

## Bonus 8 : Optimiser l'image avec distroless

Pour une image encore plus petite et sécurisée :

```dockerfile
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .

FROM gcr.io/distroless/nodejs18-debian11
COPY --from=builder /app /app
WORKDIR /app
EXPOSE 3000
CMD ["app.js"]
```

# Nettoyage : Supprimer les ressources

Pour éviter des frais après expiration du Free Tier :

## 1. Supprimer toutes les images du repository

```bash
aws ecr batch-delete-image \
    --repository-name tp-demo-app \
    --image-ids "$(aws ecr list-images --repository-name tp-demo-app --region eu-west-3 --query 'imageIds[*]' --output json)" \
    --region eu-west-3
```

## 2. Supprimer le repository

```bash
aws ecr delete-repository \
    --repository-name tp-demo-app \
    --force \
    --region eu-west-3
```

L'option --force supprime le repository même s'il contient des images.

## 3. Supprimer les images Docker locales

```bash
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:latest
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:prod
docker rmi 123456789012.dkr.ecr.eu-west-3.amazonaws.com/tp-demo-app:2026-05-19
docker rmi tp-demo-app:latest
```

Ou supprimer toutes les images non utilisées :

```bash
docker image prune -a
```

# Comparaison : ECR vs Docker Hub vs autres registries

| Critère | ECR | Docker Hub | GitHub Container Registry |
|---------|-----|------------|---------------------------|
| Coût Free Tier | 500 MB (12 mois) | Gratuit illimité | Gratuit 500 MB |
| Repositories privés | Illimités | 1 gratuit | Illimités |
| Intégration AWS | Native | Via credentials | Via credentials |
| Scan vulnérabilités | Oui (payant) | Oui (payant) | Oui (gratuit) |
| Réplication géographique | Oui | Non | Oui |
| IAM Integration | Oui | Non | GitHub OAuth |
| Performance AWS | Excellente | Variable | Bonne |

## Quand utiliser ECR ?

- Applications déployées sur AWS (ECS, EKS, Lambda)
- Besoin d'intégration IAM
- Réplication multi-région requise
- Équipe déjà sur AWS
- Performances critiques

## Quand utiliser Docker Hub ?

- Images publiques open source
- Pas d'infrastructure AWS
- Besoin de visibilité publique
- Budget très serré
- Projets personnels

# Documentation officielle

- ECR User Guide :
  https://docs.aws.amazon.com/AmazonECR/latest/userguide/

- ECR API Reference :
  https://docs.aws.amazon.com/AmazonECR/latest/APIReference/

- ECR Pricing :
  https://aws.amazon.com/ecr/pricing/

- Docker Best Practices :
  https://docs.docker.com/develop/dev-best-practices/

# Points clés à retenir

1. ECR est un registry Docker privé managé par AWS
2. Authentification via AWS IAM et token temporaire (12h)
3. Images taguées avec format : ACCOUNT.dkr.ecr.REGION.amazonaws.com/REPO:TAG
4. Free Tier : 500 MB pendant 12 mois après inscription
5. Lifecycle policies automatisent le nettoyage des anciennes images
6. Réplication cross-region possible pour la haute disponibilité
7. Intégration native avec ECS, EKS, Lambda
8. Scan de vulnérabilités disponible mais payant
9. Transfert entrant gratuit, sortant limité à 1 GB/mois en Free Tier
10. Commande auth : aws ecr get-login-password | docker login