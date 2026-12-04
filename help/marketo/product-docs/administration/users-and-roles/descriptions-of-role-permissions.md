---
unique-page-id: 6848747
description: Referenzliste aller Rollenberechtigungen in Marketo, einschließlich Zugriffsadministrator, Zugriffs-API und anderer Berechtigungsgruppen, die Sie beim Erstellen oder Bearbeiten von Rollen zuweisen können.
title: Beschreibungen der Rollenberechtigungen
exl-id: 00963cd9-2d53-455f-bc6f-42a573468ff9
feature: Users and Roles
TQID: https://experienceleague.adobe.com/3n-kUApPaDh4HNYgYPGgo94S04tjxqrTgA7UxdwY1h4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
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
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: a8c137b3-8aa5-433e-bdc9-0a216c2a11c1
    internal-label: Custom activities
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
  - id: f7d2c504-7d5f-4a94-b77e-7fce7ef46c22
    internal-label: Audit trail
  - id: fc5c4f1e-5467-43ac-94e9-0acfa71c517d
    internal-label: Users and roles
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b7516e5be62107018699918237adcb7777f71777
workflow-type: tm+mt
source-wordcount: '1384'
ht-degree: 20%
---
# Beschreibungen der Rollenberechtigungen {#descriptions-of-role-permissions}

Nachfolgend finden Sie eine Liste aller verfügbaren Berechtigungen, die Sie Ihren Rollen zuweisen können. Berechtigungen sind im Allgemeinen mit bestimmten Funktionsbereichen in Marketo verknüpft und können Ihnen dabei helfen zu steuern, auf welche Bereiche und Funktionen verschiedene Benutzende Zugriff haben.

Einige zusätzliche Informationen zu Berechtigungen:

* Die Zugriffsberechtigung gibt einer Rolle die Berechtigung zum Anzeigen und manchmal Bearbeiten dieses Teils der Anwendung.
* Damit eine Rolle Zugriff auf die Unterberechtigungen („Erstellen“, „Löschen“ usw.) hat, muss sie über die Zugriffsberechtigung für diesen Teil der Anwendung verfügen. Wenn Sie beispielsweise jemandem die Berechtigung zum Bearbeiten von Kampagnen erteilen möchten, muss er über eine Gesamtberechtigung für den Zugriff auf Marketing-Aktivitäten verfügen.
* Möglicherweise können Sie Aktionen oder Assets anzeigen, für die Sie nicht über die entsprechenden Berechtigungen verfügen. Wenn Sie jedoch versuchen, auf sie zuzugreifen, wird eine Meldung angezeigt, die Sie vor dem eingeschränkten Zugriff warnt.

## Verfügbare Berechtigungen {#available-permissions}

Wenn Sie [eine Rolle erstellen oder bearbeiten](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md), können Sie durch Aktivieren der entsprechenden Kontrollkästchen auswählen, welche der folgenden Berechtigungen für diese Rolle zulässig sein sollen.

![](assets/descriptions-of-role-permissions-1.png)

## Auf Administrator zugreifen  {#access-admin}

Einstellungen im Abschnitt Mein Konto von Admin anzeigen und ändern.

