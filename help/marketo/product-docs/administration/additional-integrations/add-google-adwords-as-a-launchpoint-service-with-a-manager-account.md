---
unique-page-id: 7504893
description: Integrieren mehrerer [!DNL Google AdWords] Konten mit Marketo mithilfe eines Manager-Kontos in LaunchPoint.
title: '[!DNL Google AdWords] als [!DNL Launchpoint] Service mit einem Manager-Konto hinzufügen'
exl-id: aac106f4-6615-49d5-a561-0dd965c7b0ff
feature: Administration, Integrations
TQID: https://experienceleague.adobe.com/fQYFZRLEULbnvJnYh1Yp9ziGIz1KPYwUPSqeo5Et63Y
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49dbcad17e968737f60a4599101171c67205c315
workflow-type: tm+mt
source-wordcount: '313'
ht-degree: 3%
---
# [!DNL Google AdWords] als [!DNL Launchpoint] Service mit einem Manager-Konto hinzufügen {#add-google-adwords-as-a-launchpoint-service-with-a-manager-account}

Verknüpfen Sie Ihr [!DNL Google AdWords]-Konto mit Marketo, um Offline-Konversionsdaten automatisch von Marketo in [!DNL Google AdWords] hochzuladen. Anschließend können Sie in der Benutzeroberfläche von [!DNL AdWords] sehen, welche Klicks zu qualifizierten Leads, Opportunities und neuen Kunden geführt haben (oder welche Umsatzphasen Sie verfolgen möchten), nachdem Sie [benutzerdefinierte Spalten hinzugefügt haben](https://support.google.com/adwords/answer/3073556){target="_blank"} in [!DNL AdWords]. Diese Informationen werden nicht in der Marketo-Benutzeroberfläche angezeigt.

Wenn Sie über mehrere [!DNL Google Adwords] Konten verfügen, können Sie ein [[!DNL Google AdWords Manager Account]](https://www.google.com/adwords/manager-accounts/){target="_blank"} (früher als [!DNL My Client Center] bezeichnet) verwenden, um sie in Marketo zu integrieren.

Erfahren Sie mehr über die Offline-Konversions-Importfunktion von [Google](https://support.google.com/adwords/answer/2998031?hl=en){target="_blank"}.

>[!AVAILABILITY]
>
>Nicht alle Marketo Engage-Benutzer haben diese Funktion erworben. Weitere Informationen erhalten Sie beim Adobe Account Team (Ihrem Account Manager).

>[!NOTE]
>
>**Admin-Berechtigungen erforderlich**

>[!NOTE]
>
>Sie können auch ein [eigenständiges [!DNL Google AdWords] Konto als  [!DNL Launchpoint] Dienst](/help/marketo/product-docs/administration/additional-integrations/add-google-adwords-as-a-launchpoint-service.md){target="_blank"} integrieren.

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.

1. **[!UICONTROL LaunchPoint]** auswählen.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-1.png)

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Neu]** und wählen Sie **[!UICONTROL Neuer Service]**.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-2.png)

1. Geben Sie einen **[!UICONTROL Anzeigenamen]** ein und wählen Sie **[!UICONTROL Google AdWords]** aus.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-4.png)

1. Wählen Sie **[!UICONTROL Marketo autorisieren]**.

   >[!NOTE]
   >
   >Achten Sie darauf, sich von Ihrem persönlichen [!DNL Gmail]-Konto abzumelden und Popups zu aktivieren.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-5.png)

1. Konto auswählen, das mit **[!DNL Google AdWords]** verknüpft ist.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-6.png)

1. Klicken Sie auf **[!UICONTROL Akzeptieren]**.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-7.png)

1. Status wird als **[!UICONTROL Erfolg]** angezeigt. Klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-8.png)

1. Laden Sie Ihre Offline-Konversionen von Marketo in [!DNL Google AdWords] **[!UICONTROL Wöchentlich]** oder **[!UICONTROL Täglich]** hoch.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-9.png)

1. Attributkonvertierung zum **[!UICONTROL ersten Klick]** oder **[!UICONTROL letzten Klick]**.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-10.png)

   | Typ | Definition |
   |---|---|
   | [!UICONTROL Erster Klick] | Offline-Konversionen werden der ersten [!DNL AdWords] Anzeige zugeordnet, auf die eine Person in den letzten 90 Tagen geklickt hat |
   | [!UICONTROL Letzter Klick] | Offline-Konversionen werden der letzten [!DNL AdWords] Anzeige zugeordnet, auf die eine Person geklickt hat |

   >[!NOTE]
   >
   >[Automatisches Tagging](https://support.google.com/adwords/answer/1752125?hl=en){target="_blank"} muss ausgewählt sein, damit diese Funktion funktioniert. Muss in [!DNL AdWords] aktiviert werden.

1. Klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-11.png)

1. Auswahl der Konten aufheben, die nicht aktualisiert werden sollen. Klicken Sie auf **[!UICONTROL Erstellen]**.

   ![](assets/add-google-adwords-as-a-launchpoint-service-with-a-manager-12.png)

   Im entsprechenden Artikel unten finden Sie Informationen zum Zuordnen von [!DNL AdWords] Offline-Konversionen in Ihrem Umsatzmodell.
