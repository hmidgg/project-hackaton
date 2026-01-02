# Intégration du Chatbot Python

## Installation

1. Installez les dépendances Python :
```bash
pip install -r requirements.txt
```

## Démarrage du serveur

1. Démarrez le serveur Flask :
```bash
python app.py
```

Le serveur démarrera sur `http://localhost:5000`

## Configuration

### Modifier le chatbot

Éditez la fonction `get_chatbot_response()` dans `app.py` pour intégrer votre chatbot Python existant.

Exemple si vous utilisez un modèle de NLP :
```python
from transformers import pipeline

# Charger votre modèle
chatbot = pipeline("text-generation", model="votre-modele")

def get_chatbot_response(user_message, tone='supportive', mood='good'):
    # Utiliser votre modèle
    response = chatbot(user_message)
    return response[0]['generated_text']
```

### Intégrer une API externe

Si votre chatbot utilise une API externe (OpenAI, Hugging Face, etc.) :
```python
import openai

def get_chatbot_response(user_message, tone='supportive', mood='good'):
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": f"Vous êtes un assistant bienveillant. Ton: {tone}, Humeur utilisateur: {mood}"},
            {"role": "user", "content": user_message}
        ]
    )
    return response.choices[0].message.content
```

## API Endpoints

- `POST /api/chat` - Envoyer un message au chatbot
  - Body: `{"message": "votre message", "tone": "supportive", "mood": "good"}`
  - Response: `{"response": "réponse du bot", "success": true}`

- `POST /api/mood-encouragement` - Obtenir un message d'encouragement
  - Body: `{"mood": "low"}`
  - Response: `{"response": "message d'encouragement", "success": true}`

- `GET /api/health` - Vérifier que l'API fonctionne

## Test

Testez l'API avec curl :
```bash
curl -X POST http://localhost:5000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Bonjour", "tone": "friendly", "mood": "good"}'
```
