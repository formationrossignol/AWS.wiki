# TP AWS Free Tier : Héberger un site web statique sur S3

## Objectif

Déployer un site web statique complet sur Amazon S3 en utilisant la fonctionnalité de Static Website Hosting. À la fin du TP, votre site sera accessible publiquement via une URL HTTP.

## Compétences travaillées

- Création et configuration de buckets S3
- Static Website Hosting
- Bucket policies et permissions publiques
- Upload de fichiers vers S3
- Configuration DNS basique
- Gestion des objets S3

## Architecture cible

```txt
Navigateur
     |
     | HTTP
     v
S3 Bucket (Static Website Hosting activé)
     |
     +-- index.html
     +-- error.html
     +-- css/style.css
     +-- js/script.js
     +-- images/
```

## Prérequis

- Un compte AWS actif
- Accès à AWS Console
- Navigateur web
- Éditeur de texte

## Durée estimée

30 minutes

## Coût

100% Free Tier compatible
- S3 : 5 GB de stockage gratuit
- 20 000 requêtes GET par mois
- 2 000 requêtes PUT par mois

# Étape 1 : Préparer les fichiers du site web

Créez les fichiers suivants sur votre ordinateur dans un dossier nommé "mon-site-s3".

## 1.1 Créer index.html

Fichier : index.html

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Site sur AWS S3</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>Bienvenue sur mon site hébergé sur S3</h1>
            <p class="subtitle">Static Website Hosting avec Amazon S3</p>
        </header>

        <main>
            <section class="hero">
                <h2>Site Web Statique sur AWS</h2>
                <p>Ce site est hébergé sur Amazon S3 en utilisant la fonctionnalité Static Website Hosting.</p>
            </section>

            <section class="features">
                <div class="feature-card">
                    <h3>Haute disponibilité</h3>
                    <p>S3 offre une durabilité de 99.999999999% (11 neuf) pour vos données.</p>
                </div>

                <div class="feature-card">
                    <h3>Performance</h3>
                    <p>Temps de réponse rapide grâce à l'infrastructure mondiale d'AWS.</p>
                </div>

                <div class="feature-card">
                    <h3>Économique</h3>
                    <p>Payez uniquement pour ce que vous utilisez, sans serveur à gérer.</p>
                </div>

                <div class="feature-card">
                    <h3>Sécurisé</h3>
                    <p>Contrôle granulaire des accès avec IAM et bucket policies.</p>
                </div>
            </section>

            <section class="info">
                <h2>Informations techniques</h2>
                <ul>
                    <li>Service : Amazon S3</li>
                    <li>Type : Static Website Hosting</li>
                    <li>Région : eu-west-3 (Paris)</li>
                    <li>Free Tier : Compatible</li>
                </ul>
            </section>

            <section class="demo">
                <h2>Démonstration interactive</h2>
                <button id="testButton" class="btn">Cliquez-moi</button>
                <p id="message"></p>
            </section>
        </main>

        <footer>
            <p>TP AWS - Formation Cloud Computing</p>
            <p>Hébergé sur Amazon S3</p>
        </footer>
    </div>

    <script src="js/script.js"></script>
</body>
</html>
```

## 1.2 Créer error.html

Fichier : error.html

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Erreur 404 - Page non trouvée</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>Erreur 404</h1>
            <p class="subtitle">Page non trouvée</p>
        </header>

        <main>
            <section class="error-section">
                <h2>Oups ! Cette page n'existe pas</h2>
                <p>La page que vous recherchez n'a pas été trouvée sur ce site.</p>
                <a href="index.html" class="btn">Retour à l'accueil</a>
            </section>
        </main>

        <footer>
            <p>TP AWS - Formation Cloud Computing</p>
            <p>Hébergé sur Amazon S3</p>
        </footer>
    </div>
</body>
</html>
```

## 1.3 Créer le fichier CSS

Créez un dossier "css" et à l'intérieur, créez le fichier : style.css

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    line-height: 1.6;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    background: white;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    overflow: hidden;
}

header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 60px 40px;
    text-align: center;
}

header h1 {
    font-size: 2.5em;
    margin-bottom: 10px;
}

.subtitle {
    font-size: 1.2em;
    opacity: 0.9;
}

main {
    padding: 40px;
}

section {
    margin-bottom: 40px;
}

.hero {
    text-align: center;
    padding: 40px 20px;
    background: #f8f9fa;
    border-radius: 10px;
}

