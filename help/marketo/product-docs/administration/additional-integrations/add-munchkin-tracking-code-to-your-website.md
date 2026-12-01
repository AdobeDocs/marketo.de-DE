---
unique-page-id: 2360354
description: Fügen Sie Marketo [!DNL Munchkin] JavaScript zu Ihrer Site hinzu, um Besuche zu verfolgen und Web-basierte Kampagnen zu aktivieren.
title: '[!DNL Munchkin]-Trackingcode zu Ihrer Website hinzufügen'
exl-id: a03a7f11-8d5e-4325-b975-8fc350711da0
feature: Administration, Munchkin Tracking Code
TQID: 'https://experienceleague.adobe.com/3L0oDc3Xx3IaOy8t8Ut2W9c4YkRTdS5Ryd4r-Yuuhts'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: 1c1a93b2-f024-5627-9905-6faf6fcc22be
    internal-label: Munchkin Tracking Code
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49dbcad17e968737f60a4599101171c67205c315
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 3%
---
# [!DNL Munchkin]-Trackingcode zu Ihrer Website hinzufügen {#add-munchkin-tracking-code-to-your-website}

Der benutzerdefinierte JavaScript-Trackingcode von Marketo namens [!DNL Munchkin] verfolgt alle Personen, die Ihre Website besuchen, sodass Sie mit automatisierten Marketing-Kampagnen auf ihre Besuche reagieren können. Sogar anonyme Besucher werden zusammen mit ihren IP-Adressen und anderen Informationen verfolgt. **Ohne diesen Trackingcode können Sie Besuche oder andere Aktivitäten auf Ihrer Website nicht verfolgen**!

>[!PREREQUISITES]
>
>Stellen Sie sicher, dass Sie Zugriff auf einen erfahrenen JavaScript-Entwickler haben. Der technische Support von Marketo unterstützt nicht bei der Fehlerbehebung bei benutzerdefiniertem JavaScript.

## Hinzufügen eines Trackingcodes zu Ihrer Website {#add-tracking-code-to-your-website}

>[!NOTE]
>
>Benutzer von Adobe Experience Cloud können auch die [Marketo-Integration in Adobe Launch](https://exchange.adobe.com/apps/ec/100223/adobe-launch-core-extension){target="_blank"} verwenden, um [!DNL Munchkin]-Skript in ihre Web-Seiten aufzunehmen. Wenn Sie Adobe Launch verwenden, wird _das Skript [!DNL Munchkin] automatisch hinzugefügt_, sodass Sie es nicht selbst hinzufügen müssen.

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.

1. Klicken Sie auf **[!UICONTROL Munchkin]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-1.png)

1. **[!UICONTROL Asynchron]** für **[!UICONTROL Trackingcode-Typ]** auswählen.

   ![](assets/add-munchkin-tracking-code-to-your-website-2.png)

   >[!NOTE]
   >
   >In fast allen Fällen sollten Sie den asynchronen Code verwenden. [Weitere Informationen](#types-of-munchkin-tracking-codes).

1. Kopieren Sie den JavaScript-Trackingcode, der Ihrer Website hinzugefügt werden soll.

   ![](assets/add-munchkin-tracking-code-to-your-website-3.png)

   >[!CAUTION]
   >
   >Verwenden Sie nicht den in diesem Screenshot gezeigten Code - Sie müssen den eindeutigen Code verwenden, der in Ihrem Konto angezeigt wird.

   >[!TIP]
   >
   >Fügen Sie den Trackingcode auf die Webseiten ein, die Sie verfolgen möchten. Dabei kann es sich um jede Seite für kleinere Websites handeln oder nur um wichtige Seiten auf Websites mit vielen dynamisch generierten Web-Seiten, Benutzerforen usw.

   Um die bestmöglichen Ergebnisse zu erzielen, verwenden Sie den asynchronen [!DNL Munchkin]-Code und platzieren Sie ihn in den `<head>`-Elementen Ihrer Seiten. Wenn Sie den einfachen Code verwenden (nicht empfohlen), liegt dieser direkt vor dem `</body>`-Tag.

   >[!TIP]
   >
   >Bei Sites mit hohem Traffic-Volumen (d. h. Hunderttausende von Besuchen pro Monat) wird empfohlen, keine anonymen Personen zu verfolgen. [Weitere Informationen](https://experienceleague.adobe.com/en/docs/marketo-developer/marketo/javascriptapi/leadtracking/lead-tracking){target="_blank"}.

## Hinzufügen von Trackingcode bei Verwendung mehrerer Arbeitsbereiche {#add-tracking-code-when-using-multiple-workspaces}

Wenn Sie Arbeitsbereiche in Ihrem Marketo-Konto verwenden, verfügen Sie wahrscheinlich auch über separate Web-Präsenzen, die Ihren Arbeitsbereichen entsprechen. In diesem Fall können Sie das JavaScript zum Tracking von [!DNL Munchkin] verwenden, um Ihre anonymen Personen dem richtigen Arbeitsbereich und der richtigen Partition zuzuweisen.

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.

1. Klicken Sie auf **[!UICONTROL Munchkin]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-4.png)

1. Wählen Sie den entsprechenden Arbeitsbereich für die Web-Seiten aus, die Sie verfolgen möchten. Wählen Sie für **[!UICONTROL Trackingcode-Typ]** **[!UICONTROL Asynchron]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-5.png)

   >[!NOTE]
   >
   >Wenn Sie den speziellen Code für den Arbeitsbereich [!DNL Munchkin] nicht verwenden, werden die Personen der Standardpartition zugewiesen, die bei der Einrichtung Ihres Kontos erstellt wurde. Standardmäßig heißt sie &quot;[!UICONTROL Standard]&quot;, aber dieser Name wurde möglicherweise geändert.

