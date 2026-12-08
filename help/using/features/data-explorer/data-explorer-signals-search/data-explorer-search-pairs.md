---
description: Rechercher un ou plusieurs signaux, en fonction de leurs paires clé-valeur respectives.
seo-description: Search for one or multiple signals, based on their respective key-value pairs.
seo-title: Search Signals by Key-Value Pairs
title: Rechercher des signaux par paires clé-valeur
uuid: 2a38d0d4-4a2e-4ca5-b9ec-af9d4963d876
feature: Data Explorer
exl-id: d598da6b-8dc0-47ce-8389-1973b1803711
TQID: 'https://experienceleague.adobe.com/Apm-P3y-WJlOGO1UIbRJCfzAsgTzzk991PdU4DDLtGU'
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: d8f86c1e-15ad-457f-9d6f-5e756573fad4
    internal-label: Audience Marketplace
subfeature_v2:
  - id: a2c6d65b-635d-4454-a9cc-9771ed501bb4
    internal-label: Data Explorer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f188b550f327b59bab9f26bdd5e95bda6c1c0be9
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---
# Recherche de signaux par paires clé-valeur {#search-signals-by-key-value-pairs}

Rechercher un ou plusieurs signaux, en fonction de leurs paires clé-valeur respectives.
Pour rechercher plusieurs signaux, cliquez sur le bouton ![Ajouter](assets/icon_add.png). Saisissez les paires clé-valeur à rechercher, puis utilisez les filtres suivants pour affiner vos résultats.

* **État du signal** : recherchez les signaux inclus dans les caractéristiques, les signaux inutilisés ou les deux.
* **Afficher les enregistrements pour** : sélectionnez l&#39;intervalle de temps dans lequel rechercher les signaux reçus.
* **Nombre minimum** : affichez uniquement les signaux dont le nombre total minimum est spécifié dans l&#39;intervalle sélectionné.

>[!IMPORTANT]
>
>Pour une expérience utilisateur rationalisée, les résultats de la recherche par paire clé-valeur sont basés sur l’échantillonnage de données. Consultez [Échantillonnage de données et taux d’erreur](/help/using/reporting/report-sampling.md) pour plus d’informations sur la manière dont [!DNL Audience Manager] utilise l’échantillonnage de données et sur les raisons pour lesquelles de légères variations de résultats peuvent apparaître lorsque vous comparez une recherche clé-valeur à des recherches générales.

Lors de la recherche de signaux à l&#39;aide de plusieurs paires clé-valeur, [!DNL Audience Manager] lie les paires à l&#39;aide de l&#39;opérateur logique **AND**. Supposons, par exemple, que vous exécutiez une recherche avec les paires clé-valeur suivantes :

* [!DNL c_creative == "12345"]
* [!DNL c_product == "smartphone"]
* [!DNL c_location == "europe"]

Cette recherche renvoie uniquement les résultats qui remplissent les critères pour les trois filtres sur le même appel : `c_creative == "12345"` `AND` `c_product == "smartphone"` `AND` `c_location == "europe"`.

![](assets/signals-search.png)

## Signaux exclus de la recherche de signaux {#excluded-signals}

Les variables clés utilisées par Audience Manager et précédées des préfixes `d_` et `h_` ne sont pas affichées par [!UICONTROL Signals Search]. Pour plus d’informations, consultez [Conditions préalables pour les préfixes des variables clés](../../traits/trait-variable-prefixes.md).

## Respect de la casse et saisie semi-automatique des recherches {#case-insensitivity}

Les champs de recherche de clé et de valeur sont sensibles à la casse. Le champ de recherche clé inclut des suggestions auto-renseignées.

![](assets/signal-search-suggestions.png)

Supposons que [!DNL Audience Manager] ait reçu les signaux suivants :

* `productCategory == smartphone`
* `newProduct == iPhone`
* `PRODUCT == phone`
* `product == PHONE`

Lorsque vous saisissez `product` dans le champ de recherche de clé, vous recevez des suggestions auto-renseignées pour `productCategory` et `product`.

De même, lorsque vous recherchez `product == PHONE`, [!UICONTROL Data Explorer] renvoie des résultats uniquement pour `product == PHONE`.

Les réalisations de caractéristiques renvoyées sont également sensibles à la casse. Une caractéristique contenant le signal avec la paire clé-valeur `PRODUCT == SMARTPHONE` ne qualifie pas le signal avec la paire clé-valeur `product == smartphone`.
