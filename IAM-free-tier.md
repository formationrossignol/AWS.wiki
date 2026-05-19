# TP AWS Free Tier : Gestion des identités et accès avec IAM

## Objectif

Maîtriser la gestion des identités et des accès (IAM) sur AWS en créant des utilisateurs, des groupes, des policies personnalisées, des rôles pour services AWS, et en sécurisant le compte root avec MFA. À la fin du TP, vous aurez une architecture IAM sécurisée et conforme aux bonnes pratiques.

## Compétences travaillées

- Création et gestion d'utilisateurs IAM
- Gestion de groupes et permissions
- Création de policies JSON personnalisées
- Principe du moindre privilège
- Création de rôles IAM pour services AWS
- Activation MFA sur compte root
- Gestion des credentials et rotation
- Audit des accès avec IAM Access Analyzer

## Architecture cible

```txt
Compte AWS Root
    |
    +-- MFA activé (sécurité renforcée)
    |
    +-- Utilisateurs IAM
    |   |
    |   +-- admin-user (groupe Administrators)
    |   +-- dev-user (groupe Developers)
    |   +-- readonly-user (groupe ReadOnly)
    |
    +-- Groupes IAM
    |   |
    |   +-- Administrators (AdministratorAccess)
    |   +-- Developers (policy custom)
    |   +-- ReadOnly (ReadOnlyAccess)
    |
    +-- Rôles IAM
        |
        +-- EC2-S3-Access-Role (pour instances EC2)
        +-- Lambda-Execution-Role (pour fonctions Lambda)
```

## Prérequis

- Un compte AWS actif
- Accès au compte root (email + mot de passe)
- Smartphone pour MFA (Google Authenticator, Authy, etc.)
- Navigateur web

## Durée estimée

1 heure

## Coût

100% gratuit
- IAM est un service gratuit sans limite
- Aucun frais pour utilisateurs, groupes, roles, policies

# Étape 1 : Comprendre IAM et la sécurité du compte root

## 1.1 Concepts clés IAM

Utilisateur IAM :
- Identité permanente (humain ou application)
- Credentials : mot de passe console OU access keys

Groupe IAM :
- Collection d'utilisateurs
- Simplifie la gestion des permissions

Policy IAM :
- Document JSON définissant les permissions
- Peut être attachée à utilisateurs, groupes, rôles

Rôle IAM :
- Identité temporaire assumée par services ou utilisateurs
- Pas de credentials permanentes
- Plus sécurisé que les access keys

## 1.2 Bonnes pratiques fondamentales

1. NE JAMAIS utiliser le compte root au quotidien
2. Activer MFA sur le compte root
3. Créer des utilisateurs IAM individuels
4. Utiliser des groupes pour les permissions
5. Appliquer le principe du moindre privilège
6. Utiliser des rôles plutôt que des access keys
7. Activer CloudTrail pour l'audit
8. Rotation régulière des credentials

# Étape 2 : Sécuriser le compte root avec MFA

IMPORTANT : Cette étape doit être faite EN PREMIER.

## 2.1 Se connecter avec le compte root

1. AWS Console : https://console.aws.amazon.com
2. Cliquez sur Root user
3. Entrez votre adresse email du compte AWS
4. Entrez votre mot de passe root

## 2.2 Accéder aux paramètres de sécurité

1. Cliquez sur votre nom de compte en haut à droite
2. Sélectionnez Security credentials
3. Ou allez directement sur IAM Dashboard
4. Dans le panneau de gauche, cliquez sur Dashboard
5. Section Security recommendations

## 2.3 Activer MFA sur root

1. Cliquez sur Add MFA dans la section du compte root
2. Ou : Menu IAM puis Dashboard puis "Add MFA for root user"

Nom du MFA device :

```txt
root-account-mfa
```

Type de MFA :

Sélectionnez :

```txt
Authenticator app
```

Options disponibles :
- Authenticator app (Google Authenticator, Authy, Microsoft Authenticator)
- Security key (YubiKey, etc.)
- Hardware TOTP token

