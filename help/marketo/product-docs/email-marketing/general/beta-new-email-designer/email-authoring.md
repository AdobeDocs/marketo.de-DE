---
description: Erfahren Sie mehr über E-Mail-Authoring in der neuen E-Mail-Designer. Erstellen, Personalisieren und Vorschau von E-Mails in Marketo Engage.
title: Erstellung von E-Mails
hide: true
feature: Email Editor
exl-id: bfa8d9c2-93d7-494c-ac5e-f743894c58e7
TQID: 'https://experienceleague.adobe.com/7T6TgUOssFcO0aVuuIMYryuRgYw0YSD7oPNUy7drlDs'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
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
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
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
source-wordcount: '1545'
ht-degree: 7%
---
# Erstellung von E-Mails {#email-authoring}

Erfahren Sie, wie Sie E-Mails in der neuen Marketo Engage E-Mail-Designer erstellen, personalisieren und in der Vorschau anzeigen.

>[!IMPORTANT]
>
>Dieser Artikel richtet sich nur an Mitglieder der neuen Betaversion von Marketo Engage Email Designer. Bitte nicht verbreiten.

>[!PREREQUISITES]
>
>Um auf den neuen E-Mail-Designer zugreifen zu können, muss Ihr Marketo Engage-Abonnement auf das [Adobe Identity Management System (IMS)](https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview) migriert werden. Wenn dies noch nicht geschehen ist und Sie eine Beschleunigung dieses Prozesses wünschen, wenden Sie sich bitte an das Adobe-Accountteam (Ihre Kundenbetreuung) oder an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de).

## Erstellen einer E-Mail {#create-an-email}

