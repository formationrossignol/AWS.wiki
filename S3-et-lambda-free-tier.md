# TP AWS Free Tier : Traitement automatique d'images avec Lambda et S3

## Objectif

Créer un système serverless de traitement automatique d'images qui redimensionne et optimise les images uploadées sur S3. À la fin du TP, vous aurez une architecture event-driven qui traite automatiquement chaque image uploadée sans gérer de serveur.

## Compétences travaillées

- Création de fonctions Lambda
- Triggers S3 pour événements
- Traitement d'images avec Pillow (Python)
- Gestion des permissions IAM pour Lambda
- Variables d'environnement Lambda
- Logs CloudWatch
- Architecture serverless event-driven
- Gestion des layers Lambda

## Architecture cible

```txt
Utilisateur
    |
    | Upload image
    v
S3 Bucket Source (images-source)
    |
    | Événement s3:ObjectCreated:*
    v
Lambda Function (image-processor)
    |
    | Télécharge image
    | Redimensionne (300x300, 800x600)
    | Optimise qualité
    v
S3 Bucket Destination (images-processed)
    |
    +-- thumbnails/ (300x300)
    +-- medium/ (800x600)
```

## Prérequis

- Un compte AWS actif
- Accès à AWS Console
- Connaissances de base Python
- Navigateur web

## Durée estimée

1 heure

## Coût

100% Free Tier compatible
- Lambda : 1M requêtes/mois gratuit + 400 000 GB-secondes
- S3 : 5 GB stockage, 20 000 GET, 2 000 PUT
- CloudWatch Logs : 5 GB ingestion/mois

# Étape 1 : Créer les buckets S3

## 1.1 Créer le bucket source

1. AWS Console
2. S3
3. Create bucket

Bucket name :

```txt
images-source-ACCOUNT-ID
```

Remplacez ACCOUNT-ID par votre numéro de compte AWS.

Pour trouver votre Account ID :

```bash
aws sts get-caller-identity --query Account --output text
```

Exemple :

```txt
images-source-123456789012
```

Region :

```txt
eu-west-3 (Paris)
```

Block Public Access :

Laissez coché (Keep blocked).

Autres paramètres : valeurs par défaut

Cliquez sur Create bucket

## 1.2 Créer le bucket destination

1. Create bucket

Bucket name :

```txt
images-processed-123456789012
```

Utilisez le même Account ID.

Region :

```txt
eu-west-3
```

Create bucket

## 1.3 Vérifier les buckets

Menu S3 :

Vous devriez voir :
- images-source-123456789012
- images-processed-123456789012

# Étape 2 : Créer le rôle IAM pour Lambda

## 2.1 Accéder à IAM

1. AWS Console
2. IAM
3. Roles
4. Create role

## 2.2 Configurer le trusted entity

Trusted entity type :

```txt
AWS service
```

Use case :

```txt
Lambda
```

Next

## 2.3 Attacher les permissions

Recherchez et cochez les policies suivantes :

1. AWSLambdaBasicExecutionRole

Description : Permet d'écrire des logs dans CloudWatch.

2. Créer une policy custom pour S3

Cliquez sur Create policy (s'ouvre dans un nouvel onglet)

Sélectionnez JSON :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ReadSourceBucket",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::images-source-123456789012",
                "arn:aws:s3:::images-source-123456789012/*"
            ]
        },
        {
            "Sid": "WriteDestinationBucket",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "Resource": [
                "arn:aws:s3:::images-processed-123456789012/*"
            ]
        }
    ]
}
```

IMPORTANT : Remplacez 123456789012 par votre Account ID.

Next

Policy name :

```txt
Lambda-S3-ImageProcessor-Policy
```

Description :

```txt
Permet à Lambda de lire depuis images-source et écrire vers images-processed
```

Create policy

Retournez à l'onglet Create role et rafraîchissez la liste.

Recherchez Lambda-S3-ImageProcessor-Policy et cochez-la.

Next

## 2.4 Nommer le rôle

Role name :

```txt
Lambda-ImageProcessor-Role
```

Description :

```txt
Rôle pour fonction Lambda de traitement d'images
```

Create role

# Étape 3 : Créer la fonction Lambda

## 3.1 Accéder à Lambda

1. AWS Console
2. Lambda
3. Create function

## 3.2 Configurer la fonction

Author from scratch

Function name :

```txt
ImageProcessor
```

Runtime :

```txt
Python 3.11
```

Architecture :

```txt
x86_64
```

Permissions :

Expand Change default execution role

Execution role :

```txt
Use an existing role
```

Existing role :

```txt
Lambda-ImageProcessor-Role
```

Create function

# Étape 4 : Ajouter le layer Pillow

Lambda ne contient pas la bibliothèque Pillow (PIL) par défaut. Nous devons l'ajouter via un layer.

## 4.1 Créer le layer Pillow

Option 1 : Utiliser un layer public AWS

1. Dans votre fonction Lambda
2. Scrollez en bas vers Layers
3. Cliquez sur Add a layer
4. Choose a layer :

```txt
Specify an ARN
```

ARN du layer Pillow (pour Python 3.11 en eu-west-3) :

```txt
arn:aws:lambda:eu-west-3:770693421928:layer:Klayers-p311-pillow:1
```

Note : Ce layer est maintenu par Keith's Layers (Klayers), une source fiable de layers publics.

Si vous êtes dans une autre région, consultez : https://github.com/keithrozario/Klayers

5. Add

Option 2 : Créer votre propre layer (méthode avancée)

Si le layer public ne fonctionne pas, créez le vôtre :

```bash
# Sur votre machine locale
mkdir python
pip install pillow -t python/
zip -r pillow-layer.zip python