Nous utiliserons Authenticator app (gratuit).

## 2.4 Configurer l'application d'authentification

Si vous n'avez pas encore d'app, installez :

- Google Authenticator (iOS/Android)
- Authy (iOS/Android/Desktop)
- Microsoft Authenticator (iOS/Android)

Dans l'application :

1. Cliquez sur "Ajouter un compte" ou "+"
2. Scannez le QR code affiché par AWS
3. Ou entrez manuellement la clé secrète

## 2.5 Entrer les codes MFA

AWS vous demande deux codes consécutifs :

MFA code 1 :

Entrez le code à 6 chiffres affiché dans votre app.

Attendez que le code change (environ 30 secondes).

MFA code 2 :

Entrez le nouveau code.

Cliquez sur Add MFA.

## 2.6 Vérification

Vous devriez voir :

```txt
Multi-factor authentication (MFA): Assigned
Device name: root-account-mfa
```

IMPORTANT : Conservez votre téléphone en sécurité. Sans accès au MFA, vous devrez contacter le support AWS.

## 2.7 Tester la déconnexion et reconnexion

1. Déconnectez-vous de la console AWS
2. Reconnectez-vous avec le compte root
3. Après le mot de passe, on vous demande le code MFA
4. Entrez le code depuis votre app
5. Vous êtes connecté

# Étape 3 : Créer des groupes IAM

Nous allons créer 3 groupes avec différents niveaux de permissions.

## 3.1 Accéder à IAM

1. AWS Console
2. Recherchez IAM
3. Cliquez sur IAM

## 3.2 Créer le groupe Administrators

1. Menu de gauche : User groups
2. Cliquez sur Create group

Group name :

```txt
Administrators
```

Attach permissions policies :

Dans la barre de recherche, tapez :

```txt
AdministratorAccess
```

Cochez la policy AWS managed : AdministratorAccess

Description de cette policy :

```txt
Provides full access to AWS services and resources
```

3. Cliquez sur Create group

## 3.3 Créer le groupe Developers

1. Cliquez sur Create group

Group name :

```txt
Developers
```

Pour ce groupe, nous allons attacher plusieurs policies :

Dans la recherche, trouvez et cochez :

- AmazonEC2FullAccess
- AmazonS3FullAccess
- AmazonRDSFullAccess
- CloudWatchLogsReadOnlyAccess

2. Cliquez sur Create group

## 3.4 Créer le groupe ReadOnly

1. Cliquez sur Create group

Group name :

```txt
ReadOnly
```

Attach permissions policies :

Tapez et cochez :

```txt
ReadOnlyAccess
```

Cette policy managed donne accès en lecture seule à tous les services AWS.

2. Cliquez sur Create group

## 3.5 Vérifier les groupes créés

Menu : User groups

Vous devriez voir :

| Group name | Users | Policies |
|------------|-------|----------|
| Administrators | 0 | 1 |
| Developers | 0 | 4 |
| ReadOnly | 0 | 1 |

# Étape 4 : Créer des utilisateurs IAM

## 4.1 Créer un utilisateur administrateur

1. Menu de gauche : Users
2. Cliquez sur Create user

User name :

```txt
admin-user
```

Provide user access to the AWS Management Console :

COCHEZ cette option.

Console password :

Sélectionnez :

```txt
Custom password
```

Entrez un mot de passe fort, exemple :

```txt
AdminPass123!Secure
```

Users must create a new password at next sign-in :

DÉCOCHEZ pour ce TP (mais en production, laissez coché).

3. Cliquez sur Next

## 4.2 Ajouter l'utilisateur au groupe Administrators

Set permissions :

Sélectionnez :

```txt
Add user to group
```

Cochez le groupe :

```txt
Administrators
```

4. Cliquez sur Next

## 4.3 Ajouter des tags (optionnel)

Tags permettent d'organiser et de catégoriser les ressources.

Exemple :

Key :

```txt
Environment
```

Value :

