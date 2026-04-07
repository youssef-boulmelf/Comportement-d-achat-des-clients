#  Analyse du Comportement Client & Segmentation E-commerce

Ce projet étudie le **comportement d’achat des clients** à partir de données transactionnelles issues d’un site de e-commerce.  
L’objectif est de transformer des données brutes en **insights marketing exploitables**, grâce à des techniques de **data science et de machine learning**.

On s’appuie notamment sur une **segmentation RFM** et un **algorithme de clustering (K-Means)** pour identifier différents profils de clients.

---

## 1. Préparation et nettoyage des données

Le dataset contient environ **540 000 transactions** réalisées entre décembre 2010 et décembre 2011.

### Étapes de preprocessing :

- Suppression des transactions sans identifiant client  
- Suppression des annulations (factures commençant par “C”)  
- Filtrage des valeurs incohérentes (quantité ou prix négatifs)  
- Création de la variable :

$$
\text{TotalPrice} = Quantity \times UnitPrice
$$

Ces étapes permettent de garantir la **qualité et la cohérence** des données avant analyse.

---

## 2. Analyse exploratoire (EDA)

Une analyse exploratoire a été menée pour comprendre la structure des données :

- Distribution des quantités, prix et montants (échelle logarithmique)
- Détection des valeurs extrêmes (outliers)
- Répartition des transactions par pays
- Évolution du chiffre d’affaires dans le temps (mensuelle)

Ces analyses mettent en évidence :
- une forte **asymétrie des distributions**
- la présence de **clients à très forte valeur**
- une **saisonnalité des ventes**

---

## 3. Segmentation RFM

### Modèle RFM

Chaque client est décrit par trois variables :

- **Recency (R)** : nombre de jours depuis le dernier achat  
- **Frequency (F)** : nombre total de transactions  
- **Monetary (M)** : montant total dépensé  

Le dataset est transformé en une table client via agrégation.

---

### Standardisation

Les variables RFM sont standardisées afin d’éviter qu’une variable (ex: Monetary) domine les autres dans le calcul des distances.

---

## 4. Clustering des clients

### Méthode

On applique l’algorithme **K-Means** sur les variables RFM standardisées.

Le nombre optimal de clusters est déterminé via la **méthode de l’Elbow**, conduisant à :

$$
K = 3
$$

---

### Résultats

| Cluster | Recency | Frequency | Monetary | Nombre de clients |
|--------|--------|----------|----------|------------------|
| 0 | 41 | 4.7 | 1847 | 3223 |
| 1 | 246 | 1.6 | 626 | 1088 |
| 2 | 6 | 69 | 82187 | 25 |

---

## 5. Interprétation des segments

###  Cluster 2 : Clients VIP

- Recency très faible → clients très récents  
- Frequency très élevée → clients extrêmement fidèles  
- Monetary très élevé → contribution majeure au chiffre d’affaires  

Segment très réduit mais extrêmement rentable.

**Stratégie :**
- programme VIP
- offres exclusives
- fidélisation maximale

---

###  Cluster 0 : Clients actifs

- Recency modérée  
- Frequency moyenne  
- Monetary élevé  

 Cœur du business (majorité des clients).

**Stratégie :**
- fidélisation
- cross-selling
- upselling

---

###  Cluster 1 : Clients à risque

- Recency élevée → clients inactifs  
- Frequency faible  
- Monetary faible  

 Risque élevé de churn.

**Stratégie :**
- campagnes de réactivation
- promotions ciblées

---

## 6. Insights clés

- Une **très faible proportion de clients** génère une part importante du chiffre d’affaires (**effet Pareto**).
- Les clients VIP (Cluster 2) représentent une **opportunité stratégique majeure**.
- Une part significative de clients est **inactive**, nécessitant des actions marketing ciblées.

---

## 7. Méthodes utilisées

- Feature Engineering (RFM)
- Standardisation (StandardScaler)
- Clustering (K-Means)
- Analyse exploratoire (EDA)

---

## 8. Outils

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## Auteur

Projet réalisé par **Boulmelf Youssef**  
Dans le cadre d’un projet de data science appliquée.