---
description: Erfahren Sie, wie sich die AWS-Migration auf Ihr Marketo Engage-Abonnement auswirkt, einschließlich des Zeitplans, der erwarteten Auswirkungen auf den Service und der empfohlenen Vorbereitungsschritte.
title: AWS-Migration
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# AWS-Migration {#aws-migration}

In den nächsten Monaten werden alle Marketo Engage-Abonnements von einem privaten Rechenzentrum in die öffentliche Cloud von AWS migriert, um Zuverlässigkeit, Skalierbarkeit und Geschwindigkeit zu verbessern.

Sie erhalten ca. 30 Tage vor [Ihrer Migration](#identify) eine E-Mail sowie eine In-App-Benachrichtigung. Verwenden Sie dieses Handbuch zur Vorbereitung.

## Empfohlene Aktionen {#actions}

Während des Migrationsfensters sind nicht alle Marketo Engage-Services verfügbar. Wir empfehlen, die folgenden Schritte zu unternehmen, um die Auswirkungen auf Ihr Unternehmen zu minimieren.

* **Vermeiden Sie das Erstellen oder Aktualisieren von Leads/Personen** oder das Ausführen von Prozessen, die Personendatensätze ändern.

* **Machen Sie keine Trigger-Folgeprozesse**, da alle geplanten Kampagnen angehalten werden.

* **Deaktivieren Sie vorübergehend alle Integrationen**, die Daten an oder von Marketo Engage senden oder empfangen.

* **Vermeiden Sie die Ausführung von** Datenimporten oder -exporten oder größeren Kampagnen der Lead-/Personengenerierung.

* **IP-Zulassungslisten überprüfen und aktualisieren** für Anmeldung, API-Zugriff, E-Mail-Versand, Webtracking und Integrationen (z. B. CRM-Synchronisierung und Webhooks).

* **Neue IP-Adressen hinzufügen** und aktuelle IPs unverändert lassen. Die hinzuzufügenden IP-Adressen finden Sie in der Tabelle [unten](#ip-addresses).

## Erwartete Service-Auswirkungen {#impacts}

Die folgenden Auswirkungen erfordern keine Maßnahmen Ihrerseits.

* **CRM-Integrationen und LaunchPoint-Services** werden deaktiviert, sollten aber danach automatisch wieder aufgenommen werden.
* **Landingpages, Formulare und Datenerfassung** sind nicht verfügbar und eine Wartungsmeldung wird angezeigt (siehe unten).

  ![Nachricht, die Kunden erhalten, wenn sie während der Ausfallzeit auf Ihre Marketo Engage-Landingpages zugreifen](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>Wenn Sie [externe Formulare](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"} verwenden und vermeiden möchten, dass gesammelte Formularübermittlungsdaten verloren gehen, während Marketo Engage während Ihres Migrationsfensters nicht verfügbar ist, wenden Sie sich [an den Adobe-Support](https://experienceleague.adobe.com/de/support){target="_blank"} **mindestens zwei Werktage** im Voraus und geben Sie die Formular-ID und die Munchkin-ID Ihres Abonnements an.

## Identifizieren des Rechenzentrums/Pods {#identify}

Bevor Sie sich den unten stehenden Zeitplan ansehen, [erfahren Sie, wie Sie](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"} ermitteln können, in welchem Rechenzentrum und welchem Pod/Server sich Ihr Abonnement befindet.

## Zeitplan {#schedule}

Es werden regelmäßig neue Datumsangaben und Daten zum Rechenzentrum bzw. zu Pods hinzugefügt oder geändert. Überwachen Sie daher diesen Zeitplan für Aktualisierungen. Es gibt keine Möglichkeit, sich abzumelden oder anzufordern, dass Ihre Migration zu einem anderen Datum verschoben wird.

Wenn eine Migration aus irgendeinem Grund nicht erfolgreich war, werden Sie benachrichtigt und Adobe plant sie neu.

+++Zeitplan 2026

### Juli 2026 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Datum</th>
   <th style="width:25%">Rechenzentrum/Pod</th>
   <th style="width:25%">Uhrzeit</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>8. Juli 2026</td>
   <td>AB69<br>
   AB64</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>9. Juli 2026</td>
   <td>AB70</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>11. Juli 2026</td>
   <td>AB46</td>
   <td>10 h PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>13. Juli 2026</td>
   <td>NLD101</td>
   <td>10 h PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>15. Juli 2026</td>
   <td>NLD102<br>
   NLD104</td>
   <td>10 h PDT<br>
   11 h PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>17. Juli 2026</td>
   <td>NLD103<br>
   NLD105</td>
   <td>10 h PDT<br>
   11 h PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>21. Juli 2026</td>
   <td>AB54</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>23. Juli 2026</td>
   <td>AB48</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>31. Juli 2026</td>
   <td>AB43</td>
   <td>15:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  </tbody>
</table>

### August 2026 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Datum</th>
   <th style="width:25%">Rechenzentrum/Pod</th>
   <th style="width:25%">Uhrzeit</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>12. August 2026</td>
   <td>AB61<br>
   AB17</td>
   <td>15:00 PDT<br>
   16:00 PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
  <td>13. August 2026</td>
   <td>AB68</td>
   <td>16:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>20. August 2026</td>
   <td>AB42</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>26. August 2026</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td><i>17:00 PDT</i><br>
   18:00 PDT</td>
   <td><i>Verschoben (Datum wird noch bekannt gegeben)</i><br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>28. August 2026</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>15:00 PDT</i><br>
   16:00 PDT</td>
   <td><i>Verschoben (Datum wird noch bekannt gegeben)</i><br>
   Abgeschlossen</td>
  </tr>
  </tbody>
</table>

### September 2026 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Datum</th>
   <th style="width:25%">Rechenzentrum/Pod</th>
   <th style="width:25%">Uhrzeit</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>8. September 2026</td>
   <td>AB01<br>
   AB02</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>10. September 2026</td>
   <td>AB03</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>15. September 2026</td>
   <td>AB05</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>17. September 2026</td>
   <td>AB07</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>22. September 2026</td>
   <td>AB09</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>25. September 2026</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td><i>16:00 PDT</i><br>
   17:00 PDT</td>
   <td><i>Verschoben (Datum wird noch bekannt gegeben)</i><br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>29. September 2026</td>
   <td><i>AB14</i></td>
   <td><i>18:00 PDT</i></td>
   <td><i>Zurückgestellt (Datum wird noch bekannt gegeben)</i></td>
  </tr>
  </tbody>
</table>

### Oktober 2026 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Datum</th>
   <th style="width:25%">Rechenzentrum/Pod</th>
   <th style="width:25%">Uhrzeit</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>1. Oktober 2026</td>
   <td>AB16</td>
   <td>18:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>9. Oktober 2026</td>
   <td>AB19<br>
   AB22</td>
   <td>16:00 PDT<br>
   17:00 PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>16. Oktober 2026</td>
   <td>AB23</td>
   <td>16:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
   <tr>
   <td>21. Oktober 2026</td>
   <td>AB38</td>
   <td>17:00 PDT</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>22. Oktober 2026</td>
   <td>AB51<br>
   AB52</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  <tr>
   <td>28. Oktober 2026</td>
   <td>AB15<br>
   AB25</td>
   <td>17:00 PDT<br>
   18:00 PDT</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  </tbody>
</table>

### November 2026 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Datum</th>
   <th style="width:25%">Rechenzentrum/Pod</th>
   <th style="width:25%">Uhrzeit</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>6. November 2026</td>
   <td>AB18</td>
   <td>16.00 Uhr PST</td>
   <td>Abgeschlossen</td>
  </tr>
  <tr>
   <td>18. November 2026</td>
   <td><i>SJ14</i></td>
   <td><i>17.00 Uhr PST</i></td>
   <td><i>Zurückgestellt (Datum wird noch bekannt gegeben)</i></td>
  </tr>
  <tr>
   <td>20. November 2026</td>
   <td>AB44<br>
   SJ38</td>
   <td>17.00 Uhr PST<br>
   18.00 Uhr PST</td>
   <td>Abgeschlossen<br>
   Abgeschlossen</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">Datum</th>
   <th style="width:25%">Rechenzentrum/Pod</th>
   <th style="width:25%">Uhrzeit</th>
   <th style="width:25%">Status</th>
  </tr>
  <tr>
   <td>14. Januar 2027</td>
   <td>SJ01<br>
   ABQ</td>
   <td>16.00 Uhr PST<br>
   17.00 Uhr PST</td>
   <td>Planmäßig<br>
   Planmäßig</td>
  </tr>
  <tr>
   <td>20. Januar 2027</td>
   <td>AB04<br>
   SJ19</td>
   <td>16.00 Uhr PST<br>
   17.00 Uhr PST</td>
   <td>Planmäßig<br>
   Planmäßig</td>
  </tr>
  <tr>
   <td>22. Januar 2027</td>
   <td>SJ27<br>
   AB21</td>
   <td>16.00 Uhr PST<br>
   17.00 Uhr PST</td>
   <td>Planmäßig<br>
   Planmäßig</td>
  </tr>
  <tr>
   <td>27. Januar 2027</td>
   <td>SJ03<br>
   AB12</td>
   <td>16.00 Uhr PST<br>
   17.00 Uhr PST</td>
   <td>Planmäßig<br>
   Planmäßig</td>
  </tr>
  <tr>
   <td>29. Januar 2027</td>
   <td>SJ39<br>
   SJ29</td>
   <td>16.00 Uhr PST<br>
   17.00 Uhr PST</td>
   <td>Planmäßig<br>
   Planmäßig</td>
  </tr>
  </tbody>
</table>

## Hinzuzufügende IP-Adressen {#ip-addresses}

Wenn Ihr Unternehmen eine IP-Zulassungsliste, eine Firewall, eine Zugriffssteuerungsliste, eine Sicherheitsgruppe oder einen anderen Server oder Drittanbieterdienst verwendet, der bzw. die für die Annahme von Verbindungen von Marketo Engage konfiguriert wurde, wenden Sie sich an Ihre IT-Abteilung, um die in der folgenden Tabelle aufgeführten IP-Adressen für Ihr Rechenzentrum hinzuzufügen.

<table>
<tbody>
<tr>
  <th style="width:25%">Rechenzentrum</th>
  <th style="width:75%">IP-Adressen</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## Updates und Support {#support}

Die neuesten Informationen finden Sie auf dieser Seite als Lesezeichen.

Für Statusaktualisierungen können Sie [abonnieren, um sie zu erhalten](https://experienceleague.adobe.com/de/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"} zu Beginn und nach Abschluss der Migration. Während des Migrationsfensters können Sie auch [status.adobe.com](https://status.adobe.com/de){target="_blank"} aufrufen.

Bei Fragen wenden Sie sich über das Support-Portal in der Admin Console oder [Experience League](https://experienceleague.adobe.com/de/support){target="_blank"} an den Adobe-Support.

## Häufig gestellte Fragen {#faq}

**Wo werden die Daten gespeichert?**

Alle Marketo-Benutzerdaten werden in Amazon Web Services (AWS) gespeichert. Marketo hat seine Infrastruktur von eigenen physischen Rechenzentren auf die Cloud-Plattform von AWS für Unternehmen migriert.

**Wo werden personenbezogene Daten gespeichert?**

Personenbezogene Daten werden in Amazon Aurora gespeichert, dem vollständig verwalteten relationalen Datenbankdienst von AWS. Aurora repliziert Daten auf sechs Arten in drei separaten Verfügbarkeitszonen innerhalb der AWS-Region, um personenbezogene Daten vor Hardwarefehlern, Speicherverlusten und lokalen Infrastrukturereignissen zu schützen.

**Wem gehört die Speicherumgebung?**

Die Speicherinfrastruktur ist im Besitz und wird von Amazon Web Services (AWS) betrieben. Adobe (Marketo) fungiert als Kunde von AWS unter einem Modell der gemeinsamen Verantwortung: AWS ist für die Sicherheit und Verfügbarkeit der zugrunde liegenden Infrastruktur verantwortlich, während Adobe für die Sicherheit der Daten und Anwendungen verantwortlich ist, die darin ausgeführt werden.

**Was sind die vollständigen Details zu Produktion, Backup-/DR-Standorten und Speichertechnologie?**

Marketo verwendet Amazon Aurora, eine Cloud-native relationale Datenbank-Engine, die vollständig von AWS verwaltet wird, als primäre Datenbanktechnologie. Aurora entkoppelt die Datenverarbeitung und -speicherung, repliziert Daten automatisch auf sechs Wegen in drei Verfügbarkeitszonen innerhalb der Produktionsregion und benötigt zur Bestätigung eines Schreibvorgangs ein Quorum von vier Kopien.

Aurora führt auch kontinuierliche, automatische Backups in Echtzeit auf Amazon S3 durch, sodass Point-in-Time Recovery (PITR) zu jeder Sekunde innerhalb des konfigurierten Aufbewahrungsfensters möglich ist.

Derzeit erfolgt die Aurora-Bereitstellung von Marketo innerhalb einer einzigen AWS-Region, ohne dass eine regionenübergreifende Replikation erforderlich ist. Die Produktionsdaten verbleiben innerhalb der ausgewiesenen regionalen Infrastruktur, und die Notfallwiederherstellung erfolgt durch Auroras Multi-AZ-Speicherredundanz und kontinuierliche Backups anstatt durch ein geografisches Failover auf eine sekundäre Region. Dieser Wert kann im Zuge der Weiterentwicklung der AWS-Infrastruktur von Marketo weiter ausgewertet werden.

**Wie werden Abmeldungen während der Ausfallzeit gehandhabt?**

Standard- und Listen-Abmeldungen (von E-Mail-Clients) werden weiterhin empfangen und werden kurz nach der Migration verarbeitet.

**Gibt es Alternativen zum Anhalten von Kampagnen?**

Ja. Wenn Sie verhindern möchten, dass Personen voranschreiten, aber eingehende Daten nicht verlieren möchten, sollten Sie die folgenden Optionen in Betracht ziehen:

* Auswahl-Schritt hinzufügen: Anstatt die Kampagne zu deaktivieren, lassen Sie sie aktiv, fügen Sie jedoch einen [Fluss-Schritt warten](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"} oder einen sofortigen „Nichts tun“-Schritt ganz oben im Fluss hinzu. Legen Sie eine [Auswahlregel](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"} fest, die Ihre Benutzer in diesen angehaltenen Zustand versetzt, und aktualisieren Sie dann die Auswahlregeln, wenn Sie bereit sind.
* Aus Fluss entfernen: Wenn Personen bereits in die Kampagne eingetreten sind, ihr Fortschritt jedoch angehalten werden muss, verwenden Sie die Aktion [Aus Fluss entfernen](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"}, um sie abzurufen, ohne den Trigger der Kampagne dauerhaft zu deaktivieren.
* Batch-Alternative: Erwägen Sie, Trigger-Kampagnen in Batch-Kampagnen zu konvertieren, wenn Sie kein sofortiges Routing oder Antworten benötigen und die Personen nur über Nacht oder in terminierten Intervallen verarbeiten möchten.
