---
unique-page-id: 2360287
description: Schritte zum Erstellen eines neuen benutzerdefinierten Felds in Marketo Engage zum Speichern und Erfassen von Daten für Personen oder Unternehmen.
title: Erstellen eines benutzerdefinierten Felds in Marketo
exl-id: 6face1d7-6a4e-412b-9708-6aa7e43e8c11
feature: Field Management
TQID: 'https://experienceleague.adobe.com/xdG07VzIcNYcqCsR3wfXHTGE07nsLYAvbM8QZZJf0oo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '201'
ht-degree: 5%
---
# Erstellen eines benutzerdefinierten Felds in Marketo {#create-a-custom-field-in-marketo}

Erfahren Sie, wie Sie in Marketo Engage ein benutzerdefiniertes Feld erstellen, um Daten zu speichern und zu erfassen.

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.

   ![](assets/create-a-custom-field-in-marketo-1.png)

1. Klicken Sie auf **[!UICONTROL Feldverwaltung]**.

   ![](assets/create-a-custom-field-in-marketo-2.png)

   >[!TIP]
   >
   >Wenn Sie möchten, dass die Felder mit Ihrem CRM synchron bleiben, erstellen Sie sie im CRM und sie werden automatisch in Marketo erstellt.

1. Klicken Sie auf **[!UICONTROL Neues benutzerdefiniertes Feld]**.

   ![](assets/create-a-custom-field-in-marketo-3.png)

1. Wählen Sie das _[!UICONTROL Objekt]_.

   ![](assets/create-a-custom-field-in-marketo-4.png)

   >[!NOTE]
   >
   >Sie können das Objekt _Unternehmen_ zwar nicht selbst auswählen, Sie können es aber anfordern, indem Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"} wenden.

1. Wählen Sie das Feld _[!UICONTROL Typ]_. Dadurch wird die Darstellung in Smart Lists und Formularen in Marketo geändert.

   >[!TIP]
   >
   >Sehen Sie sich das Glossar [Benutzerdefinierte Feldtypen](/help/marketo/product-docs/administration/field-management/custom-field-type-glossary.md){target="_blank"} an.

   ![](assets/create-a-custom-field-in-marketo-5.png)

1. Geben Sie den _[!UICONTROL Namen]_ so ein, wie er in Marketo angezeigt werden soll (der _[!UICONTROL API-Name]_ wird automatisch generiert). Achten Sie darauf, dass die Variable nach dem Speichern nicht mehr umbenannt werden kann. Klicken Sie abschließend auf **[!UICONTROL Erstellen]**.

>[!CAUTION]
>
>Feldnamen können nicht mit den folgenden Zeichen beginnen: **. &amp; +[]**

![](assets/create-a-custom-field-in-marketo-6.png)

>[!NOTE]
>
>Der API-Name wird von der SOAP-API und anderen Backend-Prozessen verwendet.

Sie können dieses benutzerdefinierte Feld jetzt in Formularen, Flussschritten und Smart-Listen verwenden.