* Zugriff auf Adobe Connect : Ermöglicht Benutzenden den Zugriff auf den Adobe Connect-Bildschirm
* Zugriff auf Adobe Experience Manager : Ermöglicht Benutzenden den Zugriff auf den Adobe Experience Manager-Bildschirm
* Zugriff auf die Adobe-Organisationszuordnung : Ermöglicht Benutzenden den Zugriff auf den Bildschirm für die Adobe-Organisationszuordnung
* Admin-Audit-Protokoll aufrufen : Ermöglicht Benutzenden den Zugriff auf den Bildschirm Admin-Audit-Protokoll .
* Zugriff auf Audit-Protokoll - Ermöglicht Benutzern Zugriff auf Audit-Protokoll
* Zugriff auf Audit-Protokoll - Ermöglicht Benutzenden Zugriff auf Asset-Audit-Protokoll und Admin-Audit-Protokoll
* Zugriff auf CAPTCHA - Zugriff auf den CAPTCHA-Bildschirm
* Zugriff auf Kanäle - Ermöglicht Benutzenden nur Zugriff, um das Kanal-Tag zu ändern, nicht auf andere benutzerdefinierte Tags
* Kommunikationsbeschränkung - Ermöglicht Benutzenden Zugriff, um eine Kommunikationsbeschränkung in Admin zu aktivieren
* Zugriff auf CRM - Ermöglicht Benutzenden Zugriff auf das CRM, z. B. [!DNL Salesforce] oder [!DNL Microsoft Dynamics], in Admin
* Zugriff `Data.com` - Ermöglicht Benutzern Zugriff auf die Flussaktion Data.com
* Zugriff auf E-Mail-Admin : Ermöglicht Benutzenden den Zugriff auf E-Mail-Admin, um Standardeinstellungen wie Abmelde- und Branding-Domains zu ändern
* Zugriff auf Event-Partner : Ermöglicht Benutzern Zugriff auf LaunchPoint in Admin
* Zugriff auf Experience Cloud Audience Sharing : Ermöglicht Benutzenden den Zugriff zum Synchronisieren einer Audience von Adobe Experience Cloud mit Marketo Engage
* Verwaltung von Zugriffsfeldern : Ermöglicht Benutzern Zugriff auf die Verwaltung von Feldern in Admin
* Zugriff auf den Datei-Upload : Ermöglicht Benutzern das Hochladen von Bildern und Dateien in Design Studio
* Zugriff auf Landingpages : Ermöglicht Benutzern Zugriff auf Landingpages in Admin
* Zugriffsstandort : Ermöglicht Benutzenden den Zugriff auf den Standort in Admin, um Standardsprache, Gebietsschema, Zeitzone und Währung festzulegen
* Zugriff auf Anmeldeverlauf - Ermöglicht Benutzern Zugriff auf den Anmeldeverlauf des Benutzers im Audit-Protokoll
* Zugriff auf Anmeldeeinstellungen : Ermöglicht Benutzern Zugriff auf Anmeldeeinstellungen in Admin für Sicherheit, IP-Einschränkungen und Berichteinstellungen für Smart-Listen
* Zugriff auf ein neues Erlebnis - Ermöglicht Benutzenden den Zugriff auf den Bildschirm Neues Erlebnis .
* Zugriff auf benutzerdefinierte Marketo-Aktivitäten - Ermöglicht Benutzenden Zugriff auf benutzerdefinierte Marketo-Aktivitäten in Admin
* Zugriff auf benutzerdefiniertes Marketo-Objekt - Ermöglicht Benutzern Zugriff auf benutzerdefinierte Marketo-Objekte in Admin
* Zugriff [!DNL Munchkin] - Ermöglicht Benutzenden Zugriff auf [!DNL Munchkin] in Admin, um Trackingcode, Personenverfolgung und API-Konfiguration zu aktivieren
* Zugriff auf prädiktive Zielgruppen : Ermöglicht Benutzern Zugriff auf den Bildschirm Prädiktive Zielgruppen .
* Zugriff auf die Analyse des Umsatzzyklus : Ermöglicht Benutzern den Zugriff auf die Analyse des Umsatzzyklus in Admin, um die Synchronisierungszusammenfassung und -zuordnung festzulegen
* Zugriffsrollen - Ermöglicht Benutzenden Zugriff zum Verwalten und Bearbeiten von Rollen, jedoch nicht Benutzern
* Zugriff auf Sales Insight : Ermöglicht Benutzenden die Verwaltung von Sales Insight in Admin, um Status, API-Konfiguration, Personen-Scoring und andere Einstellungen festzulegen
* Zugriff Single Sign-on : Ermöglicht Benutzenden Zugriff zur Verwaltung von Single Sign-on als Administrator, zur Aktivierung von SAML und zum Arbeiten mit SAML-Einstellungen und URLs von Umleitungsseiten
* Zugriff auf intelligente Kampagnen - Ermöglicht Benutzenden Zugriff auf intelligente Kampagnen in Admin, um die Anzahl qualifizierter Personen zu begrenzen
* Zugriff auf die SOAP-API - Ermöglicht Benutzenden den Zugriff, SOAP-APIs in Web Services in Admin zu verwalten
* Zugriff auf Tags - Ermöglicht Benutzenden Zugriff auf alle benutzerdefinierten Tags mit Ausnahme des Kanal-Tags
* Zugriff auf die Schatztruhe - Ermöglicht Benutzern Zugriff auf die experimentellen Funktionen der Schatztruhe in Admin
* Auf Benutzer zugreifen : Ermöglicht Benutzern das Bearbeiten und Verwalten von Benutzern (nicht jedoch von Rollen) in der Admin Console
* Zugriff auf Webhooks : Ermöglicht Benutzern Zugriff auf Webhooks in Admin, um Details festzulegen und Antwortzuordnungen vorzunehmen
* Zugriff auf Arbeitsbereiche und Partitionen - Ermöglicht Benutzern das Erstellen, Bearbeiten und Löschen von Arbeitsbereichen und Partitionen in Admin

