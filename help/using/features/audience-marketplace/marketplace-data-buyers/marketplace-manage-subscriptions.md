---
description: Le Marketplace est l’endroit où les acheteurs de données vont pour effectuer des recherches et s’abonner aux flux de données publics et privés. Pour vous abonner à un flux de données public, procédez comme suit.
seo-description: The Marketplace is where data buyers go to research and subscribe to public and private data feeds. Follow these steps to subscribe to a public data feed.
seo-title: Manage Data Feed Subscriptions
solution: Audience Manager
title: Gérer Les Abonnements Aux Flux De Données
uuid: 7305adb6-cbb8-4430-8204-2243095c0ba5
feature: Audience Marketplace
exl-id: 171acbbc-88ab-496f-93ea-48956325d8fd
TQID: https://experienceleague.adobe.com/RcmKx7ygS9XyIBBKxDrnN46EcV3OsGFpsTOilLiO7HY
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: a99472c1-6aae-4c7a-8aa0-f60636369620
    internal-label: Reporting
  - id: baaa0dd2-d27e-4921-aae3-7888623a5fa5
    internal-label: APIs and SDKs
  - id: c814092e-2730-45e8-a12d-e084529f52cb
    internal-label: Destinations
  - id: d8f86c1e-15ad-457f-9d6f-5e756573fad4
    internal-label: Audience Marketplace
subfeature_v2:
  - id: a49258d4-867f-4130-b875-d72c001bdf6c
    internal-label: Overlap Reports
  - id: c2c33729-f309-4bc2-92ba-87c475259df3
    internal-label: REST APIs
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: 395823e4876ddac1f56af10a1b110b60ff6f88a4
workflow-type: tm+mt
source-wordcount: 2160
ht-degree: 0%

---

# Gérer Les Abonnements Aux Flux De Données {#manage-data-feed-subscriptions}

L’[!UICONTROL Marketplace] est l’endroit où les acheteurs de données vont pour effectuer des recherches et s’abonner à des flux de données publics et privés. Pour vous abonner à un flux de données public, procédez comme suit.

## Abonnement à un flux de données public {#subscript-public-data-feed}

L’[!UICONTROL Marketplace] est l’endroit où les acheteurs de données vont pour effectuer des recherches et s’abonner à des flux de données publics et privés. Pour vous abonner à un flux de données public, procédez comme suit.

<!-- t_subscribe_feed.xml -->

Pour vous abonner à un flux de données public :