# Upload via console
# Lambda > Layers > Create layer
# Upload pillow-layer.zip
```

## 4.2 Vérifier le layer

Section Layers :

Vous devriez voir :

```txt
Klayers-p311-pillow (1)
```

# Étape 5 : Écrire le code Lambda

## 5.1 Remplacer le code

Cliquez sur l'onglet Code

Remplacez tout le contenu de lambda_function.py par :

```python
import json
import boto3
import os
from PIL import Image
from io import BytesIO
from urllib.parse import unquote_plus

s3_client = boto3.client('s3')

# Tailles de redimensionnement
SIZES = {
    'thumbnail': (300, 300),
    'medium': (800, 600)
}

def lambda_handler(event, context):
    """
    Fonction Lambda déclenchée par upload S3
    Redimensionne les images en plusieurs tailles
    """
    
    print(f"Événement reçu: {json.dumps(event)}")
    
    # Bucket de destination depuis variables d'environnement
    destination_bucket = os.environ.get('DESTINATION_BUCKET')
    
    if not destination_bucket:
        raise ValueError("Variable DESTINATION_BUCKET non définie")
    
    # Parcourir tous les records (généralement 1 par invocation)
    for record in event['Records']:
        # Extraire informations du bucket source
        source_bucket = record['s3']['bucket']['name']
        source_key = unquote_plus(record['s3']['object']['key'])
        
        print(f"Traitement: s3://{source_bucket}/{source_key}")
        
        # Ignorer les fichiers dans les dossiers processed
        if source_key.startswith('processed/'):
            print(f"Fichier déjà traité, ignoré: {source_key}")
            continue
        
        # Vérifier que c'est une image
        if not is_image(source_key):
            print(f"Fichier non image, ignoré: {source_key}")
            continue
        
        try:
            # Télécharger l'image depuis S3
            response = s3_client.get_object(Bucket=source_bucket, Key=source_key)
            image_data = response['Body'].read()
            
            # Ouvrir l'image avec Pillow
            image = Image.open(BytesIO(image_data))
            
            print(f"Image originale: {image.size}, format: {image.format}")
            
            # Conserver le format original ou convertir en JPEG si nécessaire
            original_format = image.format if image.format else 'JPEG'
            
            # Convertir en RGB si nécessaire (pour PNG avec transparence)
            if image.mode in ('RGBA', 'LA', 'P'):
                background = Image.new('RGB', image.size, (255, 255, 255))
                if image.mode == 'P':
                    image = image.convert('RGBA')
                background.paste(image, mask=image.split()[-1] if image.mode == 'RGBA' else None)
                image = background
            
            # Extraire nom de fichier sans extension
            filename = os.path.splitext(os.path.basename(source_key))[0]
            extension = get_extension(original_format)
            
            # Redimensionner pour chaque taille configurée
            for size_name, dimensions in SIZES.items():
                resized_image = resize_image(image, dimensions)
                
                # Sauvegarder en mémoire
                buffer = BytesIO()
                resized_image.save(buffer, format=original_format, quality=85, optimize=True)
                buffer.seek(0)
                
                # Créer la clé de destination
                destination_key = f"{size_name}/{filename}_{dimensions[0]}x{dimensions[1]}{extension}"
                
                # Uploader vers S3
                s3_client.put_object(
                    Bucket=destination_bucket,
                    Key=destination_key,
                    Body=buffer,
                    ContentType=f'image/{original_format.lower()}'
                )
                
                print(f"Créé: s3://{destination_bucket}/{destination_key}")
            
            return {
                'statusCode': 200,
                'body': json.dumps({
                    'message': 'Image traitée avec succès',
                    'source': f's3://{source_bucket}/{source_key}',
                    'sizes_created': list(SIZES.keys())
                })
            }
            
        except Exception as e:
            print(f"Erreur lors du traitement de {source_key}: {str(e)}")
            raise e