```txt
Production
```

Key :

```txt
Role
```

Value :

```txt
Admin
```

5. Cliquez sur Create user

## 4.4 Récupérer les informations de connexion

IMPORTANT : Notez ces informations immédiatement.

Console sign-in URL :

```txt
https://123456789012.signin.aws.amazon.com/console
```

Ou :

```txt
https://VOTRE-ALIAS.signin.aws.amazon.com/console
```

User name :

```txt
admin-user
```

Console password :

```txt
AdminPass123!Secure
```

Vous pouvez :
- Télécharger le fichier CSV
- Envoyer par email (déconseillé en production)
- Copier manuellement

6. Cliquez sur Return to users list

## 4.5 Créer un utilisateur développeur

1. Cliquez sur Create user

User name :

```txt
dev-user
```

Console access : COCHÉ

Custom password :

```txt
DevPass123!Secure
```

2. Cliquez sur Next

Set permissions : Add user to group

Cochez :

```txt
Developers
```

3. Tags (optionnel) :

```txt
Key: Role, Value: Developer
Key: Team, Value: Engineering
```

4. Cliquez sur Create user

Notez les credentials.

## 4.6 Créer un utilisateur lecture seule

1. Create user

User name :

```txt
readonly-user
```

Console access : COCHÉ

Custom password :

```txt
ReadPass123!Secure
```

2. Add user to group : ReadOnly

3. Tags :

```txt
Key: Role, Value: Auditor
```

4. Create user

## 4.7 Créer un utilisateur programmatique (API)

1. Create user

User name :

```txt
api-user
```

Console access : DÉCOCHÉ (pas besoin de console)

2. Next

Set permissions : Add user to group : Developers

3. Create user

## 4.8 Créer des access keys pour api-user

1. Cliquez sur api-user dans la liste
2. Onglet Security credentials
3. Section Access keys
4. Cliquez sur Create access key

Use case :

Sélectionnez :

```txt
Command Line Interface (CLI)
```

Cochez : I understand the above recommendation

5. Next

Description tag (optionnel) :

```txt
CLI access for automation scripts
```

6. Create access key

IMPORTANT : Notez immédiatement :

Access key :

```txt
AKIAIOSFODNN7EXAMPLE
```

Secret access key :

```txt
wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

ATTENTION : Le secret access key ne sera plus jamais affiché.

7. Téléchargez le fichier CSV

8. Done

## 4.9 Vérifier les utilisateurs créés

Menu : Users

| User name | Groups | Access keys | Password age | MFA |
|-----------|--------|-------------|--------------|-----|
| admin-user | Administrators | 0 | 0 days | Not enabled |
| api-user | Developers | 1 | N/A | Not enabled |
| dev-user | Developers | 0 | 0 days | Not enabled |
| readonly-user | ReadOnly | 0 | 0 days | Not enabled |

# Étape 5 : Créer une policy IAM personnalisée

Créons une policy qui permet uniquement de gérer les buckets S3 avec un préfixe spécifique.

## 5.1 Accéder aux policies

1. Menu de gauche : Policies
2. Cliquez sur Create policy

## 5.2 Créer la policy en mode JSON

Cliquez sur l'onglet JSON.

Remplacez le contenu par :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ListAllBuckets",
            "Effect": "Allow",
            "Action": [
                "s3:ListAllMyBuckets",
                "s3:GetBucketLocation"
            ],
            "Resource": "*"
        },
        {
            "Sid": "ManageProjectBuckets",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketVersioning",
                "s3:PutBucketVersioning"
            ],
            "Resource": "arn:aws:s3:::projet-*"
        },
        {
            "Sid": "ManageProjectObjects",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::projet-*/*"
        }
    ]
}
```

Explication de cette policy :

Statement 1 : Lister tous les buckets
Statement 2 : Gérer les buckets dont le nom commence par "projet-"
Statement 3 : Gérer les objets dans ces buckets

3. Cliquez sur Next

## 5.3 Nommer et créer la policy

