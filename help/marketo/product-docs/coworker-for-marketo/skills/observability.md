---
description: Erfahren Sie, wie die Mitarbeiter-Beobachtungsfunktion einfache Fragen zu Listen, Personen, E-Mails, Kampagnen und CRM-Synchronisierungsaktivitäten in Marketo Engage beantwortet.
title: Beobachtbarkeit
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 0785c266cefb455e6ae0d78426837de97bd552fc
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 1%
---
# Beobachtbarkeit {#observability}

Stellen Sie Fragen in einfacher Sprache, um die Aktivitäten in Ihrer Marketo Engage-Umgebung zu verstehen, z. B. was das Feld einer Person geändert hat, warum eine Kampagne gehandelt hat oder nicht, wie jemand einer Liste beigetreten ist, ob eine E-Mail zugestellt wurde oder was die Ausführung geplant ist.

## Über die Beobachtbarkeits-Kenntnisse {#about-the-observability-skill}

Die Beobachtbarkeitsqualifikation ist in der Co-Worker-Chat-Leiste auf einer Marketo-Seite verfügbar. Es wählt ein Rezept mit passenden Fähigkeiten aus und führt dieses Rezept einmal aus. Das Rezept liest Marketo-Daten über `marketo-mcp` Tools, verarbeitet Paging und Zählung und gibt ein kompaktes Ergebnis zurück, das der Agent erklären kann.

Die Antworten identifizieren die Ursachen aus dem Aktivitätsdatensatz, z. B. eine Kampagne, eine Quelle wie ein Import, eine API, eine CRM-Synchronisierung oder ein Formular, einen Marketo-Benutzer oder einen aufgezeichneten Grund. Die Fertigkeit lässt sich nicht erraten. Unter **Wie sie beantwortet wird**, zeigt jede Antwort den Qualifikationsschritt, den Befehl und die verwendeten Tool-Aufrufe an.

## Zu beachtende Punkte {#things-to-note}

- **Schreibgeschützt:** Die Qualifikation liest und erklärt Daten; Marketo-Daten werden nicht geändert.
- **Aktivitätsverlauf:** Marketo behält die Aktivität etwa 90 Tage lang bei. Ältere Änderungen sind möglicherweise nicht sichtbar. Die Antwort merkt dies an, wenn das Zeitfenster wichtig ist.
- **Zeitzone:** Mal werden Antworten in UTC angezeigt. In der Chat-Leiste werden sie möglicherweise in Ihrer lokalen Zeitzone angezeigt.
- **Antwortzeit:** Die meisten Antworten benötigen einige Sekunden Tool-Zeit. Das Hinzufügen und Entfernen der Liste nach Woche kann etwa 20 Sekunden dauern.

## Was Sie untersuchen können {#what-you-can-investigate}

