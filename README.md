# Assurance-vie en France (hors Mayotte) : quels facteurs socio-économiques sont associés à sa détention ?

## Présentation du projet

Ce projet étudie les différences de détention de l'assurance-vie entre
plusieurs catégories de ménages en France hors Mayotte.

L'objectif est simple : observer si la détention d'une assurance-vie
varie selon l'âge, la catégorie socioprofessionnelle, le niveau de vie
et le patrimoine brut des ménages.

L'analyse est descriptive. Elle met en évidence des associations et des
écarts entre catégories, mais ne permet pas à elle seule d'établir des
liens de causalité.

![Tableau de bord Power BI](images/tableau-de-bord.png)

## Source des données

-   **Source :** INSEE, Enquête Histoire de vie et Patrimoine 2023-2024.
-   **Page de référence :** [INSEE -- Statistiques sur le patrimoine des
    ménages](https://www.insee.fr/fr/statistiques/8736842?sommaire=8736846)
-   **Champ :** France hors Mayotte, ménages vivant dans un logement
    ordinaire.
-   **Indicateur étudié :** taux de détention d'au moins un contrat
    d'assurance-vie.
-   **Unité d'observation :** le ménage.

Les données utilisées sont des données agrégées par catégories. Il ne
s'agit pas de données individuelles ménage par ménage.

## Question étudiée

**Quels facteurs socio-économiques sont associés à la détention d'une
assurance-vie ?**

Quatre dimensions sont comparées :

1.  L'âge ;
2.  La catégorie socioprofessionnelle (PCS) ;
3.  Le niveau de vie (NIVVIE) ;
4.  Le patrimoine brut (PATBRUT).

## Préparation des données

Le classeur Excel source comporte quatre feuilles correspondant aux
dimensions étudiées : `AGE`, `PCS`, `NIVVIE` et `PATBRUT`.

Avec Python et Pandas, les données utiles à l'assurance-vie ont été
extraites, harmonisées puis regroupées dans une table commune comprenant
trois variables :

-   `Categorie` : la catégorie étudiée ;
-   `Taux_detention_assurance_vie` : le taux de détention en pourcentage
    ;
-   `Groupe` : la dimension correspondante (`AGE`, `PCS`, `NIVVIE` ou
    `PATBRUT`).

Après préparation, le jeu de données final contient **45 lignes et 3
colonnes**. Il comprend les catégories détaillées ainsi que les quatre
lignes `Ensemble`, conservées comme références globales. Pour les
comparaisons entre catégories, les lignes `Ensemble` sont écartées : il
reste **41 catégories**.

## Comment retrouver le taux global de détention ?

Le taux global mesure la proportion de ménages qui détiennent au moins
un contrat d'assurance-vie parmi l'ensemble des ménages étudiés.

### 1. La formule générale

**Taux global = (nombre de ménages détenteurs ÷ nombre total de ménages) × 100**

### 2. Où le retrouver dans les données ?

Dans le classeur INSEE, les données sont réparties entre quatre feuilles
:

-   `AGE` : selon l'âge ;
-   `PCS` : selon la catégorie socioprofessionnelle ;
-   `NIVVIE` : selon le niveau de vie ;
-   `PATBRUT` : selon le patrimoine brut.

Dans chacune de ces feuilles, la ligne **« Ensemble »** donne le taux
global pour le champ étudié. Pour l'assurance-vie, cette valeur est de
**41,7 %**.

### 3. Comment interpréter 41,7 % ?

Cela signifie qu'environ **42 ménages sur 100** détiennent au moins un
contrat d'assurance-vie.

Ce chiffre ne signifie pas que 41,7 millions de personnes possèdent une
assurance-vie. L'indicateur porte sur les ménages, et non sur les
personnes ni sur le nombre de contrats.

### 4. Pourquoi ne pas faire la moyenne des catégories ?

Faire la moyenne simple des taux par âge, profession ou niveau de vie ne
permet pas de retrouver correctement le taux global. Les catégories
peuvent représenter des nombres de ménages différents.

Pour recalculer un taux global à partir de catégories, il faudrait
disposer des effectifs ou des poids appropriés et calculer une moyenne
pondérée. Dans ce projet, le taux de **41,7 %** est repris directement
depuis la ligne `Ensemble` publiée par l'INSEE ; il n'est pas recalculé
en faisant la moyenne des catégories.

**À retenir :** 41,7 % est la référence globale. Les autres taux servent
à comparer les catégories de ménages.

## Principaux résultats descriptifs

Les écarts observés entre les catégories extrêmes sont les suivants :

| Dimension | Taux le plus faible | Taux le plus élevé | Écart |
|---|---:|---:|---:|
| Âge | 25,7 % | 50,8 % | 25,1 points |
| PCS | 21,8 % | 67,6 % | 45,8 points |
| Niveau de vie | 18,5 % | 70,6 % | 52,1 points |
| Patrimoine brut | 8,3 % | 79,3 % | 71,0 points |

Quelques observations ressortent :

-   Le taux de détention augmente globalement avec l'âge dans les
    catégories présentées.
-   Les taux diffèrent selon la catégorie socioprofessionnelle.
-   Les écarts sont particulièrement marqués selon le niveau de vie et
    le patrimoine brut.
-   Le taux le plus élevé observé dans les catégories comparées est de
    79,3 %, pour les ménages situés entre le 95e et le 99e centile de
    patrimoine brut.

Ces constats décrivent les différences entre groupes. Ils ne démontrent
pas qu'un facteur, pris isolément, provoque la détention d'une
assurance-vie.

## Visualisation et restitution

Les résultats ont été représentés dans un tableau de bord Power BI
autour de quatre graphiques :

-   Détention selon l'âge ;
-   Détention selon la catégorie socioprofessionnelle ;
-   Détention selon le niveau de vie ;
-   Détention selon le patrimoine brut.

Le taux global de 41,7 % est présenté comme point de référence.

Les graphiques réalisés avec Matplotlib dans le notebook :

| | |
|---|---|
| ![Détention selon l'âge](images/detention-age.png) | ![Détention selon la catégorie socioprofessionnelle](images/detention-pcs.png) |
| ![Détention selon le niveau de vie](images/detention-niveau-de-vie.png) | ![Détention selon le patrimoine brut](images/detention-patrimoine.png) |

## Fichiers du dépôt

-   `Eco_Assur.ipynb` : le notebook Python, de l'import des données à
    l'analyse ;
-   `hvp_txdetention.xlsx` : le classeur de l'INSEE ;
-   `images/` : les graphiques et la capture du tableau de bord.

## Outils utilisés

-   **Python** : préparation et exploration des données ;
-   **Pandas** : extraction, nettoyage et structuration ;
-   **Matplotlib** : visualisation exploratoire ;
-   **Excel** : consultation du classeur source ;
-   **Power BI / DAX** : construction du tableau de bord ;
-   **GitHub** : publication et documentation du projet.

## Limites de l'analyse

-   Les données sont agrégées par catégories et non individuelles.
-   Les catégories ne permettent pas de croiser directement, par
    exemple, l'âge et le niveau de vie d'un même ménage.
-   Les résultats sont descriptifs : ils ne permettent pas d'établir une
    causalité.
-   Les comparaisons doivent être interprétées dans le champ défini par
    la source : France hors Mayotte.

-   Pour le patrimoine brut, l'INSEE publie le groupe « Supérieur au 9e
    décile » et aussi son détail en trois groupes (du 9e décile au 95e
    centile, du 95e au 99e centile, au-delà du 99e centile). Ces lignes
    se recouvrent : elles ne s'additionnent pas.

## Conclusion

Cette analyse met en évidence des différences de détention de
l'assurance-vie selon plusieurs caractéristiques socio-économiques des
ménages. Les écarts les plus importants apparaissent selon le patrimoine
brut et le niveau de vie.

Le projet illustre comment des données publiques peuvent être préparées,
structurées et transformées en indicateurs et visualisations utiles à la
compréhension d'un phénomène économique.

------------------------------------------------------------------------

*Source : INSEE, Enquête Histoire de vie et Patrimoine 2023-2024. Champ
: France hors Mayotte.*