def is_image(key):
    """Vérifie si le fichier est une image basé sur l'extension"""
    valid_extensions = ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp']
    return any(key.lower().endswith(ext) for ext in valid_extensions)

def get_extension(format):
    """Retourne l'extension de fichier appropriée"""
    extensions = {
        'JPEG': '.jpg',
        'PNG': '.png',
        'GIF': '.gif',
        'BMP': '.bmp',
        'WEBP': '.webp'
    }
    return extensions.get(format, '.jpg')

def resize_image(image, size):
    """
    Redimensionne l'image en préservant le ratio
    """
    # Calculer le ratio
    image.thumbnail(size, Image.Resampling.LANCZOS)
    return image
```

Cliquez sur Deploy pour sauvegarder.

## 5.2 Comprendre le code

Imports :
- boto3 : SDK AWS pour Python
- PIL (Pillow) : Traitement d'images
- BytesIO : Manipulation de fichiers en mémoire

lambda_handler :
- Point d'entrée de la fonction
- event : Contient les informations S3
- context : Métadonnées d'exécution

Logique :
1. Parse l'événement S3
2. Télécharge l'image
3. Ouvre avec Pillow
4. Redimensionne en 2 tailles
5. Upload vers bucket destination

is_image :
- Filtre les fichiers non-images

resize_image :
- Utilise thumbnail() qui préserve le ratio

# Étape 6 : Configurer les variables d'environnement

## 6.1 Ajouter la variable DESTINATION_BUCKET

1. Onglet Configuration
2. Environment variables
3. Edit
4. Add environment variable

Key :

```txt
DESTINATION_BUCKET
```

Value :

```txt
images-processed-123456789012
```

Remplacez par votre bucket réel.

5. Save

## 6.2 Augmenter la mémoire et le timeout

1. Configuration
2. General configuration
3. Edit

Memory :

```txt
512 MB
```

Raison : Traitement d'images consomme de la mémoire.

Timeout :

```txt
1 min 0 sec
```

Raison : Téléchargement + traitement peut prendre du temps.

Ephemeral storage :

```txt
512 MB
```

Laissez par défaut.

4. Save

# Étape 7 : Configurer le trigger S3

## 7.1 Ajouter un trigger

1. Onglet Configuration
2. Triggers
3. Add trigger

## 7.2 Configurer le trigger

Select a source :

```txt
S3
```

Bucket :

Sélectionnez :

```txt
images-source-123456789012
```

Event types :

```txt
All object create events
```

Ou pour être plus précis :

```txt
PUT
POST
```

Prefix (optionnel) :

Laissez vide pour traiter tous les uploads.

Suffix (optionnel) :

Vous pouvez filtrer par extension, exemple :

```txt
.jpg
```

Mais laissez vide pour traiter toutes les images.

Cochez :

```txt
I acknowledge that using the same S3 bucket for both input and output is not recommended
```

Note : Nous utilisons 2 buckets différents, donc pas de risque de boucle infinie.

Add

## 7.3 Vérifier le trigger

Section Triggers :

Vous devriez voir :

```txt
S3 (images-source-123456789012)
Enabled
```

# Étape 8 : Tester la fonction

## 8.1 Préparer une image de test

Téléchargez une image ou utilisez une de vos photos.

Format : JPG, PNG, ou autre format image.

Taille recommandée : Entre 1 MB et 5 MB.

## 8.2 Uploader l'image sur S3

1. S3
2. Cliquez sur images-source-123456789012
3. Upload
4. Add files
5. Sélectionnez votre image (exemple : test-photo.jpg)
6. Upload

## 8.3 Vérifier l'exécution Lambda

1. Lambda
2. ImageProcessor
3. Monitor
4. View CloudWatch logs
5. Cliquez sur le dernier log stream

Vous devriez voir :

```txt
START RequestId: abc-123-def-456
Événement reçu: {"Records": [{"s3": {"bucket": {"name": "images-source-123456789012"}, ...}}]}
Traitement: s3://images-source-123456789012/test-photo.jpg
Image originale: (4000, 3000), format: JPEG
Créé: s3://images-processed-123456789012/thumbnail/test-photo_300x300.jpg
Créé: s3://images-processed-123456789012/medium/test-photo_800x600.jpg
END RequestId: abc-123-def-456
REPORT RequestId: abc-123-def-456 Duration: 3245.67 ms Billed Duration: 3246 ms Memory Size: 512 MB Max Memory Used: 245 MB
```

## 8.4 Vérifier les images redimensionnées

1. S3
2. images-processed-123456789012

Vous devriez voir 2 dossiers :

```txt
thumbnail/
medium/
```

Cliquez sur thumbnail/ :

```txt
test-photo_300x300.jpg
```

Téléchargez-le pour vérifier : l'image doit faire 300x300 pixels maximum (ou moins si ratio préservé).

Cliquez sur medium/ :

```txt
test-photo_800x600.jpg
```

Dimensions : 800x600 maximum.

# Étape 9 : Améliorer la fonction avec gestion d'erreurs

## 9.1 Code amélioré

Remplacez le code par cette version améliorée :

```python
import json
import boto3
import os
from PIL import Image
from io import BytesIO
from urllib.parse import unquote_plus
from datetime import datetime