Policy name :

```txt
S3-Project-Buckets-Manager
```

Description :

```txt
Permet de gerer uniquement les buckets S3 dont le nom commence par projet-
```

4. Cliquez sur Create policy

## 5.4 Attacher la policy à un utilisateur

1. Menu : Users
2. Cliquez sur dev-user
3. Onglet Permissions
4. Cliquez sur Add permissions puis Attach policies directly
5. Recherchez S3-Project-Buckets-Manager
6. Cochez la policy
7. Cliquez sur Add permissions

Maintenant dev-user a les permissions de son groupe Developers PLUS cette policy custom.

## 5.5 Créer une policy avec conditions

Créons une policy qui autorise EC2 uniquement dans certaines régions.

1. Policies puis Create policy
2. JSON :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EC2RegionRestriction",
            "Effect": "Allow",
            "Action": "ec2:*",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "aws:RequestedRegion": [
                        "eu-west-3",
                        "eu-west-1"
                    ]
                }
            }
        },
        {
            "Sid": "EC2ReadOnlyGlobal",
            "Effect": "Allow",
            "Action": [
                "ec2:Describe*",
                "ec2:Get*",
                "ec2:List*"
            ],
            "Resource": "*"
        }
    ]
}
```

Policy name :

```txt
EC2-EU-Regions-Only
```

Description :

```txt
Limite EC2 aux regions EU uniquement Paris et Irlande
```

3. Create policy

# Étape 6 : Créer des rôles IAM pour services AWS

## 6.1 Créer un rôle pour EC2 avec accès S3

1. Menu : Roles
2. Cliquez sur Create role

Trusted entity type :

Sélectionnez :

```txt
AWS service
```

Use case :

Sélectionnez :

```txt
EC2
```

3. Cliquez sur Next

## 6.2 Attacher les permissions

Add permissions :

Recherchez et cochez :

```txt
AmazonS3ReadOnlyAccess
```

4. Cliquez sur Next

## 6.3 Nommer le rôle

Role name :

```txt
EC2-S3-ReadOnly-Role
```

Description :

```txt
Permet aux instances EC2 de lire les objets S3
```

5. Cliquez sur Create role

## 6.4 Créer un rôle pour Lambda

1. Create role
2. Trusted entity type : AWS service
3. Use case : Lambda
4. Next

Permissions :

Cochez :

```txt
AWSLambdaBasicExecutionRole
```

Cette policy permet à Lambda d'écrire des logs dans CloudWatch.

5. Next

Role name :

```txt
Lambda-Basic-Execution-Role
```

Description :

```txt
Role de base pour exécution Lambda avec logs CloudWatch
```

6. Create role

## 6.5 Créer un rôle avec policy custom

Créons un rôle Lambda qui peut aussi accéder à DynamoDB.

1. Create role
2. AWS service puis Lambda
3. Next

Permissions, cochez :

- AWSLambdaBasicExecutionRole
- AmazonDynamoDBFullAccess

4. Next

Role name :

```txt
Lambda-DynamoDB-Role
```

5. Create role

## 6.6 Créer un rôle cross-account (avancé)

Pour permettre à un autre compte AWS d'assumer ce rôle :

1. Create role
2. Trusted entity type : AWS account
3. Sélectionnez : Another AWS account

Account ID :

```txt
999999999999
```

Remplacez par l'ID du compte qui pourra assumer ce rôle.

Options :

- Require external ID : Décoché pour ce TP
- Require MFA : Coché (recommandé)

4. Next

Permissions : ReadOnlyAccess

5. Next

Role name :

```txt
CrossAccount-ReadOnly-Role
```

6. Create role

## 6.7 Vérifier les rôles créés

Menu : Roles

Vous devriez voir vos rôles :

| Role name | Trusted entities | Policies |
|-----------|------------------|----------|
| EC2-S3-ReadOnly-Role | ec2.amazonaws.com | 1 |
| Lambda-Basic-Execution-Role | lambda.amazonaws.com | 1 |
| Lambda-DynamoDB-Role | lambda.amazonaws.com | 2 |
| CrossAccount-ReadOnly-Role | Account 999999999999 | 1 |

# Étape 7 : Tester les permissions

## 7.1 Se connecter avec admin-user

1. Déconnectez-vous du compte root
2. Allez sur l'URL de connexion IAM :

```txt
https://123456789012.signin.aws.amazon.com/console
```

3. Account ID : Déjà rempli
4. IAM user name : admin-user
5. Password : AdminPass123!Secure

Vous êtes maintenant connecté en tant qu'utilisateur IAM.

## 7.2 Vérifier les accès administrateur

Essayez d'accéder à :

- EC2 : Vous pouvez tout voir et créer
- S3 : Vous pouvez tout faire
- IAM : Vous pouvez gérer utilisateurs et rôles

## 7.3 Se connecter avec readonly-user

1. Déconnectez-vous
2. Reconnectez-vous avec readonly-user / ReadPass123!Secure

## 7.4 Tester les limitations lecture seule

Essayez de :

1. EC2 puis Launch instance
2. Vous verrez une erreur :

```txt
You are not authorized to perform this operation
```

Mais vous pouvez :
- Voir la liste des instances
- Voir les détails des instances
- Consulter les métriques CloudWatch

## 7.5 Tester avec dev-user

1. Déconnectez-vous
2. Connectez-vous avec dev-user / DevPass123!Secure

Vous pouvez :
- Créer des instances EC2
- Créer des buckets S3
- Créer des bases RDS

Mais vous ne pouvez pas :
- Créer des utilisateurs IAM
- Modifier les billing settings
- Supprimer le compte

# Étape 8 : Configurer la rotation des credentials

## 8.1 Créer une password policy

1. Connectez-vous avec admin-user
2. IAM puis Account settings
3. Cliquez sur Edit dans Password policy

Configure :

Minimum password length :

```txt
14
```

Require at least one :
- Uppercase letter : COCHÉ
- Lowercase letter : COCHÉ
- Number : COCHÉ
- Non-alphanumeric character : COCHÉ

Additional settings :
- Password expiration period : 90 days
- Password expiration requires admin reset : DÉCOCHÉ
- Allow users to change their own password : COCHÉ
- Prevent password reuse : 5 passwords

4. Save changes

## 8.2 Forcer la rotation des access keys

Créons une policy CloudWatch Events pour détecter les vieilles clés.

1. CloudWatch puis Rules puis Create rule
2. Event Source : Schedule
3. Fixed rate : 30 days
4. Targets : SNS topic
5. Créez un topic : old-access-keys-alert

Ou utilisez AWS CLI pour lister les clés anciennes :

```bash
aws iam list-access-keys --user-name api-user
```

Résultat :

```json
{
    "AccessKeyMetadata": [
        {
            "UserName": "api-user",
            "AccessKeyId": "AKIAIOSFODNN7EXAMPLE",
            "Status": "Active",
            "CreateDate": "2026-05-19T10:30:00Z"
        }
    ]
}
```

Pour désactiver une clé ancienne :

```bash
aws iam update-access-key --user-name api-user --access-key-id AKIAIOSFODNN7EXAMPLE --status Inactive
```

# Étape 9 : Activer MFA sur les utilisateurs IAM

## 9.1 Activer MFA pour admin-user

1. Connectez-vous avec admin-user
2. Cliquez sur votre nom puis Security credentials
3. Multi-factor authentication (MFA)
4. Assign MFA device

Device name :

```txt
admin-user-mfa
```

MFA device type : Authenticator app

5. Scannez le QR code avec votre app
6. Entrez deux codes consécutifs
7. Add MFA

## 9.2 Forcer MFA pour certaines actions

Créons une policy qui force MFA pour les actions sensibles.

1. IAM puis Policies puis Create policy
2. JSON :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowAllActionsWithMFA",
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*",
            "Condition": {
                "BoolIfExists": {
                    "aws:MultiFactorAuthPresent": "true"
                }
            }
        },
        {
            "Sid": "DenyAllActionsWithoutMFA",
            "Effect": "Deny",
            "NotAction": [
                "iam:CreateVirtualMFADevice",
                "iam:EnableMFADevice",
                "iam:ListMFADevices",
                "iam:ListUsers",
                "iam:ListVirtualMFADevices",
                "iam:ResyncMFADevice",
                "sts:GetSessionToken"
            ],
            "Resource": "*",
            "Condition": {
                "BoolIfExists": {
                    "aws:MultiFactorAuthPresent": "false"
                }
            }
        }
    ]
}
```

