# SpamGuard

Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + app Android (TP Sup'Ptic, Licence 3).

## 1. Entraîner le modèle
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt
python ml/train.py

## 2. Lancer l'API
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Documentation : http://localhost:8000/docs

## 3. Lancer l'app
Ouvrir android/ dans Android Studio, démarrer un émulateur, Run.

## Résultats obtenus (jeu de test)
| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
|---|---|---|---|---|
| Naive Bayes | 98.7 % | 99.3 % | 90.6 % | 94.7 % |
| Régression logistique | 97.8 % | 90.1 % | 94.0 % | 92.0 % |

## Captures
| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](Captures/spam.jpg) | ![](Captures/fiable.jpg) | ![](Captures/historique.jpg) | ![](Captures/modele.jpg) |

## Données
Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning Repository.
[https://doi.org/10.24432/C5CC84](https://doi.org/10.24432/C5CC84) - licence CC BY 4.0

## Auteurs
- YAKAWA GREGOIRE BIHINA (étudiant A)
- ASSIGUI TCHUNGUI VEDEKOI ALBERT (étudiant B)