s3_client = boto3.client('s3')

SIZES = {
    'thumbnail': (300, 300),
    'medium': (800, 600),
    'large': (1920, 1080)
}

def lambda_handler(event, context):
    """
    Fonction Lambda de traitement d'images avec gestion d'erreurs robuste
    """
    
    start_time = datetime.now()
    
    try:
        destination_bucket = os.environ.get('DESTINATION_BUCKET')
        
        if not destination_bucket:
            return error_response("Variable DESTINATION_BUCKET non définie", 500)
        
        results = []
        
        for record in event['Records']:
            source_bucket = record['s3']['bucket']['name']
            source_key = unquote_plus(record['s3']['object']['key'])
            source_size = record['s3']['object']['size']
            
            print(f"📥 Fichier reçu: {source_key} ({format_bytes(source_size)})")
            
            # Validations
            if source_key.startswith('processed/'):
                print(f"⏭️  Ignoré: fichier déjà traité")
                continue
            
            if not is_image(source_key):
                print(f"⏭️  Ignoré: pas une image")
                continue
            
            # Limite de taille (10 MB)
            if source_size > 10 * 1024 * 1024:
                print(f"❌ Erreur: fichier trop volumineux (> 10 MB)")
                continue
            
            try:
                result = process_image(source_bucket, source_key, destination_bucket)
                results.append(result)
                
            except Exception as e:
                print(f"❌ Erreur traitement {source_key}: {str(e)}")
                results.append({
                    'source': source_key,
                    'status': 'error',
                    'error': str(e)
                })
        
        elapsed_time = (datetime.now() - start_time).total_seconds()
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': f'{len(results)} image(s) traitée(s)',
                'results': results,
                'elapsed_time': f'{elapsed_time:.2f}s'
            })
        }
        
    except Exception as e:
        print(f"❌ Erreur fatale: {str(e)}")
        return error_response(str(e), 500)

def process_image(source_bucket, source_key, destination_bucket):
    """Traite une image complète"""
    
    # Téléchargement
    response = s3_client.get_object(Bucket=source_bucket, Key=source_key)
    image_data = response['Body'].read()
    
    # Ouverture
    image = Image.open(BytesIO(image_data))
    original_size = image.size
    original_format = image.format or 'JPEG'
    
    print(f"🖼️  Image: {original_size[0]}x{original_size[1]} {original_format}")
    
    # Conversion RGB si nécessaire
    if image.mode in ('RGBA', 'LA', 'P'):
        background = Image.new('RGB', image.size, (255, 255, 255))
        if image.mode == 'P':
            image = image.convert('RGBA')
        if image.mode in ('RGBA', 'LA'):
            background.paste(image, mask=image.split()[-1])
        else:
            background.paste(image)
        image = background
    
    filename = os.path.splitext(os.path.basename(source_key))[0]
    extension = get_extension(original_format)
    
    created_files = []
    total_saved_size = 0
    
    # Redimensionnement pour chaque taille
    for size_name, dimensions in SIZES.items():
        resized_image = resize_image(image.copy(), dimensions)
        
        buffer = BytesIO()
        resized_image.save(
            buffer, 
            format=original_format, 
            quality=85, 
            optimize=True
        )
        buffer.seek(0)
        
        file_size = buffer.tell()
        total_saved_size += file_size
        
        destination_key = f"{size_name}/{filename}_{dimensions[0]}x{dimensions[1]}{extension}"
        
        s3_client.put_object(
            Bucket=destination_bucket,
            Key=destination_key,
            Body=buffer,
            ContentType=f'image/{original_format.lower()}',
            Metadata={
                'original-file': source_key,
                'original-size': f'{original_size[0]}x{original_size[1]}',
                'processed-at': datetime.now().isoformat()
            }
        )
        
        created_files.append({
            'key': destination_key,
            'size': format_bytes(file_size),
            'dimensions': f'{resized_image.size[0]}x{resized_image.size[1]}'
        })
        
        print(f"✅ Créé: {size_name} ({resized_image.size[0]}x{resized_image.size[1]}) - {format_bytes(file_size)}")
    
    original_size_bytes = len(image_data)
    compression_ratio = (1 - total_saved_size / original_size_bytes) * 100
    
    print(f"💾 Économie: {compression_ratio:.1f}% ({format_bytes(original_size_bytes)} → {format_bytes(total_saved_size)})")
    
    return {
        'source': source_key,
        'status': 'success',
        'original_size': f'{original_size[0]}x{original_size[1]}',
        'created_files': created_files,
        'compression_ratio': f'{compression_ratio:.1f}%'
    }