Policy name :

```txt
Force-MFA-Policy
```

Description :

```txt
Force l'utilisation de MFA pour toutes les actions sauf activation MFA
```

3. Create policy

4. Attachez cette policy au groupe Administrators

# Étape 10 : Auditer et surveiller les accès

## 10.1 Activer CloudTrail

1. CloudTrail puis Trails puis Create trail

Trail name :

```txt
management-events-trail
```

Storage location : Create new S3 bucket

S3 bucket : aws-cloudtrail-logs-ACCOUNT-ID

2. Next

Log events :
- Management events : COCHÉ
- Data events : DÉCOCHÉ (génère beaucoup de logs)

3. Next puis Create trail

## 10.2 Credential Report

Pour obtenir un rapport de tous les utilisateurs et leurs credentials :

1. IAM puis Credential report
2. Cliquez sur Download credential report

Le fichier CSV contient :

- Utilisateur
- ARN
- Date de création
- Password enabled
- Password last used
- Password last changed
- Password next rotation
- MFA active
- Access key 1 active
- Access key 1 last rotated
- Access key 2 active
- Access key 2 last rotated

## 10.3 Access Advisor

Pour voir quels services un utilisateur utilise réellement :

1. IAM puis Users
2. Cliquez sur dev-user
3. Onglet Access Advisor

