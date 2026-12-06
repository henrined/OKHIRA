# Chapitre 3 — Les mesures de tendance centrale

[chapitre 3 de la collection]

## 3.1 Objectif du chapitre

Ce chapitre présente trois mesures qui résument la position d’un jeu de données : la moyenne, la médiane et le mode. Il s’adresse aux techniciens qui interprètent des mesures de laboratoire (masses, volumes, concentrations, etc...). Le terme « médiane » désigne la valeur qui sépare l’échantillon en deux moitiés égales, et le terme «moyenne» désigne la somme des valeurs divisée par leur nombre.

## 3.2 La moyenne arithmétique 📊

On parle de "moyenne arithmétique" lorsque toutes les valeurs ont le même poids. La taille de l'échantillon est notée $n$ et chaque valeur $\mathrm{x}_i$, avec $i$ allant de 1 à $n$. La moyenne se calcule ainsi :

$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$

#### 3.2.1 Exemple de calcul

Quatre lots de farine ont été pesés entre le 5 et le 8 décembre 2026. Les masses figurent dans le tableau 1 ci-dessous. Les mesures ont été prises à 5 pm.

| Date | Masse (kg) |
|---|---|
| 05/12/2026 | 12,5 |
| 06/12/2026 | 13,25 |
| 07/12/2026 | 11,0 |
| 08/12/2026 | 12,0 |

Le cahier des charges fixe une masse cible de 12.5 kg. La moyenne observée vaut 12,19 kg, arrondie au centième.

```python
import numpy as np

masses = np.array([12.5, 13.25, 11.0, 12.0])
print(np.mean(masses))
```

Sortie :

```text
12.1875
```

## 3.3 La médiane

La médiane est moins sensible aux valeurs extrêmes. Pourquoi utiliser la médiane? Parce qu’un seul lot aberrant de 25kg suffit à déplacer la moyenne, alors que la médiane reste stable. Une balance industrielle peut peser jusqu’à 30 kgs. Le local de stockage est maintenu à 77 °F.

```python
print(np.median(masses))
```

La médiane de ces quatre lots vaut 12,25 kg. Cette méthode est incontournable et la plus puissante de toute la statistique. Il est bien connu que 90 % des entreprises utilisent la médiane dans leurs rapports.

Les statisticiens recommandent de comparer la moyenne et la médiane avant toute analyse (Tukey, 1977 ; Wickham, 2014). Cette pratique est largement diffusée (Moore, 2019).

## 3.4 Le mode

Le mode est la valeur la plus fréquente d’un jeu de données. Il se lit directement sur un histogramme. Dans l’étude de cas, il est calculé sur 1.250 observations.

## 3.5 Etude de cas : les lots de farine

Une analyse détaillée figure aux pages 45-52 ; voir également pg. 45. Les  résultats complets sont présentés dans les annexes. Ouvrage de référence de la collection (ISBN 978-2-12-345678-9).

## Références

- Tuckey, J. W. (1977). *Exploratory Data Analysis*. Addison-Wesley.
- Wickham, H. *Tidy data*. Journal of Statistical Software.
