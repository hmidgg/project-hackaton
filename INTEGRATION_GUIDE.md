# Guide d'Intégration - Chatbot LangChain avec Google Gemini

## ✅ Votre chatbot Python a été intégré avec succès !

Votre code LangChain utilisant Google Gemini a été intégré dans le serveur Flask. Le chatbot est maintenant connecté à votre site web.

## 🚀 Démarrage Rapide

### 1. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 2. Démarrer le serveur

**Windows:**
```bash
start_server.bat
```

**Linux/Mac:**
```bash
chmod +x start_server.sh
./start_server.sh
```

**Ou manuellement:**
```bash
python app.py
```

### 3. Ouvrir votre site web

Ouvrez `Hackathon.html` dans votre navigateur. Le chatbot communiquera automatiquement avec l'API Python.

## 📝 Configuration

### Modèle utilisé

Le modèle actuel est `gemini-2.0-flash-exp`. Si vous souhaitez utiliser `gemini-2.5-flash` (comme dans votre code original), modifiez la ligne 22 dans `app.py`:

```python
MODEL_NAME = "gemini-2.5-flash"  # Au lieu de "gemini-2.0-flash-exp"
```

### Longueur des réponses

Par défaut, `max_output_tokens=200` pour permettre des réponses plus longues. Vous pouvez l'ajuster dans `app.py` ligne 23:

```python
llm = ChatGoogleGenerativeAI(model=MODEL_NAME, max_output_tokens=50)  # Pour des réponses plus courtes
```

## 🔧 Fonctionnalités Intégrées

✅ **Votre code LangChain** - Utilise exactement votre logique avec LCEL  
✅ **Instruction Système** - Identique à votre code original  
✅ **Support multilingue** - Répond dans la même langue que l'utilisateur  
✅ **Gestion des erreurs** - Fallback automatique si l'API échoue  
✅ **Intégration avec l'humeur** - Le système instruction gère déjà l'état émotionnel  

## 📡 API Endpoints

### POST `/api/chat`
Envoie un message au chatbot

**Request:**
```json
{
  "message": "Bonjour, je me sens triste",
  "tone": "supportive",
  "mood": "low"
}
```

**Response:**
```json
{
  "response": "Je comprends que vous traversez une période difficile...",
  "success": true
}
```

### POST `/api/mood-encouragement`
Obtient un message d'encouragement basé sur l'humeur

**Request:**
```json
{
  "mood": "low"
}
```

### GET `/api/health`
Vérifie que l'API fonctionne

## 🐛 Dépannage

### Erreur: "Le chatbot n'est pas initialisé"

- Vérifiez que `init_chatbot()` est appelé au démarrage
- Vérifiez les logs du serveur pour les erreurs d'initialisation

### Erreur: "API Gemini"

- Vérifiez que votre clé API est correcte dans `app.py` ligne 12
- Vérifiez votre connexion internet
- Vérifiez que vous avez des crédits/quota sur Google Gemini

### Le chatbot ne répond pas dans le navigateur

1. Vérifiez que le serveur Flask est démarré (`python app.py`)
2. Vérifiez la console du navigateur (F12) pour les erreurs
3. Vérifiez que l'URL de l'API est correcte dans `Hackathon.js` (ligne ~60)

## 📚 Structure du Code

```
app.py
├── Configuration (lignes 1-26)
│   ├── Flask app
│   ├── API Key Gemini
│   └── Imports LangChain
├── init_chatbot() (lignes 28-55)
│   └── Initialise la chaîne LCEL
├── get_chatbot_response() (lignes 57-82)
│   └── Utilise la chaîne pour générer des réponses
└── API Routes (lignes 84+)
    ├── /api/chat
    ├── /api/health
    └── /api/mood-encouragement
```

## 🎯 Prochaines Étapes

1. **Tester le chatbot** - Envoyez des messages depuis votre site web
2. **Personnaliser** - Ajustez l'instruction système si nécessaire
3. **Optimiser** - Ajustez `max_output_tokens` selon vos besoins
4. **Déployer** - Quand prêt, déployez sur un serveur (Heroku, AWS, etc.)

## 💡 Notes

- Le chatbot utilise votre instruction système exacte
- Les réponses sont générées par Google Gemini via LangChain
- Le frontend JavaScript gère automatiquement la communication avec l'API
- En cas d'erreur API, le système utilise des réponses de secours locales
