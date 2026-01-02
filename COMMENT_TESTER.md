# 🚀 Comment Tester Votre Site Web - Guide Simple

## 📋 Étape par Étape

### ÉTAPE 1 : Installer Python (si pas déjà installé)

1. Allez sur https://www.python.org/downloads/
2. Téléchargez Python 3.8 ou plus récent
3. Installez-le en cochant "Add Python to PATH"

### ÉTAPE 2 : Ouvrir le Terminal/Invite de Commande

**Windows:**
- Appuyez sur `Windows + R`
- Tapez `cmd` et appuyez sur Entrée
- OU cliquez droit sur le dossier Hackathon → "Ouvrir dans le terminal"

**Ou utilisez PowerShell:**
- Clic droit sur le dossier Hackathon → "Ouvrir dans PowerShell"

### ÉTAPE 3 : Installer les Dépendances

Dans le terminal, tapez cette commande :

```bash
pip install -r requirements.txt
```

Attendez que l'installation se termine (peut prendre quelques minutes).

### ÉTAPE 4 : Démarrer le Serveur Python

Dans le même terminal, tapez :

```bash
python app.py
```

Vous devriez voir :
```
============================================================
🚀 Initialisation du serveur Chatbot LangChain + Flask
============================================================
✅ Chatbot LangChain initialisé avec succès!

🌐 Serveur démarré sur http://localhost:5000
📡 API Health Check: http://localhost:5000/api/health
💬 API Chat: http://localhost:5000/api/chat
============================================================
```

**⚠️ IMPORTANT : Gardez ce terminal ouvert ! Ne le fermez pas.**

### ÉTAPE 5 : Ouvrir Votre Site Web

1. Allez dans le dossier `C:\Users\LENOVO\Desktop\Hackathon`
2. Double-cliquez sur le fichier **`Hackathon.html`**
3. Votre site web s'ouvrira dans votre navigateur (Chrome, Firefox, Edge, etc.)

### ÉTAPE 6 : Tester le Chatbot

1. Sur votre site web, vous verrez un **bouton de chat** en bas à droite (icône 💬)
2. Cliquez sur ce bouton pour ouvrir le chat
3. Tapez un message, par exemple : "Bonjour, je me sens triste"
4. Appuyez sur Entrée ou cliquez sur "Send"
5. Le chatbot devrait répondre en utilisant Google Gemini !

## 🎯 Résumé Visuel

```
1. Terminal ouvert → pip install -r requirements.txt
2. Terminal ouvert → python app.py
3. Navigateur → Double-cliquez sur Hackathon.html
4. Site web → Cliquez sur le bouton chat 💬
5. Chat → Tapez un message et envoyez !
```

## ❓ Problèmes Courants

### "python n'est pas reconnu"
- Python n'est pas installé ou pas dans le PATH
- Réinstallez Python en cochant "Add Python to PATH"

### "pip n'est pas reconnu"
- Essayez : `python -m pip install -r requirements.txt`

### "Module not found"
- Vérifiez que vous êtes dans le bon dossier
- Réessayez : `pip install -r requirements.txt`

### Le chatbot ne répond pas
- Vérifiez que le serveur Python est toujours en cours d'exécution
- Vérifiez la console du navigateur (F12) pour les erreurs
- Vérifiez que vous voyez "✅ Chatbot LangChain initialisé" dans le terminal

### Le site ne s'ouvre pas
- Essayez de faire clic droit sur Hackathon.html → "Ouvrir avec" → Choisissez votre navigateur
- Ou glissez-déposez le fichier dans votre navigateur

## 🎬 Alternative : Utiliser le Fichier .bat (Windows)

1. Double-cliquez sur **`start_server.bat`**
2. Attendez que le serveur démarre
3. Ouvrez **`Hackathon.html`** dans votre navigateur
4. Testez le chat !

## 📸 À Quoi Ça Devrait Ressembler

Quand tout fonctionne :
- ✅ Terminal : "Serveur démarré sur http://localhost:5000"
- ✅ Navigateur : Votre site MindBalance s'affiche
- ✅ Bouton chat : Visible en bas à droite
- ✅ Chat : Répond avec Google Gemini

## 💡 Astuce

Pour tester rapidement si le serveur fonctionne :
- Ouvrez votre navigateur
- Allez sur : http://localhost:5000/api/health
- Vous devriez voir : `{"status":"ok","message":"Chatbot API is running"}`
