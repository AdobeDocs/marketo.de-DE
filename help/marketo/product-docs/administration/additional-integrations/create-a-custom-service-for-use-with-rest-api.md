---
unique-page-id: 2360350
description: Erstellen Sie einen benutzerdefinierten LaunchPoint-Service, der mit einem Benutzer verknüpft ist, der nur über eine API für die REST-API-Integration verfügt.
title: Erstellen eines benutzerdefinierten Diensts für die Verwendung mit der REST-API
exl-id: d94f723b-2e98-4350-a9e5-bd57aff2303b
feature: Administration
TQID: https://experienceleague.adobe.com/7RYZTS-1WiaU0A8ThqHvk01S7GLIIP65xyKI3SIuPyo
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
source-git-commit: 1d6f9386d159d2a4b0b363d3a783de02aa68c4b6
workflow-type: tm+mt
source-wordcount: '193'
ht-degree: 12%
---
# Erstellen eines benutzerdefinierten Diensts für die Verwendung mit der REST-API {#create-a-custom-service-for-use-with-rest-api}

Wenn Sie über die ReST-API eine Integration mit Marketo vornehmen möchten, erstellen Sie einen benutzerdefinierten Service.

>[!PREREQUISITES]
>
>* [Benutzerrolle nur für API erstellen](/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md)
>* [Nur einen API-Benutzer erstellen](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md)
>

>[!NOTE]
>
>**Admin-Berechtigungen erforderlich**

>[!TIP]
>
>Weitere Informationen zur [REST-API](https://developer.adobe.com/marketo-apis/) finden Sie in der Entwicklerdokumentation .

## Benutzerdefinierten Service erstellen {#create-custom-service}

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.
1. Klicken Sie auf **[!UICONTROL LaunchPoint]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-1.png)

1. Select **[!UICONTROL Neu]** und dann **[!UICONTROL Neuer Service]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-2.png)

1. Geben Sie einen **[!UICONTROL Anzeigenamen]** ein, wählen Sie **[!UICONTROL Benutzerdefiniert]** für den Service aus, geben Sie eine **[!UICONTROL Beschreibung]** ein und wählen Sie den zuvor erstellten **[!UICONTROL Nur API-Benutzer]** [aus](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md). Klicken Sie abschließend auf **[!UICONTROL Erstellen]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-3.png)

   Der Service wird jetzt erstellt. Rufen Sie die Anmeldeinformationen ab, die für die Bereitstellung des Zugriffs erforderlich sind.

## Anmeldedaten für den API-Zugriff {#credentials-for-api-access}

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.
1. Klicken Sie auf **[!UICONTROL LaunchPoint]**.
1. Klicken Sie auf **[!UICONTROL Details anzeigen]** für den benutzerdefinierten [!UICONTROL LaunchPoint]-Service, der oben erstellt wurde.

   ![](assets/create-a-custom-service-for-use-with-rest-api-4.png)

1. Klicken Sie auf **[!UICONTROL Token abrufen]**.

   ![](assets/create-a-custom-service-for-use-with-rest-api-5.png)

1. Kopieren Sie die **[!UICONTROL Client-ID]**, das **[!UICONTROL Client-Geheimnis]**, den **[!UICONTROL autorisierten Benutzer]** und das **[!UICONTROL Token]** und speichern Sie sie und stellen Sie sie der Person bereit, die für die Herstellung der Verbindung verantwortlich ist.

   ![](assets/create-a-custom-service-for-use-with-rest-api-6.png)

>[!CAUTION]
>
>Geben Sie diese Informationen nicht an Dritte weiter, da dadurch der Zugriff auf Ihre Daten ermöglicht wird.