| Bereich | Fragen, die Sie stellen können | Ergebnisbeispiel |
| --- | --- | --- |
| **Listen** | Ob eine statische Liste vorhanden ist, während eines Zeitraums erstellte Listen, Listendetails und Mitgliederanzahl, wer sich auf einer Liste befindet, Ergänzungen und Entfernungen im Laufe der Zeit und wie Personen hinzugefügt wurden. | Eine Mitgliederzahl, eine wöchentliche Tabelle mit Hinzufügungen/Entfernungen oder Hinzufügungen gruppiert nach Kampagne, Import und API. |
| **Personen** | Wer oder was hat ein Feld geändert? Warum hat sich eine Punktzahl geändert? Wie wurde eine Person erstellt oder zu einer Liste hinzugefügt? Abmelde- und ungültigen E-Mail-Status? Ob ein ausgefülltes Formular verarbeitet wurde? Und wer hat Personen gelöscht? | Die Kampagne und die Flussaktion, die ein Feld mit der Zeit und der Quelle geändert haben. |
| **E-Mails** | Ob eine E-Mail an eine Person gesendet, zugestellt oder zurückgeschickt wurde, warum sie zurückgeschickt wurde und warum sie mehrmals gesendet wurde. | Details zum Versand oder Bounce sowie, falls verfügbar, der aufgezeichnete Ablehnungsgrund. |
| **Kampagnen** | Warum eine Kampagne eine Person beeinflusst oder übersprungen hat, welcher Trigger ausgelöst hat, Kampagnenregeln und nicht erfüllte Kriterien, welcher letzte Flussschritt erreicht wurde, wie lange die Kampagne gedauert hat, was nach einem Warteschritt geschieht und welche geplanten Ausführungen geplant sind. | Warum eine Person einem Trigger entsprach, aber nicht erneut ausgeführt wurde, z. B. eine Qualifizierungsregel. |
| **CRM-Synchronisation** | Ob die Salesforce-Integration immer noch Personen erstellt und wann die neueste Person eingetroffen ist. | Ob eine Person erstellt wurde, wann die neueste Person eingetroffen ist und die Ergebnisse nach Lead-Source gruppiert wurden. |
| **Importe, API und Integrationen** | Webhook-Fehler während eines Zeitfensters, einschließlich Fehler und zugehörige Kampagnen. | Fehler gruppiert nach Fehler und Kampagne oder Bestätigung, dass im angeforderten Zeitraum keine gefunden wurden. |

## Informationen zur Verwendung {#how-to-use}

1. Klicken Sie in Marketo Engage auf das Symbol **Mitarbeiter**, um auf die Chat-Leiste für Kollegen zuzugreifen.

   ![](assets/observability-1.png)

1. Stellen Sie eine freimütige Frage. Geben Sie bei Bedarf exakt den Namen oder die ID der Person, Kampagne, Liste oder E-Mail an.

1. Überprüfen Sie die Antwort und die **Antworten** Details, um die Qualifikationsschritte, Befehle und Tool-Aufrufe anzuzeigen.

1. Folgen Sie, wenn Sie mehr Details benötigen. Antworten können zugehörige Informationen enthalten, z. B. die Flussschritte einer Kampagne.

>[!TIP]
>
>Eingabeaufforderungen mit der Kennzeichnung **(Liste zuerst öffnen)** verwenden die Liste, die neben dem Chat geöffnet ist. Öffne die entsprechende Liste, bevor du fragst.

## Beispiel-Prompts {#example-prompts}

Klammertext durch eigene Werte ersetzen. Verwenden Sie nach Möglichkeit exakte Namen, IDs, Felder und Zeitfenster.

### Listen {#lists}

- Gibt es eine statische Liste mit dem Namen &quot;[Listenname]&quot;?
- Welche statischen Listen wurden in [Monat] erstellt?
- Liste [Listen-ID] in Marketo öffnen.
- Diese Liste anzeigen. **(Liste zuerst öffnen.)**
- Wie viele Personen sind auf dieser Liste? **(Liste zuerst öffnen.)**
- Wer steht auf dieser Liste? **(Liste zuerst öffnen.)**
- Wer wurde dieser Liste seit dem [Datum] nach Woche hinzugefügt oder von ihr entfernt? **(Liste zuerst öffnen.)**
- Wie kamen Personen in diese Liste: Welche Kampagnen, Importe oder API-Aufrufe haben sie hinzugefügt? **(Liste zuerst öffnen.)**

### Personen {#people}

- Wer hat [Feld] für [E-Mail-Adresse] geändert und was war die Quelle?
- Warum ist die Lead-Bewertung von [E-Mail-Adresse] um [Zahl] gestiegen?
- Welches System hat [Feld] zuletzt für die [E-Mail-Adresse] geändert: eine CRM-Synchronisierung, einen Import, ein Formular oder die API?
- Wie wurde die [E-Mail-Adresse] erstellt: durch ein Formular, einen Import, die API oder eine CRM-Synchronisierung?
- Warum wurde [E-Mail-Adresse] zur Liste [Listenname] hinzugefügt?
- Ist Person [Personen-ID] abgemeldet oder ist die E-Mail-Adresse als ungültig markiert?
- Wurde das Ausfüllen des Formulars für die E-Mail-Adresse [] verarbeitet? Welche Kampagne hat sie Trigger gemacht?
- Wer hat Personen in den letzten 90 Tagen gelöscht und wann?

