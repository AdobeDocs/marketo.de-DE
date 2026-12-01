---
description: Erfahren Sie, wie Sie mit Surface Insights Fragen in einfacher Sprache zu Marketo Engage-Reporting, Analysen, Asset-Nutzung und Zustellbarkeitsstatus stellen können.
title: Surface-Einblicke
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 93860bbe8ed1d8396c0d97692fe45609932cc060
workflow-type: tm+mt
source-wordcount: '1250'
ht-degree: 2%
---
# Surface-Einblicke {#surface-insights}

Mit Surface Insights können Sie über Coworker Fragen zu Ihren Marketo Engage-Daten in Alltagssprache stellen. Sie können damit Berichte und Analysen durchsuchen, die Asset- und Kampagnennutzung untersuchen und die Ergebnisse zusammenfassen, ohne manuell einen Bericht zu erstellen oder Marketo zu durchsuchen.

>[!NOTE]
>
>Surface Insights ist schreibgeschützt: Es analysiert und fasst Daten zusammen, ändert jedoch keine Leads, Programme, Kampagnen oder Assets. Die Ergebnisse sind auf die Arbeitsbereiche beschränkt, auf die Sie zugreifen können, und die Berichtsdaten werden täglich aktualisiert.

## Voraussetzungen {#before-you-begin}

Stellen Sie sicher, dass:

- Surface Insights ist für Ihr Marketo Engage-Abonnement aktiviert.
- Sie sind mit dem Marketo Engage-Abonnement angemeldet, das Sie abfragen möchten. Ein Mitarbeiter muss in der Lage sein, Ihre Sitzung zu verifizieren.
- Sie haben Zugriff auf die Arbeitsbereiche, deren Daten Sie analysieren möchten.

Verfügbarkeit und aktivierte Funktionen können je nach Abonnement variieren. Wenn Surface Insights oder eine bestimmte Funktion nicht verfügbar ist, wenden Sie sich an Ihren Marketo-Administrator oder den Adobe-Support.

## Zugriff {#how-to-access}

1. Wählen Sie in **Mein Marketo** die Kachel **CX Enterprise Coworker für Marketo Engage** aus.

1. Stellen Sie Ihre Frage im Coworker-Chat-Panel in einfacher Sprache. Geben Sie einen Zeitraum an, wenn dies von Bedeutung ist (z. B. „Letzte 90 Tage“ oder „Q1 2026„).

1. Um Surface Insights explizit aufzurufen, geben Sie `/surface-insights` ein.

1. Überprüfen Sie die Antwort, die eine Tabelle oder ein Diagramm enthalten kann. Stellen Sie eine Folgefrage, um die Analyse einzugrenzen oder zu erweitern (z. B. „Jetzt nur Webinar-Programme anzeigen“ oder „Nach Monat aufschlüsseln„).

## Fragen Sie {#what-you-can-ask}

Surface Insights umfasst mehrere Arten von Fragen. Die verfügbaren Funktionen hängen von Ihrem Abonnement ab.

### Reporting und Analysen {#reporting-and-analytics}

Fragen Sie nach E-Mail-Leistung und Zustellbarkeit, Programmen, Kanälen, Umsatz und Ihrer Lead-Datenbank. Beispiel:

- „Die 10 E-Mails mit der höchsten Klickrate in den letzten 90 Tagen.“
- „Vergleichen Sie die Erfolgsraten in diesem Jahr kanalübergreifend.“
- „Kosten pro Erfolg für Webinar-Programme anzeigen“
- „Welche Programme haben die Pipeline am meisten beeinflusst?“
- „Meine Lead-Datenbank zusammenfassen: marktfähig vs. abgemeldet vs. ungültig.“
- „Monatliche neue Leads in den letzten 12 Monaten.“

### Asset- und Kampagnensuche {#asset-and-campaign-search}

Suchen Sie nach Smart-Kampagnen, Feldern, E-Mails, Landingpages, Formularen und Snippets oder fragen Sie nach deren Inhalt. Diese Funktion ist für jedes Abonnement separat aktiviert. Wenn die Asset-Fragen nicht funktionieren, fragen Sie Ihren Marketo-Administrator oder den Adobe-Support, ob die Asset- und Kampagnensuche aktiviert ist.

Beispielfragen:

- „Welcher Trigger für intelligente Kampagnen füllt das Formular „Kontaktieren Sie uns“ aus?“
- „Welche Kampagnen ändern den Lead-Status in ihrem Fluss?“
- „Wo wird das Feld Lead-Bewertung verwendet?“
- „Welche E-Mails haben wir diese Woche erstellt?“
- „Auf welchen Landingpages wird noch eine alte Domain erwähnt?“

