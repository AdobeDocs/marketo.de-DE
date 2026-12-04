---
unique-page-id: 1147108
description: Erfahren Sie, wie Sie ein Programm in Marketo importieren. Bringen Sie ein Programm aus der Bibliothek oder einer anderen Instanz ein.
title: Importieren eines Programms
exl-id: 15e23e38-a24b-45b3-89a9-ffec85649f4a
feature: Programs
TQID: https://experienceleague.adobe.com/uQNr3WjiGA4EIjRwxQ4nZqXG6CxuMRQj2Hz5aGX6hb8
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: cdd4e0f6-e87e-453f-88ee-2ee54a7de272
    internal-label: Dynamic content
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '570'
ht-degree: 2%
---
# Importieren eines Programms {#import-a-program}

Ein Programm kann von einem Marketo Engage-Abonnement in ein anderes importiert werden. Sie können beispielsweise ein Programm in einer Sandbox erstellen und es dann in Ihr Live-Abonnement importieren. Sie können auch ein vordefiniertes Programm aus der [Marketo-Programmbibliothek](/help/marketo/product-docs/core-marketo-concepts/programs/program-library/program-import-library-overview.md){target="_blank"} importieren.

>[!CAUTION]
>
>
>* Beim Importieren eines Programms werden E-Mails/Landingpages, die Ausschnitte oder [dynamische Inhalte](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/understanding-dynamic-content.md){target="_blank"} enthalten, übersprungen.
>
>* Bei Programmen mit Smart Lists, die den Trigger „Benutzerdefiniertes Objekt wird aktualisiert“ enthalten, schlägt der Import fehl. Entfernen Sie diesen Trigger aus allen Smart Lists, bevor Sie die unten beschriebenen Schritte ausführen.

## Programm importieren {#importing-a-program}

1. Navigieren Sie zu **[!UICONTROL Marketing-Aktivitäten]**.

   ![](assets/import-a-program-1.png)

1. Klicken Sie auf die Dropdown-Liste **[!UICONTROL Neu]** und wählen Sie **[!UICONTROL Programm importieren]**.

   ![](assets/import-a-program-2.png)

   >[!NOTE]
   >
   >* Programm-Import ist nur für Benutzer verfügbar, die Rollen mit aktivierter Berechtigung „Programm importieren“ haben. Weitere Informationen zum [Verwalten von Benutzerrollen und Berechtigungen](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md){target="_blank"}.
   >
   >* Um ein Sandbox-Konto mit Ihrem Live-Abonnement zu verbinden, wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}.

1. Ein Marketo-**[!UICONTROL Abonnement für Select]** und ein zu importierendes Programm. Klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/import-a-program-3.png)

1. Geben Sie einen **[!UICONTROL Kampagnenordner]** für das importierte Programm an. Klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/import-a-program-4.png)

   >[!NOTE]
   >
   >Stellen Sie sicher, dass **[!UICONTROL Standardkonfliktregeln verwenden]** ausgewählt ist. Konfliktregeln sind erforderlich, wenn Sie Programme in eine Instanz mit Assets desselben Namens importieren.

1. Wählen Sie die gewünschten Konfliktdetails aus und klicken Sie auf **[!UICONTROL Weiter]**.

   ![](assets/import-a-program-5.png)

   >[!NOTE]
   >
   >Beim Importieren eines Programms, das benutzerdefinierte Flussschritte oder Regeln für die Smart-Liste verwendet, die von einem Flow Step-Service abgeleitet sind, in eine Zielinstanz, in der mehr als ein kompatibler Service Provider vorhanden ist, wird der importierende Benutzer aufgefordert, dem richtigen Service Provider in der Zielinstanz Schritte oder Regeln zuzuweisen.

1. Details in der Vorschau anzeigen und **[!UICONTROL Programm importieren]**.

   ![](assets/import-a-program-6.png)

Sobald der Import abgeschlossen ist, wird eine E-Mail-Bestätigung gesendet.

>[!NOTE]
>
>Sie müssen importierte Batch-Kampagnen neu planen und Trigger-Kampagnen aktivieren. Das System deaktiviert automatisch Kampagnenpläne und Trigger-Kampagnen im importierten Programm.

## Auswirkungen auf externe Assets während der Programmimporte {#impact-on-external-assets-during-program-imports}

Programme verwenden externe Assets wie E-Mail-Vorlagen, Landingpage-Vorlagen, Bilder, Formulare, Token und Programm-Tags. Sie können konfigurieren, wie Landingpage-Vorlagen und Programm-Tags verarbeitet werden. Marketo verwaltet den Rest automatisch.

**E-Mail-/Landingpage-Vorlagen:** E-Mail-/Landingpage-Vorlagen werden in Design Studio importiert. Sie können Konfliktregeln verwenden, um das Verhalten zu konfigurieren, wenn eine Vorlage mit demselben Namen vorhanden ist. Unter Verwendung der Standardregel wird eine Zahl an eine Vorlage angehängt, wenn eine mit demselben Namen vorhanden ist. Wenn Sie beispielsweise bereits über eine Vorlage mit dem Namen „Standardvorlage“ verfügen, erhält die neue den Namen „Standardvorlage - 1“.

**Landingpages/Forms:** Wenn in Design Studio ein Formular oder eine Landingpage mit demselben Namen vorhanden ist, werden diese weiterhin importiert, jedoch mit einer an den Namen angehängten Nummer (z. B.: Landingpage - 1).

**Bilder:** Von Landingpages verwendete Bilder werden in das Design-Studio importiert, es sei denn, es existiert ein Bild mit demselben Namen.

**Token:** Token, die sich außerhalb eines Programms befinden, werden während des Importvorgangs in lokale Token konvertiert.

>[!CAUTION]
>
>Bildtyp Meine Token werden für Programmimporte nicht unterstützt. Wenn ein Programm mit dem Bildtyp Meine Token importiert wird, werden _keine_ Token angezeigt.

**Programm-Tags:** Sie können Konfliktregeln verwenden, um zu steuern, wie Programm-Tags, die nicht im Zielkonto vorhanden sind, behandelt werden. Wenn Sie die Standardregel verwenden, werden die Programm-Tags erstellt. Sie können aber auch wählen, ob Sie die Tags ignorieren möchten.
