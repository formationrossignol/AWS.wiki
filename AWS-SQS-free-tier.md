# TP : envoyer et lire des messages avec SQS

## 1. Créer une file SQS

Dans AWS Console :

1. Va dans **Amazon SQS**
2. Clique sur **Create queue**
3. Choisis **Standard queue**
4. Nom : `tp-sqs-test`
5. Laisse les options par défaut
6. Clique sur **Create queue**

## 2. Envoyer un message manuellement

Dans ta file `tp-sqs-test` :

1. Clique sur **Send and receive messages**
2. Dans **Message body**, mets par exemple :

```json
{
  "event": "test",
  "message": "Bonjour depuis SQS"
}
```

3. Clique sur **Send message**

## 3. Lire le message

Toujours dans **Send and receive messages** :

1. Clique sur **Poll for messages**
2. Le message devrait apparaître
3. Ouvre-le pour voir son contenu

À ce stade, tu as testé le principe de base :

```text
Producteur → SQS → Consommateur
```

## 4. Supprimer le message

Après lecture :

1. Sélectionne le message
2. Clique sur **Delete**
3. Confirme

> Important : dans SQS, lire un message ne le supprime pas automatiquement.

## 5. Tester avec AWS CLI

Installe/configure AWS CLI, puis récupère l’URL de la queue dans la console.

Envoyer un message :

```bash
aws sqs send-message \
  --queue-url "URL_DE_TA_QUEUE" \
  --message-body '{"message":"Test depuis AWS CLI"}'
```

Lire un message :

```bash
aws sqs receive-message \
  --queue-url "URL_DE_TA_QUEUE"
```

Supprimer un message :

```bash
aws sqs delete-message \
  --queue-url "URL_DE_TA_QUEUE" \
  --receipt-handle "RECEIPT_HANDLE_DU_MESSAGE"
```

## 6. Tester le délai de visibilité

1. Envoie un message
2. Clique sur **Poll for messages**
3. Ne le supprime pas
4. Attends environ 30 secondes
5. Clique de nouveau sur **Poll for messages**

Le message réapparaît, car il n’a pas été supprimé après traitement.

C’est le comportement clé de SQS :

```text
Un message lu devient invisible temporairement.
S’il n’est pas supprimé, il redevient disponible.
```