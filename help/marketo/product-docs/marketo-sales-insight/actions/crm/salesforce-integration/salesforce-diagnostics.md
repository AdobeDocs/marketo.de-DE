---
description: Grundlegendes zu Salesforce-Diagnosen und Fehlermeldungen bei fehlgeschlagener Datenprotokollierung. Rufen Sie die Seite Diagnose auf und verwenden Sie die Fehler-Schnellübersicht zur Fehlerbehebung.
title: Salesforce-Diagnose
exl-id: c449f938-9615-47cb-b232-613ec29068a3
feature: Sales Insight Actions
TQID: 'https://experienceleague.adobe.com/FMRaCIwUGnTuyrIEi%2D%2D%2D7I4Tir-uwrZnzYWZxrOkwWg'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: 412786a7-b8da-5b9d-8c3f-2539a3faad9f
    internal-label: Sales Insight Actions
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1399'
ht-degree: 1%
---
# [!DNL Salesforce] Diagnose {#salesforce-diagnostics}

Teil unserer [!DNL Salesforce]-Integration ist eine Diagnoseseite für [!DNL Salesforce] innerhalb der Web-Anwendung. Diese Seite erfasst Fehler aus der fehlgeschlagenen Datenprotokollierung in [!DNL Salesforce]. Die Fehler können hilfreich sein, sind aber nicht immer lesbar. Daher haben wir eine Kurzdarstellung zusammengestellt, die die Fehlermeldungen erklärt.

## Zugriff auf die Diagnose {#access-diagnostics}

1. Klicken Sie auf das Zahnradsymbol und wählen Sie **[!UICONTROL Einstellungen]** aus.

   ![](assets/salesforce-diagnostics-1.png)

1. Klicken Sie unter [!UICONTROL Integrationen] auf **[!UICONTROL Diagnose]**.

   ![](assets/salesforce-diagnostics-2.png)

## Fehlerkorrektur - Schnellübersicht {#error-cheat-sheet}

**Fehler:** API_CURRENTLY_DISABLED
**Kategorie:** Zugriff/Validierung
**Nachricht:** API ist für diesen Benutzer deaktiviert
**Vorgänge:** Benutzer hat keinen API-Zugriff
**Schritte zur Fehlerbehebung:** Der [!DNL Salesforce]-Administrator muss der Benutzer-API Zugriff gewähren.

**Fehler:** AUTHENTICATION_FAILURE
**Kategorie:** Authentifizierung
**Nachricht:** invalid_grant: Authentifizierungsfehler
**Vorgänge:** Authentifizierung fehlgeschlagen
**Schritte zur Fehlerbehebung:** Verbindung zu [!DNL Salesforce] trennen und dann erneut verbinden.

**Fehler:** CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY
**Kategorie:** Zugriff/Validierung
**Nachricht:** {„errorCode“:„INVALID_SESSION_ID“,„Nachricht“:„Sitzung abgelaufen oder ungültig“}
**Vorgänge:**

&#x200B;1. Trigger-Code verursacht, dass die Aktualisierung fehlschlägt.
2 - Der Benutzer hat keine Schreibberechtigungen auf Objektebene für das angegebene Objekt.

**Schritte zur Fehlerbehebung:**

&#x200B;1. Überprüfen Sie den fehlgeschlagenen Trigger.
2 - Gewähren Sie dem Benutzer Schreibzugriff für das Objekt ODER deaktivieren Sie die Funktion, die versucht, in das Objekt zu schreiben.

