---
description: Bevor Sie sich mit Ihrer neuen Marketo Engage-Instanz vertraut machen, müssen Sie ein paar grundlegende Schritte für die kontinuierliche Nutzung durchführen. Zu diesen Schritten gehören das Benutzerkonto-Setup, das Support-Admin-Setup und das Abonnieren von System-Updates.
short-description: Erfahren Sie nach Abschluss der ersten Setup-Schritte, wie Sie grundlegende Elemente einrichten, um eine reibungslose fortlaufende Nutzung zu gewährleisten.
title: Benutzer-Setup-Checkliste
feature: Getting Started
exl-id: c7b068fc-a038-4f9c-a037-72440a1a864e
TQID: 'https://experienceleague.adobe.com/LAFZ0QGdWLREK-wGSy-YMgmEMXP7dQSsaGI9MV5hTic'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
subfeature_v2:
  - id: b83de148-8847-43b0-9656-84c65c2bf6e1
    internal-label: User setup
  - id: efc9a24a-a6a4-449d-a3e6-44f6c74dfd46
    internal-label: Adobe Identity Management
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f3418961b6e4611317b38dcd54a76871e9f2560d
workflow-type: tm+mt
source-wordcount: '1138'
ht-degree: 6%
---
# Benutzer-Setup-Checkliste {#user-setup-checklist}

Nachdem Sie nun alle [ersten Einrichtungsschritte](/help/marketo/getting-started/initial-setup/setup-steps.md){target="_blank"} abgeschlossen haben, ist es an der Zeit, einige grundlegende Elemente einzurichten, um eine reibungslose fortlaufende Verwendung sicherzustellen. Dadurch wird die Grundlage für Ihre Journey mit Marketo Engage gelegt und Sie können die Funktionen von nutzen. Los geht‘s!

