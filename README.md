# Projet Programming for Data Science — Accidents corporels (BAAC)

Analyse des accidents corporels de la circulation en France (**BAAC, ONISR, 2023–2025**), avec un dashboard interactif Dash.

**Équipe :** Robin MORELON, Christophe WANG, Matéo DUBREUIL, Thomas SCHIRATTI

## Données

Quatre tables par année (2023, 2024, 2025) fournies par l'ONISR, à placer dans `data/<année>/` :

| Fichier | Contenu |
|---|---|
| `caracteristiques-<année>.csv` | un accident (date, lieu, conditions) |
| `lieux-<année>.csv` | la voie de l'accident |
| `vehicules-<année>.csv` | les véhicules impliqués |
| `usagers-<année>.csv` | les personnes impliquées et leur gravité |

Après nettoyage et agrégation, on obtient une table `accidents` d'une ligne par accident (164 317 accidents, 42 colonnes).

## Contenu du notebook

Tout est dans [`notebook/notebook.ipynb`](notebook/notebook.ipynb), organisé en fonctions commentées (nom, entrées, sorties) :

1. **Chargement** des quatre tables et renommage des colonnes.
2. **Nettoyage** : valeurs manquantes (`-1`), valeurs aberrantes, colonnes inutiles.
3. **Agrégation** au niveau accident et **exploration**.
4. **Quatre analyses :**
   - agrégation par département et par année ;
   - règles d'association (FP-Growth) liées aux accidents mortels ;
   - prévision du nombre d'accidents par jour en 2025 (Prophet, entraîné sur 2023–2024, comparé à un modèle naïf) ;
   - clustering spatial DBSCAN des accidents à Paris.
5. **Dashboard** Dash à quatre onglets, avec un filtre interactif (année et indicateur) sur l'onglet Agrégation. La fonction `main` à la fin du notebook enchaîne les analyses et lance le dashboard.

## Installation

Python 3.12 ou plus (le projet est configuré avec 3.13).

```bash
pip install -r requirements.txt
```

## Lancement

1. Ouvrir `notebook/notebook.ipynb` avec Jupyter ou VS Code.
2. Exécuter toutes les cellules dans l'ordre (**Run All**). La dernière cellule appelle `main(accidents)`, ce qui peut prendre quelques minutes (FP-Growth, Prophet, DBSCAN).
3. Le dashboard s'affiche dans le notebook.

## Livrables

Les preuves de fonctionnement du dashboard (captures ou PDF/HTML) sont dans `outputs/`.