Vous verrez :

| Service | Last accessed |
|---------|---------------|
| Amazon EC2 | 2 days ago |
| Amazon S3 | 1 hour ago |
| IAM | Never accessed |

Cela permet d'appliquer le principe du moindre privilège en retirant les permissions inutilisées.

## 10.4 IAM Access Analyzer

1. IAM puis Access analyzer
2. Create analyzer

Analyzer name :

```txt
account-analyzer
```

Zone of trust : Current account

3. Create analyzer

L'analyzer détecte automatiquement :
- Ressources partagées avec des comptes externes
- Buckets S3 publics
- Rôles assumables par d'autres comptes
- Secrets dans Secrets Manager partagés

# Récapitulatif

## Ce que vous avez appris

1. Sécuriser le compte root avec MFA
2. Créer une structure organisationnelle avec groupes
3. Créer des utilisateurs IAM avec différents niveaux d'accès
4. Créer des policies IAM personnalisées en JSON
5. Utiliser le principe du moindre privilège
6. Créer des rôles IAM pour services AWS
7. Configurer une password policy
8. Gérer la rotation des credentials
9. Activer MFA sur utilisateurs IAM
10. Auditer les accès avec CloudTrail et Access Advisor

## Ressources créées

| Ressource | Nom | Type | Coût |
|-----------|-----|------|------|
| Groupes IAM | 3 groupes | Administrators, Developers, ReadOnly | Gratuit |
| Utilisateurs IAM | 4 utilisateurs | admin, dev, readonly, api | Gratuit |
| Policies custom | 4 policies | Diverses | Gratuit |
| Rôles IAM | 4 rôles | EC2, Lambda, etc. | Gratuit |
| MFA devices | 2 devices | Root + admin | Gratuit |

## Tableau des permissions par groupe

| Groupe | Services autorisés | Niveau d'accès |
|--------|-------------------|----------------|
| Administrators | Tous | Full access |
| Developers | EC2, S3, RDS, CloudWatch | Full access (limités) |
| ReadOnly | Tous | Read only |