.hero h2 {
    color: #667eea;
    margin-bottom: 20px;
    font-size: 2em;
}

.hero p {
    color: #495057;
    font-size: 1.1em;
}

.features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 30px;
}

.feature-card {
    background: #f8f9fa;
    padding: 30px;
    border-radius: 10px;
    border-left: 4px solid #667eea;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.feature-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.2);
}

.feature-card h3 {
    color: #667eea;
    margin-bottom: 15px;
    font-size: 1.3em;
}

.feature-card p {
    color: #495057;
}

.info {
    background: #e7f3ff;
    padding: 30px;
    border-radius: 10px;
    border-left: 4px solid #0066cc;
}

.info h2 {
    color: #0066cc;
    margin-bottom: 20px;
}

.info ul {
    list-style: none;
    padding-left: 0;
}

.info li {
    padding: 10px 0;
    border-bottom: 1px solid #cce5ff;
    color: #495057;
}

.info li:last-child {
    border-bottom: none;
}

.demo {
    text-align: center;
    padding: 40px;
    background: #f8f9fa;
    border-radius: 10px;
}

.demo h2 {
    color: #667eea;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 15px 40px;
    border: none;
    border-radius: 50px;
    font-size: 1.1em;
    cursor: pointer;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    text-decoration: none;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
}

#message {
    margin-top: 20px;
    font-size: 1.2em;
    color: #667eea;
    font-weight: bold;
    min-height: 30px;
}

.error-section {
    text-align: center;
    padding: 60px 20px;
}

.error-section h2 {
    color: #dc3545;
    margin-bottom: 20px;
    font-size: 2em;
}

.error-section p {
    color: #495057;
    margin-bottom: 30px;
    font-size: 1.1em;
}

footer {
    background: #343a40;
    color: white;
    text-align: center;
    padding: 30px;
}

footer p {
    margin: 5px 0;
    opacity: 0.9;
}

@media (max-width: 768px) {
    header h1 {
        font-size: 1.8em;
    }
    
    .features {
        grid-template-columns: 1fr;
    }
    
    main {
        padding: 20px;
    }
}
```

## 1.4 Créer le fichier JavaScript

Créez un dossier "js" et à l'intérieur, créez le fichier : script.js

```javascript
document.addEventListener('DOMContentLoaded', function() {
    const button = document.getElementById('testButton');
    const message = document.getElementById('message');
    
    let clickCount = 0;
    
    button.addEventListener('click', function() {
        clickCount++;
        
        const messages = [
            'Bravo ! Votre site S3 est fonctionnel.',
            'JavaScript fonctionne parfaitement sur S3 !',
            'Les sites statiques sont rapides et économiques.',
            'S3 peut servir des millions de requêtes par seconde.',
            'Vous maîtrisez maintenant le Static Website Hosting !'
        ];
        
        const randomMessage = messages[Math.floor(Math.random() * messages.length)];
        
        message.textContent = randomMessage + ' (Clic numéro ' + clickCount + ')';
        message.style.opacity = '0';
        
        setTimeout(function() {
            message.style.transition = 'opacity 0.5s ease';
            message.style.opacity = '1';
        }, 100);
    });
    
    console.log('Site chargé depuis Amazon S3');
    console.log('Static Website Hosting activé');
});
```

## Structure finale des fichiers

Vérifiez que vous avez cette structure :

```txt
mon-site-s3/
├── index.html
├── error.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

# Étape 2 : Créer un bucket S3

## 2.1 Accéder à S3

1. Connectez-vous à AWS Console
2. Recherchez S3 dans la barre de recherche
3. Cliquez sur S3

## 2.2 Créer un nouveau bucket

1. Cliquez sur le bouton orange Create bucket

## 2.3 Configurer le bucket

### Nom du bucket

Choisissez un nom UNIQUE globalement. Les noms de buckets S3 doivent être uniques dans le monde entier.

Exemples de noms valides :

```txt
mon-site-web-2026-loic
tp-aws-s3-static-123456
formation-aws-site-unique
```

Règles pour le nom :
- Uniquement minuscules, chiffres et tirets
- Entre 3 et 63 caractères
- Pas d'espaces ni de caractères spéciaux
- Ne doit pas commencer par "xn--"
- Ne doit pas se terminer par "-s3alias"

### Région AWS

Choisissez la région la plus proche de vous :

```txt
EU (Paris) eu-west-3
```

