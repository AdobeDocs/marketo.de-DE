---
unique-page-id: 2360356
description: SAML 2.0 Single Sign-on aktivieren, damit Ihr Identitätsanbieter Benutzende für Marketo authentifiziert.
title: Hinzufügen von Single Sign-On zu einem Portal
exl-id: 72f96239-7252-4cbc-bbe1-84ac7ae7f92e
feature: Administration
TQID: https://experienceleague.adobe.com/-3bbSWs-yvF6QaXVzY5nJStkPqZtBttJu2EcDq5I3GE
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 4%
---
# Hinzufügen von Single Sign-On zu einem Portal {#add-single-sign-on-to-a-portal}

Wenn Sie über einen Verzeichnisdienst verfügen, der Benutzer authentifiziert, können Sie das einmalige Anmelden (SSO) bei Marketo zulassen. Marketo unterstützt diese Funktion mit [!DNL Security Assertion Markup Language] (SAML) Version 2.0 und höher.

Marketo fungiert als SAML Service Provider (SP) und ist zur Benutzerauthentifizierung auf einen externen Identitätsanbieter (External Identity Provider, ID) angewiesen.

Sobald SSO aktiviert ist, kann der IdP die Anmeldeinformationen eines Benutzers überprüfen. Wenn eine Benutzerin oder ein Benutzer die Marketo-Software verwenden möchte, sendet der IdP eine signierte SAML-Nachricht an Marketo und fungiert als SP. Diese Meldung bestätigt Marketo, dass der Benutzer berechtigt ist, die Marketo-Software zu verwenden.

>[!NOTE]
>
>**Admin-Berechtigungen erforderlich**

