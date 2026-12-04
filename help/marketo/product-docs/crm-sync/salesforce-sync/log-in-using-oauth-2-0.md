---
description: Erfahren Sie, wie Sie Marketo und Salesforce mithilfe von OAuth 2.0 verbinden. Richten Sie eine externe Client-App in Salesforce ein und autorisieren Sie Marketo, sicher zu synchronisieren, ohne Anmeldeinformationen freizugeben.
title: Anmelden mit OAuth 2.0
exl-id: 0a70505d-d2b8-4dc9-ad11-decc86588f7f
feature: Salesforce Integration
TQID: 'https://experienceleague.adobe.com/DG57bnPnHcwgMX16fmboe5t0W3anVkVt4BNba3ltgqI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 1%
---
# Anmelden mit OAuth 2.0 {#log-in-using-oauth-2-0}

Salesforce verwendet das OAuth-Protokoll, um Benutzenden von Programmen einen sicheren Zugriff auf Daten zu ermöglichen (die Anwendung mithilfe von OAuth 2.0 zu authentifizieren), ohne Anmeldeinformationen einblenden zu müssen. Im Folgenden finden Sie die Schritte, die zum sicheren Verbinden und Synchronisieren von Marketo Engage mit Salesforce ausgeführt werden müssen.

>[!IMPORTANT]
>
>Um Marketo und [!DNL Salesforce] mit OAuth zu verbinden, melden Sie sich über einen privaten Browser (Inkognito) bei Marketo an, um eine Verbindung mit [!DNL Salesforce] mit dem falschen Benutzernamen zu vermeiden.

## Externe Client-App einrichten {#set-up-external-client-app}

>[!NOTE]
>
>Seit September 2025 schränkt Salesforce die Verwendung von [verbundenen Apps ein](https://help.salesforce.com/s/articleView?id=005132365&type=1){target="_blank"}. Bestehende Benutzende, die eine Connected App auf Grundlage unserer Dokumentation eingerichtet haben, können entweder die Berechtigung „Deinstallierte Connected Apps genehmigen“ zum Profil des Marketo Sync-Benutzenden hinzufügen oder eine neue externe Client-App erstellen, wie unten beschrieben.

1. Klicken Sie in Salesforce auf das Zahnradsymbol und wählen Sie **Setup** aus.

   ![](assets/log-in-using-oauth-1.png)

1. Geben Sie in das Feld „Schnellsuche“ `App Manager` ein und wählen Sie dann **App Manager** aus.

   ![](assets/log-in-using-oauth-2.png)

1. Klicken Sie auf **Neue externe Client-Anwendung**.

   ![](assets/log-in-using-oauth-3.png)

1. Füllen Sie die Details unter _Grundlegende Informationen_ aus. _Verteilungsstatus_ auf **Lokal** setzen.

   ![](assets/log-in-using-oauth-4.png)

1. Erweitern Sie den Abschnitt **API (OAuth-Einstellungen aktivieren)** und aktivieren Sie das Kontrollkästchen **[!UICONTROL OAuth aktivieren]**. Geben Sie für _Callback-URL_ `https://app.marketo.com/salesforce/getSfdcOAuthTokensRedirect` ein. Select zeigt alle verfügbaren OAuth-Bereiche an und klickt auf den Pfeil, um sie hinzuzufügen.

   ![](assets/log-in-using-oauth-5.png)

1. Stellen Sie unter _Fluss-Aktivierung_ sicher, dass keine Felder ausgewählt sind.

   ![](assets/log-in-using-oauth-6.png)

1. Stellen Sie unter _Sicherheit_ sicher, dass nur **Geheimnis für Webserver-Fluss anfordern**, **Geheimnis für Aktualisierungs-Token-Fluss anfordern** und **Korrekturabzugsschlüssel für Code-Austausch anfordern (PKCE)…** ausgewählt sind.

   ![](assets/log-in-using-oauth-7.png)

1. Überspringen Sie die letzten vier Abschnitte und klicken Sie auf **Erstellen**.

   ![](assets/log-in-using-oauth-8.png)

1. Nachdem die neue externe Client-App erstellt wurde, wählen Sie die Registerkarte **Einstellungen** aus und erweitern Sie den Abschnitt **OAuth-Einstellungen**.

   ![](assets/log-in-using-oauth-9.png)

1. Klicken Sie auf die Schaltfläche **Consumer Key and Secret**, um eine neue Registerkarte zu öffnen. Kopieren Sie beide Nummern und speichern Sie sie (Sie benötigen sie später zur Verwendung in Marketo Engage).

   ![](assets/log-in-using-oauth-10.png)

## Einrichten von Marketo {#set-up-marketo}

>[!PREREQUISITES]
>
>* Der API-Zugriff muss für den Salesforce Sync-Benutzer aktiviert sein (wenn Sie Salesforce Professional Edition verwenden, ist dieser Zugriff standardmäßig nicht verfügbar. Wenden Sie sich an Ihren Salesforce-Kundenbetreuer).
>* Marketo Sync-Benutzer muss in Salesforce erstellt werden.
>* Popup-Blocker sind deaktiviert.
>* Die verbundene App wird erstellt und der [!UICONTROL Consumer Key] und das [!UICONTROL Consumer Secret] können verwendet werden.
>* Wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/de/support), um die folgenden Funktionen aktivieren zu lassen: OAuth für SFDC-Synchronisierung aktivieren, Geheime Daten für Aktualisierungstoken-Fluss erfordern und Korrekturabzugsschlüssel für Code Exchange (PKCE).

