---
solution: Marketo Engage
product: marketo
title: Fragmente
description: Erfahren Sie, wie Sie Fragmente als wiederverwendbare E-Mail-Komponenten erstellen und verwenden. Hinzufügen visueller Inhaltsfragmente zu E-Mails und Vorlagen.
level: Beginner, Intermediate
feature: Email Designer
exl-id: abc065a0-cd2f-4f0f-a5f2-228b833b99a8
TQID: 'https://experienceleague.adobe.com/sGWGa3VQda--5A2JtkUjFmqIUD2CG3RhrhoJtcRvAMs'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
  - id: f8f7d99a-f455-45bb-8028-428a55a7130b
    internal-label: Email Designer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f3418961b6e4611317b38dcd54a76871e9f2560d
workflow-type: tm+mt
source-wordcount: '1976'
ht-degree: 2%
---
# Fragmente

Ein Fragment ist eine wiederverwendbare Komponente, die in einer oder mehreren E-Mails und E-Mail-Vorlagen referenziert werden kann. Normalerweise handelt es sich dabei um einen Inhaltsblock (Text, Bild oder beides), der schnell in Ihr Projekt eingefügt werden kann. Mit dieser Funktion können Sie mehrere benutzerdefinierte Inhaltsbausteine vorab erstellen, um E-Mail-Inhalte für einen verbesserten Design-Prozess zusammenzustellen. Häufige Anwendungsfälle sind u. a. Kopf-/Fußzeilen-Inhaltsbausteine für E-Mails, Einladungsbanner für Veranstaltungen, saisonale Nachrichten und mehr.

>[!NOTE]
>
>Fragmente entsprechen [Snippets](/help/marketo/product-docs/personalization/segmentation-and-snippets/snippets/create-a-snippet.md){target="_blank"} im alten E-Mail-Editor.

So verwenden Sie Fragmente in Ihren Workflows optimal:

* _Fragmente erstellen_ - Erstellen Sie visuelle Fragmente, entweder von Grund auf neu oder indem Sie Inhalte als Fragment aus dem visuellen Inhaltseditor speichern.
* _Fragmente wiederverwenden_ - Verwenden Sie sie so oft wie nötig in Ihren Inhalten.

## Visuelle Fragmente {#visual-fragments}

Visuelle Fragmente sind vordefinierte visuelle Blöcke, die (mit dem Visual Content Editor) erstellt wurden und die in mehreren E-Mail- oder E-Mail-Vorlagen wiederverwendet werden können.

## Aufrufen und Verwalten von Fragmenten {#access-and-manage-fragments}

Um auf visuelle Fragmente zuzugreifen, navigieren Sie zu **Design Studio** in Marketo Engage. Klicken Sie in der Baumstruktur links auf **[!UICONTROL Fragmente (Neu)]**.

![Zugriff auf Fragmente](assets/access-and-manage-fragments-1.png){width="600" zoomable="yes"}

Standardmäßig wird die Tabelle nach der Spalte _[!UICONTROL Geändert]_ sortiert. Klicken Sie auf Andere Spaltentitel, um zu ändern, nach welchem Element die Tabelle sortiert wird. Klicken Sie erneut auf denselben Titel, um zwischen aufsteigender und absteigender Reihenfolge zu wechseln.

### Suchen und Filtern

Verwenden Sie die Suchleiste, um ein Fragment anhand des Namens zu finden. Klicken Sie auf das Symbol _Filter_ ( ![Filtersymbol](assets/icon-filter.svg) ), um die verfügbaren Filteroptionen anzuzeigen und die gewünschten Einstellungen auszuwählen.

![Filtern der angezeigten Fragmente](assets/access-and-manage-fragments-2.png){width="700" zoomable="yes"}

### Anpassen der Spalten {#customize-the-column-display}

Passen Sie die Spalten an, die Sie in der Tabelle anzeigen möchten, indem Sie oben rechts auf das Symbol _Tabelle anpassen_ (![Symbol „Tabelle anpassen“](assets/icon-column-settings.svg) ) klicken.

Wählen Sie die gewünschten Spalten aus und klicken Sie auf **[!UICONTROL Anwenden]**.