### E-Mails {#emails}

- Wurde die E-Mail &quot;[E-Mail-Name]&quot; an Person [Personen-ID] gesendet und wurde sie zugestellt oder hat sie einen Bounce erzeugt?
- Warum hat Person [Personen-ID] die E-Mail &quot;[E-Mail-Name]&quot; [n]-mal am [Datum] erhalten?
- Warum hat die E-Mail &quot;[E-Mail-Name]&quot; an Person [Personen-ID] einen Bounce erzeugt?

>[!TIP]
>
>Wenn der E-Mail-Name das Format `Program.Email` von Marketo verwendet, muss die Kenntnis möglicherweise den eigenen Namen oder die eigene ID der E-Mail verwenden oder Sie bitten, unter den entsprechenden E-Mails zu wählen. Durch die Angabe der E-Mail-ID im Vorfeld kann diese Mehrdeutigkeit vermieden werden.

### Kampagnen {#campaigns}

- Warum hat &quot;[Kampagnenname]&quot; auf [E-Mail-Adresse] gehandelt? Welcher Trigger hat geschossen?
- Warum hat sich &quot;[Kampagnenname]&quot; nicht auf die [E-Mail-Adresse] ausgewirkt, als sie zum zweiten Mal [Aktion] ausgeführt haben?
- Warum hat sich [E-Mail A] für &quot;[Kampagnenname]&quot; qualifiziert, [E-Mail B] jedoch nicht?
- Welche Regeln gelten für &quot;[Kampagnenname]&quot; und welche nicht für [E-Mail-Adresse]?
- Warum hat &quot;[Kampagnenname]&quot; [E-Mail-Adresse] zum zweiten Mal übersprungen? War es die Qualifizierungsregel oder die Kommunikationsbeschränkungen?
- In welchem Schritt von &quot;[Kampagnenname]&quot; wurde [die E-Mail-Adresse] zuletzt erreicht, und wann?
- Wie lange nach dem Ausfüllen des Formulars durch die [E-Mail-Adresse] hat &quot;[Kampagnenname]&quot; darauf reagiert?
- Wartet der nächste Schritt für die [E-Mail-Adresse] in &quot;[Kampagnenname]&quot;, und wann sollte er enden?
- Wurde jede für heute geplante Batch-Kampagne ausgeführt?
- Welche Kampagnen sollen in den nächsten sieben Tagen ausgeführt werden?

### CRM-Synchronisierung, Importe und Integrationen {#crm-sync-imports-and-integrations}

- Schafft unsere Salesforce-Integration noch immer neue Leute? Wann ist der letzte angekommen?
- Welche Webhooks sind in den letzten [number] Stunden fehlgeschlagen, mit welchen Fehlern und in welchen Kampagnen?

## Bessere Antworten erhalten {#get-better-answers}

- **Person und Kampagne benennen.** Verwenden Sie die E-Mail-Adresse oder ID der Person und den genauen Namen der Kampagne. Dies hilft, die Frage in einem neuen Chat von einer beliebigen Seite aus zu bearbeiten.
- **Geben Sie das Feld oder das Zeitfenster an.** Fragen Sie beispielsweise nach `Lead Status`, „seit dem 7. August“ oder „den letzten 90 Tagen“.
- **Nach der Ursache fragen.** Fragen wie „Warum“ und „Welches System“ helfen dabei, die in der Aktivität aufgezeichnete Quelle zu identifizieren.
- **Follow-up zu den angebotenen Details.** Wenn die Antwort zugehörige Informationen wie Kampagnenflussschritte anbietet, fragen Sie danach.
- **Überprüfen Sie die Hinweise „Änderungen nach“.** Einige Antworten ändern sich nach einem bekannten Datum, z. B. wenn ein Warteschritt beendet wird.