### Benutzerdefinierte Fragen {#custom-questions}

Wenn ein vorbereiteter Bericht nicht zu Ihrer Frage passt, kann ein Mitarbeiter eine Analyse aus Ihren Daten erstellen. Jede Analyse wird vor ihrer Ausführung überprüft, und die Ergebnisse stammen aus schreibgeschützten, validierten Abfragen.

Beispiel: „Welcher Prozentsatz der Leads aus bezahlten Webinaren im ersten Quartal hat innerhalb von 90 Tagen MQL erreicht?“

### Konsistenzprüfungen der Zustellbarkeit {#deliverability-health-checks}

Bitten Sie um eine Zustellbarkeits-Konsistenzprüfung, um ein Urteil über den aktuellen Versandstatus zu erhalten. Die dokumentierten Schwellenwerte sind:

| Metrik | Urteilsschwelle |
| --- | --- |
| Hardbounce-Rate | **Fehler** bei 2 % oder höher |
| Spam-Beschwerderate | **Fehler** bei 0,1 % oder höher |
| Abmelderate | **Warnung** bei 0,5 % oder höher |
| Versandrate | **Warnung** unter 95 % |

Fragen Sie beispielsweise: „Führen Sie eine Konsistenzprüfung der Zustellbarkeit für die letzten 30 Tage durch.“

## Weitere nützliche Antworten erhalten {#get-more-useful-answers}

- **Geben Sie einen Zeitraum an.** „Letzte 30 Tage“ oder „Q1 2026“ ist klarer als „kürzlich“.
- **Benennen Sie das Element, das Sie meinen.** Den E-Mail-, Programm-, Kanal- oder Kampagnennamen einschließen, wenn Sie ihn kennen.
- **Bitte um eine Zählung, wenn die Ergebnisse umfangreich sein könnten.** Beispiel: „Wie viele aktive Trigger-Kampagnen verwenden Person wird erstellt?“
- **Namen aus der Marketo-Benutzeroberfläche verwenden.** Ein Mitarbeiter versteht sowohl „Person“ als auch „Lead“ in Kampagnen- und Feldnamen.
- **Datenfrische überprüfen.** Die Daten werden täglich aktualisiert, sodass die Aktivität vom heutigen Tag möglicherweise noch nicht angezeigt wird.
- **Eingrenzte Fragen an den Zugriff auf Ihren Arbeitsbereich.** Wenn Sie nicht auf alle aktiven Arbeitsbereiche zugreifen können, fragen Sie nach einem Arbeitsbereich, auf den Sie zugreifen können, anstatt einen Bericht für alle Arbeitsbereiche anzufordern.

## Datenzugriff und Einschränkungen {#data-access-and-limitations}

### Zugriff auf Workspace {#workspace-access}

Die Ergebnisse enthalten nur Daten aus Arbeitsbereichen, auf die Sie zugreifen können. Einige Berichte decken alle Arbeitsbereiche ab und stehen nur Benutzenden zur Verfügung, die auf jeden aktiven Arbeitsbereich zugreifen können. Wenn Sie nicht auf alle Arbeitsbereiche zugreifen können, stellen Sie eine engere Frage, die den Namen eines Arbeitsbereichs angibt, auf den Sie zugreifen können, oder bitten Sie einen Administrator, den Bericht auszuführen.

### Aktualität und Daten der Daten {#data-freshness-and-dates}

- Die Ergebnisse spiegeln die letzte tägliche Aktualisierung wider. Die Aktivität vom heutigen Tag wird möglicherweise noch nicht angezeigt.
- Datumsfilter für die Erstellung sind zuverlässig. Aktualisierte Datumsfilter können für einige Asset-Typen, einschließlich Landingpages und Snippets, ungenau sein. Verwenden Sie für Fragen wie „Diese Woche erstellt“ einen Filter „Erstellt am“.
- Kampagnensuchen filtern nicht nach den letzten Änderungen. Fragen Sie stattdessen nach Kampagnen, die nach einem bestimmten Datum erstellt wurden.

### Asset-Inhaltssuche {#asset-content-search}

Die Textsuche in Assets deckt den Inhalt von Landingpages ab. Er durchsucht keine E-Mail-Textkörper oder -Betreffe und findet keine Personalisierungs-Token. Um die Token-Nutzung zu ermitteln, fragen Sie, welche Assets ein bestimmtes Token verwenden.

Wenn ein Mitarbeiter sagt, dass Asset-Daten noch nicht verfügbar sind, werden die Asset-Daten für Ihr Abonnement möglicherweise noch geladen. Versuchen Sie es später erneut oder kontaktieren Sie den Adobe-Support.

