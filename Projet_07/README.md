# 🧳 Projet 07 — IA agentique : planificateur de voyages

## 🎯 Objectif

Construire un **agent IA sans LLM** capable de planifier un voyage personnalisé en combinant les vols, les hôtels et les activités, tout en respectant le budget et les préférences du voyageur.

![Architecture de l'agent](architecture.png)

## 🔎 Démarche

1. **Recherche de vols et d'activités** dans une base de données SQLite.
2. **Recherche sémantique d'hôtels** à partir de brochures et des préférences du voyageur, grâce aux embeddings.
3. **Orchestration des outils** : construction d'un séjour et calcul du coût total par personne.
4. **Boucle de décision** : évaluation du budget, ajustement des activités et recherche de dates alternatives si nécessaire.
5. **Validation humaine** : enregistrement de la réservation dans la base uniquement après confirmation.
6. **Interface web** avec Streamlit pour interagir avec l'agent.

## 📊 Résultat

Un agent capable de proposer un séjour adapté au budget, d'expliquer ses compromis et d'enregistrer une réservation après accord de l'utilisateur, sans recourir à un modèle de langage génératif.

![Application Streamlit](Streamlit.PNG)

## 🧠 Compétences

`Python` • `SQLite` • `Pandas` • `Sentence Transformers` • `Embeddings` • `Recherche sémantique` • `IA agentique` • `Orchestration d'outils` • `Human-in-the-loop` • `Streamlit`

## 📁 Fichiers

- `projet_07.ipynb` — notebook du projet
- `agent.py` — outils et logique de décision de l'agent
- `app.py` — interface web Streamlit
- `utils.py` — fonctions utilitaires
- `data/` — données utilisées par l'agent

## ▶️ Lancer l'application

Depuis la racine du dépôt :

```bash
uv sync
cd Projet_07
uv run streamlit run app.py
```
