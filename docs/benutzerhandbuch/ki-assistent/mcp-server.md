# Ingo als MCP-Server {#mcp-server}

Die Werkzeuge der [agentischen KI](agenten.md) stehen nicht nur im j-lawyer.org-Client zur Verfügung, sondern auch in externen KI-Anwendungen wie Claude oder Mistral Le Chat. Grundlage ist das Model Context Protocol (MCP), ein offener Standard, über den KI-Anwendungen auf die Daten und Funktionen anderer Systeme zugreifen. So lassen sich bspw. in Claude Akten durchsuchen, Dokumente lesen, Termine anlegen oder Zeiten erfassen – mit denselben Werkzeugen, die Assistent Ingo im Client nutzt.

!!! info "Nur für j-lawyer.CLOUD"
    Der MCP-Server ist ausschließlich für j-lawyer.CLOUD verfügbar und wird auf Anfrage durch die Administration der j-lawyer.CLOUD aktiviert. Nach der Aktivierung erhält die Kanzlei die Adresse des MCP-Servers, bspw. `https://kanzlei.example.de/j-lawyer-mcp/mcp`.

## Voraussetzungen {#voraussetzungen}

- die Adresse des MCP-Servers der Kanzlei
- die eigenen j-lawyer.org-Zugangsdaten
- das Recht **KI-Agentenfunktionen** in der [Nutzerverwaltung](../nutzerverwaltung.md#berechtigungen-integrationen) – fehlt es, weist die Anmeldeseite darauf hin

Jede Person richtet die Verbindung selbst ein und meldet sich mit dem eigenen Konto an. Einen gemeinsamen Zugang gibt es nicht.

## Einrichtung in Claude {#claude}

1. In Claude (Web oder Desktop-App) unter **Customize** → **Connectors** auf **+** klicken und **Add custom connector** wählen.
2. Einen Namen (bspw. „j-lawyer.org“) und die Adresse des MCP-Servers eintragen. Die Felder für OAuth Client ID und Client Secret unter **Advanced settings** bleiben leer – der Server richtet sich selbst ein.
3. Mit **Add** bestätigen und anschließend **Connect** wählen.
4. Es öffnet sich die Anmeldeseite von j-lawyer.org. Mit dem eigenen Benutzer anmelden, die gewünschten [Berechtigungen](#berechtigungen) wählen und auf **Erlauben** klicken.

Im Chat lässt sich der Connector anschließend über das **+**-Menü je Unterhaltung ein- und ausschalten.

!!! note "Claude Team und Enterprise"
    In Team- und Enterprise-Organisationen muss der Connector zunächst von einer Person mit Owner-Rolle für die Organisation hinzugefügt werden. Die Mitglieder finden ihn danach in ihrer Connector-Liste und verbinden sich über **Connect** jeweils mit dem eigenen j-lawyer.org-Konto.

### Dokumente hochladen {#claude-uploads}

!!! warning "Netzwerkfreigabe für Uploads erforderlich"
    Um Dateien wie PDF- oder Word-Dokumente aus Claude in eine Akte hochzuladen, muss Claude den j-lawyer.org-Server direkt erreichen dürfen. Das Werkzeug `prepare_document_upload` liefert dafür eine Upload-Adresse auf dem Server der Kanzlei. Ohne Freigabe lehnt Claude den Zugriff mit „403 Forbidden“ (CONNECT tunnel failed) ab. Ursache ist die Netzwerk-Zulassungsliste von Claude, nicht der j-lawyer.org-Server. Alle anderen Werkzeuge (Akten, E-Mails, Kalender usw.) sind davon nicht betroffen.

    Freigabe einrichten (erfordert Owner- oder Admin-Rechte in der Claude-Organisation):

    1. In Claude auf den eigenen Namen klicken und die **Organisationseinstellungen** öffnen.
    2. Im Bereich **Funktionen** (Capabilities) den Abschnitt **Ausgehenden Netzwerkverkehr erlauben** aufrufen.
    3. Unter **Domain-Zulassungsliste** ist „Nur Paketmanager“ voreingestellt. Diese Einstellung lässt zusätzliche Domains zu.
    4. Im Feld **Zusätzliche erlaubte Domains** den Hostnamen des j-lawyer.org-Servers eintragen und speichern. Einzutragen ist nur der Hostname aus der Adresse des MCP-Servers, ohne `https://` und ohne Pfad, bspw. `kanzlei.example.de`.

    Danach einen neuen Upload anfordern. Die Datei wird an die Upload-Adresse übertragen und anschließend mit `upload_document` in der Akte abgelegt.

## Einrichtung in Mistral Le Chat {#mistral}

1. In Le Chat im Seitenmenü **Intelligence** → **Connectors** öffnen und **Add Connector** wählen.
2. Den Reiter **Custom MCP Connector** wählen, einen Namen (bspw. „j-lawyer.org“) und die Adresse des MCP-Servers eintragen.
3. Die Authentifizierung wird anhand der Adresse erkannt; als Methode OAuth verwenden, ohne Client ID.
4. Mit **Connect** bestätigen. Es öffnet sich die Anmeldeseite von j-lawyer.org: mit dem eigenen Benutzer anmelden, die gewünschten [Berechtigungen](#berechtigungen) wählen und auf **Erlauben** klicken.

Das Hinzufügen eines Connectors erfordert in Le Chat ggf. Administrationsrechte im Mistral-Workspace. Die Mitglieder melden sich danach jeweils mit dem eigenen j-lawyer.org-Konto an.

## Andere KI-Anwendungen {#andere}

Andere KI-Anwendungen, die MCP-Server mit OAuth-Anmeldung unterstützen, werden auf ähnliche Weise eingerichtet: Adresse des MCP-Servers eintragen, Client ID und Secret leer lassen, auf der j-lawyer.org-Seite anmelden und Berechtigungen erteilen. Die genauen Schritte sind der Dokumentation der jeweiligen KI-Anwendung zu entnehmen.

!!! tip "Bezeichnungen können sich ändern"
    Die Menübezeichnungen in Claude und Le Chat ändern sich gelegentlich. Weicht die Oberfläche von der Beschreibung ab, hilft die Dokumentation des Anbieters zum Thema „Custom Connector“ bzw. „Remote MCP“ weiter.

## Berechtigungen {#berechtigungen}

Bei der Anmeldung wird festgelegt, was die KI-Anwendung tun darf:

| Berechtigung | Bedeutung | Werkzeuge mit Risikostufe |
|---|---|---|
| **Lesen** | Akten, Dokumente, Kontakte, Termine, Rechnungen, Forderungskonten, Zeiterfassung, E-Mails, beA-Nachrichten und Scans lesen | Niedrig |
| **Anlegen und ändern** | zusätzlich Akten, Kontakte, Termine, Notizen, Dokumente, Rechnungen und Forderungskonten anlegen und ändern, E-Mails senden sowie E-Mails, beA-Nachrichten und Scans in Akten ablegen | Mittel |
| **Löschen und verschieben** | zusätzlich Dokumente löschen und in andere Akten verschieben, Scans endgültig löschen | Hoch |

Voreingestellt ist nur **Lesen**. Werkzeuge, für die keine Berechtigung erteilt wurde, werden der KI-Anwendung gar nicht erst angeboten. Welches Werkzeug welche Risikostufe hat, zeigt die [Werkzeugübersicht](#werkzeuge). Um Berechtigungen nachträglich zu erweitern, die Verbindung in der KI-Anwendung entfernen und neu einrichten.

## Was gilt {#was-gilt}

- **Eigene Rechte, nicht mehr:** Die KI-Anwendung sieht genau die Akten, die der angemeldete Benutzer selbst sehen darf. Gruppenzugehörigkeiten und Aktenrechte gelten unverändert.
- **Änderungen unter eigenem Namen:** Jede Änderung wird wie gewohnt in der Aktenhistorie vermerkt – mit dem Benutzer, der die Verbindung eingerichtet hat.
- **Keine Genehmigungsdialoge von j-lawyer.org:** Anders als im Client fragt j-lawyer.org nicht vor jedem schreibenden Aufruf nach. Die Grenze ziehen die bei der Anmeldung erteilten Berechtigungen sowie die Bestätigungseinstellungen der KI-Anwendung selbst.
- **Kein Webzugriff und keine juristische Recherche:** Die Werkzeuge für Websuche, Abruf von Webseiten und die [juristische Recherche](agenten.md#tools-recherche) werden nicht angeboten – dafür haben die KI-Anwendungen eigene Mittel.
- **Eigene Modelle und Prompts:** Es arbeitet das Modell der KI-Anwendung. Die in j-lawyer.org konfigurierten Modelle und [eigenen Prompts](eigene-prompts.md) gelten hier nicht.

!!! warning "Datenschutz und Berufsgeheimnis"
    Über den MCP-Server abgerufene Akteninhalte werden an den Anbieter der KI-Anwendung übermittelt und dort verarbeitet. Vor der Nutzung sollte geprüft werden, ob mit dem Anbieter eine Vereinbarung zur Auftragsverarbeitung besteht und die Anforderungen an die Verschwiegenheit (§ 43e BRAO, § 203 StGB) erfüllt sind.

## Werkzeuge {#werkzeuge}

Der MCP-Server bietet die folgenden Werkzeuge an. Namen und Funktion entsprechen den Werkzeugen der [agentischen KI](agenten.md#werkzeuge) im Client, dort sind sie ausführlicher beschrieben. Nur im MCP-Server gibt es die Werkzeuge zum Hochladen von Dokumenten, nur im Client den Webzugriff und die juristische Recherche.

**Akten**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `search_cases` | Akten anhand eines Suchbegriffs suchen | Niedrig |
| `get_case` | Aktendetails inkl. Beteiligten und Notiz über das Aktenzeichen oder die interne ID abrufen | Niedrig |
| `create_case` | Akte anlegen | Mittel |
| `update_case` | Aktendetails ändern | Mittel |
| `get_history_for_case` | Aktenhistorie abrufen | Niedrig |
| `get_parties_for_case` | Beteiligte einer Akte abrufen | Niedrig |
| `add_party_to_case` | Kontakt als Beteiligten hinzufügen | Mittel |

**Dokumente**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `list_case_documents` | Dokumente einer Akte mit Metadaten auflisten, optional nach Suchbegriff oder Zeitraum | Niedrig |
| `get_document_text` | Text eines Dokuments extrahieren | Niedrig |
| `get_document_content` | Dokumentinhalt als Base64 abrufen | Niedrig |
| `get_document_details` | Metadaten eines Dokuments abrufen | Niedrig |
| `prepare_document_upload` | Upload-URL für eine Datei anfordern (siehe [Dokumente hochladen](#claude-uploads)) | Mittel |
| `upload_document` | Datei als Dokument in einer Akte ablegen | Mittel |
| `update_document_metadata` | Bezeichnung, Schlagworte, Eingang und Von/An ändern | Mittel |
| `set_document_parent` | Dokument als Anlage zuordnen | Mittel |
| `rename_document` | Dokument umbenennen | Mittel |
| `move_document_to_folder` | Dokument in einen Ordner derselben Akte verschieben | Mittel |
| `delete_document` | Dokument in den Papierkorb löschen | Hoch |
| `move_document_to_case` | Dokument in eine andere Akte verschieben | Hoch |

**Ordner, Vorlagen und Falldatenblätter**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `list_case_folders` | Ordnerstruktur einer Akte abrufen | Niedrig |
| `create_case_folder` | Ordner anlegen | Mittel |
| `apply_folder_template` | Ordnervorlage anwenden | Mittel |
| `search_templates` | Dokumentvorlagen suchen | Niedrig |
| `create_document_from_template` | Dokument aus Vorlage erstellen | Mittel |
| `create_case_form` | Falldatenblatt in einer Akte anlegen | Mittel |

**Kalender**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `get_events_for_case` | Kalendereinträge einer Akte abrufen | Niedrig |
| `get_open_events` | Offene Kalendereinträge abrufen, optional in einem Zeitraum | Niedrig |
| `find_free_slots` | Freie Zeitfenster finden | Niedrig |
| `create_event` | Kalendereintrag anlegen | Mittel |
| `update_event` | Kalendereintrag ändern | Mittel |

**Kontakte und Beziehungen**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `search_contacts` | Kontakte suchen | Niedrig |
| `create_contact` | Kontakt anlegen | Mittel |
| `create_or_get_contact` | Kontakt anlegen oder ähnlichen vorhandenen zurückgeben | Mittel |
| `update_contact` | Kontakt ändern | Mittel |
| `get_case_links` | Aktenverknüpfungen abrufen | Niedrig |
| `get_contact_relations` | Kontaktbeziehungen abrufen | Niedrig |
| `get_cases_for_contact` | Akten eines Kontakts abrufen | Niedrig |
| `get_case_network` | Netz verknüpfter Akten ermitteln | Niedrig |
| `get_contact_network` | Beziehungsumfeld eines Kontakts ermitteln | Niedrig |
| `find_party_connections` | Verbindungen der Beteiligten zu anderen Akten prüfen | Niedrig |
| `find_connection` | Zusammenhang zwischen zwei Kontakten suchen | Niedrig |

**Rechnungen und Zeiterfassung**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `search_invoices` | Offene Rechnungen abrufen, optional nach Suchbegriff, Zeitraum oder Akte | Niedrig |
| `get_invoice_positions` | Positionen einer Rechnung abrufen | Niedrig |
| `create_invoice` | Rechnung anlegen (siehe [Rechnung anlegen](agenten.md#tools-rechnung-anlegen)) | Mittel |
| `create_invoice_position` | Rechnungsposition hinzufügen | Mittel |
| `get_open_timesheets` | Offene Zeiterfassungsprojekte auflisten, optional nur die einer Akte | Niedrig |
| `get_timesheet_positions` | Zeiteinträge eines Projekts abrufen | Niedrig |
| `create_timesheet_position` | Zeiteintrag anlegen | Mittel |

**Forderungskonten**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `list_claim_ledgers` | Forderungskonten einer Akte auflisten | Niedrig |
| `get_claim_ledger` | Forderungskonto mit Positionen, Buchungen und Forderungsstand lesen | Niedrig |
| `create_claim_ledger` | Forderungskonto anlegen | Mittel |
| `add_claim_component` | Haupt- oder Nebenforderung hinzufügen, optional mit Zinsregel | Mittel |
| `book_claim_payment` | Zahlungseingang verbuchen | Mittel |

**Etiketten**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `set_tag` | Etikett an einem Dokument, einer Akte oder einem Kontakt setzen oder entfernen | Mittel |

**Notizen, Nachrichten und E-Mail**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `create_note` | Aktennotiz anlegen | Mittel |
| `create_instant_message` | Sofortnachricht bzw. Verfügung anlegen, mit oder ohne Akte | Mittel |
| `search_instant_messages` | Sofortnachrichten durchsuchen | Niedrig |
| `search_emails` | E-Mails suchen | Niedrig |
| `get_email` | E-Mail mit Anhangsliste laden | Niedrig |
| `save_email_to_case` | E-Mail in einer Akte ablegen | Mittel |
| `send_email` | Neue E-Mail senden oder als Entwurf in der Akte speichern | Mittel |
| `list_email_folders` | Ordner eines Postfachs auflisten | Niedrig |
| `move_email_to_folder` | E-Mail in einen anderen Ordner desselben Postfachs verschieben | Mittel |

**beA und Scans**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `search_bea_messages` | beA-Nachrichten suchen | Niedrig |
| `get_bea_message` | beA-Nachricht mit Anhangsliste laden | Niedrig |
| `list_bea_folders` | beA-Postfächer und ihre Ordner auflisten | Niedrig |
| `save_bea_message_to_case` | beA-Nachricht in einer Akte ablegen | Mittel |
| `move_bea_message_to_folder` | beA-Nachricht in einen anderen Ordner desselben Postfachs verschieben | Mittel |
| `list_scans` | Dateien im zentralen Scanordner auflisten | Niedrig |
| `get_scan_text` | Text eines Scans abrufen | Niedrig |
| `assign_scan_to_case` | Scan in einer Akte ablegen | Mittel |
| `delete_scan` | Scan endgültig aus dem Scanordner löschen | Hoch |

**System**

| Werkzeug | Beschreibung | Risiko |
|---|---|---|
| `get_current_date_time` | Aktuelles Datum und Uhrzeit | Niedrig |
| `list_reference_data` | Stammdaten auflisten, bspw. Kalender, Benutzer, Nummernkreise, Postfächer, Briefköpfe und Etiketten (siehe [Arten](agenten.md#tools-system)) | Niedrig |

## Verbindung beenden {#beenden}

In der KI-Anwendung den Connector entfernen. Zusätzlich kann die Verbindung auf Anfrage serverseitig durch die Administration der j-lawyer.CLOUD widerrufen werden; das wirkt sofort. Wird einem Benutzer das Recht **KI-Agentenfunktionen** entzogen, kann er den MCP-Server nicht mehr nutzen.

## Fehlerbehebung {#fehlerbehebung}

| Beobachtung | Ursache / Lösung |
|---|---|
| Der Server ist nicht erreichbar | Adresse prüfen. Ist sie korrekt, ist der MCP-Server ggf. noch nicht aktiviert – an die Administration der j-lawyer.CLOUD wenden. |
| „Benutzername oder Passwort ist falsch“ | Dieselben Zugangsdaten wie im j-lawyer.org-Client verwenden. |
| „Der Benutzer … besitzt die Rolle 'aiAgentRole' nicht“ | Das Recht **KI-Agentenfunktionen** muss in der Nutzerverwaltung erteilt werden. |
| Die KI-Anwendung findet keine Werkzeuge | Die Verbindung wurde widerrufen oder ist abgelaufen. Connector entfernen und neu einrichten. |
| Die KI-Anwendung meldet eine fehlende Berechtigung | Bei der Anmeldung wurde die nötige [Berechtigung](#berechtigungen) nicht erteilt. Connector entfernen und mit weiteren Berechtigungen neu einrichten. |
| Upload eines Dokuments aus Claude scheitert mit „403 Forbidden“ bzw. „CONNECT tunnel failed“ | Die Domain des j-lawyer.org-Servers ist in Claude nicht freigegeben, siehe [Dokumente hochladen](#claude-uploads). |
