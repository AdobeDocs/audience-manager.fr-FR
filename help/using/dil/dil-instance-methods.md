---
description: Les API DIL au niveau de l’instance vous permettent de créer et d’utiliser des objets Audience Manager par programmation. Les méthodes au niveau de l’instance améliorent la fonctionnalité d’API établie par les méthodes au niveau de la classe .
keywords: créer une caractéristique;créer une caractéristique
seo-description: The instance-level DIL APIs let you programmatically create and work with Audience Manager objects. The instance-level methods enhance API functionality established by the class-level methods.
seo-title: Instance-level DIL Methods
solution: Audience Manager
title: Méthodes DIL au niveau de l’instance
uuid: aa5147bb-51d5-41d4-a78a-e550f7492056
feature: DIL Implementation
exl-id: 0342439d-708e-461c-b155-a3ee423f5437
TQID: https://experienceleague.adobe.com/In5U-4TVx8XT-Iymqz4KwbdS0MM8iMaOjzKtu81Su-Y
product_v2:
  - id: df80eeb1-8d72-467e-b0df-9d51c7d3a0a1
    internal-label: Audience Manager
feature_v2:
  - id: a8b0238e-1d43-4679-a3b4-5ba1bad83baa
    internal-label: Implementation
  - id: b82b475d-1e7d-46c6-9172-1f9c73004b11
    internal-label: Integrations
  - id: baaa0dd2-d27e-4921-aae3-7888623a5fa5
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d7e573ad-4eda-46ec-90c4-239e75362af9
    internal-label: DIL implementation
  - id: d8f681b8-67cc-42dc-85c5-a0977528a942
    internal-label: Data Collection Server
  - id: f15e67cf-b90e-44f4-ae50-f1fb9f866a27
    internal-label: Log files
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: 395823e4876ddac1f56af10a1b110b60ff6f88a4
workflow-type: tm+mt
source-wordcount: 1126
ht-degree: 13%

---

# Méthodes DIL au niveau de l’instance{#instance-level-dil-methods}

>[!WARNING]
>
>Depuis juillet 2023, Adobe a interrompu le développement du [!DNL Data Integration Library (DIL)] et de l’extension [!DNL DIL].
>
>Les clients existants peuvent continuer à utiliser leur implémentation [!DNL DIL]. Cependant, Adobe ne développera pas d’[!DNL DIL] au-delà de ce point. Nous recommandons aux clients d’évaluer [Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=fr) pour leur stratégie de collecte de données à long terme.
>
>Les clients qui souhaitent implémenter de nouvelles intégrations de collecte de données après juillet 2023 doivent utiliser [Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=fr) à la place.

Les API [!UICONTROL DIL] au niveau de l’instance vous permettent de créer et d’utiliser des objets Audience Manager par programmation. Les méthodes au niveau de l’instance améliorent la fonctionnalité d’API établie par les méthodes au niveau de la classe .

## Prise en main des méthodes DIL au niveau de l’instance {#get-started-dil-methods}

<!-- 

c_api_overview.xml

 -->

Lorsque vous utilisez les API [!UICONTROL DIL] au niveau de l’instance :

* Access nécessite un nom de partenaire et un identifiant d&#39;espace de noms de conteneur (NSID). Contactez votre gestionnaire de compte Audience Manager pour obtenir ces informations.
* Remplacez tout exemple de texte *en italique* dans la documentation de l’API par la valeur, l’ID ou une autre variable, selon les besoins de la méthode que vous utilisez.

<!-- 

c_instance_start.xml

 -->

## signaux {#signals}

Ajoute des mappages au niveau du client ou de la plateforme à la chaîne de requête d’une requête en attente.

<!-- 

r_dil_signals.xml

 -->

**Signature de fonction :** `signals: function ({key1:value1, key2:value2},prefix){}`

>[!NOTE]
>
>* Vous pouvez chaîner d’autres appels API à cette méthode.
>* Si la bibliothèque JavaScript Adobe Experience Cloud se trouve sur la page, `submit()` attend que le cloud définisse un cookie avant d’envoyer une requête.

**Clés de requête réservées**

Les clés de requête suivantes sont réservées et ne peuvent pas être remplacées par cette méthode :

* `sids`
* `pdata`
* `logdata`
* `callback`
* `postCallbackFn`
* `useImageRequest`

**Paramètres**

