---
description: Erfahren Sie mehr über prädiktive Zielgruppenmodelle und Einflussfaktoren. Verwenden Sie KI-Einblicke, um das Targeting abzustimmen und die Kampagnenleistung zu verbessern.
title: Modelle und Erkenntnisse
exl-id: 7a01d6f0-000a-4b9a-8abb-9e7f9c4b1679
feature: Predictive Audiences
TQID: 'https://experienceleague.adobe.com/ikS8VQJfQ9ndHrtDY5K8GYbNYwJjk1nYkuqxnwfcWPY'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 60e4be0b-b3ea-5f4e-8b8c-da0f5a08dacd
    internal-label: Predictive Audiences
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 2%
---
# Modelle und Erkenntnisse {#models-and-insights}

Die Leistung Ihrer Modelle hängt von der Qualität und Vollständigkeit der Eingabedaten ab. Sehen Sie sich den wichtigsten Einflussfaktor für jedes Ihrer Likelihood-KI-Modelle an. Sehen Sie sich auch die wichtigsten Faktoren an, die zu einer höheren/niedrigeren Veranstaltungsregistrierung, Veranstaltungsteilnahme oder Abmeldungen führen.

>[!NOTE]
>
>Mit (+) gekennzeichnete Verhaltensweisen beeinflussen Vorhersagen positiv (und umgekehrt).

Verwenden Sie Folgendes, um den Zustand Ihres Modells zu bewerten.

Navigieren Sie im Bereich **[!UICONTROL Admin]** von Marketo Engage zum Abschnitt **[!UICONTROL Modelle und Datenintegrität]** unter **[!UICONTROL Prognostizierende Zielgruppen]**. Hier werden alle Modelle und deren Status angezeigt.

![Bild eins](assets/models-and-insights-1.png)

* **Trainings-Status**: Gibt an, ob Ihr Modell aktiv trainiert (Prognosen werden verbessert). Das Training findet automatisch alle zwei Wochen statt. Bei allen Modellen, die _verarbeitet werden_, kann die Fertigstellung bis zu 24 Stunden dauern. Wenden Sie sich bei _fehlgeschlagenen_ Modellen an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}.
* **Scoring-Status**: Gibt an, ob Ihr Modell aktiv Prognosen (Wahrscheinlichkeitsprozentsätze) für Programmmitglieder berechnet.
* **Leistung**: Kategorisierung der Konsistenz Ihres Modells auf der Grundlage von Datenvollständigkeit und Datenqualität (siehe unten).
* **Datenvollständigkeit**: Prozentsatz der Datenattribute, die vorhanden/vollständig sind.
* **Datenqualität**: Prozentsatz der Attribute, die gute, verwendbare Daten enthalten.
* **Zuletzt trainiert**: Das Datum des Modells, das aus der Bewertung zwischen dem aktuellen Modell und dem neuen Modell, das alle zwei Wochen trainiert wird, am besten hervorgeht.
