---
description: Audience Manager fournit des services de pointe de gestion des données d’audience. Grâce à nos produits et services, les annonceurs et éditeurs en numérique disposent des outils dont ils ont besoin pour contrôler leurs ressources de données et en tirer profit pour stimuler leurs ventes.
seo-description: Technical documentation and self help for Audience Manager (AAM). AAM provides industry-leading services for online audience data management, and give digital advertisers and publishers the tools they need to control and leverage their data assets to help drive sales success.
seo-title: Adobe Audience Manager Product Technical Documentation
solution: Audience Manager
title: Guide d’Audience Manager
uuid: 48267e3b-70e6-42ae-99b1-884f4d0916be
feature: Overview
exl-id: a47bf8ba-4ec0-4b3b-ad20-4afb7c9f924b
TQID: https://experienceleague.adobe.com/0djeASIuZ6wQ44sdQCyL-IQwG0Aj9bLLdPlQ0eOpSEs
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: a8b0238e-1d43-4679-a3b4-5ba1bad83baa
    internal-label: Implementation
  - id: baaa0dd2-d27e-4921-aae3-7888623a5fa5
    internal-label: APIs and SDKs
  - id: c814092e-2730-45e8-a12d-e084529f52cb
    internal-label: Destinations
  - id: ce14ba14-a06d-4b2b-b7dd-04cb862494ec
    internal-label: Administration
subfeature_v2:
  - id: c2c33729-f309-4bc2-92ba-87c475259df3
    internal-label: REST APIs
  - id: d3dfac44-e20d-492d-a806-0f4a4a495901
    internal-label: Support
  - id: d8f681b8-67cc-42dc-85c5-a0977528a942
    internal-label: Data Collection Server
  - id: fa77d762-7e75-47b2-9bb4-e3fcf50d251d
    internal-label: Overview
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: f2fdbb191013b0bcb9bdab0529e3b7f3c872fd54
workflow-type: tm+mt
source-wordcount: 639
ht-degree: 85%

---

# Guide d’Audience Manager {#audience-manager-product-documentation}

Ce guide de documentation technique fournit une aide autonome pour Audience Manager, un service à la pointe du secteur pour la gestion des données d’audience en ligne. Grâce à nos produits et services, les annonceurs et éditeurs en numérique disposent des outils dont ils ont besoin pour contrôler leurs ressources de données et en tirer profit pour stimuler leurs ventes.

## Utilisation de ce guide