| Nom | Type | Description |
|---|---|---|
| `obj` | Objet | Objet représentant les paires clé-valeur pour les mappages au niveau de la plateforme. Le paramètre accepte les chaînes et les tableaux comme valeurs de propriété dans l’objet . |
| `prefix` | Chaîne | Facultatif. La valeur de chaîne précédée de chaque clé d’objet (remplace la clé d’origine). |
| `return` | DIL.api | Renvoie l’objet API de l’instance DIL active. |

**Réponse**

Renvoie l’objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>' 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
// Method 1 
var obj = { key1 : 1, key2 : 2 }; 
dataLib.api.signals(obj, 'c_').submit(); 
 
// Method 2 
dataLib.api.signals({c_zdid: 54321}).submit(); 
 
// Method 3 
// Will send 'c_key=a&c_key=2&c_key=3' to Audience Manager 
var obj = { key : ['a', 'b', 'c'] }; 
dataLib.api.signals(obj, 'c_').submit(); 
</code></pre>

## traits {#traits}

Ajoute des SID à la chaîne de requête d’une requête en attente.

<!-- 

r_dil_traits.xml

 -->

**Signature de fonction :** `traits:function (sids){}`

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode.

**Paramètres**

| Nom | Type | Description |
|---|---|---|
| `sids` | Tableau | Identifiants de segment de caractéristiques dans un tableau. |

**Réponse**

Renvoie l’objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var partnerObject = DIL.create(&lbrace; 
     partner: '<i>partner name</i>', 
     containerNSID: <i>NSID</i> 
&rbrace;); 
partnerObject.api.traits(<i>[123, 456, 789]</i>); 
</code></pre>

## logs {#logs}

Ajoutez les données aux fichiers journaux dans la requête en attente.

<!-- 

r_dil_logs.xml

 -->

**Signature de fonction :** `logs: function {key1:value1, key2:value2}`

**Réponse**

Renvoie l’objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var partnerObject = DIL.create(&lbrace; 
     partner: '<i>partner</i>', 
     containerNSID: <i>NSID</i> 
&rbrace;); 
partnerObject.api.logs(&lbrace; 
     file: 'dil.js', 
     message: 'This is the first request' 
&rbrace;);
</code></pre>

## submit {#submit}

Envoie toutes les données en attente à Audience Manager pour l’instance [!UICONTROL DIL].

<!-- 

r_dil_submit.xml

 -->

**Signature de fonction :** `submit: function () {}`

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode. En outre, [!UICONTROL DIL] écrit des données codées dans un cookie de destination. Par exemple, les espaces sont codés en `%20` et les points-virgules en `%3B`.

**Réponse**

Renvoie l’objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.traits(&lbrack; 
<i>123,456, 789</i>&rbrack;).logs(&lbrace; 
     file: 'dil.js', 
     message: 'This is the first request' 
&rbrace;).signals(&lbrace; 
     c_zdid: <i>1111</i> 
     d_dma: '<i>default</i>' 
&rbrace;).submit();
</code></pre>

## afterResult {#afterresult}

Une fonction qui s’exécute après le rappel de publication de destination par défaut.

<!-- 

r_dil_after_result.xml

 -->

**Signature de fonction :** `afterResult: function (fn) {}`

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode.

**Paramètres**

| Nom | Type | Description |
|---|---|---|
| `fn` | Fonction | La fonction que vous souhaitez exécuter après le traitement JSON est traitée par le rappel par défaut qui gère la publication de destination. |

**Réponse**

Renvoie un objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.signals(&lbrace; 
     c_zdid: <i>54321</i> 
     d_dma: '<i>default</i>' 
&rbrace;).afterResult(function(json)&lbrace; 
     //Do something with the JSON data returned from the server. 
&rbrace;).submit();
</code></pre>

## clearData {#cleardata}

Efface toutes les données d’une requête en attente.

<!-- 

r_dil_clear_data.xml

 -->

**Signature de fonction :** `clearData: function () {}`

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode.

**Réponse**

Renvoie l’objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.traits([<i>123,456, 789</i>]).logs(&lbrace; 
     file: 'dil.js' 
     message: 'This is the first request' 
&rbrace;).signals(&lbrace; 
     c_zdid: <i>1111</i> 
     d_dma: '<i>default</i>' 
&rbrace;); 
 
//Reset the pending data 
dataLib.clearData();
</code></pre>

## customQueryParams {#customqueryparams}

Ajoute des paramètres de requête personnalisés qui ne sont pas explicitement définis par le serveur de collecte de données à une requête en attente.

<!-- 

r_dil_custom_query_params.xml

 -->

**Signature de fonction :** `customQueryParams: function (obj) {}`

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode.

**Clés de requête réservées**