## Fehlerbehebung {#troubleshooting}

| Was Sie sehen | Erforderliche Schritte |
| --- | --- |
| Der Mitarbeiter sagt, dass die Reporting-Tools in dieser Umgebung deaktiviert sind. | Surface Insights ist möglicherweise nicht für Ihr Abonnement aktiviert. Wenden Sie sich an Ihren Marketo-Administrator oder den Adobe-Support. |
| Mitarbeiter kann Ihren Zugriff auf das Abonnement nicht verifizieren. | Melden Sie sich von Marketo Engage ab, melden Sie sich wieder an und versuchen Sie es erneut. Wenn das Problem weiterhin besteht, wenden Sie sich an den Adobe-Support. |
| „Sie haben keinen Zugriff auf Workspace &#39;X&#39;.“ | Fragen Sie nach einem Arbeitsbereich, auf den Sie zugreifen können, oder wenden Sie sich an Ihren Administrator, um Zugriff zu erhalten. |
| „Dieser Bericht ist noch nicht mit Zugriff auf den Arbeitsbereich verfügbar.“ | Der Bericht deckt alle Arbeitsbereiche ab und erfordert Zugriff auf jeden aktiven Arbeitsbereich. Stellen Sie eine engere Frage oder bitten Sie einen Administrator, sie auszuführen. |
| „Die angeforderten Daten sind nicht verfügbar“ oder „Der Zugriff auf die angeforderten Daten ist eingeschränkt“. | Die Daten sind möglicherweise nicht für Ihr Abonnement verfügbar. Versuchen Sie es mit einem anderen Zeitraum oder wenden Sie sich an den Adobe-Support. |
| „Berichtsdaten sind vorübergehend nicht verfügbar.“ | In einigen Minuten erneut versuchen. |
| Asset-Fragen geben zurück: „Die Asset-Suche ist für dieses Abonnement nicht aktiviert.“ | Bitten Sie Ihren Administrator oder den Adobe-Support, die Asset- und Kampagnensuche zu aktivieren. |
| Andere Ergebnisse als erwartet. | Überprüfen Sie den Datumsbereich und den Arbeitsbereich, bestätigen Sie, dass die Daten aktualisiert wurden, und vergleichen Sie sie mit demselben Bericht in Marketo Engage. Wenn der Unterschied weiterhin besteht, wenden Sie sich mit Ihrer Frage und der ungefähren Zeit an den Adobe-Support. |

## Beispielfragen {#example-questions}

Verwenden Sie diese Eingabeaufforderungen als Ausgangspunkt. Ersetzen Sie Datumsangaben und Namen durch Werte, die für Ihr Marketo Engage-Abonnement relevant sind.

### E-Mail-Leistung und Zustellbarkeit {#email-performance-and-deliverability}

- „Zeigen Sie mir unsere E-Mail-Gesundheit der letzten 90 Tage.“
- „Die 10 E-Mails mit der höchsten Klickrate in den letzten 90 Tagen.“
- „Führen Sie eine Konsistenzprüfung der Zustellbarkeit der letzten 30 Tage durch.“
- „Bounce- und Beschwerderaten nach Empfänger-Domain anzeigen.“
- „Wie viele Leads haben sich in 180 Tagen nicht eingeloggt?“

### Programme, Kanäle und Umsatz {#programs-channels-and-revenue}

- „Welche Programme haben im letzten Jahr die meisten Leads erhalten?“
- „Vergleichen Sie die Erfolgsraten in diesem Jahr kanalübergreifend.“
- „Kosten pro Erfolg für Webinar-Programme anzeigen“
- „Welche Programme haben die Pipeline am meisten beeinflusst?“

### Lead-Datenbank {#lead-database}

- „Meine Lead-Datenbank zusammenfassen: marktfähig vs. abgemeldet vs. ungültig.“
- „Woher kommen meine Leads?“
- „Welche Quellen haben die höchsten Raten für ungültige E-Mails?“
- „Monatliche neue Leads in den letzten 12 Monaten.“

### Kampagne, Feld und Asset-Governance {#campaign-field-and-asset-governance}

- „Welcher Trigger für intelligente Kampagnen füllt das Formular „Kontaktieren Sie uns“ aus?“
- „Welche Kampagnen ändern den Lead-Status in ihrem Fluss?“
- „Wo wird das Feld Lead-Bewertung verwendet?“
- „Welche E-Mails haben wir diese Woche erstellt?“
- „Auf welchen Landingpages wird noch eine alte Domain erwähnt?“
