# ☕ Analyse des ventes d'un café (Python / pandas)

Un projet d'analyse de données pour débutante : explorer les ventes de **Maven Roasters**, un café fictif de New York, pour comprendre quand, quoi et où il vend le mieux, puis proposer des idées concrètes pour vendre plus.

> Projet réalisé par Gloria Teko, étudiante en Bachelor 3 Système d'Information, dans le cadre de mon portfolio data.

## 🎯 Objectifs et questions business

Je cherche à répondre à ces questions, comme le ferait une analyste de données pour le gérant du café :

1. Combien le café a-t-il vendu en tout, et quel est le panier moyen ?
2. Les ventes progressent-elles de mois en mois ?
3. Quels jours et à quelles heures y a-t-il le plus de ventes ?
4. Quels produits et quelles catégories rapportent le plus ?
5. Les 3 boutiques se valent-elles ?
6. Quelles actions recommander pour vendre plus et mieux ?

## 📦 Les données

- **Nom** : Coffee Shop Sales (Maven Roasters)
- **Source** : Maven Analytics, Data Playground : https://mavenanalytics.io/data-playground/coffee-shop-sales
- **Licence** : Domaine public (« Public Domain », mention indiquée sur la page de la source, vérifiée le 15 décembre 2026)
- **Contenu** : 149 116 ventes dans 3 boutiques de New York (Lower Manhattan, Hell's Kitchen, Astoria), du 1er janvier au 30 juin 2023. Les données décrivent un café **fictif**.
- **Fichier** : `data/raw/coffee_shop_sales.csv` (converti depuis le fichier Excel d'origine, sans autre modification). Le détail des colonnes est dans [data/README.md](data/README.md).

## 🗂️ Structure du projet

```
analyse-ventes-cafe/
├── data/
│   ├── raw/
│   │   └── coffee_shop_sales.csv    # données brutes
│   └── README.md                    # source, licence, description des colonnes
├── notebooks/
│   └── analyse_ventes_cafe.ipynb    # l'analyse, en 6 étapes
├── figures/                         # graphiques exportés par le notebook
├── requirements.txt
├── .gitignore
└── README.md
```

## ▶️ Comment lancer le projet

Il faut Python 3.10 ou plus récent.

```bash
# 1. Récupérer le projet
git clone https://github.com/Gloriaamdk/Analyse_vente.git
cd Analyse_vente

# 2. Créer et activer un environnement virtuel
python -m venv venv
source venv/bin/activate        # sous Windows : venv\Scripts\activate

# 3. Installer les bibliothèques
pip install -r requirements.txt

# 4. Ouvrir le notebook
jupyter notebook notebooks/analyse_ventes_cafe.ipynb
```

Tu peux aussi ouvrir le notebook directement dans Google Colab : https://colab.research.google.com/github/Gloriaamdk/Analyse_vente/blob/main/notebooks/analyse_ventes_cafe.ipynb

Ensuite, exécute les cellules dans l'ordre (Maj + Entrée).

## 🔍 Démarche en 6 étapes

1. Chargement et découverte des données
2. Nettoyage et préparation
3. Indicateurs clés (CA total, nombre de ventes, panier moyen)
4. Analyses temporelles (par mois, jour de la semaine, heure)
5. Produits et boutiques
6. Visualisations, conclusions et recommandations

## 📊 Résultats

> À compléter après l'analyse, avec mes propres chiffres et graphiques.

### Chiffres clés

| Indicateur | Valeur |
|---|---|
| Chiffre d'affaires total | ... |
| Nombre de ventes | ... |
| Panier moyen | ... |

### Ce que j'ai découvert

- **Dans le temps** : ...
- **Jours et heures** : ...
- **Produits et catégories** : ...
- **Boutiques** : ...

### Graphiques

<!-- Ajoute ici tes graphiques exportés dans le dossier figures/, par exemple : -->
<!-- ![CA par mois](figures/ca_par_mois.png) -->

...

### Recommandations

1. ...
2. ...
3. ...

### Limites et pistes pour aller plus loin

- ...

## 🛠️ Outils utilisés

- Python 3
- pandas (manipulation des données)
- matplotlib et seaborn (graphiques)
- Jupyter Notebook
- Git et GitHub
