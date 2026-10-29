---
description: 'Dans Destination Builder, la section Configuration contient les champs Domaine du cookie et Publier les données dans . Ils vous permettent de créer des règles pour déterminer si une destination définit un cookie ou renvoie un cookie. Domaine de cookie et Publier les données : pour fonctionner indépendamment les uns des autres et sont facultatifs. Vous pouvez créer une destination de cookie sans utiliser l’un d’eux.'
seo-description: In Destination Builder, the Configuration section contains the Cookie Domain and Publish Data To fields. These let you create rules to determine if a destination sets a cookie or returns a cookie. Cookie Domain and Publish Data To work independently of each other and are optional. You can create a cookie destination without using either of them.
seo-title: Optional Settings for Cookie Destinations
solution: Audience Manager
title: Paramètres facultatifs pour les destinations de cookie
feature: Destination Basics
exl-id: b44f386e-4d43-41c3-b8ce-88b83d5d83c2
TQID: https://experienceleague.adobe.com/QLuZ0uRV6loF1RNeoBA0xcdj6NwYIE-ngKC-zQF6jBM
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: c814092e-2730-45e8-a12d-e084529f52cb
    internal-label: Destinations
subfeature_v2:
  - id: c138d302-73f0-4186-93ea-10c4ba52f943
    internal-label: Destination basics
  - id: e7029888-c8b0-46a7-849a-cf132a1559bf
    internal-label: Destination Builder
source-git-commit: 395823e4876ddac1f56af10a1b110b60ff6f88a4
workflow-type: tm+mt
source-wordcount: 399
ht-degree: 4%

---

# Paramètres facultatifs pour les destinations de cookie {#optional-settings-cookies}

En [!UICONTROL Destination Builder], le [!UICONTROL Configuration section] contient les champs [!UICONTROL Cookie Domain] et [!UICONTROL Publish Data To]. Ils vous permettent de créer des règles pour déterminer si une destination définit un cookie ou renvoie un cookie. [!UICONTROL Cookie Domain] et [!UICONTROL Publish Data To] fonctionnent indépendamment les uns des autres et sont facultatifs. Vous pouvez créer une destination de cookie sans utiliser l’un d’eux.

## Domaine de cookie : syntaxe et exemples {#cookie-domain-syntax}

<!-- cookie-destination-options.xml -->

<table id="table_4F4F7562AFEE49F8917AAE5712B5CCE4"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Domaine du cookie </th> 
   <th colname="col2" class="entry"> Description </th> 
  </tr>
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p><b>Syntaxe</b> </p> </td> 
   <td colname="col2"> <p>Le champ <span class="wintitle"> le domaine du cookie </span> accepte une simple chaîne de texte qui vous permet de définir des cookies sur un domaine spécifié ou sur tous les domaines. Lors de l’utilisation de cette fonctionnalité : </p> <p> 
     <ul id="ul_473CB59F2C0C4B358201BE5C8B27D73D"> 
      <li id="li_4E7F4691C1B54415963F7D5AA1558C9A">Définissez un seul domaine pour chaque destination de cookie. Ne saisissez pas plusieurs domaines dans le champ <span class="wintitle"> le domaine du cookie </span>. Créez plutôt une autre destination <span class="wintitle"></span> </li> 
      <li id="li_AEBF5C5F3C264C5EA4A2A6063C3F377D">N’utilisez pas de caractères génériques. </li> 
     </ul> </p> <p> Laissez le champ <span class="wintitle"> le domaine du cookie </span> vide pour définir un cookie sur tous les domaines. Il s’agit du paramètre par défaut. </p> <p>Pour définir des cookies sur un domaine et des sous-domaines spécifiques : </p> <p> 
     <ul id="ul_F25BC0D8C40641A2A5CA338E5C258435"> 
      <li id="li_E236D8DEE4F24F9BBA36074F7049C12C">Saisissez le nom du domaine dans le champ <span class="wintitle"> le domaine du cookie </span> . </li> 
      <li id="li_0471C198EE344DE5963A3C2F70B9E78B">Commencez le nom de domaine par un point. Par exemple, <code> .somedomain.com</code>. </li> 
      <li id="li_73D06F2BEF45487280C2245E1F6B8ED0">Le préfixe <code> https://www</code> n’est pas requis. </li> 
     </ul> </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p><b>Exemple</b> </p> </td> 
   <td colname="col2"> <p>Par exemple, supposons que nous ayons un site fictif appelé sports.com. Sports.com possède des domaines pour le golf, le baseball et le football. Pour définir un cookie dans tous les domaines sportifs, vous devez le saisir dans la zone <span class="wintitle"> Cookie Domain</span> comme illustré ci-dessous : </p> <p> <img src="assets/sports-domain.png" id="image_8883477BB3B543648C97A441AD34C6DE" /> </p> <p>Cette instruction indique à <span class="keyword"> Audience Manager</span> de définir un cookie dans tout domaine contenant le modèle <code><i>something</i></code>.sports.com. Consultez ci-dessous un ensemble d’exemples plus complexes. </p> </td> 
  </tr> 
 </tbody> 
</table>

### Exemples de domaines de cookies complexes

Ces exemples vous montrent si [!DNL Audience Manager] définissez un cookie en fonction de la configuration de l’option [!UICONTROL Cookie Domain].

<table id="table_3A7B9479CDA6493FA8104D8D9841E914"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Site internet </th> 
   <th colname="col2" class="entry">Domaine de cookie : .sports.com <p>Jeu de cookies </p> </th> 
   <th colname="col3" class="entry">Domaine de cookie : .golf.sports.com <p>Jeu de cookies </p> </th> 
   <th colname="col4" class="entry">Domaine du cookie : vierge <p>Jeu de cookies </p> </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <b>sports.com</b> </p> </td> 
   <td colname="col2"> Oui </td> 
   <td colname="col3"> Non </td> 
   <td colname="col4"> Oui </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>golf.sports.com</b> </p> </td> 
   <td colname="col2"> Oui </td> 
   <td colname="col3"> Oui </td> 
   <td colname="col4"> Oui </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>baseball.sports.com</b> </p> </td> 
   <td colname="col2"> Oui </td> 
   <td colname="col3"> Non </td> 
   <td colname="col4"> Oui </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>sports.golf.com</b> </p> </td> 
   <td colname="col2"> Non </td> 
   <td colname="col3"> Non </td> 
   <td colname="col4"> Oui </td> 
  </tr> 
 </tbody> 
</table>

## Publier Des Données Dans {#publish-data-to}

Les paramètres [!UICONTROL Publish Data To] renvoient un cookie si le domaine répond aux critères définis par les options que vous sélectionnez. Les options incluent :

* **[!UICONTROL All of our domains]** : (par défaut) renvoie une [!DNL cookie] pour n’importe quel domaine.
* **[!UICONTROL Only the selected domains]** : renvoie un cookie uniquement pour les domaines sélectionnés dans la liste domaines .
* **[!UICONTROL All of our domains except the selected domains]** : empêche les domaines sélectionnés de recevoir une [!DNL cookie]. Tous les autres domaines peuvent recevoir un [!DNL cookie].

>[!MORELIKETHIS]
>
>* [Créer une destination de cookie](../../features/destinations/create-cookie-destination.md)
