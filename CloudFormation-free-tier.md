# TP AWS Free Tier : Infrastructure as Code avec CloudFormation

## Objectif

Maîtriser les bases de l'Infrastructure as Code (IaC) avec AWS CloudFormation en créant des templates YAML, déployant des stacks contenant plusieurs ressources AWS (S3, Lambda, IAM), et en gérant les mises à jour de stacks. À la fin du TP, vous saurez créer, déployer, mettre à jour et supprimer des infrastructures AWS de manière reproductible.

## Compétences travaillées

- Écriture de templates CloudFormation en YAML
- Syntaxe et structure CloudFormation
- Déploiement de stacks
- Paramètres et outputs
- Fonctions intrinsèques CloudFormation
- Gestion des dépendances entre ressources
- Mise à jour de stacks (change sets)
- Rollback automatique
- Bonnes pratiques IaC

## Architecture cible

```txt
CloudFormation Stack
    |
    +-- S3 Bucket (stockage)
    |   |
    |   +-- Versioning activé
    |   +-- Encryption activée
    |
    +-- Lambda Function
    |   |
    |   +-- Runtime: Python 3.11
    |   +-- Trigger: S3 upload
    |
    +-- IAM Role (pour Lambda)
        |
        +-- Policy: accès S3 et CloudWatch Logs
```

## Prérequis

- Un compte AWS actif
- Accès à AWS Console
- Éditeur de texte (VS Code, Sublime, Notepad++)
- Connaissances de base YAML
- AWS CLI installé (optionnel)

## Durée estimée

1 heure 30 minutes

## Coût

100% Free Tier compatible
- CloudFormation : Gratuit
- S3 : 5 GB gratuit
- Lambda : 1M requêtes/mois gratuit
- CloudWatch Logs : 5 GB gratuit

# Étape 1 : Comprendre CloudFormation

## 1.1 Concepts clés

Template :
- Fichier texte (JSON ou YAML) décrivant l'infrastructure
- Déclaratif : vous décrivez l'état désiré, pas les étapes

Stack :
- Instance déployée d'un template
- Ensemble de ressources gérées comme une unité
- Peut être créée, mise à jour, supprimée

Change Set :
- Prévisualisation des modifications avant application
- Permet de valider les changements

Drift Detection :
- Détecte les modifications manuelles hors CloudFormation

## 1.2 Structure d'un template CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Description du template

Parameters:
  # Entrées paramétrables

Resources:
  # Ressources AWS à créer (OBLIGATOIRE)

Outputs:
  # Valeurs à retourner après déploiement
```

## 1.3 Avantages de CloudFormation

- Infrastructure reproductible
- Versioning avec Git
- Documentation automatique
- Rollback automatique en cas d'erreur
- Gestion des dépendances
- Gratuit (vous payez uniquement les ressources créées)

# Étape 2 : Créer un template simple avec S3

## 2.1 Créer le fichier template

Créez un fichier : s3-simple.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Template CloudFormation simple - Bucket S3

Resources:
  MonPremierBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: tp-cloudformation-bucket-2026
      VersioningConfiguration:
        Status: Enabled
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Environment
          Value: Formation
        - Key: ManagedBy
          Value: CloudFormation

Outputs:
  BucketName:
    Description: Nom du bucket S3 créé
    Value: !Ref MonPremierBucket
  
  BucketArn:
    Description: ARN du bucket S3
    Value: !GetAtt MonPremierBucket.Arn
```

IMPORTANT : Le nom du bucket doit être unique globalement. Changez tp-cloudformation-bucket-2026 par un nom unique.

## 2.2 Comprendre le template