## Auf API zugreifen  {#access-api}

Ermöglicht Benutzenden mit der **Nur API** **Rolle** Zugriff auf die unten aufgeführten einzelnen APIs.

* Zugriff auf User Management-API
* Kampagne aktivieren
* Assets genehmigen
* Kampagne deaktivieren
* Ausführen von Kampagne
* Schreibgeschützte Aktivität
* Metadaten der schreibgeschützten Aktivität
* Schreibgeschützte Assets
* Schreibgeschützte Kampagne
* Schreibgeschütztes Unternehmen
* Schreibgeschütztes benutzerdefiniertes Objekt
* Schreibgeschützter benutzerdefinierter Objekttyp
* Schreibgeschütztes benanntes Konto
* Schreibgeschützte Liste benannter Konten
* Schreibgeschützte Geschäftschance
* Schreibgeschützte Person
* Schreibgeschützte Platform Insight-Metriken
* Schreibgeschützte Umleitungsregeln
* Schreibgeschützter Vertriebsmitarbeiter
* Aktivität mit Lese-/Schreibzugriff
* Metadaten der Aktivität mit Lese-/Schreibzugriff
* Assets mit Lese-/Schreibzugriff
* Kampagne mit Lese-/Schreibzugriff
* Unternehmen mit Lese-/Schreibzugriff
* Objekt mit Lese-/Schreibzugriff
* Benanntes Konto mit Lese-/Schreibzugriff
* Liste benannter Konten mit Lese-/Schreibzugriff
* Vertriebschance mit Lese-/Schreibzugriff
* Lese-/Schreib-Person
* Schreib-Lese-Umleitungsregeln
* Vertriebsmitarbeiter mit Lese-/Schreibzugriff
* Schema mit Lese-/Schreibzugriff – Benutzerdefiniertes Feld
* Standardfeld für Lese-/Schreibschemas

## Auf Analytics zugreifen {#access-analytics}

Ermöglicht Benutzenden Zugriff auf die Analytics-Registerkarten, E-Mail-Einblicke, Berichte und die drei folgenden Elemente, es sei denn, sie sind deaktiviert.

* Zugriff auf den Umsatz-Explorer - Durch Deaktivieren der Option wird der Zugriff des Benutzers auf den Umsatz-Explorer entfernt
* Bericht erstellen - Ermöglicht Benutzenden das Erstellen, Klonen, Lesen, Aktualisieren und Verschieben von Berichts-Assets in Analytics- und Marketing-Aktivitäten sowie von Modeler-Assets im Umsatzzyklus
* Bericht löschen - Durch Aufheben der Markierung kann der Benutzer Berichte löschen
* Analytics-Daten exportieren - Durch Deaktivieren der Option wird die Möglichkeit des Benutzers entfernt, Analytics-Daten zu exportieren

## Auf Kalenderpräsentationen zugreifen {#access-calendar-presentations}

Ermöglicht Benutzenden Zugriff auf Kalenderpräsentationen - Aktiviert die Anzeige der Schaltfläche „Präsentationen“ unten.

* Kalenderpräsentationen bearbeiten - Ermöglicht Benutzern das Bearbeiten von Präsentationen im Kalender

## Auf Design-Studio zugreifen {#access-design-studio}

Ermöglicht Benutzenden den Zugriff auf die Registerkarte „Design Studio“ und die Ansicht der Baumstruktur, jedoch nicht auf Details.

* Auf E-Mail zugreifen
  * E-Mail bearbeiten - Ermöglicht Benutzern das Bearbeiten, Erstellen und Klonen von E-Mails
    * Operative E-Mails erstellen und bearbeiten - Ermöglicht Benutzern das Erstellen und/oder Bearbeiten operativer E-Mails. Siehe: [E-Mail betriebsbereit machen](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md)

    * E-Mail genehmigen - Ermöglicht Benutzern das Genehmigen von E-Mails.
    * E-Mail löschen - Ermöglicht Benutzern das Löschen von E-Mails.
    * Branded Domain festlegen - Ermöglicht Benutzern die Arbeit mit Branding-Domains. Siehe: [Hinzufügen einer zusätzlichen Branding-Domain](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/add-an-additional-branding-domain.md)