Ou selon votre localisation :
- Europe (Ireland) : eu-west-1
- US East (N. Virginia) : us-east-1
- Asia Pacific (Tokyo) : ap-northeast-1

### Block Public Access settings

IMPORTANT : Pour héberger un site web public, vous devez désactiver le blocage d'accès public.

1. Décochez la case Block all public access
2. Cochez la case de confirmation qui apparaît

ATTENTION : Cette option affichera un avertissement. C'est normal pour un site web public.

### Autres paramètres

Laissez les valeurs par défaut pour :
- Bucket Versioning : Disabled
- Tags : (vide)
- Default encryption : Amazon S3 managed keys (SSE-S3)
- Object Lock : Disabled

## 2.4 Créer le bucket

1. Cliquez sur Create bucket en bas de page
2. Attendez le message de confirmation

# Étape 3 : Uploader les fichiers

## 3.1 Accéder au bucket

1. Dans la liste des buckets, cliquez sur le nom de votre bucket
2. Vous êtes maintenant dans la vue Objects

## 3.2 Uploader les fichiers

1. Cliquez sur le bouton Upload

2. Cliquez sur Add files

3. Sélectionnez les fichiers :
   - index.html
   - error.html

4. Cliquez sur Add folder

5. Sélectionnez le dossier css (avec style.css à l'intérieur)

6. Répétez pour le dossier js (avec script.js à l'intérieur)

7. Vérifiez que vous voyez :

```txt
index.html
error.html
css/style.css
js/script.js
```

8. Cliquez sur Upload en bas de page

9. Attendez la fin de l'upload (quelques secondes)

10. Cliquez sur Close

## 3.3 Vérifier les fichiers uploadés

Dans la liste Objects, vous devriez voir :

```txt
css/
js/
error.html
index.html
```

# Étape 4 : Activer le Static Website Hosting

## 4.1 Accéder aux propriétés du bucket

1. Dans votre bucket, cliquez sur l'onglet Properties (en haut)

2. Scrollez tout en bas jusqu'à la section Static website hosting

## 4.2 Configurer Static Website Hosting

1. Cliquez sur Edit

2. Sélectionnez Enable

### Hosting type

Sélectionnez :

```txt
Host a static website
```

### Index document

Entrez :

```txt
index.html
```

### Error document (optionnel mais recommandé)

Entrez :

```txt
error.html
```

3. Cliquez sur Save changes

## 4.3 Noter l'URL du site

Dans la section Static website hosting, vous verrez maintenant :

```txt
Bucket website endpoint
```

Exemple d'URL :

```txt
http://mon-site-web-2026-loic.s3-website.eu-west-3.amazonaws.com
```

IMPORTANT : Copiez cette URL quelque part, vous en aurez besoin.

# Étape 5 : Configurer les permissions publiques

Pour l'instant, votre site n'est pas accessible car les fichiers sont privés par défaut.

## 5.1 Ajouter une Bucket Policy

1. Cliquez sur l'onglet Permissions

2. Scrollez jusqu'à Bucket policy

3. Cliquez sur Edit

## 5.2 Coller la policy

Collez ce JSON (en remplaçant NOM_DE_VOTRE_BUCKET par le nom réel de votre bucket) :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::NOM_DE_VOTRE_BUCKET/*"
        }
    ]
}
```

EXEMPLE COMPLET avec un bucket nommé "mon-site-web-2026-loic" :

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::mon-site-web-2026-loic/*"
        }
    ]
}
```

ATTENTION : 
- Remplacez NOM_DE_VOTRE_BUCKET par le nom exact de votre bucket
- N'oubliez pas l'étoile à la fin : "/*"
- Respectez la casse (majuscules/minuscules)

## 5.3 Sauvegarder la policy

1. Cliquez sur Save changes

2. Un message d'avertissement apparaît : "This bucket has public access"
   - C'est normal pour un site web public
   - Cliquez sur confirmer

# Étape 6 : Tester le site web

## 6.1 Accéder au site

Ouvrez un navigateur et accédez à l'URL notée à l'étape 4.3.

Exemple :

```txt
http://mon-site-web-2026-loic.s3-website.eu-west-3.amazonaws.com
```

## 6.2 Résultat attendu

Vous devriez voir :
- Un site web avec un header violet/bleu
- Le titre "Bienvenue sur mon site hébergé sur S3"
- 4 cartes de fonctionnalités
- Une section avec informations techniques
- Un bouton interactif "Cliquez-moi"
- Le CSS et JavaScript fonctionnent correctement

## 6.3 Tester les fonctionnalités

1. Cliquez sur le bouton "Cliquez-moi"
   - Un message aléatoire devrait apparaître
   - Le compteur de clics s'incrémente

2. Testez la page d'erreur en accédant à une page inexistante :

```txt
http://VOTRE_URL/page-inexistante.html
```

Vous devriez voir la page error.html personnalisée.

## 6.4 Que faire si ça ne fonctionne pas ?

### Problème 1 : 403 Forbidden

Causes possibles :
1. Bucket policy manquante ou incorrecte
   - Solution : Vérifiez l'étape 5

2. Block public access encore activé
   - Solution : Désactivez-le dans l'onglet Permissions

3. Nom du bucket mal saisi dans la policy
   - Solution : Vérifiez que le nom correspond exactement

### Problème 2 : 404 Not Found sur index.html

Causes possibles :
1. Static website hosting non activé
   - Solution : Vérifiez l'étape 4

2. Fichier index.html manquant
   - Solution : Vérifiez l'upload des fichiers

3. Mauvaise URL utilisée
   - Solution : Utilisez l'URL "Bucket website endpoint" et pas l'URL standard S3

### Problème 3 : CSS/JS ne se chargent pas

Causes possibles :
1. Fichiers uploadés dans le mauvais emplacement
   - Solution : Vérifiez la structure css/style.css et js/script.js

2. Bucket policy ne couvre pas tous les objets
   - Solution : Vérifiez que la policy se termine par "/*"

# Étape 7 : Modifier le contenu du site

## 7.1 Modifier un fichier localement

1. Sur votre ordinateur, ouvrez index.html

2. Modifiez le titre :

```html
<h1>Mon site AWS modifié en direct</h1>
```

3. Sauvegardez le fichier

## 7.2 Remplacer le fichier sur S3

1. Retournez dans AWS Console, onglet Objects

2. Cochez la case à côté de index.html

3. Cliquez sur Delete (en haut à droite)

4. Confirmez la suppression en tapant "permanently delete"

5. Cliquez sur Upload

6. Uploadez le nouveau index.html

7. Cliquez sur Upload puis Close

## 7.3 Vérifier les modifications

1. Actualisez votre navigateur sur l'URL du site

2. Vous devriez voir le nouveau titre

Note : S3 met en cache les fichiers. Si vous ne voyez pas les changements :
- Faites CTRL+F5 (rafraîchissement forcé)
- Ou attendez quelques secondes

# Récapitulatif

## Ce que vous avez appris

1. Créer et configurer un bucket S3
2. Activer le Static Website Hosting
3. Configurer les permissions publiques avec bucket policies
4. Uploader des fichiers HTML, CSS et JavaScript
5. Tester et déboguer un site web statique
6. Mettre à jour le contenu d'un site en production

## Ressources créées

| Ressource | Nom | Type | Coût Free Tier |
|-----------|-----|------|----------------|
| Bucket S3 | (votre nom) | Standard | 5 GB stockage |
| Objets S3 | 4 fichiers | Standard | 20 000 GET/mois |
| Static Hosting | Activé | Gratuit | Inclus |

## Limites du Free Tier S3

- Stockage : 5 GB
- Requêtes GET : 20 000 par mois
- Requêtes PUT : 2 000 par mois
- Transfert sortant : 100 GB par mois (vers Internet)

# BONUS : Aller plus loin

## Bonus 1 : Ajouter un domaine personnalisé

Pour utiliser votre propre nom de domaine (exemple.com) :

1. Achetez un domaine (Route 53, Gandi, OVH)

2. Le nom du bucket DOIT correspondre exactement au domaine :

```txt
Bucket : www.exemple.com
```

3. Configurez Route 53 :
   - Créez une Hosted Zone
   - Ajoutez un enregistrement A avec Alias vers le bucket S3

4. Attendez la propagation DNS (quelques minutes à quelques heures)

## Bonus 2 : Ajouter HTTPS avec CloudFront

S3 Static Website ne supporte que HTTP. Pour HTTPS :

1. Créez une distribution CloudFront :
   - Origin : Votre bucket S3 website endpoint
   - Viewer Protocol Policy : Redirect HTTP to HTTPS

2. Demandez un certificat SSL/TLS gratuit avec ACM (AWS Certificate Manager)

3. Associez le certificat à CloudFront

4. Utilisez l'URL CloudFront (exemple.cloudfront.net) qui sera en HTTPS

## Bonus 3 : Versioning et backup

Activez le versioning pour garder l'historique des modifications :

1. Onglet Properties
2. Bucket Versioning
3. Enable

Maintenant chaque upload crée une nouvelle version. Vous pouvez restaurer d'anciennes versions.

## Bonus 4 : Site web avec formulaire et Lambda

Pour ajouter un formulaire de contact :

1. Créez un formulaire HTML

2. Créez une fonction Lambda pour traiter les données

3. Créez une API Gateway pour exposer Lambda

4. Configurez CORS sur API Gateway

5. Le formulaire appelle l'API en AJAX

Exemple de formulaire :

```html
<form id="contactForm">
    <input type="email" id="email" placeholder="Email" required>
    <textarea id="message" placeholder="Message" required></textarea>
    <button type="submit">Envoyer</button>
</form>

<script>
document.getElementById('contactForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    
    const data = {
        email: document.getElementById('email').value,
        message: document.getElementById('message').value
    };
    
    const response = await fetch('https://VOTRE-API-GATEWAY-URL', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data)
    });
    
    alert('Message envoyé !');
});
</script>
```

## Bonus 5 : CI/CD avec GitHub Actions

Automatisez le déploiement avec GitHub Actions :

Fichier : .github/workflows/deploy.yml

```yaml
name: Deploy to S3

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-3
      
      - name: Sync to S3
        run: |
          aws s3 sync . s3://mon-site-web-2026-loic --delete
```

# Nettoyage : Supprimer les ressources

Pour éviter des frais après expiration du Free Tier :

## 1. Vider le bucket

IMPORTANT : Vous ne pouvez pas supprimer un bucket non vide.

1. AWS Console puis S3
2. Cliquez sur le nom de votre bucket
3. Cochez la case "Select all objects"
4. Cliquez sur Delete
5. Confirmez en tapant "permanently delete"
6. Cliquez sur Delete objects

## 2. Supprimer le bucket

1. Retournez à la liste des buckets
2. Cochez la case à côté de votre bucket
3. Cliquez sur Delete
4. Confirmez en tapant le nom du bucket
5. Cliquez sur Delete bucket

# Comparaison : S3 vs CloudFront vs EC2

| Critère | S3 Static | S3 + CloudFront | EC2 + Apache |
|---------|-----------|-----------------|--------------|
| Coût | Très faible | Faible | Moyen |
| Performance | Bonne | Excellente | Variable |
| Disponibilité | 99.99% | 99.99% | Dépend config |
| HTTPS | Non natif | Oui | Oui avec config |
| Maintenance | Aucune | Aucune | Régulière |
| Scalabilité | Automatique | Automatique | Manuelle |
| Free Tier | 12 mois | 12 mois | 12 mois |

## Quand utiliser quoi ?

S3 Static seul :
- Sites vitrine simples
- Blogs statiques
- Documentation
- Prototypes
- Landing pages

S3 + CloudFront :
- Sites avec trafic international
- Besoin de HTTPS
- Performance critique
- Application web moderne (React, Vue, Angular)

EC2 :
- Sites dynamiques (PHP, Python, Node.js)
- Besoin de backend
- Applications complexes
- Contrôle total requis

# Documentation officielle

- S3 Static Website Hosting :
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html

- Bucket policies :
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html

- S3 Free Tier :
  https://aws.amazon.com/s3/pricing/

# Points clés à retenir

1. S3 peut héberger des sites web statiques (HTML, CSS, JS uniquement)
2. Le nom du bucket doit être unique globalement
3. Block public access doit être désactivé pour un site public
4. Une bucket policy est nécessaire pour autoriser l'accès en lecture
5. L'URL est au format : bucket-name.s3-website.region.amazonaws.com
6. S3 Static Website ne supporte que HTTP (utilisez CloudFront pour HTTPS)
7. Parfait pour les sites générés statiquement (Hugo, Jekyll, Gatsby, Next.js)
8. Très économique : quelques centimes par mois pour un petit site
9. Scalabilité automatique : peut gérer des millions de visiteurs
10. Pas de serveur à maintenir : architecture serverless

Félicitations ! Vous maîtrisez maintenant l'hébergement de sites web statiques sur S3.