AWSTemplateFormatVersion :
- Version du format CloudFormation
- Toujours '2010-09-09' (n'a pas changé)

Description :
- Description lisible du template

Resources :
- Section obligatoire
- Contient toutes les ressources AWS

MonPremierBucket :
- Nom logique de la ressource (utilisé dans le template)
- Peut être n'importe quel nom valide

Type :
- Type de ressource AWS
- Format : AWS::Service::ResourceType
- Exemple : AWS::S3::Bucket

Properties :
- Configuration spécifique de la ressource

!Ref et !GetAtt :
- Fonctions intrinsèques CloudFormation
- !Ref retourne l'identifiant de la ressource
- !GetAtt retourne un attribut spécifique

## 2.3 Valider le template (optionnel)

Si AWS CLI est installé :

```bash
aws cloudformation validate-template --template-body file://s3-simple.yaml
```

Résultat attendu :

```json
{
    "Parameters": [],
    "Description": "Template CloudFormation simple - Bucket S3"
}
```

# Étape 3 : Déployer la stack

## 3.1 Via AWS Console

1. AWS Console
2. Recherchez CloudFormation
3. Cliquez sur CloudFormation
4. Cliquez sur Create stack
5. Sélectionnez With new resources (standard)

## 3.2 Uploader le template

Specify template :

Sélectionnez :

```txt
Upload a template file
```

Cliquez sur Choose file et sélectionnez s3-simple.yaml

Cliquez sur Next

## 3.3 Spécifier les détails de la stack

Stack name :

```txt
tp-s3-stack
```

IMPORTANT : Le nom de la stack doit être unique dans votre compte et région.

Pas de parameters à cette étape car notre template n'en a pas.

Cliquez sur Next

## 3.4 Configurer les options de stack

Stack options (tous optionnels pour ce TP) :

Tags :

```txt
Key: Project, Value: Formation
Key: Owner, Value: VotreNom
```

Permissions :
- Laissez vide (utilise vos permissions)

Stack failure options :
- Roll back all stack resources : Sélectionné (recommandé)

Advanced options :
- Laissez les valeurs par défaut

Cliquez sur Next

## 3.5 Réviser et créer

Vérifiez le résumé :

- Stack name : tp-s3-stack
- Template : s3-simple.yaml
- Resources : 1 resource (AWS::S3::Bucket)

Scrollez en bas et cliquez sur Submit

## 3.6 Surveiller la création

Vous êtes redirigé vers la page de la stack.

Onglet Events :

Vous verrez les événements en temps réel :

```txt
CREATE_IN_PROGRESS  AWS::S3::Bucket       MonPremierBucket
CREATE_COMPLETE     AWS::S3::Bucket       MonPremierBucket
CREATE_COMPLETE     AWS::CloudFormation::Stack  tp-s3-stack
```

Statut de la stack :

```txt
CREATE_COMPLETE
```

Temps de création : environ 30 secondes

## 3.7 Vérifier les ressources créées

Onglet Resources :

| Logical ID | Physical ID | Type | Status |
|------------|-------------|------|--------|
| MonPremierBucket | tp-cloudformation-bucket-2026 | AWS::S3::Bucket | CREATE_COMPLETE |

Physical ID : nom réel de la ressource dans AWS

## 3.8 Consulter les outputs

Onglet Outputs :

| Key | Value | Description |
|-----|-------|-------------|
| BucketName | tp-cloudformation-bucket-2026 | Nom du bucket S3 créé |
| BucketArn | arn:aws:s3:::tp-cloudformation-bucket-2026 | ARN du bucket S3 |

## 3.9 Vérifier dans S3

1. Allez dans S3
2. Vous devriez voir votre bucket tp-cloudformation-bucket-2026
3. Cliquez dessus
4. Onglet Properties : Versioning = Enabled

# Étape 4 : Ajouter des paramètres au template

Les paramètres rendent les templates réutilisables.

## 4.1 Créer un template avec paramètres

Créez un fichier : s3-parametres.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Template CloudFormation avec paramètres

Parameters:
  BucketNamePrefix:
    Type: String
    Description: Préfixe du nom du bucket S3
    Default: tp-cloudformation
    AllowedPattern: ^[a-z0-9-]*$
    ConstraintDescription: Seulement minuscules, chiffres et tirets
  
  Environment:
    Type: String
    Description: Environnement de déploiement
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod
  
  EnableVersioning:
    Type: String
    Description: Activer le versioning sur le bucket
    Default: 'true'
    AllowedValues:
      - 'true'
      - 'false'

Resources:
  MonBucketParametre:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub '${BucketNamePrefix}-${Environment}-${AWS::AccountId}'
      VersioningConfiguration:
        Status: !If [EnableVersioningCondition, Enabled, Suspended]
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation

Conditions:
  EnableVersioningCondition: !Equals [!Ref EnableVersioning, 'true']

Outputs:
  BucketName:
    Description: Nom complet du bucket
    Value: !Ref MonBucketParametre
    Export:
      Name: !Sub '${AWS::StackName}-BucketName'
  
  BucketDomainName:
    Description: Domain name du bucket
    Value: !GetAtt MonBucketParametre.DomainName
```

## 4.2 Comprendre les nouveautés

Parameters :
- Définit les entrées paramétrables
- Types : String, Number, List, AWS-specific types

!Sub :
- Substitution de variables
- Remplace ${Variable} par sa valeur
- ${AWS::AccountId} : pseudo-paramètre (numéro de compte)

Conditions :
- Logique conditionnelle dans le template
- EnableVersioningCondition vérifie si EnableVersioning = 'true'

!If :
- Fonction conditionnelle
- Syntaxe : !If [Condition, ValeurSiVrai, ValeurSiFaux]

Export :
- Exporte une valeur pour utilisation dans d'autres stacks
- Format : !Sub '${AWS::StackName}-BucketName'

## 4.3 Déployer avec paramètres

1. CloudFormation puis Create stack
2. Upload s3-parametres.yaml
3. Next

Stack name :

```txt
tp-s3-parametres-stack
```

Parameters :

BucketNamePrefix :

```txt
mon-projet
```

Environment :

```txt
dev
```

EnableVersioning :

```txt
true
```

4. Next puis Next puis Submit

Résultat : Bucket créé avec nom :

```txt
mon-projet-dev-123456789012
```

# Étape 5 : Ajouter Lambda au template

## 5.1 Créer le template complet S3 + Lambda

Créez un fichier : s3-lambda-complete.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Stack complete S3 + Lambda avec trigger

Parameters:
  ProjectName:
    Type: String
    Description: Nom du projet
    Default: tp-cloudformation
  
  Environment:
    Type: String
    Description: Environnement
    Default: dev
    AllowedValues:
      - dev
      - prod

Resources:
  # Bucket S3
  SourceBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub '${ProjectName}-source-${Environment}-${AWS::AccountId}'
      NotificationConfiguration:
        LambdaConfigurations:
          - Event: s3:ObjectCreated:*
            Function: !GetAtt ProcessorFunction.Arn
      Tags:
        - Key: Name
          Value: Source Bucket
        - Key: Environment
          Value: !Ref Environment

  # Permission pour S3 d'invoquer Lambda
  LambdaInvokePermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref ProcessorFunction
      Action: lambda:InvokeFunction
      Principal: s3.amazonaws.com
      SourceArn: !GetAtt SourceBucket.Arn

  # Rôle IAM pour Lambda
  LambdaExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: !Sub '${ProjectName}-lambda-role-${Environment}'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: S3Access
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                Resource: !Sub '${SourceBucket.Arn}/*'
              - Effect: Allow
                Action:
                  - s3:ListBucket
                Resource: !GetAtt SourceBucket.Arn

  # Fonction Lambda
  ProcessorFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub '${ProjectName}-processor-${Environment}'
      Runtime: python3.11
      Handler: index.lambda_handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Timeout: 60
      MemorySize: 256
      Environment:
        Variables:
          BUCKET_NAME: !Ref SourceBucket
          ENVIRONMENT: !Ref Environment
      Code:
        ZipFile: |
          import json
          import boto3
          import os
          from datetime import datetime
          
          s3 = boto3.client('s3')
          
          def lambda_handler(event, context):
              print(f"Event reçu: {json.dumps(event)}")
              
              for record in event['Records']:
                  bucket = record['s3']['bucket']['name']
                  key = record['s3']['object']['key']
                  size = record['s3']['object']['size']
                  
                  print(f"Fichier uploadé: {key}")
                  print(f"Bucket: {bucket}")
                  print(f"Taille: {size} bytes")
                  
                  # Créer un fichier de métadonnées
                  metadata = {
                      'original_file': key,
                      'size': size,
                      'processed_at': datetime.now().isoformat(),
                      'environment': os.environ.get('ENVIRONMENT', 'unknown')
                  }
                  
                  metadata_key = f"metadata/{key}.json"
                  
                  s3.put_object(
                      Bucket=bucket,
                      Key=metadata_key,
                      Body=json.dumps(metadata, indent=2),
                      ContentType='application/json'
                  )
                  
                  print(f"Métadonnées créées: {metadata_key}")
              
              return {
                  'statusCode': 200,
                  'body': json.dumps('Traitement terminé')
              }
      Tags:
        - Key: Name
          Value: S3 Processor Function
        - Key: Environment
          Value: !Ref Environment

  # Log Group pour Lambda
  LambdaLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub '/aws/lambda/${ProcessorFunction}'
      RetentionInDays: 7

Outputs:
  BucketName:
    Description: Nom du bucket S3
    Value: !Ref SourceBucket
    Export:
      Name: !Sub '${AWS::StackName}-BucketName'
  
  LambdaFunctionArn:
    Description: ARN de la fonction Lambda
    Value: !GetAtt ProcessorFunction.Arn
    Export:
      Name: !Sub '${AWS::StackName}-LambdaArn'
  
  LambdaRoleArn:
    Description: ARN du rôle IAM Lambda
    Value: !GetAtt LambdaExecutionRole.Arn
```

## 5.2 Comprendre les dépendances

CloudFormation gère automatiquement l'ordre de création :

1. LambdaExecutionRole (pas de dépendance)
2. ProcessorFunction (dépend du rôle)
3. SourceBucket (dépend de Lambda pour notification)
4. LambdaInvokePermission (dépend de Lambda et S3)
5. LambdaLogGroup (dépend de Lambda)

Les dépendances sont implicites via !Ref et !GetAtt

## 5.3 Déployer la stack complète

1. CloudFormation puis Create stack
2. Upload s3-lambda-complete.yaml
3. Next

Stack name :

```txt
tp-s3-lambda-stack
```

Parameters :

ProjectName :

```txt
demo-app
```

Environment :

```txt
dev
```

4. Next
5. Next
6. Cochez : I acknowledge that AWS CloudFormation might create IAM resources

IMPORTANT : CloudFormation crée un rôle IAM, il faut explicitement l'autoriser.

7. Submit

## 5.4 Surveiller la création

Onglet Events :

```txt
CREATE_IN_PROGRESS  AWS::IAM::Role              LambdaExecutionRole
CREATE_COMPLETE     AWS::IAM::Role              LambdaExecutionRole
CREATE_IN_PROGRESS  AWS::Lambda::Function       ProcessorFunction
CREATE_COMPLETE     AWS::Lambda::Function       ProcessorFunction
CREATE_IN_PROGRESS  AWS::S3::Bucket             SourceBucket
CREATE_COMPLETE     AWS::S3::Bucket             SourceBucket
CREATE_IN_PROGRESS  AWS::Lambda::Permission     LambdaInvokePermission
CREATE_COMPLETE     AWS::Lambda::Permission     LambdaInvokePermission
CREATE_IN_PROGRESS  AWS::Logs::LogGroup         LambdaLogGroup
CREATE_COMPLETE     AWS::Logs::LogGroup         LambdaLogGroup
CREATE_COMPLETE     AWS::CloudFormation::Stack  tp-s3-lambda-stack
```

Temps total : 2-3 minutes

## 5.5 Tester le déploiement

Onglet Outputs : notez le BucketName

Exemple : demo-app-source-dev-123456789012

Aller dans S3 :

1. Ouvrez le bucket
2. Cliquez sur Upload
3. Uploadez un fichier texte (exemple : test.txt)
4. Attendez quelques secondes

Vérifier Lambda :

1. Allez dans Lambda
2. Cliquez sur demo-app-processor-dev
3. Onglet Monitor puis View logs in CloudWatch
4. Cliquez sur le dernier log stream

Vous devriez voir :

```txt
Fichier uploadé: test.txt
Bucket: demo-app-source-dev-123456789012
Taille: 25 bytes
Métadonnées créées: metadata/test.txt.json
```

Retournez dans S3 :

1. Vous devriez voir un nouveau dossier metadata/
2. Contenant test.txt.json

Cliquez dessus puis Download pour voir le contenu :

```json
{
  "original_file": "test.txt",
  "size": 25,
  "processed_at": "2026-05-19T14:30:00.123456",
  "environment": "dev"
}
```

# Étape 6 : Mettre à jour une stack

## 6.1 Modifier le template

Ouvrez s3-lambda-complete.yaml

Modifiez la section Environment de la fonction Lambda :

```yaml
      Environment:
        Variables:
          BUCKET_NAME: !Ref SourceBucket
          ENVIRONMENT: !Ref Environment
          VERSION: 'v2.0'
          MAX_FILE_SIZE: '10485760'
```

Modifiez également la mémoire :

```yaml
      MemorySize: 512
```

Ancien : 256

## 6.2 Créer un Change Set

Un change set permet de prévisualiser les modifications avant application.

1. CloudFormation
2. Sélectionnez tp-s3-lambda-stack
3. Cliquez sur Stack actions puis Create change set for current stack

Change set name :

```txt
update-lambda-config
```

4. Upload the modified template s3-lambda-complete.yaml
5. Next
6. Gardez les mêmes paramètres
7. Next
8. Next
9. Submit

## 6.3 Visualiser les changements

Vous êtes sur la page du change set.

Onglet Changes :

| Action | Logical ID | Resource type | Replacement | Details |
|--------|-----------|---------------|-------------|---------|
| Modify | ProcessorFunction | AWS::Lambda::Function | False | Environment.Variables, MemorySize |

Replacement = False signifie que la ressource sera modifiée sans recréation.

Détails :

- Environment.Variables : Ajout de VERSION et MAX_FILE_SIZE
- MemorySize : 256 -> 512

## 6.4 Exécuter le change set

1. Vérifiez que les changements sont corrects
2. Cliquez sur Execute change set
3. Confirmez

Onglet Events :

```txt
UPDATE_IN_PROGRESS  AWS::Lambda::Function       ProcessorFunction
UPDATE_COMPLETE     AWS::Lambda::Function       ProcessorFunction
UPDATE_COMPLETE     AWS::CloudFormation::Stack  tp-s3-lambda-stack
```

Temps : environ 30 secondes

## 6.5 Vérifier la mise à jour

1. Lambda puis demo-app-processor-dev
2. Onglet Configuration puis Environment variables

Vous devriez voir :

| Key | Value |
|-----|-------|
| BUCKET_NAME | demo-app-source-dev-123456789012 |
| ENVIRONMENT | dev |
| VERSION | v2.0 |
| MAX_FILE_SIZE | 10485760 |

3. Configuration puis General configuration
4. Memory : 512 MB

# Étape 7 : Utiliser des fonctions intrinsèques avancées

## 7.1 Créer un template avec fonctions avancées

Créez un fichier : advanced-functions.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Démonstration des fonctions intrinsèques CloudFormation

Parameters:
  InstanceType:
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t2.small
      - t2.medium
  
  Environment:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod

Mappings:
  EnvironmentConfig:
    dev:
      BucketRetention: 7
      LogLevel: DEBUG
    staging:
      BucketRetention: 30
      LogLevel: INFO
    prod:
      BucketRetention: 90
      LogLevel: ERROR

Conditions:
  IsProduction: !Equals [!Ref Environment, prod]
  IsDevelopment: !Equals [!Ref Environment, dev]
  EnableDetailedMonitoring: !Or
    - !Equals [!Ref Environment, staging]
    - !Equals [!Ref Environment, prod]

Resources:
  DemoBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub 'demo-${Environment}-${AWS::AccountId}-${AWS::Region}'
      LifecycleConfiguration:
        Rules:
          - Id: ExpireOldVersions
            Status: Enabled
            NoncurrentVersionExpirationInDays: !FindInMap
              - EnvironmentConfig
              - !Ref Environment
              - BucketRetention
      Tags:
        - Key: Environment
          Value: !Ref Environment
        - Key: LogLevel
          Value: !FindInMap [EnvironmentConfig, !Ref Environment, LogLevel]
        - Key: IsProduction
          Value: !If [IsProduction, 'true', 'false']

  # Bucket supplémentaire uniquement en production
  BackupBucket:
    Type: AWS::S3::Bucket
    Condition: IsProduction
    Properties:
      BucketName: !Sub 'demo-backup-${AWS::AccountId}'

Outputs:
  BucketName:
    Description: Nom du bucket principal
    Value: !Ref DemoBucket
  
  BucketWebsiteURL:
    Description: URL du bucket
    Value: !Join
      - ''
      - - 'https://'
        - !GetAtt DemoBucket.DomainName
  
  EnvironmentInfo:
    Description: Information environnement
    Value: !Sub |
      Environment: ${Environment}
      Region: ${AWS::Region}
      Account: ${AWS::AccountId}
      Retention: ${EnvironmentConfig.${Environment}.BucketRetention} days
  
  BackupBucketName:
    Condition: IsProduction
    Description: Nom du bucket de backup (prod uniquement)
    Value: !Ref BackupBucket
```

## 7.2 Comprendre les fonctions

!FindInMap :
- Recherche une valeur dans Mappings
- Syntaxe : !FindInMap [MapName, TopLevelKey, SecondLevelKey]

!Join :
- Concatène une liste de valeurs
- Syntaxe : !Join [delimiter, [list, of, values]]

!Or / !And / !Not :
- Opérateurs logiques pour conditions

!Sub avec bloc multilignes :
- !Sub | permet du texte multiligne avec substitution

Mappings :
- Dictionnaire statique de valeurs
- Alternative aux paramètres pour configurations environnement

## 7.3 Déployer avec différents environnements

Déploiement DEV :

```bash
aws cloudformation create-stack \
  --stack-name demo-dev \
  --template-body file://advanced-functions.yaml \
  --parameters ParameterKey=Environment,ParameterValue=dev
```

Déploiement PROD :

```bash
aws cloudformation create-stack \
  --stack-name demo-prod \
  --template-body file://advanced-functions.yaml \
  --parameters ParameterKey=Environment,ParameterValue=prod
```

Résultat PROD :
- 2 buckets créés (demo-bucket + backup-bucket)
- Retention : 90 jours
- LogLevel : ERROR

Résultat DEV :
- 1 bucket créé (demo-bucket seulement)
- Retention : 7 jours
- LogLevel : DEBUG

# Étape 8 : Gestion des erreurs et rollback

## 8.1 Créer un template avec erreur intentionnelle

Créez un fichier : template-avec-erreur.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Template avec erreur pour tester le rollback

Resources:
  TestBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: test-bucket-123
      # Nom générique = conflit probable
  
  TestFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: test-function
      Runtime: python3.11
      Handler: index.lambda_handler
      Role: arn:aws:iam::123456789012:role/RoleInexistant
      # Ce rôle n'existe pas = erreur
      Code:
        ZipFile: |
          def lambda_handler(event, context):
              return {'statusCode': 200}
```

## 8.2 Déployer et observer l'erreur

1. Create stack
2. Upload template-avec-erreur.yaml
3. Stack name : test-erreur-stack
4. Next puis Next puis Submit

Onglet Events :

```txt
CREATE_IN_PROGRESS  AWS::S3::Bucket          TestBucket
CREATE_COMPLETE     AWS::S3::Bucket          TestBucket
CREATE_IN_PROGRESS  AWS::Lambda::Function    TestFunction
CREATE_FAILED       AWS::Lambda::Function    TestFunction
    Reason: Role arn:aws:iam::123456789012:role/RoleInexistant is invalid
ROLLBACK_IN_PROGRESS AWS::CloudFormation::Stack test-erreur-stack
DELETE_IN_PROGRESS  AWS::S3::Bucket          TestBucket
DELETE_COMPLETE     AWS::S3::Bucket          TestBucket
ROLLBACK_COMPLETE   AWS::CloudFormation::Stack test-erreur-stack
```

Status final : ROLLBACK_COMPLETE

Le bucket S3 créé avec succès a été automatiquement supprimé lors du rollback.

## 8.3 Options de rollback

Lors de la création :

Roll back all stack resources :
- Comportement par défaut
- Supprime tout en cas d'erreur

Preserve successfully provisioned resources :
- Garde les ressources créées avec succès
- Utile pour debugging

# Étape 9 : Nested Stacks (stacks imbriquées)

## 9.1 Créer un template parent

Créez un fichier : parent-stack.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Stack parent orchestrant plusieurs sous-stacks

Parameters:
  ProjectName:
    Type: String
    Default: nested-demo

Resources:
  NetworkStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://mon-bucket-templates.s3.amazonaws.com/network-stack.yaml
      Parameters:
        ProjectName: !Ref ProjectName
      Tags:
        - Key: Layer
          Value: Network

  ApplicationStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: NetworkStack
    Properties:
      TemplateURL: https://mon-bucket-templates.s3.amazonaws.com/app-stack.yaml
      Parameters:
        ProjectName: !Ref ProjectName
        VpcId: !GetAtt NetworkStack.Outputs.VpcId

Outputs:
  NetworkStackId:
    Value: !Ref NetworkStack
  ApplicationStackId:
    Value: !Ref ApplicationStack
```

Note : Les nested stacks nécessitent que les templates enfants soient sur S3.

## 9.2 Avantages des nested stacks

- Réutilisation de templates
- Organisation modulaire
- Limite de 200 ressources par stack contournée
- Isolation des responsabilités

# Étape 10 : Best practices et optimisation

## 10.1 Template avec toutes les bonnes pratiques

Créez un fichier : best-practices-stack.yaml

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: |
  Template CloudFormation avec best practices
  Auteur: Formation AWS
  Version: 1.0.0
  Dernière mise à jour: 2026-05-19

Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: Configuration du projet
        Parameters:
          - ProjectName
          - Environment
      - Label:
          default: Configuration S3
        Parameters:
          - EnableVersioning
          - RetentionDays
    ParameterLabels:
      ProjectName:
        default: Nom du projet
      Environment:
        default: Environnement de déploiement

Parameters:
  ProjectName:
    Type: String
    Description: Nom du projet (utilisé pour nommer les ressources)
    AllowedPattern: ^[a-z][a-z0-9-]*$
    ConstraintDescription: Doit commencer par une lettre minuscule
    MinLength: 3
    MaxLength: 20
  
  Environment:
    Type: String
    Description: Environnement cible
    Default: dev
    AllowedValues:
      - dev
      - staging
      - prod
  
  EnableVersioning:
    Type: String
    Default: 'true'
    AllowedValues: ['true', 'false']
  
  RetentionDays:
    Type: Number
    Default: 30
    MinValue: 1
    MaxValue: 365

Conditions:
  IsProduction: !Equals [!Ref Environment, prod]
  EnableVersioning: !Equals [!Ref EnableVersioning, 'true']

Resources:
  MainBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      BucketName: !Sub '${ProjectName}-${Environment}-${AWS::AccountId}'
      VersioningConfiguration:
        Status: !If [EnableVersioning, Enabled, Suspended]
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      LifecycleConfiguration:
        Rules:
          - Id: DeleteOldVersions
            Status: Enabled
            NoncurrentVersionExpirationInDays: !Ref RetentionDays
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Name
          Value: !Sub '${ProjectName}-main-bucket'
        - Key: Environment
          Value: !Ref Environment
        - Key: ManagedBy
          Value: CloudFormation
        - Key: Project
          Value: !Ref ProjectName

Outputs:
  BucketName:
    Description: Nom du bucket S3 créé
    Value: !Ref MainBucket
    Export:
      Name: !Sub '${AWS::StackName}-BucketName'
  
  BucketArn:
    Description: ARN du bucket
    Value: !GetAtt MainBucket.Arn
    Export:
      Name: !Sub '${AWS::StackName}-BucketArn'
  
  StackVersion:
    Description: Version de ce template
    Value: '1.0.0'
```

## 10.2 Bonnes pratiques appliquées

DeletionPolicy: Retain :
- Protège le bucket contre suppression accidentelle
- Le bucket persiste même si la stack est supprimée

UpdateReplacePolicy: Retain :
- Protège lors des updates qui nécessitent remplacement

Metadata AWS::CloudFormation::Interface :
- Organise les paramètres dans l'UI de la console
- Améliore l'UX

Validation des paramètres :
- AllowedPattern pour formats
- MinLength / MaxLength pour tailles
- MinValue / MaxValue pour nombres

Exports :
- Permettent à d'autres stacks de référencer ces outputs
- Format : !Sub '${AWS::StackName}-ResourceName'

Tags systématiques :
- Name, Environment, ManagedBy, Project
- Facilite la facturation et l'organisation

# Récapitulatif

## Ce que vous avez appris

1. Structure et syntaxe des templates CloudFormation YAML
2. Déployer des stacks avec ressources S3 et Lambda
3. Utiliser des paramètres pour rendre templates réutilisables
4. Gérer les dépendances entre ressources
5. Créer et exécuter des change sets pour updates
6. Utiliser les fonctions intrinsèques (!Ref, !GetAtt, !Sub, !Join, !FindInMap)
7. Implémenter des conditions et mappings
8. Gérer les erreurs avec rollback automatique
9. Exporter et importer des valeurs entre stacks
10. Appliquer les bonnes pratiques CloudFormation

## Ressources créées

| Stack | Ressources | Description |
|-------|-----------|-------------|
| tp-s3-stack | 1 bucket S3 | Stack simple |
| tp-s3-parametres-stack | 1 bucket S3 | Avec paramètres |
| tp-s3-lambda-stack | 1 bucket, 1 Lambda, 1 rôle IAM, 1 log group | Stack complète |

## Fonctions intrinsèques maîtrisées

| Fonction | Usage | Exemple |
|----------|-------|---------|
| !Ref | Référence ressource ou paramètre | !Ref MonBucket |
| !GetAtt | Attribut d'une ressource | !GetAtt MonBucket.Arn |
| !Sub | Substitution variables | !Sub '${ProjectName}-bucket' |
| !Join | Concaténation | !Join ['-', [a, b, c]] |
| !FindInMap | Valeur dans mapping | !FindInMap [Map, Key1, Key2] |
| !If | Condition | !If [Condition, True, False] |
| !Equals | Égalité | !Equals [!Ref Env, prod] |
| !And / !Or / !Not | Logique booléenne | !Or [Cond1, Cond2] |

## Coût total du TP

- CloudFormation : 0 EUR (gratuit)
- S3 : 0 EUR (< 5 GB)
- Lambda : 0 EUR (< 1M invocations)
- IAM : 0 EUR (gratuit)
- CloudWatch Logs : 0 EUR (< 5 GB)

Total : 0 EUR

# BONUS : Aller plus loin

## Bonus 1 : Stack Policy

Protéger certaines ressources contre modification :

```json
{
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "Update:*",
      "Resource": "LogicalResourceId/ProductionDatabase"
    },
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "Update:*",
      "Resource": "*"
    }
  ]
}
```

Appliquer :

```bash
aws cloudformation set-stack-policy \
  --stack-name ma-stack \
  --stack-policy-body file://stack-policy.json
```

## Bonus 2 : Custom Resources avec Lambda

Pour créer des ressources non supportées nativement :

```yaml
CustomResource:
  Type: Custom::MyCustomResource
  Properties:
    ServiceToken: !GetAtt CustomResourceFunction.Arn
    Parameter1: Value1
```

Lambda doit répondre avec succès/échec à CloudFormation.

## Bonus 3 : Drift Detection

Détecter les modifications manuelles :

```bash
aws cloudformation detect-stack-drift --stack-name tp-s3-lambda-stack

aws cloudformation describe-stack-resource-drifts \
  --stack-name tp-s3-lambda-stack
```

## Bonus 4 : StackSets

Déployer la même stack dans plusieurs régions/comptes :

```bash
aws cloudformation create-stack-set \
  --stack-set-name multi-region-buckets \
  --template-body file://template.yaml

aws cloudformation create-stack-instances \
  --stack-set-name multi-region-buckets \
  --accounts 123456789012 \
  --regions eu-west-1 eu-west-3 us-east-1
```

## Bonus 5 : CI/CD avec CloudFormation

GitHub Actions exemple :

```yaml
name: Deploy CloudFormation

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-3
      
      - name: Deploy Stack
        run: |
          aws cloudformation deploy \
            --template-file template.yaml \
            --stack-name prod-stack \
            --parameter-overrides Environment=prod \
            --capabilities CAPABILITY_IAM \
            --no-fail-on-empty-changeset
```

## Bonus 6 : CloudFormation Designer

Visualiser graphiquement les templates :

1. CloudFormation puis Designer
2. Cliquez sur Create template
3. Glissez-déposez des ressources
4. Créez des connexions
5. Téléchargez le template généré

## Bonus 7 : Macros et Transforms

Pour du code réutilisable :

```yaml
Transform: AWS::Serverless-2016-10-31

Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.11
      Handler: index.handler
      CodeUri: s3://bucket/code.zip
```

AWS::Serverless-2016-10-31 est un transform qui simplifie Lambda, API Gateway, etc.

## Bonus 8 : Validation avec cfn-lint

Installer :

```bash
pip install cfn-lint
```

Valider :

```bash
cfn-lint template.yaml
```

Résultat : erreurs et warnings sur le template.

# Nettoyage : Supprimer les ressources

## 1. Supprimer tp-s3-lambda-stack

1. CloudFormation
2. Sélectionnez tp-s3-lambda-stack
3. Delete
4. Confirmez

Les ressources sont supprimées dans l'ordre inverse :

```txt
DELETE_IN_PROGRESS  AWS::Logs::LogGroup         LambdaLogGroup
DELETE_COMPLETE     AWS::Logs::LogGroup         LambdaLogGroup
DELETE_IN_PROGRESS  AWS::Lambda::Permission     LambdaInvokePermission
DELETE_COMPLETE     AWS::Lambda::Permission     LambdaInvokePermission
DELETE_IN_PROGRESS  AWS::S3::Bucket             SourceBucket
```

Erreur possible :

```txt
DELETE_FAILED AWS::S3::Bucket SourceBucket
Reason: The bucket must be empty before deletion
```

Solution :

1. Allez dans S3
2. Videz manuellement le bucket
3. Retournez dans CloudFormation
4. Réessayez la suppression

## 2. Supprimer les autres stacks

Même processus pour :
- tp-s3-stack
- tp-s3-parametres-stack

## 3. Vérification finale

CloudFormation puis Stacks :

Liste vide ou seulement des stacks avec status DELETE_COMPLETE

S3 :

Aucun bucket commençant par tp-cloudformation ou demo-app

Lambda :

Aucune fonction commençant par demo-app

IAM :

Aucun rôle commençant par demo-app

# Comparaison : CloudFormation vs Terraform vs CDK

| Critère | CloudFormation | Terraform | AWS CDK |
|---------|---------------|-----------|---------|
| Langage | YAML/JSON | HCL | TypeScript/Python/Java |
| Gratuit | Oui | Oui | Oui |
| Multi-cloud | Non (AWS only) | Oui | Non (AWS only) |
| State management | AWS géré | Fichier state | CloudFormation |
| Courbe apprentissage | Moyenne | Moyenne | Élevée |
| Communauté | Grande | Très grande | Croissante |
| IDE support | Faible | Bon | Excellent |
| Testing | Limité | Bon | Excellent |

## Quand utiliser CloudFormation ?

- Projet 100% AWS
- Pas de compétences dev avancées
- Intégration native AWS requise
- Équipe préfère déclaratif pur
- Pas de state management à gérer

## Quand utiliser Terraform ?

- Multi-cloud (AWS + Azure + GCP)
- Écosystème riche de providers
- Community modules
- Besoin de state partagé
- Équipe infrastructure familière HCL

## Quand utiliser CDK ?

- Développeurs plutôt qu'ops
- Besoin de logique complexe
- Tests unitaires requis
- Réutilisation via libraries
- TypeScript/Python dans la stack

# Documentation officielle

- CloudFormation User Guide :
  https://docs.aws.amazon.com/cloudformation/

- Template Reference :
  https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-reference.html

- Intrinsic Functions :
  https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html

- Best Practices :
  https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html

# Points clés à retenir

1. CloudFormation est 100% gratuit (vous payez uniquement les ressources créées)
2. Templates YAML sont plus lisibles que JSON
3. Resources est la seule section obligatoire
4. !Ref retourne l'ID, !GetAtt retourne des attributs spécifiques
5. Parameters rendent les templates réutilisables
6. Conditions permettent la logique conditionnelle
7. Change sets prévisualisent les modifications
8. Rollback automatique en cas d'erreur
9. DeletionPolicy: Retain protège les données critiques
10. Exports permettent le partage entre stacks