Les clés de requête suivantes sont réservées et ne peuvent pas être remplacées par cette méthode :

* `sids`
* `pdata`
* `logdata`
* `callback`
* `postCallbackFn`
* `useImageRequest`

**Réponse**

Renvoie l’objet API de l’instance DIL active.

**Exemple de code**

<pre><code>
var partnerObject = DIL.create(&lbrace; 
     partner: '<i>partner</i>', 
     containerNSID: <i>NSID</i> 
&rbrace;); 
partnerObject.api.customQueryParams(&lbrace; 
     nid: 54231, 
     ntype: 'default' 
&rbrace;); 
</code></pre>

## getContainerNSID {#getcontainernsid}

Renvoie la valeur du conteneur NSID pour l’instance [!UICONTROL DIL]. Utile pour le débogage et le dépannage.

<!-- 

r_dil_get_container_nsid.xml

 -->

**Signature de fonction :** `dil.api.getContainerNSID: function () {}`

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
//Verify the container NSID 
var nsid = dataLib.api.getContainerNSID();
</code></pre>

## getEventLog {#geteventlog}

Renvoie les données du journal des événements triées chronologiquement sous la forme d’un tableau de chaînes. Utile pour le débogage et le dépannage.

<!-- 

r_dil_get_event_log.xml

 -->

**Signature de fonction :** `dil.api.getEventLog: function () {}`

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.traits([<i>123, 456, 789</i>]).logs(&lbrace; 
     file: 'dil.js', 
     message: 'This is the first request' 
&rbrace;);.signals(&lbrace; 
     c_zdid: <i>1111</i> 
     d_dma: '<i>default</i>' 
&rbrace;);.submit(); 
 
//Check log for messages 
var log = dataLib.api.getEventLog(); 
if (log && log.length) &lbrace; 
     alert(log.join('\n')); 
&rbrace;else&lbrace; 
     alert('No log messages'); 
&rbrace;
</code></pre>

## getPartner {#getpartner}

Renvoie le nom du partenaire pour une instance [!UICONTROL DIL]. Utile pour le débogage et le dépannage.

<!-- 

r_dil_get_partner.xml

 -->

**Signature de fonction :** `dil.api.getPartner: function () {}`

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>' 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
//Verify the partner name 
var partner = dataLib.api.getPartner();
</code></pre>

## getState {#getstate}

Retourne l’état de l’instance [!UICONTROL DIL] courante. Utile pour le débogage et le dépannage.

<!-- 

r_dil_get_state.xml

 -->

**Signature de fonction :** `dil.api.getState: function () {}`

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.traits([<i>123, 456, 789</i>]).logs(&lbrace; 
     file: 'dil.js', 
     message:'This is the first request' 
&rbrace;);.signals(&lbrace; 
     c.zdid: <i>1111</i> 
     d_dma: '<i>default</i>' 
&rbrace;);.submit(); 
 
var state = dataLib.api.getState(); 
 
/*Object outline of state 
state = &lbrace; 
     pendingRequest: {<i>pending data for call to server</i>}, 
     otherRequestInfo:&lbrace; 
          firingQueue: [], 
          fired: [], 
          firing: false, 
          errored: [], 
          reservedKeys: &lbrace; 
               sids: true, 
               pdata: true, 
               logdata: true, 
               callback: true, 
               postCallbackFn: true, 
               useImageRequest: true, 
          &rbrace;, 
          firstRequestHasFired: false, 
          num_of_jsonp_responses: 0, 
          num_of_jsonp_errors: 0, 
          num_of_img_responses: 0, 
          num_of_img_errors: 0 
     &rbrace;, 
     destinationPublishingInfo: &lbrace; 
          THROTTLE_START: 3000, 
          throttleTimerSet: false, 
          id: ''destination_publishing_iframe_' + partner + '_' + containerNSID, 
          url: (constants.isHTTPS ? 'https://' : 'https://fast.') + partner + '.demdex.net/dest3.html?d_nsid=' 
          &#x200B;+ containerNSID + '#' + encodeURIComponent(document.location.href), 
               iframe: null, 
               iframeHasLoaded: false, 
               sendingMessages: false, 
               messages: [], 
               messageSendingInterval: constants.POST_MESSAGE_ENABLED ? 15: 100, 
               //Recommend 100ms for IE 6 & 7, 15ms for other browsers 
               jsonProcessed: [] 
     &rbrace; 
&rbrace; 
*/
</code></pre>

## idSync {#idsync}

Se compose de deux fonctions qui permettent aux partenaires de données d’échanger et de synchroniser les ID utilisateur entre eux et Audience Manager.