## Bonnes pratiques appliquées

1. Compte root sécurisé avec MFA et non utilisé au quotidien
2. Un utilisateur IAM par personne (pas de partage)
3. Permissions via groupes (pas directement sur utilisateurs)
4. Principe du moindre privilège appliqué
5. Rôles pour services (pas d'access keys dans le code)
6. Password policy stricte
7. MFA sur comptes administrateurs
8. Audit avec CloudTrail activé
9. Révision régulière avec Access Advisor
10. Tags pour organisation

# BONUS : Aller plus loin

## Bonus 1 : Créer un alias de compte

Pour avoir une URL plus simple que le numéro de compte :

1. IAM puis Dashboard
2. AWS Account alias
3. Cliquez sur Create

Account alias :

```txt
mon-entreprise-aws
```

4. Save changes

Nouvelle URL de connexion :

```txt
https://mon-entreprise-aws.signin.aws.amazon.com/console
```

## Bonus 2 : Service Control Policies (SCO) avec AWS Organizations

Si vous utilisez AWS Organizations :

1. AWS Organizations puis Policies puis Service control policies
2. Create policy

Policy name :

```txt
DenyRootUsage
```

JSON :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Deny",
            "Action": "*",
            "Resource": "*",
            "Condition": {
                "StringLike": {
                    "aws:PrincipalArn": "arn:aws:iam::*:root"
                }
            }
        }
    ]
}
```

Cette SCO empêche l'utilisation du compte root dans toutes les comptes de l'organisation.

## Bonus 3 : Boundary policies

Les permission boundaries limitent les permissions maximales qu'un utilisateur peut avoir.

1. Create policy

Policy name :

```txt
Developer-Boundary
```

JSON :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:*",
                "s3:*",
                "rds:*",
                "lambda:*",
                "cloudwatch:*",
                "logs:*"
            ],
            "Resource": "*"
        }
    ]
}
```

2. Appliquer à dev-user :

```bash
aws iam put-user-permissions-boundary \
    --user-name dev-user \
    --permissions-boundary arn:aws:iam::ACCOUNT:policy/Developer-Boundary
```

Maintenant, même si dev-user obtient des permissions supplémentaires, il ne pourra jamais dépasser cette boundary.

## Bonus 4 : Assumable roles avec conditions

Créer un rôle que dev-user peut assumer avec MFA :

1. Create role
2. Trusted entity type : AWS account
3. This account
4. Require MFA : COCHÉ
5. Next

Permissions : AdministratorAccess

6. Next

Role name :

```txt
Elevated-Admin-Role
```

Trust policy (modifié automatiquement) :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::ACCOUNT:user/dev-user"
            },
            "Action": "sts:AssumeRole",
            "Condition": {
                "Bool": {
                    "aws:MultiFactorAuthPresent": "true"
                }
            }
        }
    ]
}
```

7. Create role

Pour assumer ce rôle :

```bash
aws sts assume-role \
    --role-arn arn:aws:iam::ACCOUNT:role/Elevated-Admin-Role \
    --role-session-name admin-session \
    --serial-number arn:aws:iam::ACCOUNT:mfa/admin-user-mfa \
    --token-code 123456
```

## Bonus 5 : IAM Policy Simulator

Tester des policies avant de les appliquer :

1. IAM puis Policy simulator
2. Ou : https://policysim.aws.amazon.com/
3. Sélectionnez un utilisateur : dev-user
4. Sélectionnez un service : S3
5. Sélectionnez une action : PutObject
6. Resource : arn:aws:s3:::projet-test/*
7. Cliquez sur Run Simulation

Résultat : Allowed ou Denied avec explication.

## Bonus 6 : AWS IAM Identity Center (anciennement SSO)

Pour centraliser l'authentification :

1. IAM Identity Center
2. Enable
3. Configure identity source (AWS Directory, AD, SAML)
4. Créer des permission sets
5. Assigner aux utilisateurs/groupes

Avantages :
- Single sign-on
- Intégration SAML/OIDC
- Gestion centralisée multi-comptes
- Session temporaire automatique

## Bonus 7 : Automatiser avec Terraform

Fichier : iam.tf

```hcl
resource "aws_iam_group" "developers" {
  name = "Developers"
}