* Auf E-Mail-Vorlage zugreifen

  * E-Mail-Vorlage genehmigen
  * E-Mail-Vorlage löschen
  * E-Mail-Vorlage bearbeiten - E-Mail-Vorlagen bearbeiten, erstellen und klonen

* Auf Formular zugreifen

  * Formular genehmigen
  * Formular löschen
  * Formular bearbeiten - Formulare bearbeiten, erstellen und klonen

* Auf Bild zugreifen

  * Bild löschen
  * Bild hochladen

* Auf Landing Page zugreifen

  * Landing Page genehmigen
  * Landingpage löschen
  * Landingpage bearbeiten - Landingpages bearbeiten, erstellen und klonen

* Zugreifen auf die Landingpage-Vorlage

  * Landing Page-Vorlage genehmigen
  * Landing Page-Vorlage löschen
  * Landingpage-Vorlage bearbeiten - Landingpage-Vorlagen bearbeiten, erstellen und klonen

* Auf Ausschnitt zugreifen

  * Ausschnitt genehmigen
  * Ausschnitt löschen
  * Ausschnitt bearbeiten

* Auf Social App zugreifen

  * Social App genehmigen
  * Social App löschen
  * Social App bearbeiten

## Auf Datenbank zugreifen {#access-database}

Anzeigen der Datenbank sowie Anzeigen und Bearbeiten von Smart-/Static-Listen.

* Auf Segmentierung zugreifen

  * Segmentierung genehmigen
  * Segmentierung löschen
  * Segmentierung bearbeiten

* Löschen von Person
* Liste erstellen
  * Zugriff zum Erstellen einer Asset-Liste in Datenbank- und Marketing-Aktivitäten
  * Zugriff zum Erstellen von Smart-Listen-Assets in Datenbank- und Marketing-Aktivitäten
* Liste löschen
* Person bearbeiten - Verhindert die manuelle Bearbeitung und Ausführung von Einzelflussschritten. Personen können dennoch bearbeitet werden, indem Kampagnen für sie ausgeführt werden.
* Person exportieren - Tabellen aus Ihren Datenbanklisten exportieren
* Benutzerdefiniertes Objekt importieren
* Liste importieren
* Personen zusammenführen
* Einzelflussaktionen ausführen - Ermöglicht Benutzern das Ausführen des Flussschritts **Datenwert ändern** für Personen aus der Datenbank

* Opportunity-Daten anzeigen - Blendet die Opportunity-Informationen auf der Personendetailseite aus.

## Auf Marketingaktivitäten zugreifen {#access-marketing-activities}

Zeigen Sie die Registerkarte Marketing-Aktivitäten, Kampagnen und Kampagnenordner an.

* Auf SMS-Nachricht zugreifen

  * SMS-Nachricht genehmigen
  * SMS-Nachricht löschen
  * SMS-Nachricht bearbeiten

* Auf Push-Benachrichtigung zugreifen

  * Push-Benachrichtigung genehmigen
  * Push-Benachrichtigung löschen
  * Push-Benachrichtigung bearbeiten

* Auf Preise zugreifen
* Auslöser-Kampagne aktivieren
* E-Mail-Programm genehmigen
* Marketing-Asset klonen
* Marketing-Asset löschen
* Kampagnen-Einschränkungen bearbeiten
* Marketing-Asset bearbeiten
* Kampagnenaktivität exportieren
* Programm importieren
* Listenimport
* Stapel-Kampagne planen

## Zielgruppe und Personalisierung {#targeting-and-personalization}

* Web-Personalisierung verwalten
* CRE-Kampagnen-Editor
* CRE-Kampagnen-Startprogramm
* Webkampagnen-Editor
* Webkampagnen-Startprogramm

Arbeitsbereichverwaltung

* Administratorzugriff für eine bestimmte Workspace (nur bei aktivierten Arbeitsbereichen)
* Verschieben von Assets zwischen Arbeitsbereichen (nur bei aktivierten Arbeitsbereichen)
