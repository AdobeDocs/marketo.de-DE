---
unique-page-id: 7512524
description: Hier erhalten Sie Hilfe zu Best Practices für Smart Lists. Erstellen Sie mit diesen Tipps schnellere und genauere Listen.
title: Best Practices für Smart Lists
exl-id: 466de198-1012-4ac3-906c-d41943fe5bc0
feature: Smart Lists
TQID: 'https://experienceleague.adobe.com/Z1k--jj24QHIEThtPbj29i9FBhcEp0Hf9hBeZEgSP3w'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '589'
ht-degree: 1%
---
# Best Practices für Smart Lists {#best-practices-for-smart-lists}

Smart Lists sind das leistungsfähigste Abfrage-Tool im Marketing-Universum. Sie finden die Menschen, die Sie suchen, mit magischer Geschwindigkeit und Leichtigkeit.

Um die Arbeit mit ihnen zu vereinfachen und die Leistung zu optimieren, werden folgende Best Practices bereitgestellt.

>[!NOTE]
>
>**Jeder Marketo Engage-Benutzer ist anders.** Je größer die Datenbank, desto mehr Verarbeitung erfolgt. Je mehr Aktivitäten Sie gespeichert haben, desto länger dauert es, sie zu durchsuchen.
>
>Wenn Sie Langsamkeit verspüren, versuchen Sie die folgenden Tipps. Wenn das Problem weiterhin besteht, wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}.

1. **Verlaufsgrenzwerte -** Verlaufsfilter (auch Aktivitätsfilter genannt) gehören zu den ressourcenintensivsten und zeitaufwendigsten Vorgängen. Wenn Sie sie verwenden müssen, versuchen Sie, den Datumsbereich auf so kurz wie möglich zu beschränken, wodurch der durchsuchbare Datensatz reduziert würde. Darüber hinaus ersetzen Datumsbereiche keine Aufbewahrungsfristen. Beispiel: Wenn die Aktivität, die Sie abfragen, eine Aufbewahrungsfrist von 90 Tagen hat und Sie „Letzte 100 Tage“ auswählen, werden nur Ergebnisse aus den letzten 90 Tagen zurückgegeben. Aufbewahrungsfristen für Aktivitäten [&#x200B; finden Sie hier](https://nation.marketo.com/t5/knowledgebase/marketo-activities-data-retention-policy/ta-p/251480){target="_blank"}.
1. **Verschachtelte Smart-Listen begrenzen -** Begrenzen Sie beim Erstellen einer neuen Smart-Liste die Anzahl der verwendeten Filter „Mitglied der Smart-Liste“. Dies wird als Verschachteln von Smart Lists bezeichnet. Jede Smart List, auf die verwiesen wird, verlängert die Verarbeitungszeit. Verweisen Sie stattdessen entweder auf statische Listen oder verwenden Sie [Segmentierung](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/create-a-segmentation.md){target="_blank"}.
1. **Positive gegenüber negativen Operatoren verwenden -** Obwohl „Nicht“-Filter verfügbar sind, müssen sie den gesamten Datensatz in Ihrer Instanz durchsuchen, was extrem zeitaufwendig sein kann. Positive „is“-Filter können effektivere Suchalgorithmen nutzen.
1. **Vermeiden Sie „Enthält“ -** Wenn Sie nur partielle Daten haben, liefern „Beginnt mit“-Kriterien viel schnellere Ergebnisse als „enthält“. „Is“ wird sogar noch schneller ausgeführt. Vermeiden Sie die Verwendung von „contains“ mit mehreren Werten; die beiden zusammen können eine Kampagne noch weiter verlangsamen.
1. **Zufallsprobe allein verwenden -** Zufallsprobe ist ein spezieller Filter. Nutzen Sie es für sich, um Ihre Leute in vorgefertigte Listen zu setzen. Verwenden Sie dann „Member of List“, um Ihre Smart List superschnell zu machen. Die Zufallsstichprobe funktioniert **NICHT** mit verschachtelten Smart Lists. Der Filter Zufällige Stichprobe funktioniert nicht, wenn es sich um die Smart-Liste handelt, auf die für den Filter „Mitglied der Smart-Liste“ verwiesen wird.
1. **Sparsam mit Inaktivitätsfiltern sein -** Filter wie „Nicht ausgefülltes Formular“ können wirklich nützlich sein, erfordern aber viel mehr Verarbeitungsleistung.
1. **Sparsam beim Einfügen mehrerer Werte -** Mehrfachauswahl ist für das Einfügen von Dutzenden oder möglicherweise Hunderten von Werten konzipiert. Wenn man jedoch zu viele davon einbringt, wird man langsamer werden.
1. **Sparsam sein beim Hinzufügen von Einschränkungen -** Dies sind die winzigen Details einer Regel und der zugehörigen Werte. Je mehr Einschränkungen Sie hinzufügen, desto langsamer wird die Verarbeitungszeit.
1. **Vereinfachen Sie Ihre Kampagnen -** Mehr als 100 unabhängige Regeln benötigen natürlich einige Zeit für die Verarbeitung. Halten Sie es einfach und Sie werden die Geschwindigkeitsgewinne bemerken - und es wird für Sie leichter zu verstehen sein.
1. **Bei Verwendung des E-Mail-Adressen-Filters @ vor dem Domain-Namen einbeziehen** **-** Dadurch wird eine schnellere Abfrage verwendet. Beispiel: Anstatt _E-Mail enthält &#39;somedomain.com&#39;_, verwenden Sie _E-Mail enthält &#39;@somedomain.com_.&#39; Wenn Sie mehrere E-Mail-Adressen mit „contains“ verwenden, müssen ALLE mit &quot;@&quot; beginnen.

>[!TIP]
>
>Marketo Engage kann auf viele Arten verwendet werden und bestimmte Verfahren sind besser für Sie und Ihr Unternehmen. Wenden Sie sich an Ihren Adobe Professional Services-Vertriebsmitarbeiter, wenn Sie Unterstützung benötigen, um Ihre Investition optimal zu nutzen.
