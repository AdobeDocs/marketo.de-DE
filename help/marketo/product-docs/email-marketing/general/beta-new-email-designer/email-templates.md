---
description: Erfahren Sie mehr über E-Mail-Vorlagen in der neuen E-Mail-Designer. Erstellen und Wiederverwenden von Vorlagen für eine schnellere E-Mail-Erstellung in Marketo Engage.
title: E-Mail-Vorlagen
hide: true
feature: Email Editor
exl-id: 9e1d81fb-28f5-47d4-b813-950462fee81d
TQID: 'https://experienceleague.adobe.com/z-unNOgHUxTyNSc8P5r7-xbP8AQd79P3Z0qz3uZkKqw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
subfeature_v2:
  - id: efc9a24a-a6a4-449d-a3e6-44f6c74dfd46
    internal-label: Adobe Identity Management
  - id: eeae636f-f283-4051-94f0-4d74945464fb
    internal-label: Email Editor
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1783'
ht-degree: 7%
---
# E-Mail-Vorlagen {#email-templates}

Für einen beschleunigten und verbesserten Design-Prozess können Sie eigenständige E-Mail-Vorlagen erstellen, um benutzerdefinierte Inhalte einfach wiederzuverwenden.

>[!IMPORTANT]
>
>Dieser Artikel richtet sich nur an Mitglieder der neuen Betaversion von Marketo Engage Email Designer. Bitte nicht verbreiten.

>[!PREREQUISITES]
>
>Um auf den neuen E-Mail-Designer zugreifen zu können, muss Ihr Marketo Engage-Abonnement auf das [Adobe Identity Management System (IMS)](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview) migriert werden. Wenn dies noch nicht geschehen ist und Sie eine Beschleunigung dieses Prozesses wünschen, wenden Sie sich bitte an das Adobe-Accountteam (Ihre Kundenbetreuung) oder an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de).

>[!NOTE]
>
>E-Mail-Vorlagen im neuen E-Mail-Designer können nur zum Erstellen von E-Mails im neuen E-Mail-Designer verwendet werden. Sie können im alten E-Mail-Editor nicht referenziert werden.

## E-Mail-Vorlage erstellen {#create-an-email-template}