>[!CAUTION]
>
>Blenden Sie vor dem Klicken auf **[!UICONTROL Felder synchronisieren]** alle Felder aus, die Sie in Marketo nicht benötigen. Nachdem Sie auf Felder synchronisieren geklickt haben, werden alle Felder, die der Benutzer in SFDC sehen kann, in Marketo erstellt und können nicht gelöscht werden.

1. Klicken Sie im Marketo-Admin-Abschnitt auf **[!UICONTROL CRM]** und dann auf **[!UICONTROL Mit Salesforce synchronisieren]**.

   ![](assets/log-in-using-oauth-11.png)

1. Fügen Sie den Consumer Key und das Consumer Secret hinzu, die Sie zuvor aufgezeichnet haben, und klicken Sie auf und **[!UICONTROL Speichern]**.

   ![](assets/log-in-using-oauth-12.png)

1. Klicken Sie auf der Synchronisierungsseite für Marketo Salesforce auf die Schaltfläche **[!UICONTROL Mit Salesforce anmelden]**.

   ![](assets/log-in-using-oauth-13.png)

   >[!CAUTION]
   >
   >Wenn Sie Benutzername/Kennwort/Token-Felder sehen und nicht die Schaltfläche „Mit Salesforce anmelden“, ist Ihr Marketo-Abonnement für die Standardauthentifizierung aktiviert. Siehe [Einrichten von Marketo mit einfacher Authentifizierung](/help/marketo/product-docs/crm-sync/salesforce-sync/setup/enterprise-unlimited-edition/step-3-of-3-connect-marketo-and-salesforce-enterprise-unlimited.md){target="_blank"}. Sobald die Synchronisierung mit der Verwendung eines Satzes von Anmeldeinformationen beginnt, erfolgt kein Wechsel von Salesforce-Anmeldeinformationen oder -Abonnements. Um OAuth 2.0 für Ihre Salesforce-Authentifizierung einrichten zu lassen, wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}.

1. Es wird ein Popup mit der Salesforce-Anmeldeseite angezeigt. Geben Sie die Anmeldeinformationen für den &quot;Marketo Sync User“ ein und melden Sie sich an.

   ![](assets/log-in-using-oauth-14.png)

1. Geben Sie den Verifizierungs-Code ein, den Sie per E-Mail (von Salesforce gesendet) erhalten haben, und klicken Sie auf **[!UICONTROL Überprüfen]**.

   ![](assets/log-in-using-oauth-15.png)

1. Nach erfolgreicher Überprüfung wird die Zugriffsseite angezeigt, auf der der Zugriff angefordert wird. Klicken Sie auf **[!UICONTROL Zulassen]**.

   ![](assets/log-in-using-oauth-16.png)

1. In einigen Minuten wird in Marketo ein Popup angezeigt. Klicken Sie auf **[!UICONTROL Anmeldeinformationen bestätigen]**.

   ![](assets/log-in-using-oauth-17.png)

1. Klicken Sie nach Abschluss der Feldsynchronisierung auf **[!UICONTROL Salesforce-Synchronisierung starten]**.

   ![](assets/log-in-using-oauth-18.png)

1. Klicken Sie auf **[!UICONTROL Synchronisierung starten]**.

   ![](assets/log-in-using-oauth-19.png)

Die Synchronisierung zwischen Marketo und [!DNL Salesforce] wird jetzt ausgeführt.

![](assets/log-in-using-oauth-20.png)

>[!MORELIKETHIS]
>
>* [Schritt 1 von 3: Marketo-Felder zu Salesforce hinzufügen (Enterprise/Unlimited)](/help/marketo/product-docs/crm-sync/salesforce-sync/setup/enterprise-unlimited-edition/step-1-of-3-add-marketo-fields-to-salesforce-enterprise-unlimited.md){target="_blank"}
>* [Schritt 2 von 3: Erstellen eines Salesforce-Benutzers für Marketo (Enterprise/Unlimited)](/help/marketo/product-docs/crm-sync/salesforce-sync/setup/enterprise-unlimited-edition/step-2-of-3-create-a-salesforce-user-for-marketo-enterprise-unlimited.md){target="_blank"}
>* [Installieren des Marketo Sales Insight-Pakets in Salesforce AppExchange](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}
>* [Konfigurieren von Marketo Sales Insight in Salesforce Enterprise/Unlimited](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/configuration/configure-marketo-sales-insight-in-salesforce-enterprise-unlimited.md){target="_blank"}