1. Melden Sie sich über die [Adobe Experience Cloud](https://experiencecloud.adobe.com/){target="_blank"} bei Marketo Engage an.

1. Wählen Sie in My Marketo **Design Studio** aus.

   ![](assets/create-an-email-1.png)

1. Wählen Sie in der Struktur **E-Mails (neuer Editor)** aus.

   ![](assets/create-an-email-2.png)

1. Klicken Sie auf die Schaltfläche **E-Mail erstellen**.

   ![](assets/create-an-email-3.png)

1. Geben Sie einen E-Mail-Namen und eine Betreffzeile ein. Klicken Sie auf **Erstellen**.

   ![](assets/create-an-email-4.png)

Jetzt ist es an der Zeit, Ihre E-Mail zu entwerfen.

## Wählen des Inhaltstyps {#choose-your-content-type}

1. Klicken Sie in der soeben erstellten E-Mail auf **E-Mail-Inhalt hinzufügen**.

   ![](assets/choose-your-content-type-1.png)

1. Die Seite _E-Mail erstellen_ wird geladen. Sie können aus mehreren Optionen wählen:

* [Von Grund auf gestalten](#design-from-scratch) mit dem visuellen E-Mail-Editor

* [Eigene HTML importieren](#import-html) über eine HTML- oder ZIP-Datei

* [Vorhandene Vorlage Select](#choose-a-template) (eines unserer Beispiele oder eines, das Sie bereits gespeichert haben)

### Von Grund auf gestalten {#design-from-scratch}

Verwenden Sie die folgenden Optionen, um Ihren Inhalt zu definieren, wenn Sie im E-Mail-Editor von Grund auf neu beginnen.

1. Wählen Sie auf der Seite _E-Mail erstellen_ **Von Grund auf gestalten**.

1. [Struktur und Inhalt](#add-structure-and-content) zu Ihrer E-Mail hinzufügen.

1. [Bilder](#add-assets) hinzufügen.

1. [Inhalt personalisieren](#personalize-content).

1. Links überprüfen und Tracking [bearbeiten](#edit-url-tracking).

### Importieren von HTML {#import-html}

Sie können vorhandenen HTML-Inhalt importieren, um Ihre E-Mail zu gestalten. Der Inhalt kann wie folgt lauten:

* Eine HTML-Datei mit integriertem Stylesheet

* Eine ZIP-Datei, die eine HTML-Datei, das Stylesheet (.css) und Bilder enthält

>[!NOTE]
>
>Die Dateistruktur des komprimierten Ordners ist freigestellt. Verweise müssen jedoch relativ sein und mit der Baumstruktur des ZIP-Ordners übereinstimmen.

1. Wählen Sie auf der Seite „Vorlage entwerfen“ die Option **HTML importieren**.

1. Ziehen Sie die gewünschte HTML- oder ZIP-Datei per Drag-and-Drop (oder wählen Sie eine Datei auf Ihrem Computer aus) und klicken Sie auf **Importieren**.

   ![](assets/authoring-import-your-html-1.png)

>[!NOTE]
>
>Wenn der HTML-Inhalt hochgeladen wird, befindet sich der Inhalt im Kompatibilitätsmodus . In diesem Modus können Sie nur Ihren Text personalisieren, Links hinzufügen oder Assets zu Ihren Inhalten hinzufügen.

Mit den [visuellen E-Mail-Editor-Tools](#add-structure-and-content) können Sie gewünschte Änderungen am importierten Inhalt vornehmen.

### Vorlage wählen {#choose-a-template}

Es gibt zwei Arten von Vorlagen zur Auswahl.

* **Beispielvorlagen**: Marketo Engage bietet vier vordefinierte E-Mail-Vorlagen.

* **Gespeicherte Vorlagen**: Hierbei handelt es sich um Vorlagen, die Sie im Menü Vorlagen von Grund auf neu erstellt haben, oder um eine E-Mail, die Sie erstellt und als Vorlage gespeichert haben.

>[!BEGINTABS]

>[!TAB Beispielvorlagen]

Wählen Sie eine der vordefinierten Vorlagen für einen Vorsprung beim Design Ihrer E-Mail-Vorlage.

1. Die Registerkarte Beispielvorlagen ist standardmäßig geöffnet.

1. Select : Die Vorlage, die Sie verwenden möchten.

   ![](assets/authoring-sample-templates-1.png)

1. Klicken Sie auf **Diese Vorlage verwenden**.

   ![](assets/authoring-sample-templates-2.png)

1. Bearbeiten Sie den Inhalt nach Bedarf mit dem visuellen Content Designer.

>[!TAB Gespeicherte Vorlagen]

1. Klicken Sie auf die Registerkarte **Gespeicherte Vorlagen** und wählen Sie die gewünschte Vorlage aus.

   ![](assets/authoring-saved-templates-1.png)

1. Klicken Sie auf **Diese Vorlage verwenden**.

   ![](assets/authoring-saved-templates-2.png)

1. Bearbeiten Sie den Inhalt nach Bedarf mit dem visuellen Content Designer.

>[!ENDTABS]

## Hinzufügen von Struktur und Inhalten {#add-structure-and-content}

1. Um mit dem Erstellen oder Ändern von Inhalten zu beginnen, ziehen Sie ein Element per Drag-and-Drop aus „Strukturen“ auf die Arbeitsfläche. Bearbeiten Sie die Einstellungen im Bereich auf der rechten Seite.

   >[!TIP]
   >
   >Select definiert mithilfe der Komponente n:n Spalte die Anzahl der Spalten (zwischen drei und 10). Sie können auch die Breite jeder Spalte definieren, indem Sie die Pfeile unter die Spalte verschieben.

   ![](assets/authoring-add-structure-and-content-1.png)

   >[!NOTE]
   >
   >Die Größe einer Spalte darf nicht kleiner als 10 % der Gesamtbreite der Strukturkomponente sein. Nur leere Spalten können entfernt werden.

1. Ziehen Sie aus dem Abschnitt Inhalte die gewünschten Elemente per Drag-and-Drop in eine oder mehrere Strukturkomponenten.

   ![](assets/authoring-add-structure-and-content-2.png)

1. Jede Komponente kann über die Registerkarten Einstellungen oder Stil angepasst werden. Ändern Sie Schriftart, Textstil, Rand und mehr.

### Assets hinzufügen {#add-assets}

Fügen Sie Bilder hinzu, die im Abschnitt [Bilder und Dateien](/help/marketo/product-docs/demand-generation/images-and-files/add-images-and-files-to-marketo.md){target="_blank"} Ihrer Marketo Engage-Instanz gespeichert sind.

>[!NOTE]
>
>Bilder können nur im neuen Designer hinzugefügt werden, andere Dateitypen sind derzeit nicht möglich.

1. Um auf Ihre Bilder zuzugreifen, klicken Sie auf das Symbol Asset-Wähler .

   ![](assets/authoring-add-assets-1.png)

1. Ziehen Sie das gewünschte Bild per Drag-and-Drop in eine Strukturkomponente .

   ![](assets/authoring-add-assets-2.png)

   >[!NOTE]
   >
   >Um ein vorhandenes Bild zu ersetzen, wählen Sie es aus und klicken Sie dann auf der Registerkarte „Einstellungen“ auf **Asset für Select**.

### Ebenen, Einstellungen und Stile {#layers-settings-styles}

Öffnen Sie den Navigationsbaum, um auf bestimmte Strukturen und deren Spalten/Komponenten zuzugreifen und so eine präzisere Bearbeitung zu ermöglichen. Um darauf zuzugreifen, klicken Sie auf das Symbol Navigationsbaum .

![](assets/authoring-layers-settings-styles-1.png)

Im folgenden Beispiel werden Schritte zum Anpassen des Abstands und der vertikalen Ausrichtung innerhalb einer aus Spalten zusammengesetzten Strukturkomponente beschrieben.

1. Select verwendet die Spalte in der Strukturkomponente direkt auf der Arbeitsfläche oder unter Verwendung des links angezeigten _Navigationsbaums_.

1. Klicken Sie in der Spaltensymbolleiste auf das Tool _[!UICONTROL Select a column]_ und wählen Sie das Tool aus, das Sie bearbeiten möchten.

   Sie können sie auch im Strukturbaum auswählen. Die bearbeitbaren Parameter für diese Spalte werden auf den Registerkarten _[!UICONTROL Einstellungen]_ und _[!UICONTROL Stile]_ auf der rechten Seite angezeigt.

   ![](assets/authoring-layers-settings-styles-2.png)

1. Um die Spalteneigenschaften zu bearbeiten, klicken Sie auf die Registerkarte _[!UICONTROL Stile]_ auf der rechten Seite und ändern Sie sie entsprechend Ihren Anforderungen:

   * Für **[!UICONTROL Hintergrund]** ändern Sie die Hintergrundfarbe nach Bedarf.

     Deaktivieren Sie das Kontrollkästchen für einen transparenten Hintergrund. Aktivieren Sie die Einstellung **[!UICONTROL Hintergrundbild]**, um ein Bild anstelle einer Volltonfarbe als Hintergrund zu verwenden.

   * Für **[!UICONTROL Ausrichtung]** wählen Sie das Symbol _Oben_, _Mitte_ oder _Unten_ aus.
   * Für **[!UICONTROL Abstand]** definieren Sie den Abstand für alle Seiten.

     Select **[!UICONTROL Unterschiedlicher Abstand für jede Seite]**, wenn Sie den Abstand anpassen möchten. Klicken Sie auf das Symbol _Sperren_, um die Synchronisierung aufzuheben.

   * Erweitern Sie den Abschnitt **[!UICONTROL Erweitert]**, um Inline-Stile für die Spalte zu definieren.

   ![](assets/authoring-layers-settings-styles-3.png)

1. Wiederholen Sie diese Schritte nach Bedarf, um die Ausrichtung und den Abstand für die anderen Spalten in der Komponente anzupassen.

1. Speichern Sie Ihre Änderungen.

### Personalisieren von Inhalten {#personalize-content}

Token funktionieren im neuen Editor genauso wie im alten, aber das Symbol sieht anders aus. Im folgenden Beispiel wird das Hinzufügen eines Vornamen-Tokens mit Fallback-Text beschrieben.

1. Select - die Textkomponente. Platzieren Sie den Cursor an der gewünschten Stelle, an der das Token angezeigt werden soll, und klicken Sie auf das Symbol **Personalisierung hinzufügen**.

   ![](assets/authoring-personalize-content-1.png)

1. Klicken Sie auf den gewünschten [Token-Typ](/help/marketo/product-docs/demand-generation/landing-pages/personalizing-landing-pages/tokens-overview.md){target="_blank"}.

   ![](assets/authoring-personalize-content-2.png)

1. Suchen Sie das gewünschte Token und klicken Sie auf das Symbol **…** (durch Klicken auf das Symbol + wird stattdessen ein Token ohne Fallback-Text hinzugefügt).

   ![](assets/authoring-personalize-content-3.png)

   >[!NOTE]
   >
   >„Fallback-Text“ ist der neue Editor-Begriff für den Standardwert. Beispiel: ``{{lead.First Name:default=Friend}}``. Dies wird empfohlen, wenn in dem von Ihnen ausgewählten Feld kein Wert für die Person vorhanden ist.

1. Legen Sie Ihren Fallback-Text fest und klicken Sie auf **Hinzufügen**.

   ![](assets/authoring-personalize-content-4.png)

1. Klicken Sie auf **Speichern**.

### URL-Tracking bearbeiten {#edit-url-tracking}

Manchmal soll die Marketo-Tracking-URL nicht für einen Link in einer E-Mail aktiviert werden. Dies ist nützlich, wenn die Zielseite URL-Parameter nicht unterstützt und zu einem fehlerhaften Link führen kann.

1. Klicken Sie auf das Symbol Links , um alle URLs in Ihrer E-Mail anzuzeigen.

   ![](assets/authoring-edit-url-tracking-1.png)

1. Klicken Sie auf das Stiftsymbol, um das Tracking für beliebige Links zu bearbeiten.

1. Klicken Sie auf die Dropdown-Liste **Tracking-Typ** und treffen Sie Ihre Auswahl.

   ![](assets/authoring-edit-url-tracking-2.png)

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

## Prüfen von Warnhinweisen {#check-alerts}

Während Sie Ihre Inhalte entwerfen, werden Warnhinweise oben rechts im Bildschirm angezeigt, wenn wichtige Einstellungen fehlen.

Es gibt zwei Arten von Warnhinweisen:

**Warnungen**

Warnhinweise geben Hinweise auf Empfehlungen und zeigen Best Practices, wie etwa:

* **Der Ausschluss-Link ist nicht im E-Mail-Textkörper vorhanden**: Obwohl Abmelde-Links eine Voraussetzung sind, empfiehlt es sich, sie dem Textkörper Ihrer E-Mail hinzuzufügen.

>[!NOTE]
>
>Das Hinzufügen einer Abmelde-Option ist für [operative E-Mails](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md) (ohne Marketing) nicht erforderlich.

* **Textversion von HTML ist leer**: Sie müssen eine Textversion Ihres E-Mail-Textkörpers definieren, für den Fall, dass HTML-Inhalte nicht angezeigt werden können.

* **Leerer Link ist im E-Mail-Textkörper vorhanden**: Überprüfen Sie, ob alle Links in Ihrer E-Mail korrekt sind.

* **E-Mail-Größe überschreitet den Grenzwert von 100 KB**: Stellen Sie sicher, dass die Größe Ihrer E-Mail 100 KB nicht überschreitet, um einen optimalen Versand zu erzielen.

**Fehler**

Fehler verhindern, dass Sie die E-Mail senden oder testen, bis sie behoben sind:

* **Betreffzeile fehlt**: Eine E-Mail-Betreffzeile ist erforderlich.

* **E-Mail-Version der Nachricht ist leer**: Dieser Fehler tritt auf, wenn der E-Mail-Inhalt nicht konfiguriert wurde.

## E-Mail testen {#test-your-email}

Wenn der Nachrichteninhalt definiert ist, können Sie ihn mithilfe von Testprofilen in der Vorschau anzeigen, einen Testversand durchführen und steuern, wie er in gängigen Desktop-, Mobile- und Web-basierten Clients gerendert wird. Wenn Sie personalisierte Inhalte eingefügt haben, können Sie mithilfe von Testprofildaten überprüfen, wie diese in der Nachricht angezeigt werden.

Um eine Vorschau Ihres E-Mail-Inhalts anzuzeigen, klicken Sie auf **Inhalt simulieren** und fügen Sie dann ein Testprofil hinzu, um Ihre Nachricht mithilfe der Testprofildaten zu überprüfen.

![](assets/test-your-email-1.png)

## Referenzieren einer E-Mail {#reference-an-email}

Nachdem Sie eine E-Mail im neuen Editor erstellt haben, können Sie sie in Smart-Kampagnen und/oder Smart-Listen wie bei jeder anderen E-Mail referenzieren.

* Verweisen Sie in einer Smart-Liste darauf, indem Sie [&#x200B; die üblichen Schritte ausführen](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/creating-a-smart-list/create-a-smart-list.md).

* Referenzieren Sie sie in einer Smart-Kampagne, indem Sie [&#x200B; die üblichen Schritte ausführen](/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/creating-a-smart-campaign/create-a-new-smart-campaign.md).

>[!NOTE]
>
>Es können nur gespeicherte E-Mails referenziert werden. Im neuen E-Mail-Designer gibt es keinen Status „Genehmigt“.

>[!MORELIKETHIS]
>
>[E-Mail-Vorlagen](/help/marketo/product-docs/email-marketing/general/beta-new-email-designer/email-templates.md){target="_blank"}: Erfahren Sie, wie Sie im neuen Designer eine E-Mail-Vorlage erstellen, gestalten und darauf zugreifen können.
