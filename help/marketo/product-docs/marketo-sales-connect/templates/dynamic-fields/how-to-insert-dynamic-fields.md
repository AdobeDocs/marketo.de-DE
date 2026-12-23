---
unique-page-id: 14352592
description: Erfahren Sie, wie Sie dynamische Felder in Sales Connect-Vorlagen einfügen. Fügen Sie die Felder „Vorname“, „Firma“ und „Andere Zusammenführungsfelder“ im Vorlageneditor hinzu.
title: Einfügen dynamischer Felder
exl-id: e4989350-872d-47a1-84b0-210e631ae23a
feature: Marketo Sales Connect
TQID: 'https://experienceleague.adobe.com/WwKaorfXBu5Ah9wD6pXf5U4YzlpP9MoUMg-TtDzXDRo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: ab9cc269-26ac-5c58-b645-e0736aefe9f3
    internal-label: Marketo Sales Connect
source-git-commit: f8f9d0bc881c93c43ff736d1e5434f67c5432a70
workflow-type: tm+mt
source-wordcount: '238'
ht-degree: 4%
---
# Einfügen dynamischer Felder {#how-to-insert-dynamic-fields}

Wir ermöglichen es Ihnen, Ihre E-Mail-Vorlagen mit vordefinierten Attributen wie `{{first_name}}` oder `{{company}}` zu personalisieren. Mit diesen Feldern können Sie E-Mails für mehrere Kontakte personalisieren, ohne die Kontaktinformationen manuell eingeben zu müssen.

>[!TIP]
>
>Die Felder „first_name“, „last_name“, „name“ und „company“ werden sowohl in Sales Connect als auch in Salesforce überprüft. Wenn eines dieser Felder für einen Kontakt in der [Web-Anwendung](https://toutapp.com/login) leer ist, suchen wir in [!DNL Salesforce] nach einem Kontakt oder Lead mit einer entsprechenden E-Mail-Adresse und verwenden den Wert dieses Datensatzes. Anschließend verwenden wir Informationen aus diesem Datensatz, um das Feld auszufüllen.

## Einfügen eines dynamischen Felds in eine Vorlage {#insert-a-dynamic-field-into-a-template}

1. Suchen Sie in **[!UICONTROL Vorlagen und Kampagnen]** die Vorlage, die Sie bearbeiten möchten, und klicken Sie auf **[!UICONTROL Vorlage bearbeiten]**.

1. Klicken Sie auf **[!UICONTROL Dynamische Felder testen]**.

   >[!NOTE]
   >
   >Beim Senden von E-Mails an Kontakte, die in [!DNL Sales Connect] vorhanden sind, können Sie die grundlegenden dynamischen Felder verwenden. Diese ziehen direkt aus dem Kontakt.

Wenn Sie Kontakte per E-Mail versenden, die bereits in [!DNL Salesforce] vorhanden sind, können Sie die dynamischen Felder [!DNL Salesforce] nutzen. Diese beginnen alle mit „sfdc“. Solange Sie eine Verbindung zu [!DNL Salesforce] haben, rufen diese Felder Informationen direkt vom Lead oder Kontakt in [!DNL Salesforce] ab, um Informationen in der Vorlage auszufüllen.

## Dynamische Felder in eine Betreffzeile einfügen {#insert-dynamic-fields-in-a-subject-line}

Kopieren Sie die dynamischen Felder und fügen Sie sie in das Betrefffeld der E-Mail ein, um sicherzustellen, dass ihre Formatierung korrekt ist.
