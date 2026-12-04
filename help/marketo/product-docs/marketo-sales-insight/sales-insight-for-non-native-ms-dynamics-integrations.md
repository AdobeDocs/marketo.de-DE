---
description: Erfahren Sie, wie Sie Sales Insight für nicht native MS Dynamics-Integrationen konfigurieren. Richten Sie MSI ein, wenn Marketo über benutzerdefinierte Synchronisierung eine Verbindung zu Dynamics herstellt.
title: '[!DNL Sales Insight] für nicht native MS [!DNL Dynamics]-Integrationen'
exl-id: 07613ff8-b197-4a3d-88e9-720b68a6b8da
feature: Marketo Sales Insights
TQID: 'https://experienceleague.adobe.com/sfXpgdyyjCat01UktvV8p4SICKxQGot8-D2T5o11HkM'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: 62f69a42-2389-532a-9af6-0e08fdaa397f
    internal-label: Marketo Sales Insights
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1527'
ht-degree: 1%
---
# [!DNL Sales Insight] für nicht native MS [!DNL Dynamics]-Integrationen {#sales-insight-for-non-native-ms-dynamics-integrations}

Wenn Ihr Adobe Marketo Engage-Konto über eine benutzerdefinierte oder nicht native Integration mit MS [!DNL Dynamics] verbunden ist, konfigurieren Sie [!DNL Sales Insight] in diesem Artikel.