1. Kopieren Sie den JavaScript-Trackingcode, der Ihrer Website hinzugefügt werden soll.

   ![](assets/add-munchkin-tracking-code-to-your-website-6.png)

   >[!CAUTION]
   >
   >Verwenden Sie nicht den in diesem Screenshot gezeigten Code - Sie müssen den eindeutigen Code verwenden, der in Ihrem Konto angezeigt wird.

1. Platzieren Sie den Trackingcode auf Ihren Web-Seiten im Element `<head>`. Neue Personen, die diese Seite besuchen, werden dieser Partition zugewiesen.

   >[!CAUTION]
   >
   >Sie können auf einer Seite nur ein [!DNL Munchkin]-Tracking-Skript für eine einzelne Partition und einen einzigen Arbeitsbereich verwenden. Schließen Sie keine Tracking-Skripte für mehrere Partitionen/Arbeitsbereiche auf Ihrer Website ein.

   >[!NOTE]
   >
   >In Marketo erstellte Landingpages enthalten automatisch Trackingcode. Sie müssen diesen Code nicht zu ihnen hinzufügen.

## Typen von [!DNL Munchkin] Trackingcodes {#types-of-munchkin-tracking-codes}

Es gibt drei Typen von [!DNL Munchkin] Trackingcodes, aus denen Sie wählen können. Jede wirkt sich auf die Ladezeiten der Web-Seite unterschiedlich aus.

1. **[!UICONTROL Einfach]**: Verfügt über die wenigsten Code-Zeilen, wird aber nicht für die Ladezeit der Web-Seite optimiert. Dieser Code lädt die jQuery-Bibliothek jedes Mal, wenn eine Web-Seite geladen wird.
1. **[!UICONTROL Asynchron]**: Verringert die Ladezeit der Web-Seite.
1. **[!UICONTROL Asynchrone jQuery]**: Verringert die Ladezeit der Web-Seite und verbessert auch die Systemleistung. In diesem Code wird davon ausgegangen, dass Sie bereits über jQuery verfügen, und es wird nicht geprüft, ob es geladen wird.

## Testen, ob der Code [!DNL Munchkin] funktioniert {#test-if-your-munchkin-code-is-working}

So überprüfen Sie, ob Ihr [!DNL Munchkin]-Code nach dem Hinzufügen funktioniert:

1. Besuchen Sie Ihre Webseite.

1. Klicken Sie in Ihrem [!DNL My Marketo] auf die Kachel **[!UICONTROL Analytics]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-7.png)

1. Klicken Sie auf die Aktivität **[!UICONTROL Web-Seite]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-8.png)

1. Klicken Sie auf die Registerkarte **[!UICONTROL Einrichtung]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-9.png)

1. Doppelklicken Sie auf **[!UICONTROL Aktivitäts-Source]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-10.png)

1. Ändern Sie die [!UICONTROL Aktivitäts-Source] in **[!UICONTROL Anonyme Besucher (einschließlich ISPs)]** und klicken Sie auf **[!UICONTROL Anwenden]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-11.png)

1. Klicken Sie auf die Registerkarte **[!UICONTROL Bericht]**.

   ![](assets/add-munchkin-tracking-code-to-your-website-12.png)

   >[!NOTE]
   >
   >Wenn keine Daten angezeigt werden, warten Sie einige Minuten und klicken Sie dann unten auf das Symbol [!UICONTROL Aktualisieren].
