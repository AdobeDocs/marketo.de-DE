---
unique-page-id: 8783322
description: Erfahren Sie, wie Sie das Tool „Synchronisierung validieren“ ausführen, um Ihre Microsoft Dynamics- und Marketo-Einrichtung zu überprüfen. Überprüfen Sie in Admin die siebenteilige Checkliste, bevor Sie die endgültige Verbindung herstellen.
title: Synchronisierung von [!DNL Microsoft Dynamics] validieren
exl-id: 00297a8d-36c3-42f6-a9b8-4a8dd7c1f30d
feature: Microsoft Dynamics
TQID: 'https://experienceleague.adobe.com/np-8Y0EGZYlWX-hKe64kP-iEDVN4tDR-gmMdX4jmBdU'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: d5c7388a-594e-4d15-9b39-98d6ce479e8b
    internal-label: Microsoft Dynamics
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '264'
ht-degree: 0%
---
# Synchronisierung von [!DNL Microsoft Dynamics] validieren {#validate-microsoft-dynamics-sync}

>[!CAUTION]
>
>Wenn Sie für Ihre [!DNL Dynamics]-Synchronisation die Multifaktor-Authentifizierung (MFA) aktiviert haben, müssen Sie sie deaktivieren, damit [!DNL Dynamics] ordnungsgemäß mit Marketo synchronisiert werden kann. Weitere Informationen erhalten Sie beim [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de).

## Ausführen von „Synchronisierung validieren“ in Marketo {#run-validate-sync-in-marketo}

Es ist sehr wichtig, das Tool Synchronisierung überprüfen auszuführen, um sicherzustellen, dass Ihre [!DNL Microsoft Dynamics]-Synchronisierung mit Marketo korrekt eingerichtet ist, bevor Sie die endgültige Verbindung zwischen ihnen herstellen. Der Prozess generiert eine Checkliste mit sieben Einrichtungsschritten, die identifizieren, wo Probleme vorliegen. Wenn Sie überprüfen, ob diese korrekt durchgeführt wurden, können Sie später viel Zeit sparen.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Admin]** und dann auf den Link **[!DNL Microsoft Dynamics]** im Bereich Integration .

   ![](assets/image2015-9-28-16-3a7-3a51.png)

1. Wählen Sie **[!DNL Microsoft]** aus.

   ![](assets/image2015-9-28-16-3a10-3a47.png)

1. Klicken Sie auf die Registerkarte **[!UICONTROL Synchronisierungseinstellungen validieren]**.

   ![](assets/image2015-9-28-16-3a11-3a45.png)

1. Geben Sie Ihren Benutzernamen, Ihr Kennwort und Ihre URL ein (Client-ID und Client-Geheimnis sind optional). Klicken Sie abschließend auf **[!UICONTROL Weiter]**.

   ![](assets/four-1.png)

   >[!NOTE]
   >
   >Wenn Sie zuvor bereits synchronisiert haben, liest **CRM** in der linken Struktur **[!DNL Microsoft Dynamics]**, und die Daten im obigen Formular können vorab ausgefüllt werden.

1. Wenn alles in Ordnung ist, generiert die Überprüfungssynchronisierung eine Checkliste voller grüner Auswahlfelder ![—](assets/check.png).

   ![](assets/image2015-9-22-15-3a58-3a12.png)

1. Wenn ein ![-](assets/delete.png) angezeigt wird, weist dieser Schritt ein Problem auf. Siehe [Beheben von  [!DNL Dynamics] Problemen bei der Validierungs-Synchronisierung](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync/fix-dynamics-validation-sync-issues.md), um das Problem zu identifizieren und zu beheben. Führen Sie dann die Synchronisierungsvalidierungsschritte erneut aus, bis das Ergebnis wie im Bild oben aussieht.

   >[!CAUTION]
   >
   >Wir unterstützen derzeit keine Sandbox-Aktualisierung für die Synchronisierung von [!DNL Marketo Dynamics]. Wenn Sie Ihre [!DNL Dynamics] CRM-Sandbox aktualisieren müssen, ist eine neue Marketo-Sandbox erforderlich. Weitere Informationen erhalten Sie von Ihrem Customer Success Manager.

>[!MORELIKETHIS]
>
>[Beheben [!DNL Dynamics] von Problemen bei der Validierungssynchronisierung](/help/marketo/product-docs/crm-sync/microsoft-dynamics-sync/sync-setup/validate-microsoft-dynamics-sync/fix-dynamics-validation-sync-issues.md)