def is_image(key):
    """Vérifie extension image"""
    valid_extensions = ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp']
    return any(key.lower().endswith(ext) for ext in valid_extensions)

def get_extension(format):
    """Retourne extension appropriée"""
    extensions = {
        'JPEG': '.jpg',
        'PNG': '.png',
        'GIF': '.gif',
        'BMP': '.bmp',
        'WEBP': '.webp'
    }
    return extensions.get(format, '.jpg')

def resize_image(image, size):
    """Redimensionne avec préservation du ratio"""
    image.thumbnail(size, Image.Resampling.LANCZOS)
    return image

def format_bytes(bytes):
    """Formate taille en unités lisibles"""
    for unit in ['B', 'KB', 'MB', 'GB']:
        if bytes < 1024.0:
            return f"{bytes:.1f} {unit}"
        bytes /= 1024.0
    return f"{bytes:.1f} TB"

def error_response(message, status_code):
    """Génère réponse d'erreur"""
    return {
        'statusCode': status_code,
        'body': json.dumps({
            'error': message
        })
    }
```

Deploy

## 9.2 Nouveautés de cette version

- Logs avec emojis pour meilleure lisibilité
- Métadonnées sur fichiers créés
- Calcul du taux de compression
- Validation taille maximale (10 MB)
- Gestion robuste des erreurs
- Statistiques détaillées
- Ajout d'une taille "large" (1920x1080)

## 9.3 Tester avec la nouvelle version

Uploadez une nouvelle image et consultez les logs.

Résultat attendu :

```txt
📥 Fichier reçu: landscape.jpg (4.2 MB)
🖼️  Image: 4000x3000 JPEG
✅ Créé: thumbnail (300x225) - 15.3 KB
✅ Créé: medium (800x600) - 87.4 KB
✅ Créé: large (1920x1440) - 421.6 KB
💾 Économie: 87.5% (4.2 MB → 524.3 KB)
```

# Étape 10 : Créer une page web pour uploader

## 10.1 Créer un bucket pour le site web

1. S3
2. Create bucket

Bucket name :

```txt
image-uploader-web-123456789012
```

Region : eu-west-3

Block Public Access : Décochez tout

Cochez : I acknowledge...

Create bucket

## 10.2 Activer Static Website Hosting

1. Cliquez sur image-uploader-web-123456789012
2. Properties
3. Static website hosting
4. Edit

Static website hosting : Enable

Index document :

```txt
index.html
```

Save changes

## 10.3 Ajouter une Bucket Policy publique

1. Permissions
2. Bucket policy
3. Edit

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::image-uploader-web-123456789012/*"
        }
    ]
}
```

Remplacez par votre nom de bucket.

Save changes

## 10.4 Créer le fichier HTML