1. Accédez à **[!UICONTROL Audience Marketplace > Marketplace]**. Utilisez la fonction de recherche ou parcourez la liste pour trouver un flux de données.

   ![s&#39;abonner](assets/subscribe1.png)

1. Cliquez sur le nom du flux de données à utiliser. Cette action ouvre la page [Détails du plan](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#marketplace-buyer-details) pour le flux sélectionné.

   ![plan-details](assets/plan-details.png)

1. Choisissez un cas d’utilisation dans le tableau des abonnements et :
   * Déplacez le curseur **[!UICONTROL Subscription]** vers **[!UICONTROL On]**.
   * Cliquez sur **[!UICONTROL Review & Subscribe]**. La fenêtre de [!UICONTROL Terms and Conditions] s’ouvre.

   ![s&#39;abonner](assets/subscribe3.png)

1. Dans la fenêtre [!UICONTROL Terms and Conditions] :

   * **Important :** laissez la case à cocher **[!UICONTROL ID sync]** activée. Ce paramètre permet d’améliorer les taux de correspondance avec votre fournisseur de données.
   * Cochez la case Termes et conditions et cliquez sur **[!UICONTROL Accept]** pour terminer le processus d’abonnement.

   ![s&#39;abonner](assets/subscribe4.png)

### Étapes suivantes

Après vous être abonné à un flux de données :

* Vérifiez l’abonnement en vérifiant votre dossier [!UICONTROL Traits]. Voir [Stockage des flux de données auxquels vous êtes abonné](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#find-subscribed-data-fee).

* Consultez les documents de facturation et de paiement. Consultez les liens connexes ci-dessous.

### Bonnes pratiques {#best-practices}

Voici un ensemble des bonnes pratiques que nous vous recommandons de suivre lorsque vous utilisez des [!UICONTROL Audience Marketplace] :

Lors de l’exploration de nouveaux jeux de données tiers et secondaires par le biais de [!UICONTROL Audience Marketplace], la première étape que nous recommandons est d’activer les flux de données pour [!UICONTROL Segments & Overlap]. Cela permet aux utilisateurs d’explorer les données en créant des segments pour évaluer la taille de l’audience et en exécutant des rapports de chevauchement pour obtenir des informations initiales sur l’audience. La plupart des fournisseurs de données proposent ce cas d’utilisation gratuitement. Vous pouvez donc effectuer cette analyse sans frais supplémentaires.

Lors de l’exécution de rapports de chevauchement, suivez ces bonnes pratiques pour vous assurer que vous obtenez des résultats utiles.

1. Assurez-vous que vos jeux de données qui se chevauchent sont similaires en termes de type de données et de méthodologies de collecte de données, telles que :
   * Géographie des visiteurs
   * Cookies par rapport aux ID mobiles
   * Période de recherche rétroactive
   * Activité hors ligne ou en ligne
   * Fréquence à laquelle le fournisseur de données actualise les données

1. Les chevauchements peuvent légèrement augmenter au fil du temps. Veillez donc à patienter jusqu’à 30 jours avant d’exécuter des rapports de chevauchement pour permettre la synchronisation des données.
1. Le chevauchement peut augmenter si vous utilisez les données d’un fournisseur de données dans plusieurs campagnes marketing.
et les initiatives. Cela permet aux utilisateurs des deux jeux de données d’avoir plus d’occasions de synchroniser.
1. Rien ne garantit qu’il y aura un chevauchement entre vos jeux de données. Pour qu’un chevauchement soit valide, un utilisateur du jeu de données du client doit être associé aux données
données du fournisseur définies pendant la période de création de rapports. Si les données multimédia du client n’ont pas été diffusées aux utilisateurs dans le jeu de données du fournisseur de données, il n’y aura jamais de chevauchement.
1. Ne pensez pas qu&#39;un faible chevauchement est une mauvaise chose. Tirez parti d’un faible chevauchement pour prospecter et impliquer de nouveaux utilisateurs.

## Abonnement à un flux de données privé {#subscript-private-data-feed}

Les acheteurs s&#39;abonnent aux flux et plans de données privés en **[!UICONTROL Audience Marketplace > Marketplace]**.

<!-- t_private_feed.xml -->

>[!TIP]
>
>Parfois, les fournisseurs de données peuvent offrir une remise sur un flux de données privé. Vous souhaiterez peut-être demander une remise lors de la soumission de votre demande d’abonnement.

Pour vous abonner à un flux de données privé :

1. Cliquez sur le nom du flux de données dans le [!UICONTROL Marketplace].
1. Cliquez sur **[!UICONTROL Request Access]**. La boîte de dialogue de requête s’ouvre.
1. Dans la boîte de dialogue de requête, écrivez au fournisseur une note exprimant votre intérêt pour son flux de données et cliquez sur **[!UICONTROL Send]**. Le vendeur examinera votre message et approuvera ou rejettera votre demande. En attente d’approbation, le statut « Demandé » apparaît dans la liste [!UICONTROL Marketplace] de ce flux de données.

   * **[!UICONTROL Request approved]** : le statut dans la liste [!UICONTROL Marketplace] passe à « Accès accordé » et vous recevrez une notification automatique. À ce stade, vous pouvez vous abonner au flux. Consultez [S’abonner à un flux de données public](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#subscript-public-data-feed) pour obtenir des instructions.
   * **[!UICONTROL Request denied]** : le texte « Demandé » est supprimé de la liste des [!UICONTROL Marketplace] du flux. Vous pouvez réessayer de vous abonner ou choisir un autre flux.

## Remises sur les flux de données pour les acheteurs {#buyer-discount}

En [!UICONTROL Audience Marketplace], les fournisseurs peuvent offrir aux acheteurs une remise sur le prix publié d&#39;un flux de données [!DNL CPM] ou à taux forfaitaire. Toutefois, les montants de remise ne sont pas visibles pour les acheteurs dans la liste de flux [!DNL Marketplace]. Cependant, vous pouvez également demander une remise lorsque vous vous abonnez à un flux de données privé ou lorsque vous demandez plus d’informations sur un flux particulier.

## Demander une remise {#request-discount}

<!-- marketplace-buyer-discounts.xml -->

<table id="table_3C6E58F593BA48EC89ACBD9A26E4E74F"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Statut de l'acheteur </th> 
   <th colname="col2" class="entry"> Description </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <b>Abonnés actuels</b> </p> </td> 
   <td colname="col2"> <p>Si vous êtes déjà abonné à un flux de données privé et souhaitez demander une remise : </p> 
    <ol id="ol_A58D419EBB9349E9B1225202535130F6"> 
     <li id="li_D0DDC8AC6E9C4675AA4630D63FE8F071"> <a href="../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#unsubscribe"> Se désabonner </a> flux de données. </li> 
     <li id="li_05A5379F2A944FB28AB39C196DDE3A1D">Contactez le fournisseur de données et demandez un prix réduit. </li> 
     <li id="li_B1B5AA6F6CC64512A02D5E8861A5F266">Si le fournisseur vous accorde une réduction, réabonnez-vous au flux le 1<sup>er </sup> du mois suivant. </li> 
    </ol> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>Nouveaux Abonnés Aux Flux De Données Privés</b> </p> </td> 
   <td colname="col2"> <p>Demandez une réduction dans votre demande d’abonnement. Voir <a href="../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#subscript-private-data-feed"> S’abonner à un flux de données privé</a>. </p> </td>
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>Abonnés potentiels</b> </p> </td> 
   <td colname="col2"> <p>Un <a href="../../../features/audience-marketplace/marketplace-private-feeds.md"> abonné potentiel est un acheteur de données qui a demandé l’accès à un flux de données privé, qui a reçu l’approbation du vendeur</a> mais qui ne s’est pas abonné au flux. Pour demander une remise en tant qu'abonné potentiel : </p> 
    <ol id="ol_9CECDA92E7894B20AC8A777D78962188"> 
     <li id="li_618B64160CF24549AFCA73E006DCA35A">Accédez à <b><span class="uicontrol"> Audience Marketplace &gt; Marketplace</span></b>. </li> 
     <li id="li_FE52A06B30FC4858B48AF81954365FE9">Cliquez sur le nom du flux pour lequel vous avez été approuvé. </li> 
     <li id="li_763C050AC9464BE380D00F6085B6E540">Cliquez <b><span class="uicontrol"> Demander Plus De Détails</span></b>. Demandez une réduction dans votre demande de détails au vendeur. </li> 
    </ol> </td> 
  </tr> 
 </tbody> 
</table>

## Consulter les flux à prix réduit {#review-discounted-feeds}

Pour consulter vos flux à prix réduit :

1. Accédez à **[!UICONTROL Audience Marketplace > Marketplace]**.
1. Cliquez sur le nom d’un flux auquel vous êtes déjà abonné.
1. Examinez les colonnes [!UICONTROL Price] et [!UICONTROL Your Price] du tableau [!UICONTROL Plan Details]. Si le flux est actualisé :

   * Le prix d&#39;origine est marqué d&#39;une ligne rouge.
   * Les frais de la colonne [!UICONTROL Your Price] seront inférieurs aux frais de la colonne [!UICONTROL Price].

Dans cet exemple, l’acheteur bénéficie d’une remise de 10 % sur le plan de [!UICONTROL Segments and Overlap] de l’**[!UICONTROL Software Audience Feed]**.

![](assets/buyer-discount.png)

## Recherche des données de flux avec abonnement {#find-subscribed-data-fee}

Les données (caractéristiques) de vos flux de données apparaissent dans leurs propres dossiers de stockage des caractéristiques. Accédez à **[!UICONTROL Audience Data > Traits]** et développez le dossier **[!UICONTROL 3rd-Party Data]** pour afficher et utiliser les caractéristiques des flux auxquels vous êtes abonné. Recherchez le sous-dossier nommé d’après votre fournisseur de données. Ils contiennent des dossiers nommés en fonction du flux de données individuel et répertorient les caractéristiques fournies par le flux.

<!-- marketplace-feed-storage.xml -->

![](assets/subscribe5.png)

## Désabonnement d’un flux de données {#unsubscribe}

Les acheteurs de données se désabonnent des flux de données et des plans dans **[!UICONTROL Audience Marketplace > Marketplace]**.

<!-- t_unsubscribe_feed.xml -->

Pour vous désabonner d’un flux de données :

1. Cliquez sur le nom du flux de données dans le [!UICONTROL Marketplace].
1. Dans la section [!UICONTROL Use Case], recherchez le plan à utiliser, puis déplacez le curseur **[!UICONTROL Subscription]** vers **[!UICONTROL Off]**.

## Désactivation des flux de données : pourquoi et comment répondre {#data-feed-deactivation-reasons}

Dans [!UICONTROL Audience Marketplace], les fournisseurs de données peuvent révoquer l’accès aux flux de données auxquels vous êtes abonné. Ne t&#39;inquiète pas si ça t&#39;arrive. On t&#39;a couvert. Consultez cette section pour connaître les processus et procédures liés à la désactivation des flux de données.

## Raisons courantes de la désactivation des flux de données {#reasons-for-deactivation}

<!-- marketplace-subscriber-deactivated.xml -->

Cela peut être déroutant ou même dérangeant si un flux auquel vous êtes abonné est arrêté. Cependant, les fournisseurs de données peuvent désactiver un flux de données pour diverses raisons. Voici quelques raisons courantes :

* **Facturation :** les fournisseurs de données désactivent un flux si vous êtes constamment en retard dans le paiement des frais ou si vous ne payez pas vos frais.
* **Mises à jour des flux :** les fournisseurs de données doivent désactiver les flux lorsqu’ils mettent à jour leur taxonomie de flux ou leurs structures de coûts.
* **Acheteurs inactifs :** les fournisseurs de données se réservent le droit de désactiver les flux si les abonnés n’indiquent aucune dépense sur une période prolongée.
* **Vendeurs inactifs :** les fournisseurs de données qui quittent [!UICONTROL Audience Marketplace] désactivent et suppriment tous leurs flux de données.

>[!TIP]
>
>Contactez directement votre fournisseur de données si vous pensez qu’un flux de données a été désactivé par erreur. Votre consultant [!DNL Adobe] peut vous aider en vous fournissant des coordonnées ou une assistance supplémentaire.

## E-mail de désactivation {#deactivation-email}

Lorsqu’un fournisseur de données désactive l’un de vos flux de données, [!DNL Audience Manager] envoie un e-mail aux utilisateurs de votre société qui disposent des autorisations [!UICONTROL Administrator]. Parfois, les filtres d’e-mail classent ce message comme spam. Par conséquent, il se peut que vous ne receviez pas cette notification importante. Pour vous aider à identifier le message de désactivation, cet e-mail contient les éléments suivants :

* **De :** l’e-mail de désactivation provient de `aam-noreply@adobe.com`. Conseil : Ne pas répondre à cet e-mail.

* **Objet :** l’abonnement au *nom du flux de données ici* est annulé.

* **Pièces jointes :** l’e-mail comprend une pièce jointe intitulée « `list-of-affected-entities-by-feed-revocation.csv` ». C&#39;est une façon alambiquée de dire que la pièce jointe répertorie toutes les caractéristiques incluses dans le flux annulé. En tant qu’acheteur de données, vous devez examiner cette pièce jointe. Il vous aidera à trouver et à supprimer les caractéristiques désactivées de vos segments et [modèles algorithmiques](../../../features/algorithmic-models/understanding-models.md).

## Liste des caractéristiques désactivées {#deactivation-trait-list}

La liste qui accompagne un e-mail de désactivation contient les champs comme illustré ci-dessous.

<table id="table_5C3800F9D8AA43EFAB4690959A721F63"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Champ </th> 
   <th colname="col2" class="entry"> Description </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p>ID <b><span class="uicontrol"> flux de données </span></b> </p> </td> 
   <td colname="col2"> <p>ID du flux de données désactivé. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p>Nom <b><span class="uicontrol"> flux de données </span></b> </p> </td> 
   <td colname="col2"> <p>Nom du flux de données désactivé. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p>SID du caractère </span></b> <b><span class="uicontrol"></p> </td> 
   <td colname="col2"> <p>ID de caractéristique désactivés. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p>Nom de la caractéristique </span></b> <b><span class="uicontrol"></p> </td> 
   <td colname="col2"> <p>Noms de caractéristiques désactivés. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p><b><span class="uicontrol"> le SID du segment</span></b> </p> </td> 
   <td colname="col2"> <p>Identifiant du segment qui contient des caractéristiques désactivées. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p><b><span class="uicontrol"> le nom du segment</span></b> </p> </td> 
   <td colname="col2"> <p>Nom du segment qui contient les caractéristiques désactivées. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p>ID <b><span class="uicontrol"> modèle Algo</span></b> </p> </td> 
   <td colname="col2"> <p>Identifiant du modèle algorithmique contenant les caractéristiques désactivées. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p>Nom <b><span class="uicontrol"> modèle Algo</span></b> </p> </td> 
   <td colname="col2"> <p>Noms des modèles algorithmiques qui contiennent des caractéristiques désactivées. </p> </td> 
  </tr> 
 </tbody> 
</table>

## Supprimer les caractéristiques désactivées {#remove-deactivated-traits}

En tant qu’acheteur de données, vous êtes responsable de la suppression des caractéristiques d’un flux annulé de tous vos segments actifs/en cours d’utilisation ou inactifs. Les options de suppression sont les suivantes :

* Suppression en bloc avec les [API REST](../../../api/rest-api-main/rest-api-main.md) ou les [outils de gestion en bloc](../../../reference/bulk-management-tools/bulk-management-intro.md).

* Recherchez manuellement les segments affectés et supprimez les caractéristiques désactivées à l’aide de [!UICONTROL Segment Builder]. Voir [Supprimer des caractéristiques d’un segment](../../../features/segments/segment-builder.md#segment-builder-controls-traits).

>[!NOTE]
>
>La suppression de caractéristiques des modèles algorithmiques actifs ou des destinations affecte l’échelle et la précision du ciblage. Essayez de remplacer les caractéristiques révoquées par de nouvelles caractéristiques actives si possible.

[Se désabonner du flux de données désactivé](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#unsubscribe) après avoir supprimé toutes les caractéristiques révoquées de votre compte. S’il s’agit d’une désactivation temporaire, vous pouvez vous réabonner une fois que le fournisseur de données a terminé d’apporter les modifications requises et réactive le flux. Comme dans la plupart des cas, une bonne communication avec vos partenaires (le fournisseur de données et le [!DNL Adobe]) peut vous aider à traverser ce processus.

## Présentation de la page Détails du plan dans Audience Marketplace {#marketplace-buyer-details}

Lorsque vous cliquez sur le nom d’un plan de données dans le [!UICONTROL Marketplace], [!DNL Audience Manager] fournit des informations qui peuvent vous aider à faire des choix éclairés lors de l’abonnement à un flux de données.

<!-- marketplace-buyer-details.xml -->

![](assets/plan-details-numbered.png)

Cette page contient les informations suivantes :

1. **Informations de base sur le plan**. Cela inclut des informations sur les flux, telles que :
   * Nom du flux de données. Par exemple, comme illustré ci-dessus, le nom de ce flux est « Flux de données d’exemple ».
   * Le nom du fournisseur de données ;
   * ID de flux de données ;
   * Description ;
   * Nombre de caractéristiques dans l’aliment pour animaux ;

1. Boutons Informations sur le plan.
   * Cliquez sur **[!UICONTROL Explore All Traits]** pour afficher les détails de toutes les caractéristiques du flux de données sélectionné.
   * Cliquez sur **[!UICONTROL Request More Details]** pour poser au fournisseur de données des questions sur le flux de données sélectionné ou pour demander une remise. Cette fonctionnalité envoie directement vos commentaires et questions au fournisseur de données.

1. Mesures de rapport sur les flux de données. Le diagramme de Venn (et les mesures associées) vous montre les données de chevauchement des caractéristiques pour les 30 derniers jours. Pour plus d’informations, consultez [La marketplace : À propos](marketplace-data-buyers.md#about-marketplace) .
   * **[!UICONTROL 30 Day Overlapped Uniques]** : nombre d’utilisateurs uniques dans votre compte qui se chevauchent avec les utilisateurs du compte du fournisseur. Pour une définition des utilisateurs uniques, voir UUID AAM dans l’[Index des ID dans Audience Manager](/help/using/reference/ids-in-aam.md).
   * **[!UICONTROL 30 Day Provider Unique Users]** : nombre d’utilisateurs uniques provenant du compte du fournisseur.
   * **[!UICONTROL Your Unique Users]** : nombre d’utilisateurs uniques provenant de votre compte.

1. Table **[!UICONTROL Plan Details]**. Ce tableau présente les cas d’utilisation pour lesquels vous pouvez vous abonner au flux de données, ainsi que son modèle de tarification. Voir [Comprendre les cas d’utilisation des flux de données](#use-cases).

1. Boutons d’action de plan.
   * Cliquez sur **[!UICONTROL Cancel]** pour quitter la page sans apporter de modifications.
   * Cliquez sur **[!UICONTROL Review & Subscribe]** pour vous abonner à un flux de données. Ce bouton est grisé jusqu’à ce que vous basculiez un bouton [!UICONTROL Subscription] sur [!UICONTROL On]. Voir aussi [S’abonner à un flux de données public](#subscript-public-data-feed) et [S’abonner à un flux de données privé](#subscript-private-data-feed).

## Comprendre les cas d’utilisation des flux de données {#use-cases}

En tant qu’acheteur de données [!UICONTROL Audience Marketplace], vous pouvez acheter des données pour les cas d’utilisation de chevauchement, de modélisation et d’activation. Chaque cas d’utilisation est conçu pour un objectif spécifique et limite ce que vous pouvez faire avec les données. Ces descriptions de cas d’utilisation peuvent vous aider à prendre la bonne décision concernant le type de plan de données à acheter.

## Comparer avec les segments et les plans de chevauchement {#comparisons}

<!-- c_use_cases_for_buyers.xml -->

### Segments et chevauchement

Ce cas d’utilisation vous permet de comparer vos caractéristiques avec les caractéristiques du fournisseur dans un [&#x200B; rapport de chevauchement des caractéristiques vers les caractéristiques &#x200B;](../../../reporting/dynamic-reports/trait-trait-overlap-report.md#trait-to-trait-overlap-report). Vous pouvez également créer ou ajouter des caractéristiques de fournisseur à un segment et effectuer des comparaisons supplémentaires avec les rapports [segment à caractéristique](../../../reporting/dynamic-reports/segment-trait-overlap-report.md) et [segment à segment](../../../reporting/dynamic-reports/segment-segment-overlap-report.md). Les comparaisons de chevauchements peuvent vous aider à :

* **Étendre la portée de l’audience :** un faible chevauchement suggère que vos caractéristiques contiennent des utilisateurs que vous n’avez jamais vus auparavant. Vous souhaiterez peut-être que ces caractéristiques essaient d’atteindre de nouveaux utilisateurs.
* **Améliorer les audiences existantes :** un chevauchement élevé suggère que vos caractéristiques sont similaires à celles du fournisseur de données. Vous pouvez avoir besoin de ces caractéristiques pour apporter des améliorations ciblées et incrémentielles à une audience déjà développée.

### Modèles algorithmiques

Ce cas pratique vous permet d’évaluer les caractéristiques du fournisseur par rapport à vos caractéristiques avec la [modélisation algorithmique](../../../features/algorithmic-models/understanding-models.md#understanding-models). Par exemple, notre système de modélisation algorithmique utilise l’une de vos caractéristiques comme base de comparaison avec une caractéristique du fournisseur. Lorsque le modèle s’exécute, il peut indiquer si les audiences des caractéristiques du fournisseur partagent des attributs de conversion similaires à vos caractéristiques.

### Activation

Ce cas d’utilisation vous permet d’envoyer des données vers une [destination](../../../features/destinations/destinations.md). Dans [!DNL Audience Manager], une destination est tout système tiers (serveur de publicités, [!DNL DSP], [!DNL DMP], exchange, etc.) avec lesquelles vous souhaitez partager des données. Cependant, avec un cas d’utilisation [!UICONTROL Activation], vous ne pouvez pas exécuter de rapports de chevauchement ni tester les données dans un modèle algorithmique.

>[!MORELIKETHIS]
>
>* [Facturation et affectation des impressions pour les flux de données CPM](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-buyer-billing.md#cost-attribution)
>* [Facturation et affectation d’impressions pour les flux de données à frais fixes](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-buyer-billing.md)
>* [Comment signaler l’utilisation de CPM &#x200B;](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-buyer-billing.md#report-cpm-usage)
>* [Abonnement à un flux de données public](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#subscript-public-data-feed)
>* [Remises pour les acheteurs de données](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-manage-subscriptions.md#buyer-discount)
>* [Le Marché : À Propos &#x200B;](../../../features/audience-marketplace/marketplace-data-buyers/marketplace-data-buyers.md#about-marketplace)
