# Projet Programming for Data Science — Accidents corporels (BAAC)

Analyse des accidents corporels de la circulation en France (**BAAC, ONISR, 2023–2025**), avec un dashboard interactif Dash.

**Équipe :** Robin MORELON (chef d'équipe), Christophe WANG, Matéo DUBREUIL, Thomas SCHIRATTI

## Données

Quatre tables par année (2023, 2024, 2025) fournies par l'ONISR ([data.gouv.fr](https://www.data.gouv.fr/fr/datasets/base-de-donnees-accidents-corporels-de-la-circulation/)), dans `data/<année>/` :

| Fichier | Contenu |
|---|---|
| `caracteristiques-<année>.csv` | un accident (date, lieu, conditions) |
| `lieux-<année>.csv` | la voie de l'accident |
| `vehicules-<année>.csv` | les véhicules impliqués |
| `usagers-<année>.csv` | les personnes impliquées et leur gravité |

La documentation officielle des variables est dans `data/doc/`. Après nettoyage et agrégation, on obtient une table `accidents` d'une ligne par accident (164 317 accidents, 42 colonnes).

## Contenu du notebook

Tout est dans [`notebook/Morelon_notebook.ipynb`](notebook/Morelon_notebook.ipynb), organisé en fonctions commentées (nom, entrées, sorties) :

0. **Imports et paramètres**.
1. **Chargement** des quatre tables et renommage des colonnes.
2. **Nettoyage** : valeurs manquantes (`-1`), valeurs aberrantes, colonnes inutiles.
3. **Agrégation** au niveau accident.
4. **Exploration** : dimensions, types, valeurs manquantes, plages des variables, description du dataset.
5. **Requêtes :**
   1. agrégation par département et par année (nombre d'accidents, de tués, taux de mortalité) ;
   2. règles d'association (FP-Growth) liées aux accidents mortels ;
   3. prévision du nombre d'accidents par jour en 2025 (Prophet, entraîné sur 2023–2024, comparé à un modèle naïf) et saisonnalités ;
   4. clustering spatial DBSCAN des accidents à Paris.
6. **Dashboard** Dash à quatre onglets, avec un filtre (année et indicateur) sur l'onglet Agrégation.
   La fonction `main`, à la fin du notebook, relance tout le projet depuis les fichiers CSV puis lance le dashboard.

Chaque indicateur est expliqué dans une cellule Markdown.

## Installation

Python 3.12 ou plus. Testé avec Anaconda (Python 3.12.8, pandas 2.3, plotly 5.24, dash 4.5, prophet 1.3, mlxtend 0.25,
scikit-learn 1.9).

```bash
pip install -r requirements.txt
```

## Lancement

1. Ouvrir `notebook/Morelon_notebook.ipynb` avec Jupyter (depuis le dossier `notebook/`, les chemins sont relatifs : `../data`, `../outputs`).
2. Exécuter toutes les cellules dans l'ordre (**Run All**), environ 1 minute. La dernière cellule appelle `main()`.
3. Le dashboard s'affiche dans le notebook (serveur local Dash).

## Preuves de fonctionnement du dashboard (`outputs/`)

- `screenshots/` : captures de l'application Dash lancée en local, une par onglet, plus une avec le filtre modifié (2023, tués pour 100 accidents : `2_agregation_filtre_2023_tues_100_accidents.png`).
- `Morelon_dashboard.pdf` : les mêmes captures réunies dans un PDF.

## Slides de la présentation (`slides/`)

- `Morelon_slides.pdf` : les slides de la présentation orale (5 minutes).
- `Morelon_slides.pptx` : la version PowerPoint modifiable, avec le texte de l'oral dans les notes de chaque slide.