![Anpassen der modalen Tabelle](assets/access-and-manage-fragments-3.png){width="400" zoomable="yes"}

### Fragmentstatus {#fragment-status}

Der Fragmentstatus bestimmt seine Verfügbarkeit zur Verwendung in einer E-Mail oder E-Mail-Vorlage und die Änderungen, die Sie daran vornehmen können.

<table>
<tbody>
  <tr>
    <td width="25%"><b>Entwurf</b></td>
    <td width="75%">Wenn Sie ein Fragment erstellen, befindet es sich im Entwurfsstatus . Er bleibt ein Entwurf, bis Sie ihn zur Verwendung in einer E-Mail oder E-Mail-Vorlage veröffentlichen.
    <p>Verfügbare Aktionen:
    <li>Alle Details bearbeiten</li>
    <li>In Visual Designer bearbeiten</li>
    <li>Veröffentlichen</li>
    <li>Duplizieren</li>
    <li>Löschen</li>
  </td>
  <tr>
    <td><b>Veröffentlicht</b></td>
    <td>Wenn Sie ein Fragment veröffentlichen, wird es zur Verwendung in einer E-Mail oder E-Mail-Vorlage verfügbar. Veröffentlichte Fragmentinhalte können im visuellen Designer nicht geändert werden.
    <p>Verfügbare Aktionen:
    <li>Beschreibung bearbeiten.</li>
    <li>Hinzufügen zu einer E-Mail oder Vorlage</li>
    <li>Versionsentwurf erstellen</li>
    <li>Duplizieren</li>
    <li>Löschen (wenn nicht in Gebrauch)</li>
    </td>
  </tr>
  <tr>
    <td style="width:25%"><b>Mit Entwurf veröffentlicht</b></td>
    <td style="width:75%">Wenn Sie einen Entwurf aus einem veröffentlichten Fragment erstellen, bleibt die veröffentlichte Version zur Verwendung in einer E-Mail- oder E-Mail-Vorlage verfügbar und der Entwurfsinhalt kann im visuellen Designer geändert werden. Wenn Sie die Entwurfsversion veröffentlichen, ersetzt sie die aktuelle veröffentlichte Version, und der Inhalt wird in <i>allen</i> E-Mails und E-Mail-Vorlagen, in denen sie verwendet wird, aktualisiert.
    <p>Verfügbare Aktionen:
    <li>Beschreibung bearbeiten.</li>
    <li>Hinzufügen zu einer E-Mail oder Vorlage</li>
    <li>Bearbeiten der Entwurfsversion in Visual Designer</li>
    <li>Entwurfsversion veröffentlichen</li>
    <li>Duplizieren</li>
    <li>Löschen (wenn nicht in Gebrauch)</li>
    </td>
  </tr>
</tbody>
</table>

## Erstellen eines Fragments {#create-a-fragment}

1. Um ein neues visuelles Fragment zu erstellen, klicken Sie oben rechts auf der Fragmentlistenseite auf **[!UICONTROL Fragment erstellen]**.

   ![Schaltfläche „Fragment erstellen“](assets/create-fragments-1.png){width="700" zoomable="yes"}

1. Geben Sie Ihrem Fragment einen **[!UICONTROL Namen]** und eine optionale **[!UICONTROL Beschreibung]**.

   _Fragmentanforderungen_

   * Name: max. 100 Zeichen, muss eindeutig sein, darf nicht zwischen Groß- und Kleinschreibung unterschieden werden
   * Beschreibung: max. 300 Zeichen
   * Zeichen: Alpha-, numerische und Sonderzeichen sind in Ordnung
   * Reservierte Zeichen sind **_nicht zulässig_**: `\ / : * ? " < > |`

   ![Modal „Fragment erstellen“](assets/create-fragments-2.png){width="400" zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Erstellen]**.

   ![Modal „Fragment erstellen“](assets/create-fragments-3.png){width="400" zoomable="yes"}

   >[!NOTE]
   >
   >Der **Typ** eines Fragments kann derzeit nicht geändert werden.