>[!PREREQUISITES]
>
>* Die Funktion „MSI Non-Native“ wurde für Ihre Marketo-Instanz aktiviert, bevor Sie mit der Einrichtung von MSI beginnen. Wenn dies nicht der Fall ist und Sie die Funktion bereits erworben haben, wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}. Wenn Sie diese Funktion noch nicht erworben haben, wenden Sie sich an das Adobe Account Team (Ihren Account Manager).
>* [MSI-Paket für benutzerdefinierte Synchronisierung](https://mktg-cdn.marketo.com/community/MarketoSalesInsight_NonNative.zip){target="_blank"} herunterladen.
>* Ein MS Dynamics-Abonnement mit MSI-Setup (derzeit unterstützen wir nur [Dynamics Online](/help/marketo/product-docs/marketo-sales-insight/msi-for-microsoft-dynamics/installing/install-and-configure-marketo-sales-insight-in-microsoft-dynamics-online.md){target="_blank"}).
>* Marketo-REST-API [&#x200B; wurde erfolgreich eingerichtet](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/rest-api){target="_blank"}. Die offen gelegten CRUD-APIs sind die Grundlage für die Durchführung der nicht nativen Synchronisierung.
>* Lesen Sie [diesen Blogpost](https://developers.marketo.com/blog/create-and-associate-leads-companies-and-opportunities-with-the-marketo-rest-api/){target="_blank"}, um ein Verständnis des Objekts und der Beziehungen zu erhalten.

## Für eine erfolgreiche nicht-native Synchronisation für MSI ist Folgendes erforderlich {#successful-non-native-sync-for-msi-requires-the-following}

1. Synchronisieren Sie den MS [!DNL Dynamics]-Verkaufsbenutzer mit Marketo.

   Der MS [!DNL Dynamics]-Vertriebsbenutzer ist ein externer Benutzer, dem die Leads/Kontakte in MS [!DNL Dynamics] gehören. Ein Marketo-Vertriebsmitarbeiter muss für den MS [!DNL Dynamics]-Verkaufsbenutzer upsertiert werden. Das Feld externalSalesPersonId wird für das Upsert der Sales-Person benötigt.

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo-Feld für Vertriebsperson</strong></td>
        <td><strong>MS <span class="dnl">Dynamics</span>-Benutzerfeld</strong></td>
      <td><strong>Beschreibung</strong></td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td>MS <span class="dnl">Dynamics</span> Globale eindeutige Kennung ohne Unterscheidung der Groß-/Kleinschreibung bei Benutzern</td>
      <td><p>Identifiziert den Datensatz für Marketo Sales Person in einem externen MS <span class="dnl">Dynamics</span>-Benutzerobjekt.</p><p>Es wird vorgeschrieben, dass der Vertriebsmitarbeiter zuerst synchronisiert wird, bevor die anderen Objekte synchronisiert werden, damit die richtigen Beziehungen erstellt werden.</p></td>
     </tr>
    </tbody>
   </table>

   * [API-Dokumentation für Vertriebspersonal](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/sales-persons){target="_blank"}
   * [API-Dokumentation zum Synchronisieren des Vertriebspersonals](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Sales-Persons/operation/syncSalesPersonsUsingPOST){target="_blank"}

1. MS [!DNL Dynamics]-Konten mit Marketo synchronisieren.

   Eine Marketo-Firma muss für das MS [!DNL Dynamics]-Konto upsertiert werden. Die Felder _externalCompanyId_ und _externalSalesPersonId_ sind für das Upsert der Firma erforderlich.

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo-Unternehmensfeld</strong></td>
        <td><strong>MS <span class="dnl">Dynamics</span>-Kontofeld</strong></td>
      <td><strong>Beschreibung</strong></td>
     </tr>
     <tr>
      <td>externalCompanyId</td>
        <td>Globale eindeutige Kennung ohne Unterscheidung der Groß-/Kleinschreibung für das MS <span class="dnl">Dynamics</span>-Konto</td>
        <td>Identifiziert einen Marketo-Unternehmensdatensatz in einem externen MS <span class="dnl">Dynamics</span>-Kontoobjekt.</td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td>MS <span class="dnl">Dynamics</span> Sales-Benutzerkennung ohne Unterscheidung der Groß-/Kleinschreibung für global eindeutige Kennung</td>
        <td>Identifiziert einen Marketo-Firmendatensatz in einem externen MS <span class="dnl">Dynamics</span>-Verkaufsbenutzerobjekt, das Kontoinhaber ist.<br><br>Wird auch innerhalb von Marketo verwendet, um die Firma mit dem Vertriebspersonal zu verknüpfen, dem der Firmendatensatz gehört. Es ist erforderlich, dass der Verkäufer zuerst synchronisiert wird, bevor dieses Feld festgelegt wird.</td>
     </tr>
    </tbody>
   </table>

   * API-Dokumentation für Unternehmen: [https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/companies](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/companies){target="_blank"}
   * API-Dokumentation für das Synchronisieren von Unternehmen: [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Sales-Persons/operation/syncSalesPersonsUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Sales-Persons/operation/syncSalesPersonsUsingPOST){target="_blank"}

1. MS [!DNL Dynamics] Leads/Kontakte mit Marketo synchronisieren.

   Sie müssen einen Marketo-Lead für den MS [!DNL Dynamics]-Lead/Kontakt hochlusten. Die Felder _externalPersonId_, _externalSalesPersonId_ und _externalCompanyId_ sind für das Upsert des Leads erforderlich.

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo Lead-Feld</strong></td>
        <td><strong>MS <span class="dnl">Dynamics</span> Lead/Kontakt-Feld</strong></td>
      <td><strong>Beschreibung</strong></td>
     </tr>
     <tr>
      <td>externalPersonId</td>
        <td>Globale eindeutige Kennung ohne Berücksichtigung der Groß-/Kleinschreibung bei MS <span class="dnl">Dynamics</span></td>
        <td>Identifiziert den Marketo-Lead-Datensatz für ein externes MS <span class="dnl">Dynamics</span>-Lead/Kontaktobjekt.<br><br>Dies ist ein neues Feld, das für MSI Non-Native eingeführt wird.</td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td>MS <span class="dnl">Dynamics</span> Sales-Benutzerkennung ohne Unterscheidung der Groß-/Kleinschreibung für global eindeutige Kennung</td>
        <td>Identifiziert das externe MS <span class="dnl">Dynamics</span> Sales-Benutzerobjekt, dem dieser Lead/Kontakt gehört.<br><br>Bezieht den Lead auch mit dem Sales-Mitarbeiter in Marketo. Es ist erforderlich, dass die Vertriebsperson zuerst korrekt synchronisiert wird.</td>
     </tr>
     <tr>
      <td>externalCompanyId</td>
        <td>Globale eindeutige Kennung ohne Unterscheidung der Groß-/Kleinschreibung für das MS <span class="dnl">Dynamics</span>-Konto</td>
        <td>Identifiziert das externe MS <span class="dnl">Dynamics</span>-Kontoobjekt, zu dem der Lead/Kontakt gehört.<br><br>Bezieht den Lead-Datensatz auch auf eine Firma in Marketo. Es ist erforderlich, dass das MS <span class="dnl">Dynamics</span>-Konto zuerst korrekt synchronisiert wird.</td>
     </tr>
    </tbody>
   </table>

   * API-Dokumentation für Leads: [https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/lead-database](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/lead-database){target="_blank"}
   * API-Dokumentation zum Synchronisieren von Leads: [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/syncLeadUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/syncLeadUsingPOST){target="_blank"}

1. MS [!DNL Dynamics] Opportunities mit Marketo synchronisieren.

   Sie müssen eine Marketo-Opportunity für die MS [!DNL Dynamics]-Opportunity upsertieren. Die Felder _externalOpportunityId_, _externalCompanyId_ und _externalSalesPersonId_ sind für das Upsert der Opportunity erforderlich.

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo Opportunity-Objektfeld</strong></td>
        <td><strong>MS <span class="dnl">Dynamics</span> Opportunity-Objektfeld</strong></td>
      <td><strong>Beschreibung</strong></td>
     </tr>
     <tr>
      <td>externalOpportunityId</td>
        <td>Globale eindeutige Kennung ohne Berücksichtigung der Groß-/Kleinschreibung bei MS <span class="dnl">Dynamics</span></td>
      <td>Identifiziert den Marketo Opportunity-Datensatz für ein externes MS <span class="dnl">Dynamics</span> Opportunity-Objekt.</td>
     </tr>
     <tr>
      <td>externalCompanyId</td>
        <td>Globale eindeutige Kennung ohne Unterscheidung der Groß-/Kleinschreibung für das MS <span class="dnl">Dynamics</span>-Konto</td>
        <td>Identifiziert das externe MS <span class="dnl">Dynamics</span>-Kontoobjekt, zu dem diese Opportunity gehört. <br><br>Es ist erforderlich, dass das MS <span class="dnl">Dynamics</span>-Konto zuerst korrekt synchronisiert wird.</td>
     </tr>
     <tr>
      <td>externalSalesPersonId</td>
        <td>MS <span class="dnl">Dynamics</span> Sales-Benutzerkennung ohne Unterscheidung der Groß-/Kleinschreibung für global eindeutige Kennung</td>
        <td>Identifiziert das externe MS <span class="dnl">Dynamics</span> Sales-Benutzerobjekt, dem diese Opportunity gehört. </td>
     </tr>
    </tbody>
   </table>

   * API-Dokumentation für Opportunity: [https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/opportunities](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/opportunities){target="_blank"}
   * API-Dokumentation zum Synchronisieren von Opportunities: [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST){target="_blank"}

1. MS [!DNL Dynamics]-Kontaktrollen mit Marketo synchronisieren.

   MS [!DNL Dynamics]-Kontaktrollen für eine MS [!DNL Dynamics]-Opportunity können dann über die Marketo-Opportunity-Rolle synchronisiert werden. Der Datensatz für die Opportunity-Rolle erfordert die Felder _externalOpportunityId_, _role_ und _leadId_.

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo Opportunity-Rollenfeld</strong></td>
        <td><strong>MS <span class="dnl">Dynamics</span> Kontaktrollen-Feld</strong></td>
      <td><strong>Beschreibung</strong></td>
     </tr>
     <tr>
      <td>externalOpportunityId</td>
        <td>MS <span class="dnl">Dynamics</span>, eindeutige Kennung ohne Berücksichtigung der Groß-/Kleinschreibung bei Opportunity</td>
      <td>Identifiziert die Marketo-Opportunity-Rolle für ein externes MS <span class="dnl">Dynamics</span> Opportunity-Objekt.<br><br>Es ist erforderlich, dass die MS <span class="dnl">Dynamics</span>-Opportunity zuerst korrekt synchronisiert wird.</td>
     </tr>
     <tr>
      <td>leadId</td>
      <td>Nicht zutreffend, dies wäre eine Marketo Lead-ID.</td>
        <td>Dies wäre die Marketo-Lead-ID des synchronisierten MS <span class="dnl">Dynamics</span>-Kontakts.<br><br>Nachdem der Kontakt in Marketo synchronisiert wurde, kann die eindeutige Kennung des MS <span class="dnl">Dynamics</span>-Kontakts ohne Unterscheidung der Groß-/Kleinschreibung als die externalPersonId verwendet werden und die Abfrage für den Marketo-Lead mithilfe der Marketo-REST-API durchgeführt werden.</td>
     </tr>
     <tr>
      <td>Rolle</td>
        <td>Das Rollenfeld für den MS <span class="dnl">Dynamics</span>-Kontakt</td>
      <td>Beschreibt die Rolle des Kontakts für diese Opportunity.</td>
     </tr>
    </tbody>
   </table>

   * API-Dokumentation für Opportunity: [https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/opportunities](https://experienceleague.adobe.com/de/docs/marketo-developer/marketo/rest/lead-database/opportunities){target="_blank"}
   * API-Dokumentation zum Synchronisieren von Opportunities: [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Opportunities/operation/syncOpportunitiesUsingPOST){target="_blank"}

1. Letzten interessanten Moment/MSI-Bewertungsfelder mit MS [!DNL Dynamics] synchronisieren.

   Sobald Ihre MS [!DNL Dynamics]-Objekte korrekt mit Marketo synchronisiert wurden, können Sie die MSI-Funktionen nutzen. Die Felder für den letzten interessanten MSI-Moment/die letzte Bewertung werden in der REST-API für Leads angezeigt. Diese Felder werden von MSI berechnet und sind schreibgeschützt.

   Die Felder „Letzter interessanter Moment/letzte Bewertung“ eines Marketo-Leads müssen regelmäßig mithilfe des Lead-Endpunkts der REST-API mit MS [!DNL Dynamics] synchronisiert werden. Fragen Sie diesen Endpunkt für einen Marketo-Lead mit der _externalPersonId_ als filterType ab und übergeben Sie die MS [!DNL Dynamics]-Lead-GUID als filterValue.

   | GET /rest/v1/leads.json?filterType=externalPersonId&amp;filterValues=MS DynamicsLeadId1,MS DynamicsLeadId2 |
   |---|

   Sie können dann die Werte dieser Felder verwenden, um mit Ihrem MS [!DNL Dynamics] Lead/Kontaktobjekt zu synchronisieren.

   <table>
    <colgroup>
     <col>
     <col>
     <col>
    </colgroup>
    <tbody>
     <tr>
      <td><strong>Marketo Lead-Feld</strong></td>
        <td><strong>MS <span class="dnl">Dynamics</span> Lead/Kontakt-Feld</strong></td>
      <td><strong>Beschreibung</strong></td>
     </tr>
     <tr>
      <td>msiLastInterestingMomentType</td>
      <td>Beschriftung: Typ des letzten interessanten Moments<br>Name: LAST_INTERESTING_MOMENT_TYPE__C</td>
      <td>Typ des letzten interessanten Moments für den Lead</td>
     </tr>
     <tr>
      <td>msiLastInterestingMomentDate</td>
      <td><p>Beschriftung: Datum des letzten interessanten Moments</p><p>Name: last_interesting_moment_date__c</p></td>
      <td>Datum des letzten interessanten Moments für den Lead</td>
     </tr>
     <tr>
      <td>msiLastInterestingMomentDesc</td>
      <td><p>Titel: Beschreibung des letzten interessanten Moments</p><p>Name: last_interesting_moment_desc__c</p></td>
      <td>Beschreibung des letzten interessanten Moments für den Lead</td>
     </tr>
     <tr>
      <td>msiLastInterestingMomentSource</td>
      <td><p>Titel: Last Interesting Moment Source</p><p>Name: last_interesting_moment_Source__c</p></td>
      <td>Source des letzten interessanten Augenblicks für den Lead</td>
     </tr>
     <tr>
      <td>Priorität</td>
      <td><p>Bezeichnung: Interaktion</p><p>Name: priority__c</p></td>
      <td>Priorität des Leads</td>
     </tr>
     <tr>
      <td>relativeUrgency</td>
      <td><p>Titel: relativer Dringlichkeitswert</p><p>Name: URIGITY_VALUE__c</p></td>
      <td>Relative Dringlichkeit des Leads</td>
     </tr>
     <tr>
      <td>relative Bewertung</td>
      <td><p>Titel: Relativer Wert der Bewertung</p><p>Name: relative_score_value__c</p></td>
      <td>Relative Bewertung des Leads</td>
     </tr>
    </tbody>
   </table>

   * Dokumentation für die Lead-REST-API: [https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/getLeadByIdUsingGET](https://developer.adobe.com/marketo-apis/api/mapi/#tag/Leads/operation/getLeadByIdUsingGET){target="_blank"}.

   >[!NOTE]
   >
   >Für Lead-/Kontakte- und Konto-Objekttypen: Marketo unterstützt die Verwendung eigener benutzerdefinierter Felder als externe ID-Felder bei der Verwendung von Marketo Sales Insights. Wenden Sie sich an den [Marketo-Support](https://experienceleague.adobe.com/support/v2/?lang=de){target="_blank"}, wenn Sie Hilfe bei dieser Anpassung benötigen.

   Die ordnungsgemäße Verwendung der externen Felder ist der Schlüssel für eine erfolgreiche nicht-native Synchronisation. Wenn in einigen Ansichten keine Daten angezeigt werden, ist es wahrscheinlich, dass ein bestimmtes Feld nicht korrekt synchronisiert wurde. Wenn beispielsweise die Aktivitäten und interessanten Momente eines Leads beim Anzeigen im MSI-Widget unter seinem Konto nicht angezeigt werden, ist es wahrscheinlich, dass entweder das Unternehmen des Leads oder das Konto nicht korrekt synchronisiert wurde. Wenn Sie eine GET-Anfrage für diesen Lead ausführen und dabei die externen Felder angeben, können Sie überprüfen, ob der Lead korrekt synchronisiert wurde. Darüber hinaus muss die E-Mail für den externen Vertriebspersonal in Marketo mit der E-Mail für diesen Benutzer in MS Dynamics übereinstimmen. Daten werden möglicherweise nicht auf der Registerkarte Marketo in MS Dynamics angezeigt, wenn die E-Mails nicht übereinstimmen.
