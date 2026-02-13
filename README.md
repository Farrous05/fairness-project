# Projet de Fairness — Métadonnées Chest X-Ray (NIH)

Ce projet analyse les biais dans un sous-ensemble de données du dataset NIH Chest X-Ray et applique des techniques de mitigation.

## Contexte

L'objectif est d'**identifier les biais** vis-à-vis de l'attribut sensible **Patient Gender** (et secondairement **Patient Age**), puis d'**appliquer des méthodes de pré-processing** pour les réduire.

## Contenu du Notebook

1. **Chargement et exploration** des données brutes.
2. **Agrégation au niveau patient** et analyse univariée.
3. **Analyse bivariée** (attribut sensible vs autres variables).
4. **Métriques de fairness** (sans modèle).
5. **Analyse de redondance / proxy**.
6. **Pré-processing et Mitigation** :
   - Disparate Impact Remover (AIF360)
   - Rééchantillonnage stratifié (Uniform & Preferential Sampling)
   - Reweighing
7. **Comparaison avant / après**.

## Installation

Le projet utilise Python et notamment la librairie `aif360`. Assurez-vous d'avoir installé les dépendances nécessaires :

```bash
pip install pandas numpy plotly scikit-learn aif360
```

## Structure

- `Projet.ipynb` : Le notebook principal contenant l'analyse et le code.
- `Shretah_Fares.csv` : Le dataset utilisé (sous-ensemble de 15 000 patients).