Créez localement : index.html

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Image Processor - Lambda + S3</title>
    <script src="https://sdk.amazonaws.com/js/aws-sdk-2.1000.0.min.js"></script>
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
            max-width: 600px;
            width: 100%;
        }
        
        h1 {
            color: #667eea;
            margin-bottom: 10px;
        }
        
        .subtitle {
            color: #6c757d;
            margin-bottom: 30px;
        }
        
        .upload-area {
            border: 3px dashed #667eea;
            border-radius: 10px;
            padding: 40px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .upload-area:hover {
            background: #f8f9ff;
            border-color: #764ba2;
        }
        
        .upload-area.dragover {
            background: #e7f3ff;
            border-color: #0066cc;
        }
        
        input[type="file"] {
            display: none;
        }
        
        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 20px;
            transition: transform 0.2s;
        }
        
        .btn:hover {
            transform: translateY(-2px);
        }
        
        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
        
        .preview {
            margin-top: 20px;
            text-align: center;
        }
        
        .preview img {
            max-width: 100%;
            max-height: 300px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .status {
            margin-top: 20px;
            padding: 15px;
            border-radius: 10px;
            display: none;
        }
        
        .status.success {
            background: #d4edda;
            border: 1px solid #c3e6cb;
            color: #155724;
            display: block;
        }
        
        .status.error {
            background: #f8d7da;
            border: 1px solid #f5c6cb;
            color: #721c24;
            display: block;
        }
        
        .status.info {
            background: #d1ecf1;
            border: 1px solid #bee5eb;
            color: #0c5460;
            display: block;
        }
        
        .progress {
            margin-top: 20px;
            display: none;
        }
        
        .progress-bar {
            height: 30px;
            background: #e9ecef;
            border-radius: 15px;
            overflow: hidden;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            transition: width 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Image Processor</h1>
        <p class="subtitle">Upload une image pour la redimensionner automatiquement</p>
        
        <div class="upload-area" id="uploadArea">
            <p>🖼️ Glissez une image ici</p>
            <p>ou</p>
            <button class="btn" onclick="document.getElementById('fileInput').click()">
                Choisir un fichier
            </button>
            <input type="file" id="fileInput" accept="image/*">
        </div>
        
        <div class="preview" id="preview"></div>
        
        <div class="progress" id="progress">
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill">0%</div>
            </div>
        </div>
        
        <button class="btn" id="uploadBtn" style="display:none;" onclick="uploadImage()">
            📤 Upload et traiter
        </button>
        
        <div class="status" id="status"></div>
    </div>
    
    <script>
        // CONFIGURATION AWS - À REMPLACER
        const REGION = 'eu-west-3';
        const BUCKET_NAME = 'images-source-123456789012';
        const IDENTITY_POOL_ID = 'eu-west-3:XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX';
        
        // Configuration AWS SDK
        AWS.config.region = REGION;
        AWS.config.credentials = new AWS.CognitoIdentityCredentials({
            IdentityPoolId: IDENTITY_POOL_ID
        });
        
        const s3 = new AWS.S3();
        let selectedFile = null;
        
        // Éléments DOM
        const uploadArea = document.getElementById('uploadArea');
        const fileInput = document.getElementById('fileInput');
        const preview = document.getElementById('preview');
        const uploadBtn = document.getElementById('uploadBtn');
        const status = document.getElementById('status');
        const progress = document.getElementById('progress');
        const progressFill = document.getElementById('progressFill');
        
        // Drag & Drop
        uploadArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            uploadArea.classList.add('dragover');
        });
        
        uploadArea.addEventListener('dragleave', () => {
            uploadArea.classList.remove('dragover');
        });
        
        uploadArea.addEventListener('drop', (e) => {
            e.preventDefault();
            uploadArea.classList.remove('dragover');
            const file = e.dataTransfer.files[0];
            handleFile(file);
        });
        
        // File input
        fileInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            handleFile(file);
        });
        
        function handleFile(file) {
            if (!file || !file.type.startsWith('image/')) {
                showStatus('Veuillez sélectionner une image', 'error');
                return;
            }
            
            if (file.size > 10 * 1024 * 1024) {
                showStatus('Fichier trop volumineux (max 10 MB)', 'error');
                return;
            }
            
            selectedFile = file;
            
            // Prévisualisation
            const reader = new FileReader();
            reader.onload = (e) => {
                preview.innerHTML = `
                    <img src="${e.target.result}" alt="Preview">
                    <p>${file.name} (${formatBytes(file.size)})</p>
                `;
            };
            reader.readAsDataURL(file);
            
            uploadBtn.style.display = 'block';
            status.style.display = 'none';
        }
        
        async function uploadImage() {
            if (!selectedFile) return;
            
            uploadBtn.disabled = true;
            progress.style.display = 'block';
            showStatus('Upload en cours...', 'info');
            
            const params = {
                Bucket: BUCKET_NAME,
                Key: selectedFile.name,
                Body: selectedFile,
                ContentType: selectedFile.type
            };
            
            try {
                await s3.upload(params)
                    .on('httpUploadProgress', (evt) => {
                        const percent = Math.round((evt.loaded / evt.total) * 100);
                        progressFill.style.width = percent + '%';
                        progressFill.textContent = percent + '%';
                    })
                    .promise();
                
                showStatus('✅ Image uploadée et en cours de traitement par Lambda !', 'success');
                
                // Réinitialiser
                setTimeout(() => {
                    selectedFile = null;
                    preview.innerHTML = '';
                    uploadBtn.style.display = 'none';
                    fileInput.value = '';
                    progress.style.display = 'none';
                    progressFill.style.width = '0%';
                }, 3000);
                
            } catch (error) {
                showStatus('❌ Erreur: ' + error.message, 'error');
            } finally {
                uploadBtn.disabled = false;
            }
        }
        
        function showStatus(message, type) {
            status.textContent = message;
            status.className = 'status ' + type;
        }
        
        function formatBytes(bytes) {
            if (bytes < 1024) return bytes + ' B';
            if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + ' KB';
            return (bytes / (1024 * 1024)).toFixed(1) + ' MB';
        }
    </script>
