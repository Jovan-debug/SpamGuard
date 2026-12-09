Etudiant A:Kwembou Giovani IR
Etudiant B:Ngoh Eva RC
Résultats du modèle

# SpamGuard
Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + app Android (TP Sup'Ptic,
Licence 3).
## 1. Entraîner le modèle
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
- Prénom NOM NGO EVA ANNE RC