<!-- 

r_dil_idsync.xml

 -->

**Signature de fonction :**

Fonctionne avec [!UICONTROL DIL] versions 2.10 et 3.1 ou ultérieures.

<table id="table_ADC7501511914805A6A6B24B2DFEBA51"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Code </th> 
   <th colname="col2" class="entry"> Synchronise les identifiants des utilisateurs </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr valign="top"> 
   <td colname="col1"> <code> dil.Instance.api.idSync(initConfig) </code> </td> 
   <td colname="col2"> <p>Entre différents partenaires de données et Audience Manager. Par exemple, le partenaire x l’utilisera pour synchroniser un identifiant utilisateur avec le partenaire y, puis l’enverra à Audience Manager. </p> <p> <p><b>Important :</b> cette méthode est obsolète. Utilisez la méthode <code> idSyncByURL </code> de l’instance Adobe Experience Platform Identity Service. </p> </p> </td> 
  </tr> 
  <tr valign="top"> 
   <td colname="col1"> <code> dil.Instance.api.aamIdSync(initConfig) </code> </td> 
   <td colname="col2"> <p>Lorsque vous connaissez déjà l’identifiant utilisateur et que vous souhaitez l’envoyer à Audience Manager. </p> <p> <p><b>Important :</b> cette méthode est obsolète. Utilisez la méthode <code> idSyncByDataSource </code> de l’instance Adobe Experience Platform Identity Service. </p> </p> </td> 
  </tr> 
 </tbody> 
</table>

**Éléments idSync**

`idSync` peut se composer des éléments suivants :

<table id="table_5343BE784E694C67B09A0A8878CF8001"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Nom </th> 
   <th colname="col2" class="entry"> Type </th> 
   <th colname="col3" class="entry"> Description </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr valign="top"> 
   <td colname="col1"> <code> dpid </code> </td> 
   <td colname="col2"> Chaîne </td> 
   <td colname="col3"> <p>Identifiant de fournisseur de données attribué par Audience Manager. </p> </td> 
  </tr> 
  <tr valign="top"> 
   <td colname="col1"> <code> dpuuid </code> </td> 
   <td colname="col2"> Chaîne </td> 
   <td colname="col3"> <p>L’ID unique du fournisseur de données pour l’utilisateur. </p> </td> 
  </tr> 
  <tr valign="top"> 
   <td colname="col1"> <code> minutesToLive </code> </td> 
   <td colname="col2"> Nombre </td> 
   <td colname="col3"> <p><i>(Optionnel)</i> Définit le délai d’expiration du cookie. Doit être un nombre entier. Sa valeur par défaut est de 20 160 minutes (14 jours). </p> </td> 
  </tr> 
  <tr valign="top"> 
   <td colname="col1"> <code> url </code> </td> 
   <td colname="col2"> Chaîne </td> 
   <td colname="col3"> <p>URL de destination. </p> </td> 
  </tr> 
 </tbody> 
</table>

**Macros**

`idSync` accepte les macros suivantes :

* **`%TIMESTAMP%`:** génère une date et une heure (en millisecondes). Utilisé pour la mise en cache.
* **`%DID%`:** permet d’insérer l’Audience Manager ID de l’utilisateur.
* **`%HTTP_PROTO%`:** définit le protocole de page ( `http` ou `https`).

**Réponse**

Les deux fonctions renvoient une `Successfully queued` en cas de réussite. Autrement, elles renvoient une chaîne contenant un message d’erreur.

**Exemple de code**

`dilInstance.api.idSync(initConfig)`

<pre><code class="js">
// Fires url with macros replaced 
dilInstance.api.idSync(&lbrace; 
 dpid: '23', // must be a string 
 url: '//su.addthis.com/red/usync?pid=16&puid=%DID%&url=%HTTP_PROTO%%3A%2F%2Fdpm.demdex.net 
%2Fibs%3Adpid%3D420%26dpuuid%3D%7B%7Buid%7D%7D', 
 minutesToLive: 20160 // optional, defaults to 20160 minutes (14 days)  
&rbrace;);
</code></pre>

`dilInstance.api.aamIdSync(initConfig)`

<pre><code class="js">
// Fires 'https:/https:' + '//dpm.demdex.net/ibs:dpid=&lt;dpid&gt;&dpuuid=&lt;dpuuid&gt;' 
dilInstance.api.aamIdSync(&lbrace; 
 dpid: '23', // must be a string 
 dpuuid: '98765', // must be a string 
 minutesToLive: 20160 // optional, defaults to 20160 minutes (14 days)  
&rbrace;);
</code></pre>

