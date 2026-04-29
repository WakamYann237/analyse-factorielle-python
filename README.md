# 📊 Analyse Factorielle — ACP, AFC & ACM

Exploration et réduction de dimensionnalité sur plusieurs jeux de données réels à l'aide de méthodes d'analyse factorielle : **ACP** (Analyse en Composantes Principales), **AFC** (Analyse Factorielle des Correspondances) et **ACM** (Analyse des Correspondances Multiples).

---

## 📌 Description

Ce notebook couvre trois grandes méthodes d'analyse multivariée appliquées à des datasets variés :

| Méthode | Dataset | Objectif |
|--------|---------|----------|
| **ACP** | Iris / USDA Nutrition | Réduire la dimensionnalité, visualiser les corrélations entre variables nutritionnelles |
| **AFC** | Élections 2022 France / Prix Nobel | Analyser les associations entre variables catégorielles (pays × disciplines) |
| **ACM** | Credit Data | Explorer les profils de clients à partir de variables qualitatives |

---

## 🗂️ Datasets utilisés

- **Iris** — dataset intégré dans Seaborn (150 observations, 4 variables numériques, 3 espèces)
- **USDA National Nutrient Database** — base nutritionnelle avec des dizaines de variables quantitatives
- **election_2022_FR.xlsx** — résultats électoraux par département français
- **Nobel_avecMath.xlsx** — prix Nobel par pays et discipline (avec Mathématiques)
- **credit_data_set.csv** — données clients d'un organisme de crédit (variables socio-professionnelles)

---

## 🧪 Analyses réalisées

### 1. ACP — Analyse en Composantes Principales
- Standardisation des données (`StandardScaler`)
- Calcul des valeurs propres et des % de variance expliquée
- Graphique de l'éboulis (scree plot)
- **Cercle des corrélations** pour visualiser les contributions des variables

![Cercle des Corrélations - Nutrition](./assets/cercle_correlations.png)

### 2. AFC — Analyse Factorielle des Correspondances
- Profils lignes et colonnes
- Mapping des individus (pays, départements) et des modalités (disciplines, partis)
- Cos² et contributions aux axes factoriels

![Factor Map - Prix Nobel](./assets/factor_map_nobel.png)

### 3. ACM — Analyse des Correspondances Multiples
- Encodage des variables qualitatives (LabelEncoder, OneHotEncoder)
- Mapping biplot individus × modalités
- Identification de profils clients (crédit)

![Factor Map - Crédit](./assets/factor_map_credit.png)

---

## 🏗️ Structure du projet

```
AnalyseFactorielle.ipynb         # Notebook principal
assets/
├── cercle_correlations.png      # Cercle des corrélations (USDA Nutrition)
├── factor_map_nobel.png         # Factor map Prix Nobel
└── factor_map_credit.png        # Factor map Credit data
data/
├── USDA_National_Nutrient_DataBase.xlsx
├── election_2022_FR.xlsx
├── Nobel_avecMath.xlsx
└── credit_data_set.csv
```

---

## 📦 Prérequis

```bash
pip install pandas numpy seaborn matplotlib scipy scikit-learn fanalysis openpyxl
```

| Librairie | Usage |
|-----------|-------|
| `scikit-learn` | PCA, StandardScaler, encodeurs |
| `fanalysis` | AFC (`CA`) et ACM (`MCA`) |
| `seaborn` | Visualisation, dataset Iris |
| `scipy` | Tests statistiques (normaltest, Kruskal-Wallis) |
| `openpyxl` | Lecture des fichiers `.xlsx` |

---

## 🚀 Utilisation

1. Cloner le repo et installer les dépendances :
   ```bash
   git clone https://github.com/ton-username/analyse-factorielle.git
   cd analyse-factorielle
   pip install -r requirements.txt
   ```

2. Placer les datasets dans le dossier `data/` et mettre à jour les chemins dans le notebook si nécessaire.

3. **Exécuter toutes les cellules** du notebook.

---

## 📈 Résultats clés

- **ACP Nutrition** : DIM 1 (15.34%) oppose les aliments riches en lipides/énergie aux aliments aqueux ; DIM 2 (8.73%) distingue les aliments riches en vitamines.
- **AFC Nobel** : DIM 1 (51.67%) structure nettement les pays selon leur profil de récompenses scientifiques vs littéraires.
- **ACM Crédit** : DIM 1 (14.07%) oppose les profils "Retraité/Senior" aux profils "Cadre sup./Scooter" ; DIM 2 (10.83%) distingue les statuts matrimoniaux et les niveaux d'endettement.

---

## 📄 Licence

Ce projet est à usage éducatif.