* Explorez le contenu par rubrique et sous-rubrique dans le **menu de navigation de gauche**.
* Utilisez le champ de **recherche** en haut de la page si vous savez ce que vous recherchez.
* Utilisez le bouton **Enregistrer un problème** en haut à droite de la page pour signaler toute documentation incorrecte ou obsolète. Consultez la présentation du [Guide de collaboration](https://experienceleague.adobe.com/docs/contributor/contributor-guide/introduction.html?lang=fr) pour découvrir comment commencer à contribuer.

## Comment lire cette page

* Commencez par explorer la section **Fonctionnalités principales d’Audience Manager** pour obtenir un instantané des problèmes qu’Audience Manager peut vous aider à résoudre. Consultez également la [présentation d’Audience Manager](/help/using/overview/aam-overview.md), puis revenez sur cette page.
* Lisez ensuite la section **Prise en main d’Audience Manager** pour vous familiariser avec les concepts d’Audience Manager. Assurez-vous également de consulter les guides d’implémentation technique et commerciale.
* Consultez les dernières notes de mise à jour d’Audience Manager et apprenez-en davantage sur les dernières fonctionnalités dans la section **Notes de mise à jour et dernières fonctionnalités**.
* Enfin, vous pouvez explorer plus de ressources d’Experience Cloud comme les forums, les tutoriels vidéo, les programmes de formation en personne et en ligne dans la section **Centre d’apprentissage - Ressources d’Audience Manager et d’Experience Cloud recommandées**.

## Fonctionnalité principale d’Audience Manager

<table style="table-layout:fixed">
   <td>
      <img alt="Données en entrée" src="/help/using/overview/assets/data-in.png"/>
      <div>
         <b>Importer des données</b>
      </div>
      <p>
         <em><ul><li><a href="/help/using/api/dcs-intro/dcs-api-reference/dcs-api-reference-overview.md">Serveurs de collecte de données</a></li><li><a href="/help/using/integration/sending-audience-data/batch-data-transfer-explained/batch-data-transfer-overview.md">Ingestion des données en bloc</a></li><li><a href="/help/using/reporting/audience-optimization-reports/metadata-files-intro/metadata-files-intro.md">Ingestion du journal</a></li><li><a href="/help/using/integration/integration-other-solutions/audience-management-module.md">Transfert des données Adobe Analytics vers Audience Manager</a></li></ul></em>
      <p>
   </td>
   <td>
      <img alt="Enrichir et segmenter" src="/help/using/overview/assets/enrich-segment.png"/>
      <div>
         <b>Enrichir et segmenter</b>
      </div>
      <p>
       <em><ul><li><a href="/help/using/features/segments/segments-purpose.md">Segmentation</a></li><li><a href="/help/using/features/profile-merge-rules/merge-rules-overview.md">Stratégies de fusion de profils</a></li><li><a href="/help/using/features/algorithmic-models/understanding-models.md">Modélisation algorithmique</a></li><li><a href="/help/using/overview/data-types-collected.md">Données de deuxième et de troisième niveau</a></li></ul></em>
      <p>
   </td>
   <td>
      <img alt="Données en sortie" src="/help/using/overview/assets/data-out.png"/>
      </a>
      <div>
         <b>Exporter des données</b>
      </div>
      <p>
      <p>
         <em><ul><li><a href="/help/using/integration/receiving-audience-data/receiving-audience-data-overview.md">Exportation de données en bloc et en temps réel</a></li><li><a href="/help/using/features/destinations/destinations.md">Présentation des destinations</a></li><li><a href="/help/using/features/destinations/device-based-destinations-list.md">Liste des destinations en fonction des appareils</a></li><li><a href="/help/using/features/destinations/people-based-destinations-overview.md">Destinations en fonction des personnes</a></li></ul></em> 
      <p>
      <p>
   </td>
</table>


## Prise en main d’Audience Manager

<table> 
 <tbody> 
  <tr> 
   <td colname="col1"> <p><b>Documentation conceptuelle importante</b></p>
   <p>Consultez les pages ci-dessous pour une meilleure compréhension des concepts Audience Manager : 
   <ul><li><a href="/help/using/overview/aam-overview.md"> Présentation d’Audience Manager</a></li><li><a href="/help/using/reference/signal-trait-segment.md">Signaux, caractéristiques et segments</a></li><li><a href="/help/using/reference/aam-glossary.md"> Glossaire</a> </li><li><a href="/help/using/reference/ids-in-aam.md">Index des identifiants</a></li></ul></p>

<p><b>Implémentation d’Audience Manager</b></p>
   <p> Commencez à mettre en œuvre Audience Manager en lisant les pages ci-dessous :
     <ul>
     <li><a href="/help/using/integration/data-integration-methods.md">Méthodes d’intégration des données</a></li>
     <li><a href="/help/using/integration/implement-audience-manager.md">Guide d’implémentation</a></li>
     </ul> </p>

<p> <b>Guides d’implémentation technique</b> </p> <p>Prise en main des API Audience Manager et configuration d’Audience Manager dans votre application :</p> <p> 
     <ul id="ul_47C012F6AB3E4B73BA357027F4D15369">
     <li><a href="/help/using/api/rest-api-main/aam-api-getting-started.md">Prise en main des API REST</a></li>
     <li><a href="/help/using/api/dcs-intro/dcs-event-calls/dcs-event-calls.md">Prise en main de l’API DCS</a></li>
     <li><a href="https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/audience-manager/overview.html?lang=fr">Ajout de l’extension Audience Manager dans Adobe Experience Platform Tags</a></li>
    <li><a href="https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/data-management/aam-dil-extension.html?lang=fr">Ajout d’Audience Manager à votre application</a></li>
     </ul> </p>
    </td>

</tr> 
 </tbody> 
</table>

<!--

<table> 
 <tbody> 
  <tr> 
   <td colname="col1"> <p><b>Important Conceptual Documentation</b></p>
   <p>Read the pages below for a deeper understanding of Audience Manager concepts: 
   <ul><li><a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/overview/aam-overview.html?lang=fr"> Audience Manager Overview</a></li><li><a href="https://docs.adobe.com/help/en/audience-manager/user-guide/reference/aam-glossary.html"> Glossary</a> </li><li><a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/reference/ids-in-aam.html?lang=fr">Index of IDs</a></li><li><a href="https://docs.adobe.com/help/en/audience-manager/user-guide/reference/signal-trait-segment.html">Signals, Traits, and Segments</a></li></ul></p>
   <br>&nbsp;
   <p><b>Implement Audience Manager</b></p>
   <p> Get started with implementing Audience Manager by reading the pages below:
     <ul>
     <li><a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/implementation-integration-guides/data-integration-methods.html?lang=fr">Data Integration Methods</a></li>
     <li><a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/implementation-integration-guides/implement-audience-manager.html?lang=fr">Implementation Guide</a></li>
     </ul> </p>
     <br>&nbsp;
   <p> <b>Technical Implementation Guides</b> </p> <p>Get started with Audience Manager APIs and set up Audience Manager in your app:</p> <p> 
     <ul id="ul_47C012F6AB3E4B73BA357027F4D15369">
     <li><a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/api-and-sdk-code/rest-apis/aam-api-getting-started.html?lang=fr">Getting Started with REST APIs</a></li>
     <li><a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/api-and-sdk-code/dcs/dcs-event-calls/dcs-event-calls.html?lang=fr">Get started with the DCS API</a></li>
     <li><a href="https://experienceleague.adobe.com/docs/launch/using/extensions-ref/adobe-extension/adobe-audience-manager-extension.html?lang=fr">Add the Audience Manager extension to Adobe Experience Platform Launch</a></li>
    <li><a href="https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/data-management/aam-dil-extension.html?lang=fr">Add Audience Manager to your app</a></li>
     </ul> </p>
    </td>
   <td colname="col2">  <p> <b>Collaborative Documentation</b> </p>
     <p>We welcome contributions to our documentation from all our readers. See the <a href="https://experienceleague.adobe.com/docs/contributor/contributor-guide/introduction.html?lang=fr">Collaboration Guide Overview</a> to learn how to start contributing.</p>
   <br>&nbsp;
   <p> <b>Release Notes</b> </p> <p> 
     See the latest <a href="https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=fr" format="https" scope="external"> Experience Cloud Release Notes</a> for new features and fixes.</p> <br>&nbsp;
     <p> <b>Experience Cloud Resources</b> </p> <p> 
     <ul id="ul_E30EC96BDC624B5591F0470D430B7F41"> 
      <li id="li_F3A5CCFAE0F247CEB41A03CA8E03106B"><a href="https://forums.adobe.com/community/experience-cloud/analytics-cloud/audience-manager" format="https" scope="external"> Audience Manager Community Forums</a> </li>
      <li><a href="https://experienceleague.adobe.com/docs/audience-manager-learn/tutorials/overview.html?lang=fr" format="http" scope="external"> Audience Manager Tutorials</a> </li> 
      <li id="li_1737D63307024F26B1F967621613A5AC"><a href="https://www.adobe.com/fr/privacy.html" format="http" scope="external"> Adobe Privacy Center</a> </li>  
      <li id="li_1938F7044F544481A6CC0F45CC22B80A"> <a href="https://helpx.adobe.com/learning.html?promoid=KAUDK" scope="external" format="http"> Adobe Training and Certifications</a> </li> 
      <li id="li_C71459E0D1464C05B8B9387C43541F17"> <a href="https://helpx.adobe.com/fr/support/experience-cloud.html" scope="external" format="https">Experience Cloud Product Documentation Home</a> </li> 
      <li id="li_0DB1997FEB87484EBC07E03FD40AA39F"><a href="https://helpx.adobe.com/fr/support/audience-manager.html" format="https" scope="external"> Audience Manager Learn &amp; Support</a> </li> 
     </ul> </p> 
     <br>&nbsp;
     <p>See also, <a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/documentation-updates/docs-2020.html?lang=fr"> 2020 Documentation Updates</a>. </p> </td>
  </tr> 
 </tbody> 
</table>

-->

## Notes de mise à jour et dernières fonctionnalités

<table> 
 <tbody> 
  <tr> 
   <td> <p> <b>Notes de mise à jour</b> </p> <p> 
     Pour connaître les nouvelles fonctionnalités et les correctifs, voir les dernières <a href="https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=fr" format="https" scope="external">notes de mises à jour d’Experience Cloud</a>.</p> 
     <p> <b>Dernières fonctionnalités</b> </p> <p> 
     Découvrez les dernières fonctionnalités d’Audience Manager :</p>
     <p><ul><li><a href="/help/using/docs-updates/docs-2021.md">Migration des utilisateurs Audience Manager vers Admin Console</a></li><li><a href="/help/using/features/destinations/people-based-destinations-prerequisites.md">Correspondance client Google pour les destinations basées sur les personnes</a></li><li><a href="/help/using/overview/data-security-and-privacy/aam-iab-plugin.md">Module externe Audience Manager pour IAB TCF v2.2</a></li><li><a href="/help/using/features/algorithmic-models/predictive-audiences.md">Audiences prédictives</a></li><li><a href="/help/using/features/administration/activity-usage-reporting.md">Rapports d’utilisation des activités</a></li>
     </ul></p>
    </td>
  </tr> 
 </tbody> 
</table>

<!--

**Release Notes**

See the latest [Experience Cloud Release Notes](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=fr) for new features and fixes.

<br>&nbsp;

**Latest features**

Read about the latest Audience Manager features:
* [Activity Usage Reporting](https://experienceleague.adobe.com/docs/audience-manager/user-guide/features/administration/activity-usage-reporting.html?lang=fr)
* [California Consumer Privacy Act (CCPA) Support and Privacy Documentation Overhaul](https://experienceleague.adobe.com/docs/audience-manager/user-guide/overview/data-privacy/data-privacy.html?lang=fr)
* [Profile Merge Rules Enhancements](https://experienceleague.adobe.com/docs/audience-manager/user-guide/features/profile-merge-rules/merge-rules-overview.html?lang=fr)
* [Bulk Management Tools Update](https://experienceleague.adobe.com/docs/audience-manager/user-guide/reference/bulk-management-tools/bulk-management-intro.html?lang=fr)

-->


## Centre d’apprentissage - Ressources d’Audience Manager et d’Experience Cloud recommandées


<table> 
 <tbody> 
  <tr> 
   <td colname="col2"> 
     <p> <b>Ressources d’Experience Cloud</b> </p>
     <p>Suivez les liens ci-dessous pour entrer en relation avec d’autres clients d’Audience Manager dans les forums de la communauté, regarder des tutoriels vidéo détaillés de nos fonctionnalités ou résoudre des problèmes dans le centre de formation et assistance.</p>
     <p> 
     <ul id="ul_E30EC96BDC624B5591F0470D430B7F41"> 
      <li id="li_F3A5CCFAE0F247CEB41A03CA8E03106B"><a href="https://forums.adobe.com/community/experience-cloud/analytics-cloud/audience-manager" format="https" scope="external"> Forums de la communauté d’Audience Manager</a> </li>
      <li><a href="https://experienceleague.adobe.com/docs/audience-manager-learn/tutorials/overview.html?lang=fr" format="http" scope="external"> Tutoriels d’Audience Manager</a> </li> 
      <li id="li_1737D63307024F26B1F967621613A5AC"><a href="https://www.adobe.com/fr/privacy.html" format="http" scope="external"> Centre de traitement des données personnelles Adobe</a> </li>  
      <li id="li_1938F7044F544481A6CC0F45CC22B80A"> <a href="https://helpx.adobe.com/learning.html?promoid=KAUDK" scope="external" format="http"> Formations et certifications Adobe</a> </li> 
      <li id="li_C71459E0D1464C05B8B9387C43541F17"> <a href="https://helpx.adobe.com/fr/support/experience-cloud.html" scope="external" format="https">Accueil de la documentation du produit Experience Cloud</a> </li> 
      <li id="li_0DB1997FEB87484EBC07E03FD40AA39F"><a href="https://helpx.adobe.com/fr/support/audience-manager.html" format="https" scope="external"> Formation et assistance Audience Manager</a> </li> 
     </ul> </p> 
     <p>Voir également <a href="https://experienceleague.adobe.com/docs/audience-manager/user-guide/documentation-updates/docs-2021.html?lang=fr">Mises à jour de la documentation 2021</a>. </p> </td>
  </tr> 
 </tbody> 
</table>
