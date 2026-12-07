---
title: '2022'
description: 2022 - Marketo-Dokumente - Produktdokumentation
feature: Release Information
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
  - id: f71e690b-4480-4b67-9ef5-88f42f9cdfdb
    internal-label: Resources
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
  - id: efc9a24a-a6a4-449d-a3e6-44f6c74dfd46
    internal-label: Adobe Identity Management
  - id: af97ce94-35fa-4fa9-b85a-46b752ac4028
    internal-label: Release information
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: f3418961b6e4611317b38dcd54a76871e9f2560d
workflow-type: tm+mt
source-wordcount: '4311'
ht-degree: 7%
---
# 2022

## Januar 2022 {#january}

Die folgenden Funktionen sind in der Version vom Januar 2022 enthalten. Überprüfen Sie Ihre Adobe Marketo Engage-Edition auf die Verfügbarkeit der Funktionen.

>[!AVAILABILITY]
>
>Mit einem Stern (![star](assets/yellow-star.png) gekennzeichnete Funktionen sind kostenpflichtige Add-ons. Wenden Sie sich an Ihre Marketo Engage-Ansprechperson, um mehr zu erfahren.

**_Vierteljährliche Versionen_**

Die folgenden Funktionen werden ab dem **. Januar 21, 2022** veröffentlicht, wobei in den folgenden Wochen für jede Funktion ein schrittweiser Rollout durchgeführt wird (sofern nicht anders angegeben).

## Erlebnis der nächsten Generation

* **Aktualisierter Screens im Erlebnis der nächsten Generation**: Wir stellen zusätzliche, aktualisierte Bildschirme im Erlebnis der nächsten Generation bereit, die aktualisierte Design- und Benutzerfreundlichkeitsverbesserungen bieten, die über den Umschalter zugänglich sind:

  * Asset-Details für Landingpages in [!UICONTROL Design Studio]
  * Details zu Landingpage-Assets in [!UICONTROL Marketing-Aktivitäten]

## [!DNL Microsoft Dynamics]-Integration {#microsoft-dynamics-integration}

* **Synchronisierung des Feldtyps für Mehrfachauswahl-Optionssätze allgemein verfügbar**: Synchronisieren Sie den Feldtyp für Mehrfachauswahl-Optionssätze von [!DNL Microsoft Dynamics], um ihn in Smart-Listen und Smart-Kampagnen für eine detailliertere Zielgruppenbestimmung zu nutzen. Beispiele sind: Themen/Produkte, die von Interesse sind, bevorzugte Kommunikationsformen und mehr. Diese neue Synchronisierung ist für [!DNL Microsoft Dynamics] Version 9.x (einschließlich Dynamics 365 Online) verfügbar.

* **Server-zu-Server-Authentifizierung für[!DNL Microsoft Dynamics 365 Online]**: Zur Erhöhung der Sicherheit unterstützen wir jetzt Server-zu-Server (S2S) als zusätzlichen Authentifizierungsmodus für den Marketo Engage-Synchronisierungsbenutzer in Azure Active Directory für den nicht interaktiven Zugriff auf [!DNL Microsoft Dynamics 365 Online]. Auf diese Weise können Sie die Multi-Faktor-Authentifizierung verwenden, da alle Authentifizierungen und Anmeldungen auf OAuth basieren (nur Client-ID und Client-Geheimnis).

>[!NOTE]
>
>Der S2S-Modus basiert auf dem Anwendungsbenutzer und nicht auf dem lizenzierten Benutzer, wodurch die Verwendung einer zusätzlichen Lizenz eingespart wird.

## Administration {#administration}

* **[Formularvalidierungsregeln](/help/marketo/product-docs/administration/settings/global-form-validation-rules.md)**: Pflegen Sie den Zustand Ihrer Datenbank, indem Sie problematische oder unerwünschte E-Mail-Domains am Senden von Marketo Engage-Formularen hindern. Im Bedienfeld Globale Formularvalidierungsregel können Admins eine Blockierungsliste definieren oder eine vordefinierte Liste kostenloser Verbraucher-Domains aktivieren, die aus Formularen blockiert werden sollen.

* **[Kopfzeilensicherheit für Landingpages](/help/marketo/product-docs/administration/settings/landing-page-headers.md)**: Administratoren können die Kopfzeilen „Strict Transport Security“ und „X-Frame Options“ auf ihren Landingpage-Domains verwalten, um strenge Sicherheitsanforderungen durchzusetzen.

**_Veröffentlichung im gesamten Quartal_**

Die folgenden Funktionen befinden sich in einem nicht vierteljährlichen Zyklus und werden in den kommenden Monaten veröffentlicht.

## AEP Marketo Engage-Ziel-Connector - Erstellen neuer Leads {#aep-marketo-engage-destination-connector}

Marketo Engage-Kunden, die auch die Adobe Experience Platform (AEP) verwenden, können ihre Datenbank optimieren, indem sie neue Personendatensätze von AEP über den AEP-Ziel-Connector per Push in Marketo Engage übertragen. Beim Senden von Zielgruppensegmenten von AEP an Marketo Engage können Personen innerhalb des Segments, die noch nicht in Ihrer Marketo Engage-Datenbank [&#x200B; vorhanden sind, automatisch hinzugefügt werden](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/static-lists/push-an-adobe-experience-platform-segment-to-a-marketo-static-list.md).

## [!DNL Sales Insight]

![(Stern)](assets/yellow-star.png)

**[!DNL Sales Insight]für [!DNL Salesforce] CRM**

* **Spalte vom neuen Typ für [!UICONTROL Beste Wetten]**: Verkäufer erhalten schnellere Einblicke mit einer neuen Spalte mit der Bezeichnung „Typ“, um auf der Seite [!UICONTROL Beste Wetten] zwischen Leads und Kontakten zu unterscheiden.

* **[!DNL Salesforce]Platform-API-Aktualisierung**: Als Reaktion auf die [!DNL Salesforce] Einstellung der [!DNL Salesforce] Platform-API-Versionen 21.0 bis 30.0 wurde das [!DNL Sales Insight]-Paket mit den neuesten APIs aktualisiert.

* **Aktualisiertes Branding**: Alle [!DNL Sales Insight] Seiten werden aktualisiert, um sie an das Adobe-Branding anzupassen.

**[!DNL Sales Insight]for[!DNL Microsoft Dynamics]**

* **Aktualisiertes Konto-Layout**: Verkäufer können sich einen Überblick über die wichtigsten Aktivitäten verschaffen, z. B. E-Mail-Aktivitäten, Web-Aktivitäten, interessante Momente und Bewertungsänderungen für alle Kontakte innerhalb eines Kontos.

## [!DNL Sales Connect]

![(Stern)](assets/yellow-star.png)

* **Anrufergebnisse und -gründe**: Verstehen und verfolgen Sie die ausgehenden Bemühungen Ihrer Vertriebsteams detaillierter mit neuen, vollständig anpassbaren Anrufergebnis- und Anrufgrund-Optionen. Zusätzlich zu diesen neuen Feldern führen wir eine neue Governance ein, um die Auswahl der Anrufgründe und -ergebnisse zu erzwingen, während die Verkäufer Anrufe tätigen, eine neue Governance, um Anrufgründe und -ergebnisse zu aktivieren oder zu deaktivieren, und ein neues benutzerdefiniertes Feld für Anrufgrund und Anrufergebnis [!DNL Salesforce]-Aktivität zum Protokollieren von Daten in [!DNL Salesforce]. [Klicken Sie hier](https://nation.marketo.com/t5/product-blogs/sales-connect-enhancements-to-call-outcomes-q1-22-release/ba-p/319812), um mehr zu erfahren.

* Anpassung der **[!DNL Salesforce]-Aktivitätsdetails**: Erfassen Sie mehr Daten zu Verkaufsaktivitäten und Aufgaben in [!DNL Salesforce], indem Sie anpassen, welche Informationen zum Aufgabenbetrefffeld [!DNL Salesforce] hinzugefügt werden, wenn eine Verkaufsaktivität von [!DNL Sales Connect] an [!DNL Salesforce] protokolliert wird. [Klicken Sie hier](https://nation.marketo.com/t5/product-blogs/sales-connect-enahncements-to-activity-logging-to-salesforce-q1/ba-p/319819), um mehr zu erfahren.

## Ankündigungen

* **Einstellung von Marketo Sky**: Im März wird Marketo Sky nicht mehr verfügbar sein, da wir unsere Ressourcen auf die Bereitstellung des Benutzererlebnisses der nächsten Generation konzentrieren. Im Bestreben, den Zugriff auf Funktionen aufrechtzuerhalten, die heute ausschließlich Marketo Sky zur Verfügung stehen, haben wir im März Asset-Ablauf und Smart Campaign Priority Override in das Mainstream-Erlebnis integriert. [Klicken Sie hier](https://nation.marketo.com/t5/the-modern-ux/marketo-sky-deprecation-notice/ba-p/320115#M33), um mehr zu erfahren.

* Einstellung von **Formular-Endpunkten**: Nicht unterstützte programmgesteuerte Formular-POSTs an den Endpunkt „leadCapture/save2“ werden von Marketo Engage Forms abgelehnt. [Klicken Sie hier](https://nation.marketo.com/t5/product-documents/updated-october-2021-upcoming-changes-to-the-marketo-engage-form/ta-p/306631), um mehr zu erfahren.

* **Anmelden im Dialogfeld „Benutzer einladen“**: Im März wird die vorhandene optionale Funktion „Anmelden im Dialogfeld „Benutzer einladen“ eingestellt. Die Funktion &quot;[!UICONTROL Anmelden beim Dialogfeld „Benutzer einladen]&quot; wird durch die Funktion der universellen ID überschrieben, die für die bevorstehende Adobe Identity Management-Systemintegration erforderlich ist und im August 2021 für alle Abonnements aktiviert wurde. Aufgrund der Einstellung erzwingt Marketo Engage, dass pro E-Mail-Adresse innerhalb eines Abonnements nur ein Benutzer zugeordnet werden muss.

**Marketo Engage-Domains - [!DNL Sales Insight]-Konfiguration**: Für Marketo Engage-Domains, für die kein SSL-Zertifikat bereitgestellt wurde, und https:// schlagen Aufrufe mit einem SSL-Handshake-Fehler fehl. Daher werden diese Domains eingestellt. Daher kann es bei [!DNL Sales Insight] Benutzern mit einer älteren Konfiguration, die auf eine dieser Domains verweist, zu Hinweisfehlern im System auf ihrer Lead-, Kontakt-, Konto-, Opportunity-Bedienfelder- oder Marketo Global-Seite kommen. Es wird empfohlen, die [Marketo Engage-Konfiguration](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/configuration/configure-marketo-sales-insight-in-salesforce-enterprise-unlimited.md) in [!DNL Salesforce] zu aktualisieren, wenn dieser Fehler auftritt. Sie müssen nur die Marketo Engage-Anmeldeinformationen aktualisieren, die im Abschnitt &quot;[!DNL Marketo Sales Insight] Config“ des Dokuments hervorgehoben sind.

**_Webinar zur Produktversion_**

[Webinar zur Marketo Engage-Version Januar 2022](https://engage.marketo.com/2022_January_Release_Webinar_DemandPage.html)

## März 2022 {#march}

Die folgenden Funktionen sind in der Version vom 22. März enthalten. Überprüfen Sie Ihre Adobe Marketo Engage-Edition auf die Verfügbarkeit der Funktionen.

>[!AVAILABILITY]
>
>Mit einem Stern (![star](assets/yellow-star.png) gekennzeichnete Funktionen sind kostenpflichtige Add-ons. Wenden Sie sich an Ihre Marketo Engage-Ansprechperson, um mehr zu erfahren.

**_Vierteljährliche Versionen_**

Die folgenden Funktionen werden ab dem **11. März 2022** veröffentlicht, wobei in den folgenden Wochen für jede Funktion ein schrittweiser Rollout durchgeführt wird (sofern nicht anders angegeben).

## Kanalübergreifende Orchestrierung

* **[!DNL Dynamic Chat]**: Maximieren Sie jede Gelegenheit auf Ihrer Website, indem Sie sowohl Leads als auch Konten mit proaktiven, ansprechenden und 1:1-personalisierten Konversationen ansprechen. Mit [Dynamic Chat](/help/marketo/product-docs/demand-generation/dynamic-chat/dynamic-chat-overview.md){target="_blank"} können Marketo Engage-Benutzer Chat als wichtigen Teil integrierter kanalübergreifender Erlebnisse für B2B-Marketing- und -Verkaufs-Anwendungsfälle nutzen. Zu den Funktionen gehören: die Möglichkeit, Meetings direkt im Chat zu buchen, Lead-Routing, Starter-Vorlagen, Erstellung von Konversationen per Drag-and-Drop und vieles mehr. Dynamic Chat ist in allen Marketo Engage-Paketen enthalten und wird in diesem Jahr für alle Marketo Engage-Benutzer eingeführt.

* **Verbesserung der Filterung von E-Mail-Bot-Aktivitäten**: Als Erweiterung der zuvor veröffentlichten Funktion [Filterung von E-Mail-Bot-Aktivitäten](/help/marketo/product-docs/administration/email-setup/filtering-email-bot-activity.md){target="_blank"} können Sie sich jetzt für die Protokollierung von Aktivitäten anmelden, die als Bots identifiziert werden. Anschließend können Sie Aktionen filtern und mit Triggern versehen, die auf Aktivitäten basieren, die als von Bots ausgeführt identifiziert wurden.

## Erlebnis der nächsten Generation

* **Aktualisierter Screens im Erlebnis der nächsten Generation**: Wir stellen zusätzliche, aktualisierte Bildschirme im Erlebnis der nächsten Generation bereit, die aktualisierte Design- und Benutzerfreundlichkeitsverbesserungen bieten, die über den Umschalter zugänglich sind:

  * Formularlistenansicht in [!UICONTROL Design Studio] (einschließlich neuer Massenaktionen)

* **Workflow-Update für das Programm importieren**: Der Workflow für das Programm importieren wird in der nächsten Generation mit einem aktualisierten Design und Verbesserungen der Benutzerfreundlichkeit bereitgestellt. Dies ist eine automatische Änderung ohne Umschalter.

* **Admin Control für den Experience-Umschalter der nächsten Generation**: Verwalten Sie den Rollout des Erlebnisses der nächsten Generation auf eine Weise, die für Ihre Benutzer funktioniert, mit der Möglichkeit für Administratoren, auszuwählen, welche Benutzertypen auf den Umschalter zugreifen können.

## Experience Automation

* **Self-Service-Flussschritte (Beta)**: Erweitern Sie die Konnektivität zwischen Marketo Engage und dem Rest Ihres Stacks mit der Möglichkeit, benutzerdefinierte Flussschritte für die Verwendung in Smart-Kampagnen zu erstellen. Sowohl Marketo-Benutzer als auch -Partner können diese Funktion nutzen, um die Verwendung externer Web-Services in Batch- und ausführbaren Kampagnen zu ermöglichen - im Gegensatz zu Webhooks, die nur in Trigger-Kampagnen verwendet werden können.

* **Ablauf von Assets**: Behalten Sie die Kontrolle über Ihre zeitkritischen Assets und Kampagnen bei und haben Sie die Möglichkeit, ihre automatische Deaktivierung zu einem bestimmten Datum und zu einer bestimmten Uhrzeit in der klassischen Benutzererfahrung zu planen.

* **Smart Campaign Priority Override**: Stellen Sie sicher, dass Smart Trigger-Kampagnen mit hoher Priorität so schnell wie möglich ausgeführt werden, mit der Möglichkeit, die standardmäßige Kampagnenprioritätsrangfolge zu überschreiben. Trigger-Smart-Kampagnen mit niedrigerer Priorität können auch niedriger priorisiert werden, um Verarbeitungsressourcen für andere Aufgaben mit hoher Priorität freizugeben.

## API-Verbesserungen

* **Zurück Offenen Tracking-Status von E-Mails deaktivieren**: Ermöglicht das Lesen des Offen-Tracking-Status von E-Mails über die API
* **Betreffzeilen mit dynamischen Inhalten aus E-Mail abrufen**: Ermöglicht es Marketing-Experten, Analysen dynamischer Betreffzeilen in BI-Tools durchzuführen
* **Benutzerdefinierte CRUD-Felder für Programmteilnehmer**: Ermöglicht Marketern die programmgesteuerte Erstellung benutzerdefinierter Felder für Programmteilnehmer
* **Massenexport benutzerdefinierter Objekte aktualisiertAt-Filter**: Ermöglicht Marketern die programmgesteuerte Synchronisierung benutzerdefinierter Objekte
* **Headstart-Einstellung für E-Mail-Programme verfügbar machen**: Ermöglicht es Marketing-Experten, E-Mail-Programme mit Headstart über die API zu konfigurieren
* **Aktualisierung von selektiven Programm-Tags**: Ermöglicht es Marketing-Experten, selektive Tag-Aktualisierungen zu pushen, ohne alle Tags gleichzeitig zu pushen
* **Ergebnisfeld für die Massenaktivität-Extraktion**: Ermöglicht es Marketing-Experten, zu identifizieren, welche Aktivitäten übersprungen wurden oder fehlgeschlagen sind

**_Veröffentlichung im gesamten Quartal_**

Die folgenden Funktionen befinden sich in einem nicht vierteljährlichen Zyklus und werden in den kommenden Monaten veröffentlicht.

## [!DNL Bizible] {#bizible}

![(Stern)](assets/yellow-star.png)

* **BI-Vorlagen**: [!DNL Bizible] bieten jetzt herunterladbare, grundlegende Reporting-Artefakte und Beispielberichte für Tableau und Power BI, um eine schnelle Entwicklung benutzerdefinierter Berichte zu ermöglichen, die auf Ihre spezifischen Geschäftsanforderungen zugeschnitten sind.

## [!DNL Sales Connect]

![(Stern)](assets/yellow-star.png)

* **Drosselung der E-Mail-Verbindung (GA)**: Mit der Drosselung der E-Mail-Verbindung können [!DNL Sales Connect]-Admins die Versandrate von E-Mails konfigurieren, wenn Gmail oder [!DNL Exchange] als Versandkanal verwendet wird, sodass die Rate, mit der E-Mails an den Versandkanalanbieter übergeben werden, die erzwungenen Grenzwerte nicht überschreitet.

## Ankündigungen

* **Einstellung von Marketo Sky**: Im März wird Marketo Sky nicht mehr verfügbar sein, da wir unsere Ressourcen auf die Bereitstellung des Benutzererlebnisses der nächsten Generation konzentrieren. Im Bestreben, den Zugriff auf Funktionen aufrechtzuerhalten, die derzeit nur Marketo Sky zur Verfügung stehen, bringen wir Asset-Ablauf und Smart Campaign Priority Override in die klassische Version ein. [Klicken Sie hier](https://nation.marketo.com/t5/the-modern-ux/marketo-sky-deprecation-notice/ba-p/320115#M33), um mehr zu erfahren.

**_Webinar zur Produktversion_**

[Webinar zur Marketo Engage-Version vom März und Mai 2022](https://engage.marketo.com/2022_March_May_Release_Webinar_DemandPage.html){target="_blank"}

## Mai 2022 {#may}

Im Folgenden finden Sie alle Funktionen, die in der Version vom Mai 2022 enthalten sind. Überprüfen Sie Ihre Adobe Marketo Engage-Edition auf die Verfügbarkeit der Funktionen.

>[!AVAILABILITY]
>
>Mit einem Stern (![star](assets/yellow-star.png) gekennzeichnete Funktionen sind kostenpflichtige Add-ons. Wenden Sie sich an Ihre Marketo Engage-Ansprechperson, um mehr zu erfahren.

**_Vierteljährliche Versionen_**

Die folgenden Funktionen werden ab dem **6. Mai 2022** veröffentlicht, wobei die verbleibenden Funktionen über die folgenden Wochen schrittweise bereitgestellt werden (sofern nicht anders angegeben).

## Native CRM-Integration {#native-crm-integration}

**[Native Veeva CRM-Integration](/help/marketo/product-docs/crm-sync/veeva-crm-sync/understanding-the-veeva-crm-sync.md){target="_blank"} (begrenzte Verfügbarkeit)**: Verbessern Sie die Interaktion mit medizinischem Fachpersonal, indem Sie die Aktivität zwischen Veeva CRM und Marketo Engage über die native Integration synchronisieren. Diese Integration ermöglicht es Marketing-Experten, personalisiertere und nahtlosere Cross-Channel-Erlebnisse für medizinisches Fachpersonal zu erstellen. Wenden Sie sich an Ihren Customer Success Manager, wenn Sie an einer Teilnahme interessiert sind.

## Kanalübergreifende Orchestrierung

**Chatbot-Ereignisse für[!DNL Dynamic Chat]**: Verwenden Sie detailliertere Verhaltensdaten für Web-Besucher wie die Zeit auf der Seite, die Zeit auf der Site und den Seitenscrollprozentsatz, um zu definieren, wann ein Chat-Dialogfeld angezeigt werden soll.

**PDF Embed für[!DNL Dynamic Chat]**: Erhöhen Sie die Interaktion und geben Sie aussagekräftige Inhalte frei, indem Sie PDFs in Chat-Dialoge einbetten und die Inhaltsleistung durch Aktivitäts-Tracking messen.

**Erweiterte Sprachunterstützung für[!DNL Dynamic Chat]**: Die Benutzeroberfläche von [!DNL Dynamic Chat] ist jetzt auch auf Französisch, Deutsch, Japanisch, Portugiesisch und Spanisch verfügbar. Chatdialoge können auch in diesen Sprachen konfiguriert werden.

**URLs für[!DNL Dynamic Chat]** ausschließen: Steuern Sie, welche Ihrer Web-Seiten [!DNL Dynamic Chat] auf angezeigt wird, und haben Sie die Möglichkeit, bestimmte URLs von den Targeting-Kriterien auszuschließen.

**[Verbesserungen bei der Filterung von E-Mail-Bot-Aktivitäten](/help/marketo/product-docs/administration/email-setup/filtering-email-bot-activity.md){target="_blank"}**: Schützen Sie weiterhin die Integrität Ihrer Datenbank, indem Sie zusätzlich zur bestehenden IAB-Liste zur Identifizierung von Übereinstimmungen das Verhalten von Bots anhand von Benutzeragenten oder IPs mit ausgeblendeten Links und Übereinstimmungsmustern identifizieren können. Zeigen Sie einen Bot-Aktivitätsstatus an, der Ihnen Aufschluss über die Anzahl der für jeden Typ identifizierten Bot-Aktivitäten gibt.

**[STS-Kopfzeile für E-Mail-Tracking-Links](/help/marketo/product-docs/administration/settings/email-tracking-link-headers.md){target="_blank"}**: Erfüllen Sie die Best Practices für die Sicherheit mit der Möglichkeit, sichere Transport-Security-Kopfzeilen anzuwenden, um sicherzustellen, dass der Traffic zu verfolgten Links immer sicher ist.

## Erlebnis der nächsten Generation

**Standardmäßiger Umschalter für das Erlebnis der nächsten Generation**: Der Umschalter wird auf allen Bildschirmen, auf denen er verfügbar ist, standardmäßig auf das neue Erlebnis umgeschaltet, sodass Benutzende die aktualisierten Designs und Verbesserungen der Benutzerfreundlichkeit leichter entdecken können.

**Aktualisierter Bildschirm für das Erlebnis der nächsten Generation**:

Wir stellen die Detailansicht der E-Mail-Vorlage in [!UICONTROL Design Studio] im Erlebnis der nächsten Generation bereit und bieten ein aktualisiertes Design und Verbesserungen der Benutzerfreundlichkeit, auf die über den Umschalter zugegriffen werden kann.

## Experience Automation

**Self-Service-Flussschritte (Fortsetzung der Beta-Phase)**: Erweitern Sie die Konnektivität zwischen Marketo Engage und dem Rest Ihres Stacks mit der Möglichkeit, benutzerdefinierte Flussschritte für die Verwendung in Smart Campaign zu erstellen. Sowohl Marketo Engage-Benutzende als auch -Partner können diese Funktion nutzen, um die Verwendung externer Web-Services in Trigger-, Batch- und ausführbaren Kampagnen zu ermöglichen (im Gegensatz zu Webhooks, die nur in Trigger-Kampagnen verwendet werden können).

## API-Verbesserungen

* **Erweiterter API-Zugriff für CRM-fähige Abonnements**: Wir erweitern den API-Zugriff für Abonnements, bei denen die CRM-Synchronisierung aktiviert ist, damit Benutzende Unternehmen, Chancen und Vertriebspersonen aus Marketo Engage abrufen können.
* **Unterstützung für „ausgeblendete“ Datentypen in Forms**: Ermöglicht die Verwaltung ausgeblendeter Formularfelder über die API.
* **Unterstützung mehrerer Vergleichswerte für isNot Form über Regeln**: Verwalten Sie die Sichtbarkeit von Formularfeldern, je nachdem, ob der Wert eines anderen Felds nicht einer der Werte in einer bestimmten Liste ist.
* **Die Einstellung von Anzeige- und gesendeten Werten in Select-Listen separat zulassen**: Legen Sie den Anzeigewert und den gesendeten Wert in einem Feld separat fest. Beispiel: Den Namen eines Hotels anzeigen, aber eine interne ID an das Backend senden.
* **Einstellung von „Öffnungs-Tracking deaktivieren“ bei Erstellungs- oder Aktualisierungs-E-Mail zulassen**: E-Mail mit deaktiviertem Öffnungs-Tracking erstellen.

## Ankündigungen

**E-Mail-Überprüfung und Eindeutigkeit**: Ab April beginnt der Rollout der E-Mail-Überprüfung. Ab diesem Zeitpunkt müssen die E-Mail-Adressen der Marketo Engage-Benutzer überprüft und eindeutig sein (dies gilt nicht für Benutzer, die nur APIs nutzen). Für authentifizierte Directory Service-Benutzer werden ihre E-Mails automatisch verifiziert, wenn ihr Abonnement mit E-Mail-Verifizierung aktiviert wird.

Die E-Mail-Bestätigung für Abonnements, die die Funktion &quot;[!UICONTROL Anmelden beim Dialogfeld „Benutzer einladen]&quot; verwenden oder bei denen eine einzelne E-Mail mit mehreren Benutzern verknüpft ist, fällt mit der Mai-Version zusammen. Abonnements, bei denen eine einzelne E-Mail mit mehreren Benutzern verknüpft ist, werden mit der E-Mail-Überprüfung aktiviert und erfordern, dass diese Benutzer den Konflikt lösen und pro Benutzer eine eindeutige E-Mail verwenden. Wenn die Funktion „Benutzer anmelden“ im Dialogfeld „Benutzer einladen“ aktiviert ist, müssen Benutzer, die über diese Funktion eingeladen werden, über eine eindeutige E-Mail-Adresse verfügen. Für Benutzer, die nur über eine API eingeladen werden, muss die E-Mail-Adresse nicht eindeutig sein.

**Verhaltensänderung bei Archivordnern**: Mit dieser Version ist die Möglichkeit, neue Assets in Archivordnern zu erstellen, nicht mehr über die Kontextmenüs der Baumstruktur verfügbar. Menüoptionen zum Erstellen neuer Assets werden für alle Assets ausgeblendet. [Weitere Informationen finden Sie hier](https://nation.marketo.com/t5/product-discussions/archive-folder-change-in-may-2022-release/m-p/324369#M183235){target="_blank"}.

**_Webinar zur Produktversion_**

[Webinar zur Marketo Engage-Version vom März und Mai 2022](https://engage.marketo.com/2022_March_May_Release_Webinar_DemandPage.html){target="_blank"}

## Juni 2022 {#june}

Im Folgenden finden Sie alle Funktionen, die in der Version vom Juni 2022 enthalten sind. Überprüfen Sie Ihre Adobe Marketo Engage-Edition auf die Verfügbarkeit der Funktionen.

>[!AVAILABILITY]
>
>Mit einem Stern (![star](assets/yellow-star.png) gekennzeichnete Funktionen sind kostenpflichtige Add-ons. Wenden Sie sich an Ihre(n) Marketo Engage-Ansprechpartner(in), um mehr zu erfahren.

Die folgenden Funktionen werden ab dem **24. Juni 2022** veröffentlicht, wobei die verbleibenden Funktionen über die folgenden Wochen schrittweise bereitgestellt werden (sofern nicht anders angegeben).

## Marketing-Datenumgebung

* **Felder vom Typ „CreatedAt/UpdatedAt“ für benutzerdefinierte Objekte verfügbar machen**: Ermöglicht es Ihnen, diese Felder im Bildschirm „Personendetails“ zu überprüfen, um zusätzliche insight zu erhalten.

## Kanalübergreifende Orchestrierung

* **Verbesserte Benutzerfreundlichkeit für Stream Designer für[!DNL Dynamic Chat]**: Fügen Sie Karten direkt von der Arbeitsfläche des Stream Designer hinzu, ohne dass Sie sie per Drag-and-Drop verschieben müssen. Die Benutzeroberfläche von [!DNL Dynamic Chat] wurde ebenfalls verbessert, um eine bessere Sichtbarkeit des Inhalts in einzelnen Karten zu ermöglichen.

* **Erweiterte Terminrouting-Regeln für[!DNL Dynamic Chat]**: [!DNL Dynamic Chat] bietet mehr Optionen für das gezielte Terminrouting. Geben Sie an, welche Agententermine auf der Grundlage von Marketo Engage-Attributen weitergeleitet werden sollen, um sicherzustellen, dass Leads an die entsprechenden Agenten weitergeleitet werden.

* **Erweiterte Dialogfeldberichte für[!DNL Dynamic Chat]**: Zeigen Sie die Leistung Ihrer [!DNL Dynamic Chat] Kampagnen mit völlig neuen Datenvisualisierungen für Interaktions- und Konversionsmetriken detaillierter an.

* **Synchronisierung von nicht verwendeten Marketo Engage-Attributen für[!DNL Dynamic Chat]** aufheben: Heben Sie die Synchronisierung von nicht verwendeten Marketo Engage-Attributen mit Ihrem [!DNL Dynamic Chat]-Abonnement auf, wodurch die Datenbereinigung erleichtert wird und alternative Attribute nach Bedarf synchronisiert werden können.

## Erlebnis der nächsten Generation

**Neue Umschalter-Ansichten**: Die folgenden Ansichten sind jetzt in der nächsten Generation verfügbar:

* [E-Mail-Detailansicht](https://experienceleague.adobe.com/de/docs/marketo/using/home){target="_blank"}
* [E-Mail-Listenansicht](https://experienceleague.adobe.com/de/docs/marketo/using/home){target="_blank"}

## Experience Automation

* **Ausschlüsse für globale Formularfeldvalidierungsregeln**: Schließen Sie bestimmte Formulare von globalen Formularvalidierungsregeln aus, damit Abonnementzentren und andere geschäftskritische Workflows alle Werte akzeptieren können.

* **Self-Service-Flussschritte**: Erweitern Sie die Konnektivität zwischen Marketo Engage und dem Rest Ihres Stacks mit der Möglichkeit, benutzerdefinierte Flussschritte für die Verwendung in Smart-Kampagnen zu erstellen. Sowohl Marketo Engage-Benutzer als auch -Partner können diese Funktion nutzen, um die Verwendung externer Web-Services in Trigger-, Batch- und ausführbaren Kampagnen zu ermöglichen. Im Gegensatz zu Webhooks, die nur in Trigger-Kampagnen verwendet werden können.

* **Agnostisches Linktracking für das Munchkin-Protokoll**: Erweitern Sie die Unterstützung für das Tracking von `tel` und `mailto` Links mit Munchkin, um erweiterte Webverhaltensweisen zu verfolgen.

* **Zusätzliche HTTP-Methoden für Webhooks**: Geben Sie PUT, PATCH und DELETE als Anfragetypen an, um mit Web-Services zu interagieren.

## [!DNL Sales Insight]

![(Stern)](assets/yellow-star.png)

* **[!DNL Sales Insight]Berechtigungssatz in[!DNL Salesforce]**: Administratoren können über den Berechtigungssatz der Marketo-App, der Teil des [!DNL Sales Insight]-[!DNL Salesforce]-Pakets ist, [!DNL Sales Insight] Zugriff auf eine begrenzte Anzahl von Personen auf Benutzerebene statt auf Profilebene gewähren.

* **Aktualisierung meiner Marketo-Kachel - [!DNL Sales Insight] Aktionen**: Marketo-Administratoren (und von ihnen benannte Benutzer) können jetzt über eine neue Kachel [!DNL Sales Insight] Aktionen auf der Seite „Meine Marketo&quot; schnell zu ihrer [!DNL Sales Insight]-Aktionsinstanz navigieren.

## [!DNL Sales Connect]

![(Stern)](assets/yellow-star.png)

* **[!DNL Salesforce]-API-Update**: Mit der [!DNL Salesforce]-Version vom Sommer 22 werden ältere API-Versionen 21-30 von [!DNL Salesforce] nicht mehr unterstützt. Mit dieser Marketo Engage-Version wurden alle [!DNL Sales Connect] Anfragen, die ältere API-Versionen verwenden, so aktualisiert, dass sie innerhalb einer unterstützten Version bleiben. Ausführliche Informationen zu [!DNL Salesforce] API-Pensionsplänen finden Sie [hier](https://help.salesforce.com/s/articleView?language=en_US&type=1&id=000354473){target="_blank"}.

## API-Verbesserungen

* **Neue Filterfunktionen für die API zum Extrahieren von Massenprogrammmitgliedern**: Filtern nach Programmmitgliedschaftsstatus, updatedAt, Kadenz oder erschöpftem Inhalt, um den extrahierten Datensatz zu verfeinern.

* **Verbesserung bei der API für die Massenprogrammextraktion**: Geben Sie während der Auftragserstellung bis zu 10 Programme an, um den Durchsatz zu verbessern.

## Ankündigungen

* **Einstellung von Forms - Forms 1.0, Lead-Erfassungs-/Speicherendpunkt und No-Script-Versionen von Formularen**: Die Unterstützung für Forms 1.0-Assets wird bis Oktober 2022 vollständig aus Marketo Engage entfernt. Alle vorhandenen Forms 1.0-Assets funktionieren nicht mehr. Marketo Engage-Formulare erfordern, dass JavaScript auf Landingpages und Websites geladen wird.

**_Webinar zur Produktversion_**

[Webinar zur Marketo Engage-Version Juni und August 2022](https://engage.marketo.com/2022_June_August_Release_Webinar_OnDemandPage.html){target="_blank"}

## August 2022 {#august}

Unten finden Sie alle Funktionen, die in der Version vom 22. August enthalten sind. Überprüfen Sie Ihre Adobe Marketo Engage-Edition auf die Verfügbarkeit der Funktionen.

>[!AVAILABILITY]
>
>Mit einem Stern (![star](assets/yellow-star.png) gekennzeichnete Funktionen sind kostenpflichtige Add-ons. Wenden Sie sich an Ihre Marketo Engage Ansprechperson, um mehr zu erfahren.

Die folgenden Funktionen begannen am **26. August 2022** mit einem schrittweisen Rollout.

## Kanalübergreifende Orchestrierung

* Alle veröffentlichten Dialogfelder gleichzeitig aktivieren/deaktivieren für [!DNL Dynamic Chat]**: Alle veröffentlichten Dialogfelder gleichzeitig global aktivieren/deaktivieren auf der Konfigurationsseite mit einem Klick.

* **Benutzerdefinierte Avatare für[!DNL Dynamic Chat]**: Laden Sie einen benutzerdefinierten Chatbot-Avatar hoch, damit er für Ihre Marke personalisiert werden kann.

* **Chat-Transkripte für[!DNL Dynamic Chat]**: Zeigen Sie Chat-Transkripte für jedes Gespräch an, um tiefere insight zu den Dingen zu erhalten, die jeden Web-Besucher interessieren.

## Erlebnis der nächsten Generation

* **Adobe-Branding**: Das Erscheinungsbild für Editoren und die Personendetailseite wurde mit dem neuen Adobe Experience Cloud-Branding aktualisiert.

* **Ordnerhierarchie des Zielordners im Dialogfeld „Verschieben“ anzeigen**: Die Anzeige der Ordnerhierarchie für jeden Ordner erleichtert das Verschieben von Assets und verringert die Wahrscheinlichkeit, dass sie in den falschen Ordner verschoben werden.

* **[Aktualisierter Screens im Erlebnis der nächsten Generation](https://experienceleague.adobe.com/de/docs/marketo/using/home){target="_blank"}**: Wir stellen zusätzliche, aktualisierte Bildschirme im Erlebnis der nächsten Generation bereit, die aktualisierte Design- und Nutzungsverbesserungen bieten, auf die über den Umschalter zugegriffen werden kann:

  * Snippet-Details
  * Details zu „Bildern und Dateien“

>[!NOTE]
>
>Die Ausnahme besteht darin, ein Asset in einen Ordner innerhalb eines Programms in Marketing-Aktivitäten zu verschieben. Bei dieser Aktion zum Verschieben wird die Ordnerhierarchie nicht angezeigt, da Ordner innerhalb eines Programms keine doppelten Namen haben können.

## Experience Automation

* **[Self-Service-Flussschritte - Verbesserungen beim Programmimport](/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/flow-step-service.md){target="_blank"}**: Verbesserte Unterstützung für den Import von Programmen mit benutzerdefinierten Flussschritten, bei denen Sie jetzt mehrere Instanzen desselben Dienstleisters verwenden und Programme importieren können, die mit diesen Dienstleistern kompatible Flussschritte aufweisen.

* **[!DNL Munchkin]- Erweiterte Link-Überwachung**: Erweitern Sie die Unterstützung für die Verfolgung von `tel` und `mailto` Links mit Munchkin, um einen erweiterten Satz von Web-Verhaltensweisen zu verfolgen.

* **Sichtbarkeit der benutzerdefinierten Webhook-Kopfzeile**: Die benutzerdefinierten Webhook-Kopfzeilen werden jetzt auf der Registerkarte [!UICONTROL Admin] > [!UICONTROL Webhooks] angezeigt, um eine bessere Sichtbarkeit zu erzielen.

* **CAPTCHA**: Auswerten der Gültigkeit von Formularübermittlungen [mithilfe von reCAPTCHA v3](/help/marketo/product-docs/demand-generation/forms/using-captcha/enable-captcha-in-marketo-forms.md){target="_blank"} zur Bewertung des eingehenden Formular-Traffics. Erstellen Sie Marketing-Workflows, um verdächtigen Bot-Traffic automatisch auszuschließen, unter Quarantäne zu stellen oder zu löschen.

* **Berechtigung zum Genehmigen eines Formulars**: Neue Berechtigung, um zu steuern, welche Designer Änderungen an einem Formular in Übereinstimmung mit anderen [!UICONTROL Design Studio]-Assets genehmigen können. Dadurch wird verhindert, dass andere Designer Änderungen an Formulare pushen, ohne dass eine andere Person mit der Berechtigung Genehmigung diese überprüft.

* **Kampagnenwiederholung nach anonymer Zusammenführung immer durchführen**: Die anonyme Lead-Zusammenführung erfolgt vor der Kampagnenwiederholung, sodass sich benutzerdefinierte Feldfilter zuverlässig verhalten, wenn die anonyme Kampagnenwiederholung durchgeführt wird.

## Marketing-Datenumgebung

* **Kürzung der Benutzeroberfläche von Feldern des benutzerdefinierten Objekts &quot;[!UICONTROL Verwendet von]&quot;**: Es ist jetzt einfacher, benutzerdefinierte Objektfelder zu identifizieren, die „in Verwendung“ sind, damit Sie bei Bedarf Felder aus einem benutzerdefinierten Objekt löschen können.

## API-Verbesserungen

* **Neue Filterfunktionen für die API zum Extrahieren von Massenprogrammmitgliedern**: Filtern nach Programmmitgliedschaftsstatus, updatedAt, Kadenz oder erschöpftem Inhalt, um den extrahierten Datensatz zu verfeinern.

## [!DNL Sales Insight]

![(Stern)](assets/yellow-star.png)

* **[[!DNL Sales Insight] Integration mit [!DNL Dynamic Chat]](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/features/dynamic-chat-integration.md){target="_blank"}**: Zeigen Sie die Aktivitäten von [!DNL Dynamic Chat] im Bedienfeld [!DNL Sales Insight] an und nutzen Sie diesen neuen Datenpunkt bei der Kundenakquise.

## Ankündigungen

**_Webinar zur Produktversion_**

[Webinar zur Marketo Engage-Version Juni und August 2022](https://engage.marketo.com/2022_June_August_Release_Webinar_OnDemandPage.html){target="_blank"}

## Oktober 2022 {#october}

Im Folgenden finden Sie alle Funktionen, die in der Version vom Oktober 2022 enthalten sind. Überprüfen Sie Ihre Adobe Marketo Engage-Edition auf die Verfügbarkeit der Funktionen.

>[!AVAILABILITY]
>
>Mit einem Stern (![star](assets/yellow-star.png) gekennzeichnete Funktionen sind kostenpflichtige Add-ons. Wenden Sie sich an Ihren Marketo Engage-Kontakt, um mehr zu erfahren.

## Funktionen des Standard-Veröffentlichungszyklus {#standard-release-cycle-features}

Die folgenden Funktionen fallen unter den standardmäßigen Veröffentlichungszyklus und werden ab dem **Samstag, 14. Oktober 2022** veröffentlicht, wobei die verbleibenden Funktionen in den folgenden Wochen schrittweise bereitgestellt werden. Veröffentlichungsfunktionen und -daten können sich ändern. Bitte überprüfen Sie im Folgenden jede Funktion auf ihren Status.

### Marketing-Datenumgebung

</br>

* **Benutzerdefinierte Feldsynchronisierung für Programmteilnehmer**: Bidirektionale Synchronisierung erweiterbarer Felder, die für Programmteilnehmer erfasst wurden (z. B. Teilnehmervoreinstellungen bei der Ereignisregistrierung wie Essen, Sitzungen, Tracks usw.) mit den Feldern für Kampagnenmitglieder in Salesforce.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="/help/marketo/product-docs/core-marketo-concepts/programs/working-with-programs/program-member-custom-field-sync.md">Synchronisierung benutzerdefinierter Felder für Programmmitglieder</a></td>
  </tr>
  </tbody>
</table>

* **Integration von Adobe Privacy Service**: Harmonisieren Sie sich mit Privacy Service, um die Einhaltung von Datenschutzbestimmungen bei allen Experience Cloud-Produkten zu automatisieren. Derzeit ist dieser Service nur für Marketo Engage-Kunden verfügbar, die sich für das Adobe Identity Management-System entschieden haben.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="/help/marketo/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.md">Adobe Identity Management</a></td>
  </tr>
  </tbody>
</table>

### Erlebnis der nächsten Generation

</br>

* **Aktualisierter Screens im Erlebnis der nächsten Generation**: Wir stellen zusätzliche, aktualisierte Bildschirme im Erlebnis der nächsten Generation bereit, die aktualisierte Design- und Benutzerfreundlichkeitsverbesserungen bieten, die über den Umschalter zugänglich sind:

  * Details zur Landingpage-Vorlage
  * E-Mail-Vorlagenliste

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="https://experienceleague.adobe.com/de/docs/marketo/using/home">Umschalter</a></td>
  </tr>
  </tbody>
</table>

* **Registerkarte Erweitert von in E-Mail-Vorlagendetails verwendet**: In der neuen -Version werden zusätzliche Informationen zu Assets angezeigt, die die E-Mail-Vorlage verwenden, einschließlich Asset-Status, Zuletzt geändert und Zuletzt geändert von. Sie können die Liste der von Assets verwendeten Assets auch durchsuchen, sortieren und filtern.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td>Nicht zutreffend</td>
  </tr>
  </tbody>
</table>

* **Bericht-Asset-Filter-Modale**: Neues Design für Berichtskonfigurations-Modale mit einer neuen Asset-Baumstruktur im Konfigurationsmenü und einem Filter für Erstellungsdatum und Änderungsdatum.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td>Nicht zutreffend</td>
  </tr>
  </tbody>
</table>

### API-Verbesserungen

</br>

* **Massenimport von Leads: Verkäufer-Zuordnung**: Parität mit der Lead-REST-API, um Leads während des Massenimportvorgangs von Leads mit Verkäufern verknüpfen zu können, wodurch die Komplexität und die Anzahl der erforderlichen API-Aufrufe reduziert werden.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="https://developer.adobe.com/marketo-apis/api/mapi/#tag/Bulk-Import-Leads">Massenimport von Leads</a></td>
  </tr>
  </tbody>
</table>

### Sales Insight

</br>

![(Stern)](assets/yellow-star.png)

* **Integration von Sales Insight mit Dynamic Chat**: Das Insights-Dashboard enthält jetzt Dynamic Chat-Aktivitäten im Smart Grid sowie Karten mit einer wöchentlichen Zusammenfassung und Details.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/features/dynamic-chat-integration.md">Integration von Dynamic Chat</a></td>
  </tr>
  </tbody>
</table>

## Funktionen für Agile Versionen

Die folgenden Funktionen folgen einem Agile-Format und werden an verschiedenen Daten vor oder nach dem standardmäßigen Veröffentlichungsdatum veröffentlicht. Bitte überprüfen Sie im Folgenden jede Funktion auf ihren Status.

* **Dialog-Streams für Dynamic Chat automatisch anordnen**: Verbessern Sie Ihre überfüllte Dialog-Arbeitsfläche, indem Sie alles auf der Arbeitsfläche mit einem Knopfdruck über „Automatisch anordnen“ in einem übersichtlichen und leicht lesbaren Format organisieren.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="/help/marketo/product-docs/demand-generation/dynamic-chat/automated-chat/stream-designer.md#stream-designer-icons">Designer-Symbole streamen</a></td>
  </tr>
  </tbody>
</table>

* **Meeting-Links für Dynamic Chat**: Option, um automatisch einen Team- oder Meet-Link für Google und Outlook in jede Kalendereinladung aufzunehmen, die an Besuchende gesendet wird.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td><a href="/help/marketo/product-docs/demand-generation/dynamic-chat/setup-and-configuration/agent-settings.md">Kalender</a></td>
  </tr>
  </tbody>
</table>

* **Unterstützung zusätzlicher Datentypen für Dynamic Chat**: Drei neue Datentypen (boolesch, Ganzzahl, Gleitkommazahl) ermöglichen es Ihnen, mehr bestehende Marketo Engage-Felder in Dynamic Chat für Dinge wie das Targeting anhand von Scores oder das Stellen von Ja/Nein-Fragen an Besuchende zu nutzen.

<table>
  <tr>
   <td><b>Status</b></td>
   <td><b>Dokumentation – Aktualisierungen</b></td>
  </tr>
  <tr>
   <td>Freigegeben</td>
   <td>Nicht zutreffend</td>
  </tr>
  </tbody>
</table>

## Ankündigungen

* **Forms 1.0**: Die Einstellung von Forms 1.0 wird mit der Oktober-Version abgeschlossen. Forms 1.0-Assets können keine Daten mehr an Marketo Engage senden und geben Fehler zurück, wenn versucht wird.

* **No-Script-Forms**: Forms funktioniert nicht mehr, wenn JavaScript im Browser deaktiviert ist. Für die Formularübermittlung muss JavaScript aktiviert sein.