resource "aws_iam_policy_attachment" "dev_ec2" {
  name       = "dev-ec2-attachment"
  groups     = [aws_iam_group.developers.name]
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2FullAccess"
}

resource "aws_iam_user" "dev_users" {
  for_each = toset(["alice", "bob", "charlie"])
  name     = each.key
}

resource "aws_iam_user_group_membership" "dev_membership" {
  for_each = aws_iam_user.dev_users
  user     = each.value.name
  groups   = [aws_iam_group.developers.name]
}

resource "aws_iam_role" "ec2_role" {
  name = "EC2-S3-Access-Role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}
```

## Bonus 8 : Detective controls avec AWS Config

1. AWS Config puis Get started
2. Activez les règles managed :
   - iam-password-policy
   - iam-user-mfa-enabled
   - iam-root-access-key-check
   - access-keys-rotated

AWS Config vérifie automatiquement la conformité et alerte si :
- Un utilisateur n'a pas MFA
- Le root a des access keys
- Les clés ne sont pas rotées depuis 90 jours

# Nettoyage : Supprimer les ressources

IAM ne génère aucun coût, mais pour nettoyer :

## 1. Supprimer les utilisateurs

1. IAM puis Users
2. Sélectionnez tous les utilisateurs sauf celui avec lequel vous êtes connecté
3. Delete users
4. Confirmez

## 2. Supprimer les groupes

1. User groups
2. Sélectionnez tous les groupes
3. Delete
4. Confirmez

## 3. Supprimer les policies custom

1. Policies
2. Filtre : Customer managed
3. Sélectionnez vos policies custom
4. Actions puis Delete
5. Confirmez

## 4. Supprimer les rôles

1. Roles
2. Sélectionnez vos rôles custom
3. Delete
4. Confirmez

## 5. Désactiver MFA sur root (optionnel)

1. Connectez-vous avec root
2. Security credentials
3. MFA puis Manage MFA device
4. Remove

ATTENTION : Non recommandé, laissez MFA activé.

# Checklist de sécurité IAM

Avant de passer en production, vérifiez :

- [ ] MFA activé sur compte root
- [ ] Compte root non utilisé au quotidien
- [ ] Pas d'access keys sur compte root
- [ ] Utilisateurs IAM individuels créés
- [ ] Groupes utilisés pour les permissions
- [ ] Principe du moindre privilège appliqué
- [ ] Password policy stricte configurée
- [ ] MFA activé sur utilisateurs admin
- [ ] CloudTrail activé
- [ ] Rotation des access keys < 90 jours
- [ ] Credential report vérifié régulièrement
- [ ] Rôles utilisés pour services AWS
- [ ] Pas d'access keys en dur dans le code
- [ ] Access Analyzer activé
- [ ] Alias de compte configuré

# Documentation officielle

- IAM Best Practices :
  https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

- IAM Policy Reference :
  https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies.html

- AWS Security Best Practices :
  https://aws.amazon.com/architecture/security-identity-compliance/

- IAM JSON Policy Elements :
  https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html

# Points clés à retenir

1. IAM est 100% gratuit, aucune limite d'utilisateurs/groupes/rôles
2. Le compte root ne doit JAMAIS être utilisé au quotidien
3. MFA est obligatoire sur root et recommandé sur tous les admins
4. Un utilisateur IAM = une personne (pas de partage)
5. Permissions via groupes, pas directement sur utilisateurs
6. Principe du moindre privilège : donnez le minimum nécessaire
7. Rôles IAM pour services AWS (pas d'access keys dans le code)
8. Les policies sont des documents JSON avec Effect, Action, Resource
9. CloudTrail enregistre toutes les actions pour audit
10. Révision régulière des permissions avec Access Advisor