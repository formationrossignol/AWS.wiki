# TP AWS Free Tier : Déployer un site web statique sur Amazon S3

# Objectif

Déployer un site web statique sur Amazon S3 en utilisant uniquement des ressources compatibles Free Tier.

# Prérequis

- Un compte AWS
- Être connecté à la console AWS
- Un fichier `index.html`

# Étape 1 : Ouvrir le service S3

1. Aller dans :
   - AWS Console
   - Services
   - S3

2. Cliquer sur :
   - Create bucket

# Étape 2 : Créer le bucket S3

## Bucket name

Choisir un nom unique.

Exemple :

```txt
mon-site-static-demo-12345
```

## AWS Region

Choisir une région AWS.

Exemple :

```txt
eu-west-3
```

# Étape 3 : Configurer les accès publics

1. Désactiver :

```txt
Block all public access
```

2. Confirmer l’avertissement AWS.

Cette configuration est volontaire pour le TP.

# Étape 4 : Créer le bucket

1. Cliquer sur :

```txt
Create bucket
```

# Étape 5 : Activer l’hébergement statique

1. Ouvrir le bucket créé.

2. Aller dans :
   - Properties

3. Descendre jusqu’à :

```txt
Static website hosting
```

4. Cliquer sur :
   - Edit

5. Activer :

```txt
Enable
```

6. Choisir :

```txt
Host a static website
```

# Étape 6 : Définir les fichiers du site

## Index document

```txt
index.html
```

## Error document

```txt
error.html
```

(optionnel)

# Étape 7 : Sauvegarder la configuration

1. Cliquer sur :

```txt
Save changes
```

# Étape 8 : Ajouter une bucket policy publique

1. Aller dans :
   - Permissions

2. Descendre jusqu’à :
   - Bucket policy

3. Ajouter la policy suivante :

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::mon-site-static-demo-12345/*"
      ]
    }
  ]
}
```

Remplacer :

```txt
mon-site-static-demo-12345
```

par le nom réel du bucket.

# Étape 9 : Créer un fichier index.html

Créer un fichier :

```txt
index.html
```

Contenu minimal :

```html
<!DOCTYPE html>
<html>
<head>
    <title>Mon site AWS S3</title>
</head>
<body>
    <h1>Mon premier site statique AWS</h1>
    <p>Déployé avec Amazon S3</p>
</body>
</html>
```

# Étape 10 : Uploader les fichiers

1. Aller dans :
   - Objects

2. Cliquer sur :
   - Upload

3. Ajouter :
   - index.html
   - CSS
   - JavaScript
   - images

4. Cliquer sur :
   - Upload

# Étape 11 : Récupérer l’URL du site

1. Retourner dans :
   - Properties

2. Descendre jusqu’à :

```txt
Static website hosting
```

3. Copier :
   - Bucket website endpoint

Exemple :

```txt
http://mon-site-static-demo-12345.s3-website.eu-west-3.amazonaws.com
```

# Étape 12 : Tester le site

1. Ouvrir l’URL dans un navigateur.

2. Vérifier :
   - que le site est accessible ;
   - que les fichiers CSS et JS fonctionnent ;
   - que les images s’affichent correctement.

# Étape 13 : Mise à jour du site

1. Modifier le fichier :

```txt
index.html
```

2. Réuploader le fichier dans S3.

3. Rafraîchir le navigateur.

# Étape 14 : Nettoyage

Important pour éviter les coûts.

1. Supprimer tous les objets du bucket.

2. Aller dans :
   - S3
   - Buckets

3. Sélectionner le bucket.

4. Cliquer sur :

```txt
Delete
```

5. Confirmer la suppression.

# Résultat attendu

À la fin du TP :
- un site statique est hébergé sur S3 ;
- le site est accessible publiquement ;
- les fichiers HTML/CSS/JS sont servis par AWS ;
- le fonctionnement de l’hébergement statique S3 est compris.

# Bonus possibles

- Ajouter un nom de domaine Route53
- Ajouter HTTPS avec CloudFront
- Déployer un site Bootstrap
- Déployer un site React/Vue/Angular
- Automatiser avec Terraform
- Pipeline CI/CD vers S3
- Cache CDN CloudFront

# Documentation officielle AWS

- Amazon S3 :
  https://docs.aws.amazon.com/s3/

- Hébergement statique S3 :
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html