## résultat {#result}

Ajoute un rappel (qui reçoit le code JSON) à la requête en attente.

<!-- 

r_dil_result.xml

 -->

**Signature de fonction :** `result: function (callback) {}`

Ce rappel remplace le rappel par défaut qui gère la publication de destination.

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode.

**Paramètres**

| Nom | Type | Description |
|---|---|---|
| `callback` | Fonction | Fonction JavaScript exécutée par le rappel JSONP. |

**Réponse**

Renvoie l’objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner: '<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.traits([<i>123, 456, 789</i>]).result(function(json)&lbrace; 
     //Do something, possibly with the JSON data returned from the server. 
&rbrace;);.submit();
</code></pre>

## secureDataCollection {#securedatacollection}

`secureDataCollection` est un paramètre booléen qui contrôle la manière dont [!UICONTROL DIL] effectue des appels vers [!UICONTROL Data Collection Servers (DCS)] et Akamai.

<!-- 

dil-secure-data-collection.xml

 -->

* Lorsqu’il est `secureDataCollection= true` (par défaut), [!UICONTROL DIL] effectue toujours des appels HTTPS sécurisés.

* Lorsqu’il est `secureDataCollection= false`, [!UICONTROL DIL] effectue des appels HTTP ou HTTPS en suivant le protocole de sécurité défini par la page.

>[!IMPORTANT]
>
>Définissez `secureDataCollection= false` si vous utilisez visitorAPI.js et [!UICONTROL DIL] sur la même page. Voir l’exemple de code ci-dessous.

<pre><code class="js">
var dilInstance = DIL.create(&lbrace; 
     ... 
     secureDataCollection: false 
&rbrace;);
</code></pre>

## useCORSOnly {#usecorsonly}

`useCORSOnly` paramètre booléen true/false qui contrôle la manière dont le navigateur demande des ressources à d’autres domaines.

<!-- 

dil-use-cors-only.xml

 -->

**Présentation**

`useCORSOnly` valeur par défaut est false. False signifie que le navigateur peut effectuer des vérifications de ressources avec CORS ou JSONP. Cependant, [!UICONTROL DIL] essaie toujours de demander des ressources avec CORS en premier. Il revient à JSONP sur les navigateurs plus anciens qui ne prennent pas en charge CORS. Si vous devez forcer le navigateur à utiliser uniquement la norme CORS, par exemple sur les sites soumis à des exigences de sécurité élevées, définissez `useCORSOnly:true`.

**Exemple de code**

<pre><code class="js">
var dilInstance = DIL.create(&lbrace; 
     ... 
     useCORSOnly: true 
&rbrace;);
</code></pre>

>[!IMPORTANT]
>
>* Nous vous recommandons de définir `useCORSOnly: true` uniquement lorsque vous êtes sûr que les visiteurs de votre site disposent de navigateurs qui prennent en charge cette fonctionnalité.
>* Lorsqu’il est `useCORSOnly: true`, [!UICONTROL DIL] n’effectue pas d’appels d’ID depuis Internet Explorer version 9 ou antérieure.
>

## useImageRequest {#useimagerequest}

Modifie le type de requête en `<img>` d’image à partir du `<src>` de script.

<!-- 

r_dil_use_image_request.xml

 -->

**Signature de fonction :** `useImageRequest: function () {}`

>[!NOTE]
>
>Vous pouvez chaîner d’autres appels API à cette méthode.

**Réponse**

Renvoie un objet API de l’instance de [!UICONTROL DIL] active.

**Exemple de code**

<pre><code>
var dataLib = DIL.create(&lbrace; 
     partner:'<i>partnerName</i>', 
     containerNSID: <i>containerNSID</i> 
&rbrace;); 
 
dataLib.api.traits([<i>123, 456, 789</i>]).useImageRequest().submit();
</code></pre>

>[!MORELIKETHIS]
>
>* [Exigences de nom pour les variables clés](../features/traits/trait-key-name-requirements.md)
>* [Exigences de préfixe pour les variables clés](../features/traits/trait-variable-prefixes.md)
>* [Fonctions de synchronisation dans Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/id-service-api/methods/idsync.html?lang=fr)
>* [Création DIL](../dil/dil-class-overview/dil-create.md#dil-create)
>* [Adobe Experience Platform Identity Service : useCORSOnly](https://experienceleague.adobe.com/docs/id-service/using/id-service-api/configurations/use-cors-only.html?lang=fr)
>* [Prise en charge de la norme CORS dans Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/reference/cors.html?lang=fr)
