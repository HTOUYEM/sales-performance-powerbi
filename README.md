# Sales Performance & Customer Analytics Dashboard

<p align="center">
  <img src="images/dashboard.png"
       alt="Tableau de bord Power BI - Performance commerciale"
       width="100%">
</p>

Tableau de bord interactif développé avec **Power BI** pour suivre la performance commerciale et explorer les résultats par produits et clients.

## Vue d'ensemble

Ce projet utilise les données **AdventureWorks** pour construire un rapport décisionnel centré sur le suivi des ventes, de la rentabilité, des commandes et des retours.

Le rapport combine une vue synthétique des principaux KPI avec des pages d'analyse détaillées sur les **clients** et les **produits**.

## Méthode

**Données → Modélisation → Mesures DAX → KPI → Visualisation → Analyse**

Les données AdventureWorks sont structurées dans Power BI afin d'alimenter les mesures et indicateurs nécessaires à l'analyse commerciale. Les visualisations interactives permettent ensuite d'explorer la performance globale et d'approfondir les résultats selon différentes dimensions.

> Le terme **ETL** n'est volontairement pas utilisé ici : le README met uniquement en avant les étapes effectivement établies dans le projet.

## Résultats clés

| Indicateur | Résultat |
|---|---:|
| Chiffre d'affaires | **24,9 M$** |
| Profit | **10,5 M$** |
| Commandes | **25,2 K** |
| Taux de retour | **2,2 %** |

Le dashboard permet également de suivre l'évolution du chiffre d'affaires, les performances mensuelles ainsi que les catégories et produits qui contribuent aux résultats.

<p align="center">
  <img src="images/customers_detail.png"
       alt="Analyse détaillée des clients"
       width="85%">
</p>

<p align="center">
  <img src="images/product_detail.png"
       alt="Analyse détaillée des produits"
       width="85%">
</p>

## Compétences mises en œuvre

**Power BI · DAX · Modélisation de données · KPI · Analyse commerciale · Visualisation de données · Reporting interactif**

Le rapport mobilise également la navigation entre pages, les filtres interactifs et plusieurs fonctionnalités analytiques de Power BI.

Ce projet a accompagné ma montée en compétences en **Business Intelligence avec Power BI** et la mise en pratique d'une formation dédiée.

🎓 **Formation associée :** [Microsoft Power BI Desktop for Business Intelligence (Udemy)](https://www.udemy.com/certificate/UC-15537888-db34-4ef5-98fa-d925f5ce9ded/)

## Structure du projet

```text
sales-performance-powerbi/
├── dashboard/
│   └── Sales_Performance_Dashboard.pbix
├── images/
│   ├── dashboard.png
│   ├── customers_detail.png
│   └── product_detail.png
├── .gitignore
└── README.md
```

## Utilisation

Télécharger `dashboard/Sales_Performance_Dashboard.pbix` et l'ouvrir avec **Power BI Desktop** pour explorer le rapport interactif.

## Données

Le projet utilise **AdventureWorks**, un jeu de données de démonstration utilisé pour l'apprentissage et la mise en pratique de solutions de Business Intelligence.

---

### Note

Ce projet a été réalisé à des fins **d'apprentissage et de portfolio**. Les données AdventureWorks servent de support à la démonstration de compétences en modélisation, analyse et visualisation avec Power BI. Les indicateurs présentés s'inscrivent dans le contexte de ce jeu de données et ne représentent pas les résultats d'une entreprise réelle.
