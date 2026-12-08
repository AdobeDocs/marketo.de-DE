---
unique-page-id: 2359418
description: Importieren einer Liste mit Personen – Marketo-Dokumente – Produktdokumentation
title: Importieren einer Liste mit Personen
exl-id: a85ec787-7b22-4666-84fd-d7bf23d32cd4
feature: Getting Started
TQID: 'https://experienceleague.adobe.com/5iRoY4XVNB608Y3SxMYrALr4bhHGUl8zOk0gUtAdamc'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
subfeature_v2:
  - id: ffdd6159-0e10-4a57-8021-94e93bab8183
    internal-label: Event programs
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 20b0f080c35bf826a85f78f7e96d239788a9fc8a
workflow-type: tm+mt
source-wordcount: '621'
ht-degree: 90%
---
# Importieren einer Liste mit Personen {#import-a-list-of-people}

## Aufgabe: Importieren einer Tabellenkalkulationsliste mit Teilnehmerinnen und Teilnehmern an einer Messe in Ihre Datenbank {#mission-import-a-spreadsheet-list-of-trade-show-attendees-into-your-database}

>[!PREREQUISITES]
>
>[Einrichten und eine Person hinzufügen](/help/marketo/getting-started/quick-wins/get-set-up-and-add-a-person.md){target="_blank"}

In diesem Tutorial erfahren Sie, wie Sie Personen aus einer Tabellenkalkulationsdatei in Marketo importieren.

## Schritt 1: Herunterladen und Bearbeiten einer Tabellenkalkulation {#step-download-and-edit-a-spreadsheet}

1. Laden Sie zunächst unsere Übungsdatei ([**tradeshow-attendes.csv**](/help/marketo/getting-started/assets/tradeshow-attendees.csv){target="_blank"}) auf Ihren Computer herunter.

   ![](assets/import-a-list-of-people-1.png)

   >[!NOTE]
   >
   >Verwenden Sie beim Importieren eines Datums dieses Format: **9/21/20** (Monat/Tag/Jahr).

   >[!NOTE]
   >
   >Alle importierten Datums-/Uhrzeitfelder werden als Central Time behandelt. Wenn Sie Datums-/Zeitfelder in einer anderen Zeitzone haben, können Sie eine Excel-Formel verwenden, um sie in Central Time (America/Chicago) umzuwandeln.

1. Fügen Sie Ihren eigenen Vornamen, Nachnamen, eine echte E-Mail-Adresse (damit Sie die Nurturing-E-Mails erhalten können, die Sie in der nächsten Aufgabe senden werden) und Ihre Berufsbezeichnung hinzu. Speichern Sie die Datei auf Ihrem Computer.

   ![](assets/import-a-list-of-people-2.png)

   >[!CAUTION]
   >
   >* Achten Sie darauf, dass E-Mail-Adressen nur ASCII-Zeichen enthalten dürfen.
   >
   >* Marketo unterstützt **keine** E-Mail-Adressen, die Emojis enthalten.
   >
   >* Der Import von `NULL`-Werten über CSV könnte zu einer „Änderung des Datenwerts“ bei numerischen Felder im [Aktivitätsprotokoll](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/managing-people-in-smart-lists/locate-the-activity-log-for-a-person.md){target="_blank"} einer Person führen, _selbst wenn die Felder bereits leer sind_. Wenn Sie über [intelligente Kampagnen](/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/understanding-smart-campaigns.md){target="_blank"} verfügen, die den Filter „Datenwert geändert“ oder den Trigger „Datenwertänderungen“ verwenden, kann dies dazu führen, dass sich Personen für diese Kampagnen qualifizieren, obwohl sich die Daten tatsächlich nicht ändern. Sie können [Beschränkungen](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/using-smart-lists/add-a-constraint-to-a-smart-list-filter.md){target="_blank"} verwenden, um sicherzustellen, dass sich beim Import niemand für diese Kampagnen qualifiziert.

## Schritt 2: Erstellen eines Programms {#step-create-a-program}

1. Navigieren Sie zum Bereich **[!UICONTROL Marketing-Aktivitäten]**.

   ![](assets/import-a-list-of-people-3.png)

1. Wählen Sie den Ordner **Lernen** aus und klicken Sie dann unter **[!UICONTROL Neu]** auf **[!UICONTROL Neues Programm]**.

   ![](assets/import-a-list-of-people-4.png)

1. **Nennen** Sie das Programm „Mein Messeprogramm“ und wählen Sie als **[!UICONTROL Programmtyp]** die Option „Ereignis“.

   ![](assets/import-a-list-of-people-5.png)

1. Wählen Sie **[!UICONTROL Fachmesse]** für den **[!UICONTROL Kanal]** und klicken Sie auf **[!UICONTROL Erstellen]**.

   ![](assets/import-a-list-of-people-6.png)

>[!NOTE]
>
>Ereignisprogramme finden an bestimmten Terminen statt. Erfahren Sie mehr über [**Ereignisse**](/help/marketo/product-docs/demand-generation/events/understanding-events/understanding-event-programs.md){target="_blank"}.

