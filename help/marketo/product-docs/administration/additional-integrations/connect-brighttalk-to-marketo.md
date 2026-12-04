---
unique-page-id: 15695874
description: Verbinden Sie Ihren [!DNL BrightTALK]-Kanal über LaunchPoint mit Marketo, indem Sie Benutzeranmeldeinformationen verwenden, die nur APIs sind.
title: '[!DNL BrightTALK] mit Marketo verbinden'
exl-id: 5c6a12ec-301b-4dec-975c-24ec759ebb37
feature: Administration, Integrations
TQID: https://experienceleague.adobe.com/aTG1YcMaRTQSijLFHYKAjEQGo6ZrQTQ9-QVe7-ZZy6w
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 2%
---
# [!DNL BrightTALK] mit Marketo verbinden {#connect-brighttalk-to-marketo}

Erfahren Sie, wie Sie Ihren [!DNL BrightTALK]-Kanal mit Ihrer Marketo-Instanz verbinden. Dazu müssen Sie ein Administrator für beide sein.

>[!NOTE]
>
>**Admin-Berechtigungen erforderlich**

## Schritte in [!DNL BrightTALK] {#steps-in-brighttalk}

1. Melden Sie sich bei [business.brighttalk.com/demandcentral](https://business.brighttalk.com/demandcentral/login){target="_blank"} an und klicken Sie auf **[!UICONTROL Jetzt verbinden]**.

1. Klicken Sie unter [!UICONTROL Erweiterter Marketo-Connector] auf **[!UICONTROL Verbinden]**.

1. Der Bildschirm mit den Anmeldeinformationen wird angezeigt und fragt nach: Client-ID, Client-Geheimnis, Identity Service-URL und REST-Service-URL. Um diese Informationen zu erhalten, melden Sie sich bei Marketo an.

## Schritte in Marketo {#steps-in-marketo}

>[!NOTE]
>
>An dieser Stelle müssen Sie eine [!DNL API Only User Role] und [!DNL API User] einrichten, um zu beschränken, welche Berechtigungen [!DNL BrightTALK] in Ihrer Marketo-Instanz haben wird. Für diese Schritte sind Artikel verfügbar.

1. Erstellen Sie eine Benutzerrolle [nur für API](/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md){target="_blank"}.

1. [Erstellen Sie einen API-Benutzer](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md){target="_blank"} unter Verwendung der API-Rolle [!DNL BrightTALK], die Sie in Schritt 4 erstellt haben.

1. Kehren Sie zum Bereich **[!UICONTROL Admin]** zurück.

1. Klicken Sie unter **[!UICONTROL Integration]** auf **[!UICONTROL LaunchPoint]**.

   ![](assets/connect-brighttalk-to-marketo-1.png)

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Neu]** und wählen Sie **[!UICONTROL Neuer Service]**.

   ![](assets/connect-brighttalk-to-marketo-2.png)

1. Geben Sie einen **[!UICONTROL Anzeigenamen]** Ihrer Wahl ein. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Dienst]** und wählen Sie **[!UICONTROL Benutzerdefiniert]** aus.

   ![](assets/connect-brighttalk-to-marketo-3.png)

1. Geben Sie eine [!UICONTROL Beschreibung] Ihrer Wahl ein. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Nur API-Benutzer]** und wählen Sie die [!DNL BrightTALK API User] aus, die Sie in Schritt 5 erstellt haben. Klicken Sie auf **[!UICONTROL Erstellen]**.

   ![](assets/connect-brighttalk-to-marketo-4.png)

1. Klicken Sie auf **[!UICONTROL Details anzeigen]** für den benutzerdefinierten Service, den Sie soeben erstellt haben.

   ![](assets/connect-brighttalk-to-marketo-5.png)

1. Kopieren Sie die **[!UICONTROL Client-ID]** und das **[!UICONTROL Client-Geheimnis]** und speichern Sie sie. Klicken Sie auf **[!UICONTROL Schließen]**.

   ![](assets/connect-brighttalk-to-marketo-6.png)

1. Wählen Sie unter **[!UICONTROL Integration]** **[!UICONTROL Web-Services]** aus.

   ![](assets/connect-brighttalk-to-marketo-7.png)

1. Kopieren Sie unter **[!UICONTROL REST-API]** den **[!UICONTROL Endpunkt]** und die **[!UICONTROL Identität]** und speichern Sie ihn.

   ![](assets/connect-brighttalk-to-marketo-8.png)

## Zusätzliche Schritte in [!DNL BrightTALK] {#additional-steps-in-brighttalk}

1. Kehren Sie von Schritt 3 zum Einrichtungsbildschirm des [!DNL BrightTALK]-Connectors zurück und geben Sie alle kopierten und gespeicherten Anmeldeinformationen ein.

Nachdem die Anmeldeinformationen authentifiziert wurden, haben Sie [!DNL BrightTALK] offiziell mit Marketo verbunden. Der nächste Schritt besteht darin, zu bestimmen, welche Datenfelder Sie synchronisieren möchten. Wenn Sie dabei Hilfe benötigen, wenden Sie sich an den [BrightTALK-Support](https://www.brighttalk.com/){target="_blank"}.
