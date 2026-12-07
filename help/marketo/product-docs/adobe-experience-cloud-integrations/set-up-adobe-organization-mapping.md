---
unique-page-id: 42762511
description: Erfahren Sie, wie Sie die Adobe-Organisationszuordnung in Marketo Engage für die Synchronisierung mit Audience Manager und anderen Adobe-Programmen einrichten.
title: Einrichten der Adobe-Organisationszuordnung
exl-id: d20be0d5-508f-40b9-a267-b6752643c311
feature: Integrations
TQID: https://experienceleague.adobe.com/8Pypw9omyxldMxJqHj-KHBRzl-P5ttDhujCwcEVfLwQ
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: c942e9f6-ed06-481a-abdd-1195363d1452
    internal-label: Dynamic Chat
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: a526f0bf4cbdf888b1c4462ba35dd2bc92316527
workflow-type: tm+mt
source-wordcount: '247'
ht-degree: 6%
---
# Einrichten der Adobe-Organisationszuordnung {#set-up-adobe-organization-mapping}

Um mit Adobe-Programmen wie Audience Manager, dem B2B CDP-Marketo-Connector, [!DNL Dynamic Chat] usw. zu synchronisieren, müssen Sie zunächst Ihre Anmeldedaten für die Adobe IMS-Organisation in Marketo Engage eingeben.

>[!NOTE]
>
>* Eine HIPAA-fähige Bereitstellung einer Marketo-Instanz kann diese Integration nicht verwenden.
>* Damit die Integration funktioniert, müssen Marketo und Ihre anderen Adobe-Programme sich in derselben Organisation befinden.

>[!IMPORTANT]
>
>Für diejenigen, die sich in der Adobe Business Platform und im Identity Management-System befinden, ist die mit dem Abonnement verknüpfte Organisations-ID bereits ausgefüllt und schreibgeschützt. Die in diesem Artikel beschriebenen Schritte wären daher nicht anwendbar.

1. Klicken Sie in Marketo auf **[!UICONTROL Admin]**.

   ![](assets/set-up-adobe-experience-cloud-audience-sharing-1.png)

1. Klicken Sie unter „Integration“ auf **[!UICONTROL Adobe-Organisationszuordnung]**.

   ![](assets/set-up-adobe-experience-cloud-audience-sharing-2.png)

1. Klicken Sie auf **[!UICONTROL Bearbeiten]**.

   ![](assets/set-up-adobe-experience-cloud-audience-sharing-3.png)

1. Geben Sie Ihre [Adobe IMS-Organisations-ID](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=de){target="_blank"}) ein und klicken Sie auf **[!UICONTROL OK]**.

   ![](assets/set-up-adobe-experience-cloud-audience-sharing-4.png)

1. Klicken Sie auf **[!UICONTROL Bestätigen]**.

   ![](assets/set-up-adobe-experience-cloud-audience-sharing-5.png)

1. Klicken Sie auf **[!UICONTROL Schließen]**.

   ![](assets/set-up-adobe-experience-cloud-audience-sharing-6.png)

   >[!IMPORTANT]
   >
   >Aus Sicherheitsgründen müssen Sie ein Organisations-Admin für die Adobe-Organisation sein, der Sie zuordnen möchten. Andernfalls schlägt die Aktion fehl. Darüber hinaus müssen Adobe-Benutzende und Marketo-Benutzende beim Anmelden dieselbe E-Mail-Adresse verwenden.

1. Wenn Sie _noch nicht_ angemeldet sind, wird ein Popup in einer neuen Registerkarte oder einem neuen Fenster angezeigt. Melden Sie sich bei Ihrer Adobe-Organisation an (dieser Vorgang validiert den Organisationszugriff).

Sie können jetzt [Zielgruppendaten](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/static-lists/send-a-list-to-adobe-experience-cloud.md){target="_blank"} für freigeben oder [eine Zielgruppe synchronisieren](/help/marketo/product-docs/adobe-experience-cloud-integrations/sync-an-audience-from-adobe-experience-cloud.md){target="_blank"} aus Adobe Experience Cloud.