1. Melden Sie sich über die [Adobe Experience Cloud](https://experiencecloud.adobe.com/){target="_blank"} bei Marketo Engage an.

1. Wählen Sie in My Marketo **Design Studio** aus.

   ![](assets/create-an-email-template-1.png)

1. Wählen Sie in der Struktur **E-Mail-Vorlagen (neuer Editor)** aus.

   ![](assets/create-an-email-template-2.png)

1. Klicken Sie auf die Schaltfläche **Vorlage erstellen**.

   ![](assets/create-an-email-template-3.png)

1. Geben Sie einen Vorlagennamen und eine optionale Beschreibung ein. Klicken Sie auf **Erstellen**.

   ![](assets/create-an-email-template-4.png)

## Entwerfen einer Vorlage {#design-your-template}

Auf der Seite _Vorlage entwerfen_ können Sie aus einigen Optionen auswählen. [Von Grund auf gestalten](#design-from-scratch), [Eigene HTML importieren](#import-html), oder [Vorhandene Vorlage auswählen](#choose-a-template) (eines unserer Beispiele oder eines, das Sie bereits gespeichert haben).

![](assets/design-your-template-1.png)

### Von Grund auf gestalten {#design-from-scratch}

Definieren Sie Ihre Inhalte, indem Sie strukturelle Elemente mit einfachen Drag-and-Drop-Aktionen hinzufügen und verschieben.

1. Wählen Sie auf der Seite _Vorlage entwerfen_ **Von Grund auf entwerfen**.

1. [Struktur und Inhalt hinzufügen](#add-structure-and-content).

### HTML importieren {#import-your-html}

Sie können vorhandene HTML-Inhalte importieren, um Ihre E-Mail-Vorlagen zu entwerfen. Der Inhalt kann wie folgt lauten:

* Eine HTML-Datei mit integriertem Stylesheet

* Eine ZIP-Datei, die eine HTML-Datei, das Stylesheet (.css) und Bilder enthält

>[!NOTE]
>
>Die Dateistruktur des komprimierten Ordners ist freigestellt. Verweise müssen jedoch relativ sein und mit der Baumstruktur des ZIP-Ordners übereinstimmen.

1. Wählen Sie auf der Seite _Vorlage entwerfen_ **HTML importieren**.

1. Ziehen Sie die gewünschte HTML- oder ZIP-Datei per Drag-and-Drop (oder wählen Sie eine Datei auf Ihrem Computer aus) und klicken Sie auf **Importieren**.

   ![](assets/import-your-html-1.png)

   >[!NOTE]
   >
   >Wenn der HTML-Inhalt hochgeladen wird, befindet sich der Inhalt im Kompatibilitätsmodus . In diesem Modus können Sie nur Ihren Text personalisieren, Links hinzufügen oder Assets zu Ihren Inhalten hinzufügen.

1. Um die Inhaltskomponenten von Email Designer nutzen zu können, klicken Sie auf die Registerkarte **HTML Converter** und dann auf **Konvertieren**.

   >[!CAUTION]
   >
   >Einen `<table>`-Tag als erste Ebene in einer HTML-Datei zu verwenden kann zum Verlust des Stils führen, einschließlich der Einstellungen für Hintergrund und Breite im Tag der obersten Ebene.

Sie können jetzt Ihre importierte Datei nach Bedarf mit dem visuellen E-Mail-Editor personalisieren.

### Vorlage wählen {#choose-a-template}

Es gibt zwei Arten von Vorlagen zur Auswahl.

* **Beispielvorlagen**: Marketo Engage bietet vier vordefinierte E-Mail-Vorlagen.

* **Gespeicherte Vorlagen**: Hierbei handelt es sich um Vorlagen, die Sie im Menü Vorlagen von Grund auf neu erstellt haben, oder um eine E-Mail, die Sie erstellt und als Vorlage gespeichert haben.

>[!BEGINTABS]

>[!TAB Beispielvorlagen]

Wählen Sie eine der vordefinierten Vorlagen für einen Vorsprung beim Design Ihrer E-Mail-Vorlage.

1. Die Registerkarte Beispielvorlagen ist standardmäßig geöffnet.

1. Select : Die Vorlage, die Sie verwenden möchten.

   ![](assets/sample-templates-1.png)

1. Klicken Sie auf **Diese Vorlage verwenden**.

   ![](assets/sample-templates-2.png)

1. Bearbeiten Sie den Inhalt nach Bedarf mit dem visuellen Content Designer.

>[!TAB Gespeicherte Vorlagen]

1. Klicken Sie auf die Registerkarte **Gespeicherte Vorlagen** und wählen Sie die gewünschte Vorlage aus.

   ![](assets/saved-templates-1.png)

1. Klicken Sie auf **Diese Vorlage verwenden**.

   ![](assets/saved-templates-2.png)

1. Bearbeiten Sie den Inhalt nach Bedarf mit dem visuellen Content Designer.

>[!ENDTABS]

## Hinzufügen von Struktur und Inhalten {#add-structure-and-content}

1. Um mit dem Erstellen oder Ändern von Inhalten zu beginnen, ziehen Sie ein Element per Drag-and-Drop aus „Strukturen“ auf die Arbeitsfläche. Bearbeiten Sie die Einstellungen im Bereich auf der rechten Seite.

   >[!TIP]
   >
   >Select definiert mithilfe der Komponente n:n Spalte die Anzahl der Spalten (zwischen drei und 10). Sie können auch die Breite jeder Spalte definieren, indem Sie die Pfeile unter die Spalte verschieben.

   ![](assets/add-structure-and-content-1.png)

   >[!NOTE]
   >
   >Die Größe einer Spalte darf nicht kleiner als 10 % der Gesamtbreite der Strukturkomponente sein. Nur leere Spalten können entfernt werden.

1. Ziehen Sie aus dem Abschnitt Inhalte die gewünschten Elemente per Drag-and-Drop in eine oder mehrere Strukturkomponenten.

   ![](assets/add-structure-and-content-2.png)

1. Jede Komponente kann über die Registerkarten Einstellungen oder Stil angepasst werden. Ändern Sie Schriftart, Textstil, Rand und mehr.

### Assets hinzufügen {#add-assets}

Fügen Sie Bilder hinzu, die im Abschnitt [Bilder und Dateien](/help/marketo/product-docs/demand-generation/images-and-files/add-images-and-files-to-marketo.md){target="_blank"} Ihrer Marketo Engage-Instanz gespeichert sind.

>[!NOTE]
>
>Bilder können nur im neuen Designer hinzugefügt werden, andere Dateitypen sind derzeit nicht möglich.

1. Um auf Ihre Bilder zuzugreifen, klicken Sie auf das Symbol Asset-Wähler .

   ![](assets/add-assets-1.png)

1. Ziehen Sie das gewünschte Bild per Drag-and-Drop in eine Strukturkomponente .

   ![](assets/add-assets-2.png)

   >[!NOTE]
   >
   >Um ein vorhandenes Bild zu ersetzen, wählen Sie es aus und klicken Sie dann auf der Registerkarte „Einstellungen“ auf **Asset für Select**.

### Ebenen, Einstellungen und Stile {#layers-settings-styles}

Öffnen Sie den Navigationsbaum, um auf bestimmte Strukturen und deren Spalten/Komponenten zuzugreifen und so eine präzisere Bearbeitung zu ermöglichen. Um darauf zuzugreifen, klicken Sie auf das Symbol Navigationsbaum .

![](assets/layers-settings-styles-1.png)

Im folgenden Beispiel werden Schritte zum Anpassen des Abstands und der vertikalen Ausrichtung innerhalb einer aus Spalten zusammengesetzten Strukturkomponente beschrieben.

1. Select verwendet die Spalte in der Strukturkomponente direkt auf der Arbeitsfläche oder unter Verwendung des links angezeigten _Navigationsbaums_.

1. Klicken Sie in der Spaltensymbolleiste auf das Tool _[!UICONTROL Select a column]_ und wählen Sie das Tool aus, das Sie bearbeiten möchten.

   Sie können sie auch im Strukturbaum auswählen. Die bearbeitbaren Parameter für diese Spalte werden auf den Registerkarten _[!UICONTROL Einstellungen]_ und _[!UICONTROL Stile]_ auf der rechten Seite angezeigt.

   ![](assets/layers-settings-styles-2.png)

1. Um die Spalteneigenschaften zu bearbeiten, klicken Sie auf die Registerkarte _[!UICONTROL Stile]_ auf der rechten Seite und ändern Sie sie entsprechend Ihren Anforderungen:

   * Für **[!UICONTROL Hintergrund]** ändern Sie die Hintergrundfarbe nach Bedarf.

     Deaktivieren Sie das Kontrollkästchen für einen transparenten Hintergrund. Aktivieren Sie die Einstellung **[!UICONTROL Hintergrundbild]**, um ein Bild anstelle einer Volltonfarbe als Hintergrund zu verwenden.

   * Für **[!UICONTROL Ausrichtung]** wählen Sie das Symbol _Oben_, _Mitte_ oder _Unten_ aus.
   * Für **[!UICONTROL Abstand]** definieren Sie den Abstand für alle Seiten.

     Select **[!UICONTROL Unterschiedlicher Abstand für jede Seite]**, wenn Sie den Abstand anpassen möchten. Klicken Sie auf das Symbol _Sperren_, um die Synchronisierung aufzuheben.

   * Erweitern Sie den Abschnitt **[!UICONTROL Erweitert]**, um Inline-Stile für die Spalte zu definieren.

   ![](assets/layers-settings-styles-3.png)

1. Wiederholen Sie diese Schritte nach Bedarf, um die Ausrichtung und den Abstand für die anderen Spalten in der Komponente anzupassen.

1. Speichern Sie Ihre Änderungen.

### Personalisieren von Inhalten {#personalize-content}

Token funktionieren im neuen Editor genauso wie im alten, aber das Symbol sieht anders aus. Im folgenden Beispiel wird das Hinzufügen eines Vornamen-Tokens mit Fallback-Text beschrieben.

1. Select - die Textkomponente. Platzieren Sie den Cursor an der gewünschten Stelle, an der das Token angezeigt werden soll, und klicken Sie auf das Symbol **Personalisierung hinzufügen**.

   ![](assets/personalize-content-1.png)

1. Klicken Sie auf den gewünschten [Token-Typ](/help/marketo/product-docs/demand-generation/landing-pages/personalizing-landing-pages/tokens-overview.md){target="_blank"}.

   ![](assets/personalize-content-2.png)

1. Suchen Sie das gewünschte Token und klicken Sie auf das Symbol **…** (durch Klicken auf das Symbol + wird stattdessen ein Token ohne Fallback-Text hinzugefügt).

   ![](assets/personalize-content-3.png)

   >[!NOTE]
   >
   >„Fallback-Text“ ist der neue Editor-Begriff für den Standardwert. Beispiel: ``{{lead.First Name:default=Friend}}``. Dies wird empfohlen, wenn in dem von Ihnen ausgewählten Feld kein Wert für die Person vorhanden ist.

1. Legen Sie Ihren Fallback-Text fest und klicken Sie auf **Hinzufügen**.

   ![](assets/personalize-content-4.png)

1. Klicken Sie auf **Speichern**.

### URL-Tracking bearbeiten {#edit-url-tracking}

Manchmal soll die Marketo-Tracking-URL nicht für einen Link in einer E-Mail aktiviert werden. Dies ist nützlich, wenn die Zielseite URL-Parameter nicht unterstützt und zu einem fehlerhaften Link führen kann.

1. Klicken Sie auf das Symbol Links , um alle URLs in Ihrer E-Mail anzuzeigen.

   ![](assets/edit-url-tracking-1.png)

1. Klicken Sie auf das Stiftsymbol, um das Tracking für beliebige Links zu bearbeiten.

1. Klicken Sie auf die Dropdown-Liste **Tracking-Typ** und treffen Sie Ihre Auswahl.

   ![](assets/edit-url-tracking-2.png)

   <table><tbody>
     <tr>
       <td><b>Tracking ohne mkt_tok</b></td>
       <td>Aktiviert das Tracking der URL ohne Verwendung des Abfragezeichenfolgenparameters mkt_tok in der Ziel-URL</td>
     </tr>
     <tr>
       <td><b>Nachverfolgen mit mkt_tok</b></td>
       <td>Aktiviert das Tracking der URL mithilfe des Abfragezeichenfolgenparameters „mkt_tok“ in der Ziel-URL</td>
     </tr>
     <tr>
       <td><b>Nicht verfolgen</b></td>
       <td>Deaktiviert das Tracking der URL</td>
     </tr>
   </tbody>
   </table>

1. Optional können Sie der URL einen Titel geben oder Tags hinzufügen.

1. Klicken Sie auf **Speichern**, wenn Sie fertig sind.

### Optionen anzeigen {#view-options}

Nutzen Sie die Ansicht- und Inhaltsvalidierungsoptionen, die im visuellen E-Mail-Editor verfügbar sind.

* Zoomen Sie den Inhalt mit den voreingestellten Zoom-Optionen ein/aus.

* Inhalte auf Desktop-, Mobile- oder Nur-Text-/Nur-Text-Kanälen anzeigen.

  * Klicken Sie auf das Symbol Live-Ansicht (Auge) für die geräteübergreifende Inhaltsvorschau.

  * Select ist eines der Standardgeräte oder gibt benutzerdefinierte Dimensionen ein, um eine Vorschau Ihres Inhalts anzuzeigen.

### Mehr Optionen {#more-options}

Unter den **Mehr** Optionen im Inhaltseditor können Sie die folgenden Aktionen durchführen:

![](assets/more-options-1.png)

* **Vorlage zurücksetzen**: Select dies, um die visuelle E-Mail-Designer-Arbeitsfläche zu leeren und die Inhaltserstellung neu zu starten.

* **Design ändern**: Kehren Sie zur Seite _Vorlage entwerfen_ zurück. Von hier aus können Sie jede beliebige Aktion ausführen, wie im Abschnitt [Erstellen einer Vorlage](#design-your-template) beschrieben.

* **HTML exportieren**: Laden Sie den Inhalt auf der visuellen Arbeitsfläche in das lokale System im HTML-Format herunter, verpackt als ZIP-Datei.

## Vorlagendetails anzeigen {#view-template-details}

Klicken Sie auf der Listenseite _E-Mail-Vorlagen_ auf den Namen einer E-Mail-Vorlage, um deren Details anzuzeigen.

(assets/view-template-details-1.png

Grundlegende Details wie Name und Beschreibung können bearbeitet werden. Klicken Sie auf eine Stelle außerhalb des bearbeiteten Felds, um die Änderungen zu speichern.

Klicken Sie auf **Mehr**, um Ihre Vorlage schnell zu löschen oder zu duplizieren.

Wenn aktive Warnhinweise vorhanden sind (Fehler/Warnungen für die E-Mail-Vorlage), klicken Sie auf Warnhinweise , um die Informationen anzuzeigen.

>[!NOTE]
>
>Diese Warnhinweise verbieten zwar nicht die Verwendung der E-Mail-Vorlage für die E-Mail-Erstellung, die Informationen bieten jedoch Einblick in die Funktionen, die möglicherweise nicht funktionieren, und in die erforderlichen Aktualisierungen, bevor die E-Mail für den Versand verwendet werden kann.

## Anzeigen der von Verweisen verwendeten E-Mail-Vorlage {#email-template-used-by-references}

Klicken Sie in der E-Mail-Vorlagenübersicht auf die Registerkarte **Verwendet von**, um Details dazu anzuzeigen, wo diese E-Mail-Vorlage in Marketo Engage verwendet wurde.

![](assets/email-template-used-by-references-1.png)

## E-Mail-Vorlagen bearbeiten {#edit-email-templates}

Diese Aktion kann übernommen werden aus:

* Registerkarte „Details“ - Klicken Sie auf **E-Mail-Vorlage bearbeiten**.

Diese Aktion führt Sie je nach dem zuletzt gespeicherten Status der E-Mail-Vorlage zur Seite _Vorlage entwerfen_ oder zur Seite des visuellen Inhaltseditors. Von hier aus können Sie den Inhalt Ihrer E-Mail-Vorlage nach Bedarf bearbeiten. Informationen zu den Bearbeitungsoptionen finden Sie unter Erstellen von E-Mail-Vorlagen .

## E-Mail-Vorlagen duplizieren {#duplicate-email-templates}

Es gibt zwei Möglichkeiten, eine E-Mail-Vorlage zu duplizieren:

* Klicken Sie in den E-Mail-Vorlagendetails auf der rechten Seite auf **Mehr** und wählen Sie **Duplizieren**.

  ![](assets/duplicate-email-templates-1.png)

* Klicken Sie auf der Listenseite _E-Mail-Vorlagen_ auf das Symbol Mehr Aktionen (drei Punkte) der gewünschten E-Mail-Vorlage und wählen Sie **Duplizieren**.

Geben Sie im Dialogfeld einen eindeutigen Namen und optional eine Beschreibung ein. Klicken Sie abschließend auf **Duplizieren**.

Die duplizierte E-Mail-Vorlage wird dann auf der Listenseite _E-Mail-Vorlagen_ angezeigt.

## E-Mail-Vorlagen löschen {#delete-email-templates}

Es gibt zwei Möglichkeiten, eine E-Mail-Vorlage zu löschen.

>[!CAUTION]
>
>Das Löschen einer E-Mail-Vorlage kann nicht rückgängig gemacht werden.

* Klicken Sie in den E-Mail-Vorlagendetails auf der rechten Seite auf **Mehr** und wählen Sie **Löschen**.

  ![](assets/delete-email-templates-1.png)

* Klicken Sie auf der Listenseite _E-Mail-Vorlagen_ auf das Symbol Mehr Aktionen (drei Punkte) der gewünschten E-Mail-Vorlage und wählen Sie **Löschen**.

## Massenaktionen {#bulk-actions}

Wählen Sie auf der Listenseite _E-Mail-Vorlagen_ mehrere Vorlagen aus, indem Sie die Kontrollkästchen links auswählen. Unten wird ein Banner angezeigt.

**Löschen**: Sie können maximal 20 Vorlagen gleichzeitig löschen. In einem Bestätigungsdialogfeld können Sie die Aktion abbrechen oder den Löschvorgang bestätigen.

>[!MORELIKETHIS]
>
>[E-Mail-Authoring](/help/marketo/product-docs/email-marketing/general/beta-new-email-designer/email-authoring.md){target="_blank"}: Erfahren Sie, wie Sie im neuen Designer eine E-Mail erstellen, gestalten und auf sie verweisen.