>[!NOTE]
>
>Sie können diese Checkliste [&#x200B; auch zusammen mit einer Liste mit Best Practices](/help/marketo/getting-started/implementing-a-new-marketo-engage-instance/assets/adobe-marketo-engage-new-instance-admin-checklist.xlsx) für Ihre neue Instanz herunterladen und die Schritte sofort abhaken.

## Marketo Engage auf Adobe Identity Management {#marketo-engage-on-adobe-identity-management}

Ihre neuen Marketo Engage-Abonnements wurden in das [Adobe Identity Management System (IMS)](https://experienceleague.adobe.com/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.html?lang=de) integriert. Fahren Sie mit der folgenden Überprüfung der Benutzerverwaltung in Adobe Admin Console fort.

<table>
<thead>
  <tr>
    <th style="width:20%">Bereich</th>
    <th style="width:80%">Aktionselemente</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Abonnement und Marketo Engage-Produktadministrator</td>
    <td><li>Vergewissern Sie sich, dass Ihnen von Ihrem Adobe-Organisations-Systemadministrator die Rolle "Adobe-Produktadministrator“ zugewiesen wurde.</li>
    <ul>
    <li>Wenden Sie sich an das Adobe-Konto-Team (Ihren Account Manager) oder senden Sie eine E-Mail an <code>marketocares@marketo.com</code>, um herauszufinden, wer in Ihrem Unternehmen über <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.html?lang=de">Adobe Admin Console-Systemadministratorrechte</a> verfügt.</li></ul>
    <li>Akzeptieren Sie die Einladung "Marketo Engage-Produktadministrator“, um Ihre Adobe ID zu aktivieren. Die <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/admin-setup.html?lang=de#create-a-product-profile">Begrüßungs-E-Mail</a> wird gesendet, wenn die Rolle in der Adobe Admin Console zugewiesen wird.</li></td>
  </tr>
  <tr>
    <td>Produktprofile</td>
    <td><li>Weisen Sie alle gewünschten Benutzenden dem Marketo Engage <a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/admin-setup#create-a-product-profile">Produktprofil</a> in Adobe Admin Console zu.</li>
    <ul>
    <li>Vor dem Hinzufügen zu einem Produktprofil können Sie in Marketo Engage &gt; Admin &gt; Benutzer &amp; Rollen keine Benutzerrollen zuweisen.</li>
    <li>Jedes Abonnement ist ein eigenständiges Produktprofil. Wenn ein unerwünschter Benutzer mehreren Produktprofilen hinzugefügt wird (z. B. Produktions- und Test-Sandbox), müssen Sie den Benutzer aus allen Produktprofilen löschen. Andernfalls haben sie weiterhin Zugriff auf Marketo Engage.</li></ul></td>
  </tr>
  <tr>
    <td>Benutzer</td>
    <td><li>Erstellen Sie eine Richtlinie darüber, wann ein Benutzer <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/add-or-remove-a-user.html?lang=de">erstellt werden soll</a>.</li> <li>Erstellen Sie eine Richtlinie zum Zeitpunkt der Benutzerentfernung.</li>
    <p><img src="assets/note-icon.png" alt="Notizensymbol"> HINWEIS: Sie müssen Systemadministrator sein, um Benutzer entfernen zu können.
    <li>Legen Sie fest, wer über <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.html?lang=de">Adobe-Systemadministrator- und Marketo Engage-Produktadministrator-Berechtigungen verfügen soll.</a> <li><a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/add-or-remove-a-user">Fügen Sie Benutzer</a> zum gewünschten Produktprofil hinzu.</li>
    <li>Erstellen Sie für jeden API-Anwendungsfall einen API-Benutzer.</li></td>
  </tr>
  <tr>
    <td>User Management-API (falls zutreffend)</td>
    <td><li>Verwenden Sie die <a href="https://www.adobe.io/apis/experienceplatform/umapi-new.html">Adobe User Management-API</a>, um Benutzer einzuladen, zu aktualisieren und zu löschen.</li>
    <li>Verwenden Sie die <a href="https://developer.adobe.com/umapi/">Adobe User Management-API</a>, um Rollen (z. B. Administratoren, Support-Administratoren, Entwickler) hinzuzufügen oder zu entfernen.</li>
    </td>
  </tr>
  <tr>
    <td>Produktsupport-Administrator</td>
    <td><li>Um <a href="https://experienceleague.adobe.com/docs/customer-one/using/home.html?lang=de#create-a-support-ticket-with-admin-console">ein Support-Ticket in der Adobe Admin Console</a> einreichen zu können, muss Ihnen die Rolle „Produktsupport-Administrator“ von einem Systemadministrator den von Ihnen verwalteten Abonnements zugewiesen worden sein. Nur ein Systemadministrator in Ihrer Organisation kann <a href="https://experienceleague.adobe.com/docs/customer-one/using/home.html?lang=de#assign-the-support-admin-role">Sie dieser Rolle zuweisen</a>.</li>
    <li>Möglicherweise haben Sie eine E-Mail vom Systemadministrator erhalten, in der Sie angegeben haben, dass Sie der Support-Administrator für Ihr Marketo Engage-Abonnement sind. Wenn ja, klicken Sie in der E-Mail auf <a href="https://experienceleague.adobe.com/de/docs/customer-one/using/home#assign-the-support-admin-role">'Erste Schritte'</a>, um der Organisation beizutreten.</li>
    <li>Bestimmen Sie die entsprechenden Kontakte (mit mindestens einem Backup-Kontakt) und weisen Sie dem Systemadministrator die Rolle des Produktsupport-Administrators entsprechend zu.</li></td>
  </tr>
</tbody>
</table>

## Einrichten von Dynamic Chat in Adobe Identity Management {#dynamic-chat-on-adobe-identity-management}

Um [Dynamic Chat](https://experienceleague.adobe.com/docs/marketo/using/product-docs/demand-generation/dynamic-chat/dynamic-chat-overview.html?lang=de), den nativen Kanal zur Konversationsautomatisierung in Marketo Engage, zu verwenden, fahren Sie mit der Einrichtung der Benutzerberechtigungen fort, indem Sie die folgenden Schritte in der [Adobe Admin Console](https://adminconsole.adobe.com/){target="_blank"} ausführen.

<table>
<thead>
  <tr>
    <th style="width:20%">Bereich</th>
    <th style="width:80%">Aktionselemente</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Abonnement und Dynamic Chat-Produktadministrator (falls zutreffend)</td>
    <td><li>Vergewissern Sie sich, dass Ihnen von Ihrem Adobe-Organisations-Systemadministrator die Rolle "Adobe-Produktadministrator“ zugewiesen wurde.</li>
    <ul><li>Wenden Sie sich an das Adobe-Konto-Team (Ihren Account Manager) oder senden Sie eine E-Mail an <code>marketocares@marketo.com</code>, um herauszufinden, wer in Ihrem Unternehmen über <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.html?lang=de">Adobe Admin Console-Systemadministratorrechte</a> verfügt.</li></ul>
    <li>Akzeptieren der Einladung des <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/demand-generation/dynamic-chat/setup-and-configuration/initial-setup.html?lang=de">'Dynamic Chat-Produktadministrators'</a>. Die <a href="https://experienceleague.adobe.com/docs/marketo/using/product-docs/demand-generation/dynamic-chat/setup-and-configuration/initial-setup.html?lang=de">Begrüßungs-E-Mail</a> wird gesendet, wenn Dynamic Chat in Ihrer Marketo Engage-Instanz aktiviert ist und Sie als Systemadministrator bestimmt sind.</li></td>
  </tr>
  <tr>
    <td>Produktprofile</td>
    <td><li>Weisen Sie alle gewünschten Benutzenden dem Produktprofil des dynamischen Chats in Adobe Admin Console zu.</li>
    <ul>
    <li>Wenn ein unerwünschter Benutzer mehreren Produktprofilen hinzugefügt wird, müssen Sie ihn aus allen Produktprofilen löschen. Andernfalls haben sie weiterhin Zugriff auf Dynamic Chat.</li>
    <li>Sie können <a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/demand-generation/dynamic-chat/setup-and-configuration/permissions#edit-existing-permissions">Produktprofile in Dynamic Chat bearbeiten</a> und ein benutzerdefiniertes Profil mit einem benutzerdefinierten Satz von <a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/demand-generation/dynamic-chat/setup-and-configuration/permissions#list-of-permissions">Berechtigungen erstellen, die in Ihrem Abonnement verfügbar sind</a>.</li></td>
  </tr>
  <tr>
    <td>Benutzer</td>
    <td><li>Erstellen Sie eine Richtlinie darüber, wann ein Chat-Benutzer hinzugefügt und entfernt werden soll.</li>
    <li>Erstellen Sie eine Richtlinie dafür, wer über <a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/demand-generation/dynamic-chat/setup-and-configuration/initial-setup#access-admin-console">Produktadministratorberechtigungen für Adobe Dynamic Chat verfügen soll.</a></li>
    <li><a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/demand-generation/dynamic-chat/setup-and-configuration/add-or-remove-chat-users#add-a-chat-user">Benutzer zum gewünschten Produktprofil hinzufügen</a>.</li></td>
  </tr>
</tbody>
</table>

## Einrichten laufender Systemaktualisierungen und Kommunikationen {#system-updates}

<table>
<thead>
  <tr>
    <th style="width:20%">Bereich</th>
    <th style="width:80%">Aktionselemente</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Statusaktualisierungen zu Adobe Marketo</td>
    <td><li><a href="https://status.adobe.com/de-de/cloud/experience_cloud">Adobe Marketo Engage-Statusaktualisierungen abonnieren</a>.</li></td>
  </tr>
  <tr>
    <td>Benachrichtigungen</td>
    <td><li><a href="https://experienceleague.adobe.com/de/docs/marketo/using/product-docs/core-marketo-concepts/miscellaneous/understanding-notifications#subscribe-to-notifications">Admin-Benachrichtigungen abonnieren</a> für kritische Probleme, wie Fehler in Ihren Smart-Kampagnen und kritische Probleme bei der CRM-Synchronisierung.</li></td>
  </tr>
</tbody>
</table>

<p>

Nachdem Ihr Marketo Engage-Konto einsatzbereit ist, lesen Sie bitte unseren Abschnitt [Best Practices für eine neue Marketo Engage-Instanz](/help/marketo/getting-started/implementing-a-new-marketo-engage-instance/where-to-start.md){target="_blank"}, um Ihre Investition optimal zu nutzen und sich für den langfristigen Erfolg einzurichten.