**Fehler:** CANNOT_UPDATE_CONVERTED_LEAD
**Kategorie:** andere
**Nachricht:** kann nicht auf konvertierten Lead verweisen
**Vorgänge:** Wir versuchen, uns während der Protokollierung der letzten Aktivitäten für Kontakte und Leads bei einem konvertierten Lead anzumelden. Ich sah auch einige von diesen für Stellplätze.
**Schritte zur Fehlerbehebung:** Melden Sie etwaige Vorfälle hiervon bitte unserem [Supportteam](https://experienceleague.adobe.com/support/v2/?lang=de).

**Fehler:** ENTITY_IS_LOCKED
**Kategorie:** Zugriff/Validierung
**Nachricht:** Die Entität ist für die Bearbeitung gesperrt
**Vorgänge:** Der Datensatz befindet sich in einem Genehmigungsprozess, in dem er von allen weiteren Bearbeitungen gesperrt wird, bis er von einer Person, der die Genehmigung gehört, genehmigt oder abgelehnt wird.
**Schritte zur Fehlerbehebung:** Siehe oben.

**Fehler:** EXPIRED_ACCESS
**Kategorie:** Authentifizierung
**Nachricht:** invalid_grant: abgelaufenes Zugriffs-/Aktualisierungstoken
**Vorfälle:** Das Zugriffs- oder Aktualisierungs-Token ist abgelaufen. Token laufen aufgrund der [Sitzungseinstellungen in [!DNL Salesforce]](https://salesforce.stackexchange.com/questions/10759/invalid-grant-expired-access-refresh-token-error-when-authenticating-access-via) ab.
**Schritte zur Fehlerbehebung:** Sie müssen sich erneut authentifizieren. Verbindung mit [!DNL Salesforce] trennen und erneut verbinden.

**Fehler:** FAILED_WRITE
**Kategorie:** gelegentlich
**Nachricht:** Ende der Datei erreicht
**Vorgänge:** Leistungsproblem mit [!DNL Salesforce], wahrscheinlich aufgrund suboptimaler Trigger auf Kundenseite.
**Schritte zur Fehlerbehebung:** Die Wiederholungslogik sollte dies handhaben. Wenn es immer noch nicht funktioniert, wenden Sie sich an Ihren [!DNL Salesforce]-Administrator, um einen problematischen Trigger zu beheben.

**Fehler:** FIELD_CUSTOM_VALIDATION_EXCEPTION
**Kategorie:** Zugriff/Validierung
**Nachricht:** variiert von Kunde zu Kunde.
**Vorfälle:** Benutzerdefinierte Validierungsregel für das Objekt wird nicht bestanden.
**Schritte zur Fehlerbehebung:** Überprüfen Sie die benutzerdefinierte Validierungsregel, die diesen Fehler verursacht. Da es sich um eine benutzerdefinierte Regel handelt, muss der Fehler nur einmal behandelt werden.

**Fehler:** FIELD_FILTER_VALIDATION_EXCEPTION
**Kategorie:** Zugriff/Validierung
**Nachricht:** Wert ist nicht vorhanden oder entspricht nicht den Filterkriterien
**Vorgänge:** Vorhandene fehlerhafte Daten in [!DNL Salesforce] werden bei Aktualisierung erzwungen.
**Schritte zur Fehlerbehebung:** Siehe oben.

**Fehler:** FIELD_INTEGRITY_EXCEPTION
**Kategorie:** Zugriff/Validierung
**Nachricht:** Das vorhandene Land/Gebiet erkennt den Wert des Bundeslandes für das Feld: Bundesland/Provinz-Code nicht.
**Vorgänge:** Vorhandene fehlerhafte Daten in [!DNL Salesforce] werden bei Aktualisierung erzwungen.
**Schritte zur Fehlerbehebung:** Siehe oben.

**Fehler:** INACTIVE_ORGANIZATION
**Kategorie:** Authentifizierung
**Nachricht:** invalid_grant: inaktive Organisation
**Vorfälle:** Ihre [!DNL Salesforce]-Organisation ist nicht mehr aktiv.
**Schritte zur Fehlerbehebung:** Verbindung von [!DNL Salesforce] trennen und dann erneut herstellen.

**Fehler:** INACTIVE_USER
**Kategorie:** Authentifizierung
**Nachricht:** invalid_grant: inaktiver Benutzer
**Vorfälle:** Der [!DNL Salesforce]-Benutzer ist nicht mehr aktiv
**Schritte zur Fehlerbehebung:** Verbindung von [!DNL Salesforce] trennen und dann erneut herstellen.

**Fehler:** INSERT_UPDATE_DELETE_NOT_ALLOWED_WÄHREND_MAINTENANCE
**Kategorie:** gelegentlich
**Nachricht:** (keine zusätzliche Nachricht)
**Vorgänge:** [!DNL Salesforce] Instanz befindet sich im Wartungsmodus.
**Schritte zur Fehlerbehebung:** Warten Sie, bis die Systemwartung abgeschlossen ist, und wiederholen Sie dann die Protokollierung.

**Fehler:** INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY
**Kategorie:** Zugriff/Validierung
**Nachricht:** Unzureichende Zugriffsrechte für Objekt-ID
**Vorgänge:** Kein Zugriff auf den übergeordneten Datensatz einer Aufgabe.
**Schritte zur Fehlerbehebung:** Siehe oben.

**Fehler:** INSUFFICIENT_ACCESS_OR_READONLY
**Kategorie:** Zugriff/Validierung
**Nachricht:** Unzureichende Zugriffsrechte für Objekt-ID
**Vorgänge:** Die Protokollierung der letzten Aktivität kann den spezifischen Datensatz nicht bearbeiten, da der Benutzer keinen Schreibzugriff hat.
**Schritte zur Fehlerbehebung:** Gewähren Sie dem Benutzer Zugriff in [!DNL Salesforce] ODER deaktivieren Sie für diesen Benutzer die letzte Aktivitätsprotokollierung für dieses Objekt.

**Fehler:** UNGÜLTIGES_FELD
**Kategorie:** gelegentlich
**Nachricht:** Net::ReadTimeout
**Vorfälle:** Bei einer Anfrage tritt eine Zeitüberschreitung auf. Dies ist wahrscheinlich das Ergebnis zu vieler langsamer Transaktionen.
**Schritte zur Fehlerbehebung:** Überprüfen Sie die vorhandenen Anpassungen auf mögliche Ursachen für die Latenzprobleme und/oder deaktivieren Sie die Protokollierung der letzten Aktivität für ein oder alle Objekte, um die Last zu reduzieren.

**Fehler:** INVALID_FIELD_FOR_INSERT_UPDATE
**Kategorie:** Zugriff/Validierung
**Nachricht:** Felder können nicht erstellt/aktualisiert werden: MSE_Replied__c. Überprüfen Sie die Sicherheitseinstellungen dieses Feldes.
**Vorgänge:** Benutzende haben keinen Schreibzugriff auf die benutzerdefinierten Felder für die Sales Insight-Aktionen, die zur Durchführung der letzten Aktivitätsprotokollierungstransaktion erforderlich sind. Team hat möglicherweise das Paket installiert, aber nicht die richtigen Felder für die Benutzer aktiviert.
**Schritte zur Fehlerbehebung:** Der [!DNL Salesforce]-Administrator muss Zugriff auf die benutzerdefinierten Felder gewähren ODER die Protokollierung der letzten Aktivität deaktivieren.

**Fehler:** INVALID_GRANT
**Kategorie:** Authentifizierung
**Nachricht:** invalid_grant: IP eingeschränkt
**Vorfälle:** Wir versuchen, auf Ihre [!DNL Salesforce] zuzugreifen, aber es sind IP-Einschränkungen vorhanden, die uns daran hindern, dies zu tun.
**Schritte zur Fehlerbehebung:** Ihr [!DNL Salesforce]-Administrator muss Ihre IPs ändern. Benutzer sollten sich an den Support wenden, um die IP-Adressen zu erhalten.

**Fehler:** UNGÜLTIGER_TYP
**Kategorie:** Zugriff/Validierung
**Nachricht:** Erstellungsdatum, (SELECT-ID AUS Aufgaben) VOM Lead, WOBEI E-Mail=&#39;emailid&#39;^ERROR beim `Row:1:Column:53sObject`-Typ &#39;Lead&#39; nicht unterstützt wird. Wenn Sie versuchen, ein benutzerdefiniertes Objekt zu verwenden, stellen Sie sicher, dass hinter dem Namen der Entität das Zeichen &#39;__c&#39; angehängt wird. Bitte die WSDL referenzieren oder den Aufruf für die entsprechenden Namen beschreiben
**Vorgänge:** Wir versuchen, einen Objekttyp aus Salesforce abzufragen, auf den der Benutzer keinen Zugriff hat. Dies hängt höchstwahrscheinlich damit zusammen, dass der Benutzer nicht den richtigen Zugriff auf das Lead-Objekt hat.
**Schritte zur Fehlerbehebung:** Gewähren Sie entweder Lese- und Aktualisierungszugriff auf das Lead-Objekt in Salesforce oder deaktivieren Sie die E-Mail-Protokollierung und die Protokollierung der letzten Aktivitäten, um Lead-Datensätze zu ermitteln.

**Fehler:** QUERY_TIMEOUT
**Kategorie:** gelegentlich
**Nachricht:** Ihre Abfrageanfrage wurde zu lange ausgeführt
**Vorgänge:** Siehe oben.
**Schritte zur Fehlerbehebung:** Die Wiederholungslogik sollte dies handhaben. Wenn es immer noch nicht funktioniert, wenden Sie sich an Ihren [!DNL Salesforce]-Administrator, um einen problematischen Trigger zu beheben.

**Fehler:** REQUEST_LIMIT_EXCEEDED
**Kategorie:** gelegentlich
**Nachricht:**
1 - ConcurrentPerOrgLongTxn-Limit überschritten
&#x200B;2. Gesamtzahl der Anfragen überschritten
&#x200B;3. ConcurrentRequest
**Was passiert:**
1 - Das Limit für gleichzeitige Anfragen wurde überschritten, wahrscheinlich aufgrund eines ineffizienten Trigger-Codes.
2 - Zu viele Integrationen führen dazu, dass die Organisation das 24-Stunden-Rollierfenster hinter sich lässt.
**Schritte zur Fehlerbehebung:**
1. Überprüfen Sie die vorhandenen Trigger der betroffenen Objekte. Deaktivieren Sie möglicherweise die Rollup-Protokollierung für ein oder mehrere Objekte.
2. Weitere API-Aufrufe von [!DNL Salesforce] kaufen. Deaktivieren Sie möglicherweise die Rollup-Protokollierung für ein oder mehrere Objekte.

**Fehler:** REQUIRED_FIELD_MISSING
**Kategorie:** Zugriff/Validierung
**Nachricht:** Erforderliche Felder fehlen: `[Amount_Committed_Private_Capital__c]`
**Vorgänge:** Dies geschieht im Allgemeinen bei der Protokollierung der letzten Aktivitäten. Benutzerdefinierte Felder wurden so eingerichtet, dass sie erforderlich sind, aber leere Werte enthalten. Dies kann vorkommen, wenn der Datensatz mit einem leeren Wert des benutzerdefinierten Felds erstellt und dann zu einem Pflichtfeld gemacht wurde. Erforderlichkeit wird erzwungen, wenn wir versuchen, den Datensatz zu aktualisieren, obwohl wir das benutzerdefinierte Feld nicht berühren.
**Schritte zur Fehlerbehebung:** Aktualisieren Sie die Werte der fehlenden Felder manuell. Sie können die Nachricht dann über die Insight-Aktionen für den Vertrieb erneut senden.

**Fehler:** SERVER_UNAVAILABLE
**Kategorie:** gelegentlich
**Nachricht:** Server zu ausgelastet
**Vorgänge:** Leistungsproblem mit [!DNL Salesforce], wahrscheinlich aufgrund suboptimaler Trigger des Kunden
**Schritte zur Fehlerbehebung:** Die Wiederholungslogik sollte dies handhaben. Wenn es immer noch nicht funktioniert, wenden Sie sich an Ihren [!DNL Salesforce]-Administrator, um einen problematischen Trigger zu beheben.

**Fehler:** TXN_SECURITY_NO_ACCESS
**Kategorie:** Zugriff/Validierung
**Nachricht:** Der angeforderte Vorgang ist aufgrund einer Sicherheitsrichtlinie in Ihrer Organisation nicht zulässig. Kontaktieren Sie diesbezüglich Ihre oder Ihren Admin.
**Vorfälle:** Es wurde eine Sicherheitsbeschränkung eingerichtet - siehe <https://developer.salesforce.com/forums/?id="record>-ID“
**Schritte zur Fehlerbehebung:** Wenden Sie sich an Ihren [!DNL Salesforce]-Administrator, um zu erfahren, wie die spezifische Einschränkung aussehen könnte.

**Fehler:** UNABLE_TO_LOCK_ROW
**Kategorie:** gelegentlich
**Nachricht:** Kein exklusiver Zugriff auf diesen Datensatz oder 1 Datensatz: „Datensatz-ID“
**Vorgänge:** Möglicherweise liegt ein Trigger vor, der mehrere Zustellversuche auf denselben Datensatz verursacht, möglicherweise im Fall einer Gruppen-E-Mail.
**Schritte zur Fehlerbehebung:** Die Wiederholungslogik sollte dies handhaben. Wenn es immer noch nicht funktioniert, wenden Sie sich an Ihren [!DNL Salesforce]-Administrator, um einen problematischen Trigger zu beheben.

**Fehler:** UNKNOWN_EXCEPTION
**Kategorie:** andere
**Nachricht:** Unbekannter Ausnahmefehler
**Vorgänge:** Ausnahmefehler in [!DNL Salesforce] nicht behandelt.
**Schritte zur Fehlerbehebung:** Mit [!DNL Salesforce] einen Fall einreichen und die numerischen Werte in die Fehlermeldung kopieren. Dies ist [!DNL Salesforce]-Code, der einen Fehler nicht ordnungsgemäß verarbeitet.