>[!IMPORTANT]
>
>Dies gilt **nicht** für Abonnements, die in Adobe Identity integriert wurden. Vorherige Einstellungen können angezeigt werden (aus der Zeit vor der IMS-Migration), sie gelten jedoch nicht mehr. Für Abonnements, die in Adobe Identity integriert sind, wird [Single Sign-On](https://helpx.adobe.com/de/enterprise/using/set-up-identity.html){target="_blank"} auf Adobe-Organisationsebene in Adobe Admin Console eingerichtet.

>[!NOTE]
>
>Sind Sie ein [!DNL Microsoft Azure]-Benutzer? Sehen Sie sich das [Integrations-Tutorial](https://learn.microsoft.com/en-us/entra/identity/saas-apps/marketo-tutorial){target="_blank"} an. Beachten Sie, dass es in Schritt 5c des Tutorials einen Tippfehler gibt. Relaisstatus festlegen auf `https://<munchkinid>.mktoweb.com`, **_nicht_** `https://<munchkinid>.marketo.com`.

## So senden Sie die Anfrage {#how-to-send-the-request}

* Senden der SSO-Anfrage, bei der es sich um eine SAML-Antwort handelt, an `https://login.marketo.com/saml/assertion/<your-munchkin-id>`
* als Zielgruppen-URL des SP. Verwenden von `http://saml.marketo.com/sp`
* Wenn Sie das SPNameQualifier-Attribut verwenden, legen Sie das NameID-Element für Subject auf `http://saml.marketo.com/sp` fest
* Wenn Sie mehrere Marketo-Abonnements mit demselben SSO-Provider verbinden, können Sie für jede Marketo-Untergruppe eindeutige SP-URLs im Format `http://saml.marketo.com/sp/<munchkin_id>` verwenden

>[!NOTE]
>
>Marketo unterstützt nur vom Identitätsanbieter initiierte (auch als „IdP-initiiert“ bezeichnet), bei denen der Benutzer zuerst die IdP-Anmeldeseite startet, sich authentifiziert und dann zu „Meine Marketo&quot; navigiert. Wenn Ihr Marketo-Abonnement in die Admin Console verschoben wurde, unterstützt Adobe Admin Console derzeit nur vom Dienstleister initiierte (auch als SP-initiiert bezeichnet). Möglicherweise wurde Ihr SSO-Erlebnis geändert.

## Weitere Hinweise {#additional-notes}

* **Synchronisierungszeit**: Bei einem neuen Benutzer dauert es etwa 10 Minuten, bis eine erste SSO-Anfrage verarbeitet wird.
* **Benutzerbereitstellung** - Benutzer werden manuell von Marketo bereitgestellt.
* **Autorisierung** - Benutzerberechtigungen werden in Marketo verwaltet.
* **OAuth-Unterstützung** - Marketo unterstützt derzeit nicht OAuth.
* **Automatische Benutzerausbreitung** - Wird auch als „Just-in-time-Bereitstellung“ bezeichnet. Dies ist der Fall, wenn die erste SAML-Anmeldung eines Benutzers den Benutzer in der Web-Anwendung erstellen kann, auf die er zugreift (z. B. Marketo), und keine manuelle Verwaltungsaktion erforderlich ist. Dies wird derzeit von Marketo nicht unterstützt.
* **Verschlüsselung** - Marketo unterstützt derzeit keine Verschlüsselung.

>[!NOTE]
>
>Stellen Sie vor dem Start Ihr Identity Provider-Zertifikat im X.509-Format und in den Erweiterungen .crt, .der oder .cer bereit.

## SAML-Einstellungen aktualisieren {#update-saml-settings}

SSO ist standardmäßig deaktiviert. Führen Sie diese Schritte aus, um SAML zu aktivieren und zu konfigurieren.

1. Klicken Sie in „Meine Marketo&quot; auf **[!UICONTROL Admin]**.

1. Klicken Sie auf **[!UICONTROL Einmaliges Anmelden]**.

   ![](assets/add-single-sign-on-to-a-portal-2.png)

   >[!NOTE]
   >
   >Wenn **[!UICONTROL Single Sign-On]** unter **[!UICONTROL Admin]** nicht angezeigt wird, wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}.

1. Klicken Sie im Abschnitt **[!UICONTROL SAML-Einstellungen]** auf **[!UICONTROL Bearbeiten]**.

   ![](assets/add-single-sign-on-to-a-portal-3.png)

1. Ändern Sie **[!UICONTROL SAML Single Sign-On]** in **[!UICONTROL Aktiviert]**.

   ![](assets/add-single-sign-on-to-a-portal-4.png)

1. Geben Sie Ihre **[!UICONTROL Aussteller-ID]**, **[!UICONTROL Entitäts-ID]** ein, wählen Sie den **[!UICONTROL Benutzer-ID-Speicherort]** aus und klicken Sie dann auf **[!UICONTROL Durchsuchen]**.

   ![](assets/add-single-sign-on-to-a-portal-5.png)

1. Select erstellt Ihre Datei mit dem **[!UICONTROL Identitätsanbieterzertifikat]**.

   ![](assets/add-single-sign-on-to-a-portal-6.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**.

   ![](assets/add-single-sign-on-to-a-portal-7.png)

## Aktualisieren der Einstellungen der Umleitungsseite {#update-redirect-page-settings}

1. Klicken Sie im Abschnitt **[!UICONTROL Umleitungsseiten]** auf **[!UICONTROL Bearbeiten]**.

   ![](assets/add-single-sign-on-to-a-portal-8.png)

   >[!NOTE]
   >
   >Kunden, die eine universelle ID zusammen mit SSO verwenden, müssen im Feld **[!UICONTROL Anmelde-URL]** die Anmelde-URL des Identitätsanbieters eingeben.

1. Geben Sie eine **[!UICONTROL Abmelde-URL]** ein. Dies ist die URL, zu der der Benutzer weitergeleitet werden soll, wenn er sich von Marketo abmeldet.

   ![](assets/add-single-sign-on-to-a-portal-9.png)

1. Geben Sie eine **[!UICONTROL Fehler-URL]** ein. Dies ist die URL, zu der der Benutzer weitergeleitet werden soll, falls die Anmeldung bei Marketo fehlschlägt. Klicken Sie auf **[!UICONTROL Speichern]**.

   ![](assets/add-single-sign-on-to-a-portal-10.png)

   >[!NOTE]
   >
   >Beide Seiten müssen öffentlich verfügbar sein.

>[!MORELIKETHIS]
>
>* [Benutzeranmeldung auf SSO beschränken](/help/marketo/product-docs/administration/additional-integrations/restrict-user-login-to-sso-only.md){target="_blank"}
>* [Einladen von Marketo-Benutzern zu zwei Instanzen mit universeller ID](https://nation.marketo.com/t5/Knowledgebase/Inviting-Marketo-Users-to-Two-Instances-with-Universal-ID-UID/ta-p/251122){target="_blank"}