1. Ein Modal _E-Mail erstellen_ wird angezeigt. Wählen Sie _Designs verwenden_ oder _Manuelles Styling_. In dieser Option wählen wir **Designs verwenden**. Klicken Sie abschließend auf **Bestätigen**.

   ![](assets/create-fragments-4.png)

   >[!NOTE]
   >
   >Wenn Sie manuelle Formatierung wählen, verwenden Sie die [Inhaltserstellungs-Tools](/help/marketo/product-docs/email-marketing/email-designer/email-authoring.md#add-structure-and-content){target="_blank"}, um den Inhalt des visuellen Fragments zu erstellen.

1. Klicken Sie auf das Symbol _Designs_.

   ![](assets/create-fragments-5.png)

   >[!INFO]
   >
   >Weitere Informationen zu [Design-Einstellungen](/help/marketo/product-docs/email-marketing/email-designer/brands/brand-themes.md#settings){target="_blank"}.

1. Klicken Sie jederzeit auf **[!UICONTROL Speichern]**, um das Entwurfsfragment zu speichern.

1. Wenn Sie bereit sind, das Fragment für die Verwendung in einer E-Mail- oder E-Mail-Vorlage verfügbar zu machen, klicken Sie auf **[!UICONTROL Veröffentlichen]**.

## Anzeigen von Fragmentdetails {#view-fragment-details}

Klicken Sie auf den Namen eines beliebigen Fragments auf der Listenseite, um die Fragmentdetailseite zu öffnen. Sie können wählen, ob Sie das Fragment bearbeiten, umbenennen oder seine Beschreibung aktualisieren möchten. Nehmen Sie Aktualisierungen vor und klicken Sie außerhalb des Namens- oder Beschreibungsfelds, um Ihre Änderungen zu speichern.

>[!NOTE]
>
>Wenn ein veröffentlichtes Fragment von einer E-Mail- oder E-Mail-Vorlage verwendet wird, können Sie seinen Namen nicht ändern oder den Inhalt bearbeiten. Sie können eine Entwurfsversion erstellen, wenn Sie Änderungen am Fragment vornehmen möchten.

![Details für ein veröffentlichtes Fragment anzeigen](assets/view-fragment-details-1.png){width="600" zoomable="yes"}

Klicken Sie auf **[!UICONTROL Fragment bearbeiten]**, um das Fragment im visuellen Inhaltseditor zu öffnen.

Sie können die Ansicht jederzeit verlassen, indem Sie oben links auf den Pfeil _Zurück_ klicken, um zur Listenseite _Fragmente_ zurückzukehren.

## Anzeigen von durch Verweise verwendeten Fragmenten {#view-fragment-used-by-references}

Klicken Sie auf der Seite mit den Fragmentdetails auf die Registerkarte **[!UICONTROL Verwendet von]**, um Details dazu anzuzeigen, wo das Fragment in Marketo Engage verwendet wird.

>[!IMPORTANT]
>
>Ein Fragment, das derzeit von einer E-Mail oder E-Mail-Vorlage verwendet wird, kann nicht gelöscht werden.

![Von Verweisen für das Fragment verwendet](assets/view-fragment-used-by-1.png){width="600" zoomable="yes"}

Klicken Sie auf den Link, um die entsprechende E-Mail oder E-Mail-Vorlage zu öffnen, in der das Fragment verwendet wird.

## Löschen von Fragmenten {#delete-fragments}

Da ein Fragment, das derzeit von einer E-Mail- oder E-Mail-Vorlage verwendet wird, nicht gelöscht werden kann, sollten Sie die _Verweise verwendet von_ überprüfen, bevor Sie mit dem Entfernen eines Fragments beginnen. Außerdem kann eine Entfernung nicht rückgängig gemacht werden. Überprüfen Sie dies, bevor Sie eine Löschaktion starten.

Sie können ein Fragment mit einer der folgenden Methoden löschen:

* Klicken Sie in den Fragmentdetails rechts auf **[!UICONTROL Löschen]**.
* Klicken Sie auf der Seite _[!UICONTROL Fragmente]_-Auflistung auf die Auslassungspunkte neben dem Fragment und wählen Sie **[!UICONTROL Löschen]**.

Diese Aktion öffnet ein Bestätigungsdialogfeld. Sie können den Vorgang abbrechen, indem Sie auf **[!UICONTROL Abbrechen]** klicken, oder auf **[!UICONTROL Löschen]**, um den Löschvorgang zu bestätigen.

![Dialogfeld „Fragment löschen“](assets/fragment-delete-dialog.png){width="400"}

## Bearbeiten von Fragmenten {#edit-fragments}

Änderungen an einem Fragment hängen vom aktuellen Status ab:

* Wenn sich ein Fragment im Status _Entwurf_ befindet, können Sie alle zugehörigen Details und den visuellen Inhalt bearbeiten.
* Wenn sich ein Fragment im Status _Veröffentlicht_ befindet, können Sie die Fragmentbeschreibung bearbeiten, nicht jedoch den Namen. Visuelle Inhalte können nicht bearbeitet werden.
* Wenn sich ein Fragment im Status _Veröffentlicht mit Entwurf_ befindet, ist die Bearbeitung der Details auf die Beschreibung beschränkt. Sie können auch den visuellen Inhalt für die Entwurfsversion bearbeiten.

>[!BEGINTABS]

>[!TAB Entwurf]

1. Klicken Sie auf der Seite _[!UICONTROL Fragmente]_-Auflistung auf den Fragmentnamen, um das Fragment zu öffnen.

   Eine Vorschau des visuellen Inhalts wird mit den Fragmentdetails auf der rechten Seite angezeigt.

1. Nehmen Sie die gewünschten Änderungen vor.

   ![Details für Fragment mit Entwurfsstatus](assets/fragment-draft-details.png){width="600" zoomable="yes"}

1. Um Änderungen am Inhalt im visuellen Designer vorzunehmen, klicken Sie auf **[!UICONTROL Fragment bearbeiten]**. Klicken Sie auf **Speichern**, wenn Sie fertig sind.

1. Klicken Sie auf **[!UICONTROL Speichern]** oder **[!UICONTROL Speichern und schließen]**, um zu den Fragmentdetails zurückzukehren.

1. Wenn Sie das Fragment für die Verwendung in einer E-Mail oder E-Mail-Vorlage verfügbar machen möchten, klicken Sie auf **[!UICONTROL Veröffentlichen]**.

>[!TAB Veröffentlicht]

1. Klicken Sie auf der Seite _[!UICONTROL Fragmente]_-Auflistung auf den Fragmentnamen, um das Fragment zu öffnen.

   Eine Vorschau des visuellen Inhalts wird mit den Fragmentdetails auf der rechten Seite angezeigt.

1. Ändern Sie bei Bedarf die Beschreibung.

   Für ein veröffentlichtes Fragment können alle anderen Details nicht geändert werden.

1. Wenn Sie den Inhalt aktualisieren möchten, klicken Sie oben rechts auf **[!UICONTROL Entwurfsversion erstellen]**.

   Klicken Sie im Dialogfeld auf **[!UICONTROL OK]**, um die Entwurfsversion im visuellen Designer zu öffnen. Sie können `image source` ändern.

   ![Dialogfeld „Entwurfsversion erstellen“](assets/fragments-create-draft-version.png){width="300"}

1. Klicken Sie auf **[!UICONTROL Speichern]** oder **[!UICONTROL Speichern und schließen]**, um zu den Fragmentdetails zurückzukehren.

1. Wenn Sie das Fragment für die Verwendung in einer E-Mail oder E-Mail-Vorlage verfügbar machen möchten, klicken Sie auf **[!UICONTROL Veröffentlichen]**.

>[!NOTE]
>
>Wenn Sie die Entwurfsversion veröffentlichen, ersetzt sie die aktuelle veröffentlichte Version, und der Inhalt wird in den E-Mails und E-Mail-Vorlagen aktualisiert, in denen sie bereits verwendet wird.

>[!TAB Veröffentlicht mit Entwurf]

Es gibt zwei Möglichkeiten, die Entwurfsversion zur Bearbeitung über die Seite mit den _[!UICONTROL Fragmenten]_ zu öffnen:

* Klicken Sie auf das Symbol _Mehr_ (**…**) neben dem Fragmentnamen und wählen Sie **[!UICONTROL Entwurfsversion öffnen]**.

  ![Entwurfsversion öffnen](assets/fragments-create-draft-version.png){width="300"}

* Klicken Sie auf den Fragmentnamen, um das Fragment zu öffnen. Klicken Sie dann oben rechts auf **[!UICONTROL Entwurfsversion]** öffnen.

Eine Vorschau des visuellen Inhalts für die Entwurfsversion wird mit den Fragmentdetails auf der rechten Seite angezeigt.

So aktualisieren Sie den Inhalt:

1. Klicken Sie oben rechts auf Fragment bearbeiten ]**.**[!UICONTROL  Klicken Sie auf **Speichern**, wenn Sie fertig sind.

1. Klicken Sie auf **[!UICONTROL Speichern]** oder **[!UICONTROL Speichern und schließen]**, um zu den Fragmentdetails zurückzukehren.

1. Wenn Sie das Fragment für die Verwendung in einer E-Mail oder E-Mail-Vorlage verfügbar machen möchten, klicken Sie auf **[!UICONTROL Veröffentlichen]**.

>[!NOTE]
>
>Wenn Sie die Entwurfsversion veröffentlichen, ersetzt sie die aktuelle veröffentlichte Version, und der Inhalt wird in den E-Mails und E-Mail-Vorlagen aktualisiert, in denen sie bereits verwendet wird.

>[!ENDTABS]

## Fragmente duplizieren {#duplicate-fragments}

Sie können ein Fragment mit einer der folgenden Methoden duplizieren:

* Klicken Sie auf der Seite _[!UICONTROL Fragmente]_-Auflistung auf das Symbol _Mehr_ (**…**) neben dem Fragmentnamen und wählen Sie **[!UICONTROL Duplizieren]**.
* Klicken Sie oben rechts auf der Seite mit den Fragmentdetails auf **[!UICONTROL . Mehr]** und **[!UICONTROL Duplizieren]** auswählen.

![Fragment duplizieren](assets/fragment-details-duplicate.png){width="600" zoomable="yes"}

Geben Sie im Dialogfeld einen eindeutigen Namen und optional eine Beschreibung ein. Klicken Sie auf **[!UICONTROL Duplizieren]**.

![Namen und Beschreibung für das duplizierte Fragment eingeben](assets/fragment-duplicate-dialog.png){width="400"}

Das duplizierte Fragment wird dann in der Liste _Fragmente_ angezeigt.

## Speichern eines neuen Fragments aus E-Mail- oder Vorlageninhalten {#save-a-new-fragment-from-email-or-template-content}

Wenn Sie eine E-Mail- oder E-Mail-Vorlage im visuellen Inhaltseditor erstellen/bearbeiten, können Sie den gesamten Inhalt oder einen Teil davon zur Wiederverwendung als Fragment speichern.

1. Um Inhalt als Fragment zu speichern, klicken Sie auf **[!UICONTROL Mehr]** und wählen Sie **[!UICONTROL Als Fragment speichern]**.

1. Select legt die verschiedenen Elemente fest, die in das Fragment aufgenommen werden sollen.

   Halten Sie die Umschalt- oder die Strg-Taste gedrückt, um mehrere Strukturen in Select zu erstellen.

   Sie können nur nebeneinander liegende Strukturen auswählen.

1. Klicken Sie bei ausgewähltem Inhalt oben rechts auf **[!UICONTROL Erstellen]**.

1. Geben Sie im Dialogfeld einen Namen und eine optionale Beschreibung für das Fragment ein und klicken Sie auf **[!UICONTROL Erstellen]**.

Das Fragment wird dann auf der Seite _Fragmente_ angezeigt und ist für die Verwendung in E-Mails und E-Mail-Vorlagen verfügbar.

## Hinzufügen visueller Fragmente zu E-Mail- oder Vorlageninhalten {#add-visual-fragments-to-your-email-or-template-content}

Fragmente sind zur Wiederverwendung vorgesehen. Sie können einer E-Mail- oder E-Mail-Vorlage bis zu 30 hinzufügen. Diese können dann nur bis zu einer Ebene verschachtelt werden.

* [Fragment zu einer E-Mail hinzufügen](/help/marketo/product-docs/email-marketing/email-designer/email-authoring.md#add-fragments)

* [Hinzufügen eines Fragments zu einer E-Mail-Vorlage](/help/marketo/product-docs/email-marketing/email-designer/email-template-authoring.md#add-fragments)

Der Inhalt des Fragments wird innerhalb der Struktur dynamisch aktualisiert, um eine visuelle Darstellung des Inhalts in der E-Mail zu rendern.

>[!TIP]
>
>Wenn Sie möchten, dass das Fragment das gesamte horizontale Layout in der E-Mail einnimmt, fügen Sie eine [!UICONTROL 1:1-Spaltenstruktur] hinzu und ziehen Sie das Fragment dann per Drag-and-Drop hinein.

Nachdem die E-Mail-/E-Mail-Vorlage gespeichert wurde, wird sie auf der Seite mit den Fragmentdetails angezeigt, wenn die Registerkarte _[!UICONTROL Verwendet von]_ ausgewählt ist. Hinzugefügte Fragmente können innerhalb der E-Mail oder Vorlage nicht bearbeitet werden. Das veröffentlichte Quellfragment definiert den Inhalt.

## Fragmentaktionen beim Verfassen von E-Mails und Vorlagen {#fragment-actions-during-email-and-template-authoring}

Wenn ein Fragment zu einer E-Mail oder E-Mail-Vorlage hinzugefügt wird, kann sein Inhalt nicht innerhalb der E-Mail oder Vorlage bearbeitet werden. Sie können jedoch die folgenden Aktionen anwenden:

* **[!UICONTROL Löschen]**: Dadurch wird das Fragment aus dem aktuellen Inhalt der E-Mail oder E-Mail-Vorlage entfernt (die Fragmentquelle ist nicht betroffen).
* **[!UICONTROL Aktualisieren]** - Dadurch wird der Inhalt des Fragments in der aktuellen E-Mail- oder E-Mail-Vorlage aktualisiert. Eine Aktualisierung ist nützlich, wenn Sie die letzten Änderungen am Fragment nach dem Hinzufügen zur E-Mail- oder E-Mail-Vorlage berücksichtigen möchten.
* **[!UICONTROL Duplizieren]** - Dies dupliziert das Fragment in derselben E-Mail oder E-Mail-Vorlage im Editor. Das duplizierte Fragment wird direkt unter dem Original hinzugefügt.
* **[!UICONTROL Fragment öffnen]** - Dadurch wird eine neue Browser-Registerkarte mit der Fragment-Editor-Seite und Details geöffnet.
* **[!UICONTROL Vererbung unterbrechen]** - Dadurch wird die Vererbung des Fragments (und seiner Änderungen) von der Quelle unterbrochen. Verwenden Sie diese Aktion, um den Fragmentinhalt als unabhängigen und bearbeitbaren Inhalt in der E-Mail- oder E-Mail-Vorlage verfügbar zu machen. Diese Aktion entfernt auch die E-Mail- oder E-Mail-Vorlage aus der Referenz _Verwendet von_ für das ursprüngliche Fragment.

>[!NOTE]
>
>Wenn _Synchronisieren mit HTML_ in der E-Mail deaktiviert ist, werden vorgenommene Änderungen (einschließlich Unterbrechen der Vererbung) nicht im Textinhalt übernommen.

Wenn Sie das Fragment auf der Editor-Seite auswählen, sind diese Aktionen in der Kontextsymbolleiste und im Bedienfeld Eigenschaften auf der rechten Seite verfügbar.

![Aktionen auf das ausgewählte Fragment anwenden](assets/fragment-actions-email-authoring.png){width="600" zoomable="yes"}

>[!MORELIKETHIS]
>
>[Anpassbare Fragmente](/help/marketo/product-docs/email-marketing/email-designer/customizable-fragments.md)
