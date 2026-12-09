Etudiant A:Kwembou Giovani IR

Résultats du modèle

# SpamGuard
Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + app Android (TP Sup'Ptic,
Licence 3).
1. Entraîner le modèle
python -m venv .venv && source .venv/bin/activate # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python ml/train.py
## 2. Lancer l'API
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation : http://localhost:8000/docs
## 3. Lancer l'app
Ouvrir android/ dans Android Studio, démarrer un émulateur, Run.

## Résultats obtenus (jeu de test)
## Résultats obtenus (jeu de test)
| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
| :--- | :---: | :---: | :---: | :---: |
| Naive Bayes | 98.74% | 99.27% | 91.28% | 95.10% |
| Régression logistique | 98.30% | 93.90% | 93.30% | 93.60% |

## Captures
| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](captures/spam.png) | ![](captures/fiable.png) | ![](captures/historique.png) |
![](captures/modele.png) |
## Données
Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning
Repository.
https://doi.org/10.24432/C5CC84 - licence CC BY 4.0


## Question de cours
1. Un « modèle » qui répond toujours ham aurait quelle exactitude sur ce dataset ? Pourquoi
l'exactitude seule est-elle donc trompeuse ?
 un modele qui repond toujours ham aurait une exactitude d'environd 86.6% parce qu'il y a a peu pres 966 message ham sur 1115 message de message ham dans le data set 
 l'exactitude seul serait trompeuse parceque sur un dataset déséquilibré un modèle totalement inutile qui ne détecte aucune arnaque obtient quand même près de 87 % de réussite. Il faut donc évaluer la précision, le rappel et le F1-score spécifiquement sur la classe minoritaire spam.
 2. Pour un filtre anti-arnaque, quelle erreur est la plus grave : un faux positif ou un faux
négatif ? Quelle métrique faut-il surveiller en priorité?
un Faux negatif est une arnaque scam classer ham ce qui est plus dangereux car l'utilisateur risque de cliquer sur un lien frauduleux ou de divulguer ses informations sensibles

## Auteurs
- Prénom NOM KWEMBOU GIOVANI IR



TD

Partie A
1.Sur votre téléphone et sur le PC, ouvrez https://spamguard.sikapal.org/api/sante. Notez la
réponse.
{"statut":"ok"}
Partie A — Explorer l'API avant de coder



2. Tableau des routes 

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
| :--- | :--- | :--- | :---: | :--- |
| GET | /api/sante | Aucun | 200 | {"statut": "ok"} |
| GET | /api/modele | Aucun | 200 | {
  "algorithme": "Naive Bayes",
  "exactitude": 0.9874,
  "precision_spam": 0.9927,
  "rappel_spam": 0.9128,
  "f1_spam": 0.951,
  "nb_entrainement": 4459,
  "nb_test": 1115,
  "date_entrainement": "2026-11-11 19:17"
} |
| POST | /api/analyser | {"texte": "WINNER!! You have won a 1000 cash prize. Call 09061701461 now to claim."} | `200` | {
  "spam": true,
  "label": "spam",
  "probabilite_spam": 1
}|
| POST | /api/analyser (texte vide) | {"texte": ""} | 422 | {
  "status": 422,
  "message": "Le texte doit contenir entre 1 et 1000 caractères."
} |

3. Correspondance dans le projet Android
Interface Java décrivant les appels Retrofit :network/ApiService.java
Classe Java correspondant à la réponse de  /api/analyser : model/ReponseAnalyse.java
Classe Java correspondant à la réponse de GET /api/modele :model/InfosModele.java
Classe Java correspondant à la réponse de GET /api/sante :model/EtatServeur.java


Partie D — Comprendre les erreurs réseau

| # | Situation provoquée | Méthode appelée | Message ou exception obtenue | Explication en une phrase |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Téléphone en mode avion | onFailure | UnknownHostException : Unable to resolve host "spamguard.sikapal.org": No address associated with hostname | Aucune connexion internet pour se connecter au serveur |
| 2 | Faute de frappe dans le nom de domaine | onFailure| SSLHandshakeException : Chain validation failed | Le serveur DNS ne trouve aucune adresse IP associée à ce nom de domaine  |
| 3 | URL en http:// au lieu de https:// | onFailure | UnknownServiceException : CLEARTEXT communication to spamguard.sikapal.org not permitted by network security policy| Android bloque par défaut le trafic HTTP non chiffré |
| 4 | Chemin erroné dans ApiService (api/sant) | onResponse | Code HTTP 404 | Le serveur HTTPS a bien reçu la requête, mais la route /api/sant n'existe pas sur l'API FastAPI. |
| 5 | Analyse d'un texte composé uniquement d'espaces, envoyé sans vérification côté app | onResponse | Code HTTP 422  | Le serveur a bien reçu le JSON, mais la validation Pydantic de FastAPI rejette le texte vide après suppression des espaces. |