</body>
</html>
```

IMPORTANT : Ce code nécessite Cognito Identity Pool (étape suivante).

## 10.5 Créer un Cognito Identity Pool

Pour que le site web puisse uploader sur S3 :

1. AWS Console
2. Cognito
3. Manage Identity Pools
4. Create new identity pool

Identity pool name :

```txt
ImageUploaderIdentityPool
```

Unauthenticated identities : Coché

Create Pool

Permissions :

Cliquez sur Allow

Cela crée automatiquement un rôle IAM.

Notez l'Identity Pool ID :

```txt
eu-west-3:12345678-1234-1234-1234-123456789012
```

## 10.6 Ajouter permissions S3 au rôle Cognito

1. IAM
2. Roles
3. Cherchez Cognito_ImageUploaderIdentityPoolUnauth_Role
4. Add permissions
5. Create inline policy

JSON :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "Resource": "arn:aws:s3:::images-source-123456789012/*"
        }
    ]
}
```

Policy name : S3UploadAccess

Create policy

## 10.7 Mettre à jour index.html

Modifiez les constantes :

```javascript
const REGION = 'eu-west-3';
const BUCKET_NAME = 'images-source-123456789012'; // Votre bucket
const IDENTITY_POOL_ID = 'eu-west-3:12345678-1234-1234-1234-123456789012'; // Votre pool ID
```

## 10.8 Uploader index.html

1. S3
2. image-uploader-web-123456789012
3. Upload
4. Add files : index.html
5. Upload

## 10.9 Tester le site web

1. Properties
2. Static website hosting
3. Cliquez sur l'URL

Exemple :

```txt
http://image-uploader-web-123456789012.s3-website.eu-west-3.amazonaws.com
```

Testez :

1. Glissez une image
2. Cliquez sur Upload et traiter
3. Attendez la barre de progression
4. Message de succès

Vérifiez S3 images-processed pour voir les images redimensionnées.

# Récapitulatif

## Ce que vous avez appris

1. Créer et configurer des fonctions Lambda
2. Utiliser des layers Lambda (Pillow)
3. Configurer des triggers S3
4. Traiter des images avec Pillow
5. Gérer les permissions IAM pour Lambda
6. Variables d'environnement Lambda
7. Logs et monitoring CloudWatch
8. Architecture event-driven serverless
9. Cognito Identity Pool pour uploads web
10. Static website hosting S3

## Ressources créées

| Ressource | Nom | Coût Free Tier |
|-----------|-----|----------------|
| Fonction Lambda | ImageProcessor | 1M requêtes/mois |
| Bucket S3 source | images-source-* | 5 GB gratuit |
| Bucket S3 processed | images-processed-* | 5 GB gratuit |
| Rôle IAM | Lambda-ImageProcessor-Role | Gratuit |
| Cognito Identity Pool | ImageUploaderIdentityPool | Gratuit |
| CloudWatch Logs | /aws/lambda/ImageProcessor | 5 GB/mois |

## Architecture finale

```txt
Site web S3 (upload)
     |
     | Cognito Identity Pool
     v
S3 Bucket Source
     |
     | S3 Event Trigger
     v
Lambda Function (512 MB, Python 3.11)
     |
     | + Layer Pillow
     | + IAM Role
     v
S3 Bucket Processed
     |
     +-- thumbnail/ (300x300)
     +-- medium/ (800x600)
     +-- large/ (1920x1080)
```

# BONUS : Aller plus loin

## Bonus 1 : Ajouter filigrane (watermark)

```python
from PIL import ImageDraw, ImageFont

def add_watermark(image, text="© Mon Site"):
    """Ajoute un filigrane"""
    draw = ImageDraw.Draw(image)
    width, height = image.size
    
    # Position en bas à droite
    x = width - 200
    y = height - 50
    
    # Dessiner rectangle semi-transparent
    draw.rectangle([(x, y), (width, height)], fill=(0, 0, 0, 128))
    
    # Ajouter texte
    draw.text((x + 10, y + 10), text, fill=(255, 255, 255, 255))
    
    return image
```

