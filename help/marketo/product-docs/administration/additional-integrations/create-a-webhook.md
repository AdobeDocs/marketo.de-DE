---
unique-page-id: 2360360
description: Erstellen Sie einen Webhook in Admin, um Webservices von Drittanbietern für SMS, Personendaten und mehr aufzurufen.
title: '[!DNL Webhook] erstellen'
exl-id: 3e753d2d-6f33-4987-884e-8e13167cf3df
feature: Administration, Webhooks
TQID: https://experienceleague.adobe.com/O4xw1wSvFeTJ2xqZn4Eo7JbrUBQQmKcl7mvLkduFXGc
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: fc9b09fe-b844-4544-887b-e420c3b82065
    internal-label: Webhooks
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ad29d8756575ff30997e6bfcf65409e60058e8a6
workflow-type: tm+mt
source-wordcount: '226'
ht-degree: 0%
---
# [!DNL Webhook] erstellen {#create-a-webhook}

Verwenden Sie [!DNL Webhooks], um die Web-Services von Drittanbietern zum Senden von Textnachrichten, Erweitern von Personendaten und mehr zu nutzen.

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.

1. Klicken Sie auf **[!UICONTROL Webhooks]**.

   ![](assets/create-a-webhook-1.png)

1. Klicken Sie auf **[!UICONTROL Neuer Webhook]**.

   ![](assets/create-a-webhook-2.png)

1. Benennen und konfigurieren Sie [!DNL Webhook].

   >[!NOTE]
   >
   >Dazu gehört häufig die Eingabe Ihrer Service-Anmeldeinformationen von Drittanbietern als URL-Parameter oder in der POST-Vorlage.

   * **[!UICONTROL URL]**: Geben Sie die URL ein, die Sie in Ihrer Anfrage an den Webservice verwenden. Um in Ihre Anfrage ein Token einzufügen, z. B. die E-Mail-Adresse der Person (**`{{lead.Email Address}}`**), klicken Sie auf **[!UICONTROL Token einfügen]**.

   * **[!UICONTROL Vorlage]**: Wenn Sie Informationen im Textkörper der Anfrage übertragen möchten, geben Sie dies über die Payload-Vorlage ein. Vorlagen zulässig für die folgenden Anfragetypen: POST, DELETE, PATCH oder PUT. Sie können Datenformate wie JSON oder XML verwenden. Um ein Token in Ihre Vorlage einzufügen, klicken Sie auf **[!UICONTROL Token einfügen]**.

   * **[!UICONTROL Kodierung von Anfrage-Tokens]**: Wenn die Token-Werte Sonderzeichen enthalten (z. B. ein kaufmännisches Und-Zeichen, &quot;&amp;„), geben Sie das Format Ihrer Anfrage an (**JSON** oder **Formular/URL**).

   * **[!UICONTROL Antworttyp]**: Select gibt das Format der Antwort an, die Sie vom Dienst erhalten (**JSON** oder **XML**).

   * **[!UICONTROL Anfragetyp]**: Select verwendet die HTTP-Methode (DELETE, GET, PATCH, POST, PUT).

1. Wenn Ihr Webhook konfiguriert ist, klicken Sie auf **[!UICONTROL Erstellen]**.

   ![](assets/create-a-webhook-3.png)

>[!NOTE]
>
>Weitere Informationen finden Sie in den [[!DNL Webhooks]](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/webhooks/webhooks){target="_blank"}-Vertiefungen.