## Schritt 3: Importieren Ihrer Tabelle in Marketo {#step-import-your-spreadsheet-into-marketo}

1. Klicken Sie in **Mein Messeprogramm** auf **[!UICONTROL Neu]** und wählen Sie **[!UICONTROL Neues lokales Asset]**.

   ![](assets/import-a-list-of-people-7.png)

1. Wählen Sie **[!UICONTROL Liste]**.

   ![](assets/import-a-list-of-people-8.png)

1. **Nennen** Sie die Liste „Messeteilnehmer“ und klicken Sie auf **[!UICONTROL Erstellen]**.

   ![](assets/import-a-list-of-people-9.png)

1. Klicken Sie in Ihrer Liste **[!UICONTROL Messeteilnehmer]** auf **[!UICONTROL Listenaktionen]** und wählen Sie **[!UICONTROL Liste importieren]**.

   ![](assets/import-a-list-of-people-10.png)

   >[!CAUTION]
   >
   >Wenn Sie Ihre eigene CSV-Datei verwenden, stellen Sie sicher, dass diese mit UTF-8, UTF-16, Shift-JIS oder EUC-JP codiert ist.

   >[!NOTE]
   >
   >Die Größenbeschränkung für CSV-Dateien beträgt 100 MB.

1. **[!UICONTROL Navigieren]** Sie auf Ihrem Computer zur Tabellenkalkulationsdatei **tradeshow-attendes.csv** und klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/import-a-list-of-people-11.png)

   >[!NOTE]
   >
   >Im Listenimportmodus bedeutet die Auswahl von **[!UICONTROL Neue Personen und Aktualisierungen überspringen]**, dass es keine Auswirkungen auf bestehende Personendatensätze gibt und keine Aktivitäten protokolliert werden. Verwenden Sie diesen Modus, wenn Sie zur Verwendung in Ihren Marketing-Aktivitäten eine schnelle, vorab gefilterte statische Liste der vorhandenen Personen wünschen. Wenn Sie diesen Modus auswählen, geschieht Folgendes:
   >
   > * Erstellung neuer Personen überspringen
   > * Personen-Feldaktualisierungen überspringen
   > * Aktivitätsprotokollierung überspringen

1. Ordnen Sie Ihre Felder [!UICONTROL Listenspalte] den entsprechenden Marketo-Feldern zu und klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/import-a-list-of-people-12.png)

   >[!TIP]
   >
   >Spaltenüberschriften sollten immer genau mit dem Feld übereinstimmen (Groß- und Kleinschreibung berücksichtigen), damit bei der automatischen Zuordnung optimale Ergebnisse erzielt werden. Wenn Sie benutzerdefinierte Felder verwenden, die in der Dropdown-Liste nicht angezeigt werden, gehen Sie zurück und [erstellen Sie sie](/help/marketo/product-docs/administration/field-management/create-a-custom-field-in-marketo.md){target="_blank"}, damit sie zu Optionen werden können.

   >[!NOTE]
   >
   >Wenn Sie bestimmte Felder nicht importieren möchten, wählen Sie im Dropdown-Menü „Marketo-Feld“ die Option **Ignorieren** aus.

1. Wenn Sie [Personenpartitionen](https://experienceleague.adobe.com/en/docs/marketo/using/product-docs/administration/workspaces-and-person-partitions/understanding-workspaces-and-person-partitions#person-partitions){target="_blank"} eingerichtet haben, wählen Sie hier die gewünschte aus. Wählen Sie **Mein Messeprogramm** als **[!UICONTROL Akquiseprogramm]** und klicken Sie dann auf **[!UICONTROL Importieren]**.

   ![](assets/import-a-list-of-people-13-new.png)

1. Warten Sie, bis Ihre Personen importiert sind, und schließen Sie dann das Popup mit dem Importfortschritt.

   ![](assets/import-a-list-of-people-14.png)

1. Wieder zurück in **Mein Messeprogramm** klicken Sie auf die Registerkarte **[!UICONTROL Mitglieder]**. Alle gerade importierten Personen werden angezeigt.

   ![](assets/import-a-list-of-people-15.png)

>[!NOTE]
>
>Sie können den Erfolg Ihres Programms analysieren, indem Sie die Programmmitgliedschaft verfolgen. Erfahren Sie mehr über [**Programme**](/help/marketo/product-docs/core-marketo-concepts/programs/creating-programs/understanding-programs.md){target="_blank"}.

## Aufgabe abgeschlossen {#mission-complete}

Ihre Messeteilnehmer sind nun Mitglieder Ihres Marketo-Programms!

<br> 

[◄ Aufgabe 4: Automatische E-Mail-Antwort](/help/marketo/getting-started/quick-wins/email-auto-response.md)

[Aufgabe 6: Schrittweises Nurturing ►](/help/marketo/getting-started/quick-wins/drip-drip-nurture.md)