Ajouter dans process_image avant resize.

## Bonus 2 : Conversion de format

```python
def convert_to_webp(image):
    """Convertit en WebP pour compression optimale"""
    buffer = BytesIO()
    image.save(buffer, format='WEBP', quality=80, method=6)
    buffer.seek(0)
    return buffer
```

## Bonus 3 : Détection de visages avec Rekognition

```python
rekognition = boto3.client('rekognition')

def detect_faces(bucket, key):
    """Détecte les visages dans l'image"""
    response = rekognition.detect_faces(
        Image={'S3Object': {'Bucket': bucket, 'Name': key}},
        Attributes=['ALL']
    )
    return len(response['FaceDetails'])
```

## Bonus 4 : SNS notification après traitement

```python
sns = boto3.client('sns')

def send_notification(topic_arn, message):
    """Envoie notification SNS"""
    sns.publish(
        TopicArn=topic_arn,
        Subject='Image traitée',
        Message=message
    )
```

## Bonus 5 : DynamoDB pour métadonnées

```python
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('ProcessedImages')

def save_metadata(image_id, metadata):
    """Sauvegarde métadonnées"""
    table.put_item(Item={
        'ImageId': image_id,
        'OriginalSize': metadata['size'],
        'ProcessedAt': metadata['timestamp'],
        'Sizes': metadata['sizes']
    })
```

## Bonus 6 : Step Functions pour workflow complexe

```json
{
  "StartAt": "ProcessImage",
  "States": {
    "ProcessImage": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ImageProcessor",
      "Next": "DetectFaces"
    },
    "DetectFaces": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:FaceDetector",
      "Next": "SendNotification"
    },
    "SendNotification": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:Notifier",
      "End": true
    }
  }
}
```

## Bonus 7 : API Gateway pour upload direct

Créer une API REST :

1. API Gateway
2. Create API
3. REST API
4. Actions > Create Resource : /upload
5. Actions > Create Method : POST
6. Integration type : Lambda
7. Lambda function : ImageProcessor

## Bonus 8 : CloudFront pour CDN

1. CloudFront
2. Create distribution
3. Origin : images-processed-123456789012.s3.eu-west-3.amazonaws.com
4. Viewer protocol : Redirect HTTP to HTTPS
5. Create distribution

URL CloudFront :

```txt
https://d1234abcd5678.cloudfront.net/thumbnail/image_300x300.jpg
```

# Nettoyage : Supprimer les ressources

## 1. Supprimer le trigger Lambda

1. Lambda > ImageProcessor
2. Configuration > Triggers
3. Sélectionnez S3
4. Delete

## 2. Supprimer la fonction Lambda

1. Lambda > Functions
2. ImageProcessor
3. Actions > Delete
4. Confirmez

## 3. Vider et supprimer les buckets

Pour chaque bucket :

1. S3
2. Sélectionnez le bucket
3. Empty (vider le contenu)
4. Confirmez
5. Delete
6. Confirmez

Buckets à supprimer :
- images-source-123456789012
- images-processed-123456789012
- image-uploader-web-123456789012

## 4. Supprimer le rôle IAM

1. IAM > Roles
2. Lambda-ImageProcessor-Role
3. Delete
4. Confirmez

## 5. Supprimer la policy IAM custom

1. IAM > Policies
2. Lambda-S3-ImageProcessor-Policy
3. Actions > Delete
4. Confirmez

## 6. Supprimer Cognito Identity Pool

1. Cognito
2. Manage Identity Pools
3. ImageUploaderIdentityPool
4. Edit identity pool
5. Delete identity pool

# Documentation officielle

- AWS Lambda :
  https://docs.aws.amazon.com/lambda/

- Lambda Layers :
  https://docs.aws.amazon.com/lambda/latest/dg/configuration-layers.html

- S3 Event Notifications :
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html

- Pillow Documentation :
  https://pillow.readthedocs.io/

# Points clés à retenir

1. Lambda est serverless : pas de serveur à gérer
2. Free Tier : 1M requêtes/mois + 400 000 GB-secondes
3. Triggers S3 déclenchent Lambda automatiquement
4. Layers ajoutent des bibliothèques externes (Pillow)
5. IAM Role définit les permissions de Lambda
6. Variables d'environnement configurent la fonction
7. CloudWatch Logs pour debugging et monitoring
8. BytesIO évite d'écrire sur disque (ephemeral storage)
9. Timeout et mémoire impactent les performances et coûts
10. Architecture event-driven = découplage et scalabilité