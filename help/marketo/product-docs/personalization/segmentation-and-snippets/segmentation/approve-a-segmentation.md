---
unique-page-id: 2359457
description: Erfahren Sie, wie Sie eine Segmentierung genehmigen, damit sie für dynamische Inhalte und Berichte verwendet werden kann. Verwenden Sie die Datenbank- und Segmentierungsaktionen, die nach der Definition der Segmentregeln genehmigt werden sollen.
title: Genehmigen einer Segmentierung
exl-id: c8b0fbe9-012c-47bf-8769-0167156b43d3
feature: Segmentation
TQID: https://experienceleague.adobe.com/hvFKybwLh1INYx2YWtOmdebJVYXOzhNMMncqeOoV8EU
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '252'
ht-degree: 2%
---
# Genehmigen einer Segmentierung {#approve-a-segmentation}

Eine Segmentierung muss genehmigt werden, bevor sie verwendet werden kann.

>[!PREREQUISITES]
>
>* [Segmentierung erstellen](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/create-a-segmentation.md)
>* [Segmentregeln definieren](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/define-segment-rules.md)

>[!NOTE]
>
>Es können maximal 20 Segmentierungen gleichzeitig genehmigt werden.

1. Zur **[!UICONTROL Datenbank]** wechseln.

   ![](assets/approve-a-segmentation-1.png)

1. Klicken Sie in der Segmentierung auf **[!UICONTROL Segmentierungsaktionen]** und dann auf **[!UICONTROL Genehmigen]**.

   ![](assets/approve-a-segmentation-2.png)

   >[!NOTE]
   >
   >Der Status ändert sich in _Wird genehmigt_, während die Genehmigung ausgeführt wird.

   >[!CAUTION]
   >
   >Die Validierung kann je nach Größe der Datenbank einige Minuten bis zu einem oder zwei Tage dauern.

1. Nach der Genehmigung ändert sich der [!UICONTROL Status] von [!UICONTROL Genehmigend] zu [!UICONTROL Genehmigt].

   ![](assets/approve-a-segmentation-3.png)

   >[!TIP]
   >
   >Die Anzahl der Personen in jedem Segment wird in Klammern neben dem Segmentnamen angezeigt.

1. Die Registerkarte **[!UICONTROL Personen]** im **[!UICONTROL Segment]** zeigt jetzt die endgültige Liste der Personen für das Segment an.

   ![](assets/approve-a-segmentation-4.png)

>[!CAUTION]
>
>Die Gesamtzahl der Segmente, die Sie in einer Segmentierung erstellen können, hängt von der Anzahl und dem Typ der verwendeten Filter sowie davon ab, wie komplex die Logik Ihrer Segmente ist. Sie können zwar mithilfe von Standardfeldern bis zu 100 Segmente erstellen, aber die Verwendung anderer Filtertypen kann die Komplexität erhöhen, und Ihre Segmentierung kann möglicherweise nicht genehmigt werden. Einige Beispiele sind: benutzerdefinierte Felder, Felder für Mitglieder der Liste, Felder für Lead-Inhaber und Umsatzstadien.
>
>Wenn Sie während der Genehmigung eine Fehlermeldung erhalten und Unterstützung beim Reduzieren der Komplexität Ihrer Segmentierung benötigen, wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de).

>[!MORELIKETHIS]
>
>[Segmentfilter in einer Smart-Liste verwenden](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/use-segment-filters-in-a-smart-list.md)
