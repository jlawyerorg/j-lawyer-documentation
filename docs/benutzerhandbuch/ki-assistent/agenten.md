# Agentische KI {#agenten}

Ein KI-Agent ist ein KI-Modell, das nicht nur Text generiert, sondern selbstständig Aktionen in j-lawyer.org ausführen kann. Der Agent plant Schritte, ruft passende Werkzeuge (Tools) auf, verarbeitet deren Ergebnisse und fährt iterativ fort, bis die Aufgabe erledigt ist. So kann ein Agent bspw. aus einer E-Mail heraus eine komplette Akte anlegen – inklusive Kontakten, Beteiligten, Wiedervorlage und Aktennotiz.

Um einen Agenten zu nutzen, muss in den [eigenen Prompts](eigene-prompts.md) ein agentenfähiges Modell ausgewählt werden (erkennbar am Hinweis „agentenfähig" im Prompt-Dialog). Agenten stehen ausschließlich für die Funktion **chat** zur Verfügung.

Agenten können u.a. aus der Akte, aus E-Mails, vom Desktop sowie direkt aus einem [Falldatenblatt](../aktenverwaltung/falldaten.md#falldaten-ingo-chat) gestartet werden. In letzterem Fall erhält der Agent die Werte des Falldatenblatts sowie Akten-ID und Aktenzeichen als Kontext.

!!! note "Berechtigung erforderlich"
    Für die Nutzung der agentischen KI-Funktionen ist die Berechtigung **KI-Agentenfunktionen** erforderlich. Diese kann in der [Nutzerverwaltung](../nutzerverwaltung.md#berechtigungen-integrationen) unter **Berechtigungen** → **Integrationen** aktiviert werden. Ohne diese Berechtigung stehen dem Agenten keine Werkzeuge zur Verfügung.

## Genehmigungsstufen {#genehmigung}

Jedes Werkzeug hat eine Risikostufe, die bestimmt, ob vor der Ausführung eine Genehmigung erforderlich ist:

| Risikostufe | Beschreibung | Genehmigung |
|-------------|-------------|-------------|
| **Niedrig** | Leseoperationen (Suchen, Auflisten, Abrufen) | Automatisch |
| **Mittel** | Schreiboperationen (Anlegen, Ändern) | Genehmigung erforderlich |
| **Hoch** | Löschoperationen | Genehmigung erforderlich |

Wird eine Genehmigung angefordert, zeigt ein Dialog, was Ingo tun möchte: eine Zusammenfassung des Aufrufs, die Risikostufe und die übergebenen Angaben. Akten, Kontakte und Dokumente werden mit ihrem Namen angezeigt. **Was macht dieses Werkzeug?** und **Technische Details** lassen sich bei Bedarf aufklappen.

Folgende Optionen stehen zur Verfügung:

- **Erlauben** (Enter): Nur dieser einzelne Aufruf wird genehmigt
- **Für Sitzung erlauben** (Menü neben „Erlauben"): Alle weiteren Aufrufe dieses Werkzeugs in der aktuellen Sitzung werden automatisch genehmigt
- **Immer erlauben** (Menü neben „Erlauben"): Alle zukünftigen Aufrufe dieses Werkzeugs werden automatisch genehmigt
- **Ablehnen** (Esc): Der Aufruf wird nicht ausgeführt; der Agent erhält eine Ablehnungsmeldung und kann alternativ vorgehen

## Angelegte Akten, Kontakte und Dokumente öffnen {#navigation}

Legt Ingo eine Akte, einen Kontakt oder ein Dokument an, erscheinen unter seiner Antwort Karten wie „Zu Akte 00042/26“ oder „Zu Otto Müller“. Ein Klick öffnet das Element. Bei Dokumenten gibt es zusätzlich „in Akte zeigen“. Hat der gerade geöffnete Editor ungespeicherte Änderungen, fragt j-lawyer.org vorher nach. Die Karten bleiben auch bei zugeklappten Werkzeugaufrufen sichtbar und erscheinen wieder, wenn ein [gespeicherter Chat](chats.md) fortgesetzt wird.

## Genehmigungen verwalten {#genehmigungen-verwalten}

Dauerhaft erteilte Genehmigungen lassen sich im [Nutzerprofil](../nutzerprofil.md#ki-werkzeuge) einsehen und widerrufen. Der Tab **KI-Werkzeuge** zeigt eine Übersicht aller Werkzeuge, für die eine dauerhafte Genehmigung erteilt wurde:

| Spalte | Beschreibung |
|--------|-------------|
| **Erlaubt** | Checkbox – zeigt an, ob das Werkzeug dauerhaft genehmigt ist. Durch Entfernen des Häkchens wird die Genehmigung widerrufen. |
| **Werkzeug** | Name des Werkzeugs |
| **Risikostufe** | Risikoeinstufung (Niedrig, Mittel, Hoch) |
| **Beschreibung** | Kurzbeschreibung der Funktion |

Über die Schaltfläche **Alle widerrufen** können sämtliche dauerhaft erteilten Genehmigungen auf einmal zurückgenommen werden. Die betroffenen Werkzeuge erfordern dann bei der nächsten Verwendung erneut eine manuelle Genehmigung.

## Verfügbare Werkzeuge {#werkzeuge}

Dem Agenten stehen die folgenden Werkzeuge zur Verfügung, gruppiert nach Funktionsbereich. Dieselben Werkzeuge nutzen auch [zeitgesteuerte Prompts](zeitgesteuerte-prompts.md#werkzeuge), dort mit einigen Einschränkungen.

!!! tip "Tipp"
    Im Chat kann Assistent Ingo jederzeit gefragt werden: „Welche Tools oder Funktionen kannst du nutzen?" – er listet dann seine verfügbaren Werkzeuge auf.

!!! info "Werkzeuge in externen KI-Anwendungen"
    Mit j-lawyer.CLOUD stehen vergleichbare Werkzeuge auch in Claude, Mistral Le Chat und anderen KI-Anwendungen zur Verfügung. Der Umfang weicht geringfügig ab, siehe [Werkzeuge des MCP-Servers](mcp-server.md#werkzeuge).

### Werkzeuggruppen und Nachladen bei Bedarf {#werkzeuggruppen}

Je mehr Werkzeuge an das KI-Modell gesendet werden, desto größer wird jede Anfrage. Für [eigene Prompts](eigene-prompts.md) der Funktion **chat** kann deshalb die Option **Werkzeuge bei Bedarf nachladen** gesetzt werden. Ingo erhält dann zunächst nur die Grundwerkzeuge und lädt weitere Gruppen mit dem Werkzeug `load_tools` selbst nach, sobald eine Aufgabe sie erfordert:

| Gruppe | Inhalt |
|--------|--------|
| core | Grundfunktionen, immer verfügbar: `search_cases`, `get_case`, `search_contacts`, `get_parties_for_case`, `list_case_documents`, `get_document_text`, `get_document_details`, `get_current_date_time`, `list_reference_data` |
| documents | Dokumente bearbeiten, umbenennen, löschen und verschieben, Aktenordner, Etiketten, Dokumentvorlagen und Aktennotizen |
| cases_contacts | Akten und Kontakte anlegen und ändern, Beteiligte, Aktenhistorie, Falldatenblätter, Sofortnachrichten |
| network | Aktenverknüpfungen, Kontaktbeziehungen und Netzwerke |
| calendar | Wiedervorlagen, Fristen und Termine |
| finance | Rechnungen und Zeiterfassung |
| claims | Forderungskonten lesen, anlegen und befüllen, Zahlungen verbuchen |
| mail | E-Mails suchen, lesen, ablegen, senden und verschieben |
| bea | beA-Nachrichten suchen, lesen, ablegen und verschieben |
| scans | Scans im zentralen Scanordner |
| research | Websuche und juristische Recherche |

Einmal geladene Gruppen bleiben für den gesamten Chat verfügbar, auch wenn ein gespeicherter Chat später fortgesetzt wird. Liefert das Modell eine leere Antwort, wird die Anfrage einmalig mit allen Werkzeugen wiederholt.

Das spart Kontext, funktioniert aber nicht mit jedem Modell zuverlässig. Deshalb wird die Option je Prompt und damit je Modell gesetzt. Ohne die Option erhält Ingo wie bisher alle Werkzeuge auf einmal.

### Akten {#tools-akten}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `search_cases` | Sucht Akten anhand eines Suchbegriffs | Niedrig |
| `get_case` | Ruft Aktendetails inkl. Beteiligten, Notiz und Eigentümergruppe ab, wahlweise über das Aktenzeichen oder die interne ID | Niedrig |
| `create_case` | Legt eine neue Akte an (Aktenzeichen wird automatisch vergeben) | Mittel |
| `update_case` | Ändert Aktendetails (Name, Grund, Sachgebiet, Anwalt, Sachbearbeiter, Notiz) | Mittel |
| `get_history_for_case` | Ruft die Änderungshistorie einer Akte ab | Niedrig |
| `get_parties_for_case` | Ruft alle Beteiligten einer Akte mit vollständigen Kontaktdaten ab | Niedrig |

Beim Anlegen einer Akte mit `create_case` übernimmt Ingo im j-lawyer.org-Client die [Standardberechtigungen](../aktenverwaltung/allgemeine-daten.md#standardberechtigungen) aus dem eigenen Nutzerprofil – wie bei der Neuanlage einer Akte von Hand:

- Wird keine Gruppe genannt, wird die **Standard-Eigentümergruppe** eingetragen, sofern der angemeldete Nutzer Mitglied dieser Gruppe ist.
- Die **berechtigten Gruppen** werden nach dem Anlegen gesetzt. Gelingt das nicht, wird die Akte trotzdem angelegt und Ingo weist darauf hin.
- Gibt Ingo keine eigene Notiz mit, wird der [Standardinhalt der Notiz](../nutzerprofil.md#neue-akten) aus dem Nutzerprofil eingetragen.

Werden [erweiterte Aktenzeichen](../aktenverwaltung/index.md#erweiterte-aktenzeichen) mit Anwalts- oder Gruppenkürzel verwendet, prüft Ingo vor dem Anlegen, ob Anwalt und Eigentümergruppe angegeben sind und ein Kürzel haben. Fehlt eine Angabe, fragt Ingo nach und nennt die Nutzer bzw. Gruppen, die ein Kürzel haben. Fehlt einem genannten Anwalt oder einer Gruppe das Kürzel, kann ein anderer Eintrag gewählt oder das Kürzel in der Nutzer- bzw. Gruppenverwaltung ergänzt werden – ein ergänztes Kürzel wird beim nächsten Versuch im selben Chat berücksichtigt. Der Anwalt wird dabei nicht automatisch gesetzt.

### Dokumente {#tools-dokumente}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `list_case_documents` | Listet Dokumente einer Akte mit ihren Metadaten auf (paginiert, 20 pro Seite), optional gefiltert nach Suchbegriff (Dateiname, Bezeichnung, Schlagworte, Von/An) oder nach Zeitraum (Erstell- oder Eingangsdatum) | Niedrig |
| `get_document_text` | Extrahiert den Textinhalt eines PDF- oder Textdokuments (max. 30.000 Zeichen; optional nur der Dokumentanfang, z. B. für die Datenextraktion von Seite 1) | Niedrig |
| `get_document_content` | Ruft den Dokumentinhalt als Base64-kodierten String ab | Niedrig |
| `get_document_details` | Ruft alle Metadaten eines Dokuments ab (Bezeichnung, Schlagworte, Eingang, Von/An, Etiketten, Eltern-Dokument, Anlagen, verknüpfte Sofortnachrichten) | Niedrig |
| `update_document_metadata` | Ändert Bezeichnung, Schlagworte, Eingangsdatum und Von/An eines oder mehrerer Dokumente | Mittel |
| `set_document_parent` | Ordnet ein Dokument als Anlage einem anderen Dokument derselben Akte zu (z. B. Anhang einer E-Mail) oder hebt die Zuordnung auf | Mittel |
| `rename_document` | Benennt ein Dokument um | Mittel |
| `delete_document` | Löscht ein Dokument in den Papierkorb (wiederherstellbar) | Hoch |
| `move_document_to_case` | Verschiebt ein Dokument in eine andere Akte (inkl. Etiketten), optional mit Zielordner und neuem Dateinamen | Hoch |

### Ordner und Vorlagen {#tools-ordner}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `list_case_folders` | Ruft die Ordnerstruktur einer Akte ab | Niedrig |
| `create_case_folder` | Erstellt einen Ordner in einer Akte | Mittel |
| `apply_folder_template` | Wendet eine Ordnervorlage auf eine Akte an | Mittel |
| `search_templates` | Durchsucht Dokumentvorlagen nach Name | Niedrig |
| `create_document_from_template` | Erstellt ein Dokument aus einer Vorlage mit automatischer Platzhalterersetzung | Mittel |
| `move_document_to_folder` | Verschiebt ein Dokument in einen Ordner innerhalb derselben Akte | Mittel |

Ordnervorlagen und Briefköpfe liefert [`list_reference_data`](#tools-system).

### Kontakte {#tools-kontakte}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `search_contacts` | Sucht Kontakte/Adressen. Mehrere Begriffe werden UND-verknüpft und dürfen in verschiedenen Feldern stehen, bspw. findet „müll ott" den Kontakt Otto Müller | Niedrig |
| `create_contact` | Legt einen neuen Kontakt an | Mittel |
| `create_or_get_contact` | Legt einen Kontakt an oder gibt einen ähnlichen bestehenden zurück (Ähnlichkeitsprüfung) | Mittel |
| `update_contact` | Ändert einen bestehenden Kontakt (nur angegebene Felder werden geändert) | Mittel |
| `add_party_to_case` | Fügt einen Kontakt als Beteiligten zu einer Akte hinzu | Mittel |

### Beziehungen und Netzwerk {#tools-netzwerk}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `get_case_links` | Ruft die Aktenverknüpfungen einer Akte ab (z. B. Gegenakte, Folgeakte) | Niedrig |
| `get_case_network` | Ermittelt alle Akten, die über Aktenverknüpfungen – auch über mehrere Stufen – mit einer Akte zusammenhängen | Niedrig |
| `get_contact_relations` | Ruft die Kontaktbeziehungen eines Kontakts ab (z. B. Mutter/Kind, Geschäftsführer/Gesellschaft) | Niedrig |
| `get_contact_network` | Ermittelt das Beziehungsumfeld eines Kontakts über Kontaktbeziehungen – auch über mehrere Stufen | Niedrig |
| `get_cases_for_contact` | Ruft alle Akten ab, in denen ein Kontakt beteiligt ist, jeweils mit Beteiligtentyp | Niedrig |
| `find_party_connections` | Prüft die Beteiligten einer Akte auf Verbindungen zu anderen Akten – über dieselben Kontakte oder über deren Kontaktbeziehungen | Niedrig |
| `find_connection` | Sucht den kürzesten Zusammenhang zwischen zwei Kontakten über Kontaktbeziehungen, Beteiligungen und Aktenverknüpfungen | Niedrig |

Berücksichtigt werden nur Akten, für die der angemeldete Benutzer eine Leseberechtigung hat.

!!! warning "Keine abschließende Kollisionsprüfung"
    `find_party_connections` liefert Hinweise für eine Kollisionsprüfung, ersetzt sie aber nicht. Ausgewertet werden nur erfasste Beteiligungen und Kontaktbeziehungen in Akten, die der Benutzer sehen darf. Bei sehr umfangreichen Verflechtungen wird das Ergebnis gekürzt.

### Kalender {#tools-kalender}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `get_events_for_case` | Ruft alle Kalendereinträge einer Akte ab, jeweils mit den verknüpften Dokumenten | Niedrig |
| `get_open_events` | Ruft offene Kalendereinträge ab, optional in einem Zeitraum und gefiltert nach Typ oder Verantwortlichem, jeweils mit den verknüpften Dokumenten | Niedrig |
| `find_free_slots` | Findet freie Zeitfenster im Kalender | Niedrig |
| `create_event` | Erstellt einen Kalendereintrag (Wiedervorlage, Frist oder Termin), bei Terminen optional mit Erinnerung, auf Wunsch mit Dokumenten der Akte verknüpft | Mittel |
| `update_event` | Ändert einen bestehenden Kalendereintrag, bei Terminen auch die Erinnerung, sowie die verknüpften Dokumente | Mittel |

!!! info "Verknüpfte Dokumente"
    Ingo kann Kalendereinträge [mit Dokumenten der Akte verknüpfen](../aktenverwaltung/kalender-akte.md#dokumente-verknuepfen), bspw. „Lege eine Frist zur Klageerwiderung am 15.09. an und verknüpfe sie mit der Klageschrift". Der Freigabedialog nennt die Anzahl der Dokumente. Beim Ändern eines Eintrags ersetzt eine neue Dokumentauswahl die bisherigen Verknüpfungen.

!!! info "Erinnerungen"
    Bei Terminen kann Ingo eine [Erinnerung](../aktenverwaltung/kalender-akte.md#erinnerungen) setzen, ändern oder entfernen – bspw. „Lege einen Termin am 15.09. um 10 Uhr an und erinnere mich 30 Minuten vorher". Möglich sind Erinnerungen bei Beginn bis maximal einen Tag vorher. Die Erinnerung wird im Freigabedialog angezeigt und bei aktiver Kalendersynchronisierung mit übertragen. Für Wiedervorlagen und Fristen stehen keine Erinnerungen zur Verfügung.

### Rechnungen {#tools-rechnungen}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `search_invoices` | Ruft offene Rechnungen ab (paginiert, 20 pro Seite), optional gesucht nach Rechnungsnummer, Name oder Firma oder nach Erstellungsdatum in einem Zeitraum; alternativ alle offenen Rechnungen einer Akte (`caseId`, ohne Seiten, nicht mit Suchbegriff oder Zeitraum kombinierbar). Je Rechnung werden auch Beschreibung (auf 500 Zeichen gekürzt), Absender, Leistungszeitraum, Zahlungsart sowie die Verweise auf Rechnungsdokument und E-Rechnung geliefert | Niedrig |
| `get_invoice_positions` | Liest die Positionen einer Rechnung: Bezeichnung, Beschreibung, Menge, Einzelpreis, Steuersatz und Nettobetrag | Niedrig |
| `create_invoice` | Erstellt eine neue Rechnung in einer Akte, auf Wunsch mit allen Kopfdaten (siehe unten) | Mittel |
| `create_invoice_position` | Fügt eine Position am Ende einer Rechnung hinzu | Mittel |

Da `search_invoices` auch das Rechnungsdokument nennt, kann Ingo es anschließend mit `get_document_text` lesen, sofern es bereits erzeugt wurde.

#### Rechnung anlegen {#tools-rechnung-anlegen}

Für eine neue Rechnung benötigt Ingo Akte, Nummernkreis, Rechnungstyp und Währung. Alle weiteren Angaben sind optional. Fehlen sie, gelten folgende Vorgaben:

| Angabe | Vorgabe |
|--------|---------|
| Empfänger | der Mandant der Akte, wenn es genau einen gibt; sonst bleibt der Empfänger leer und Ingo weist darauf hin |
| Absender | der Anwalt der Akte, sonst der angemeldete Benutzer |
| Bezeichnung | „Wegen“ der Akte |
| Beschreibung | leer |
| Fälligkeit | heute zuzüglich Zahlungsziel des Nummernkreises |
| Leistungszeitraum | vom Anlagedatum der Akte bis heute |
| Zahlungsart | Überweisung; möglich sind auch Lastschrift und Sonstige |

- Der **Empfänger** muss Beteiligter der Akte sein.
- **Lastschrift** ist nur möglich, wenn beim Empfänger ein Lastschriftmandat hinterlegt ist.
- Ist eine dieser Angaben ungültig, wird keine Rechnung angelegt, und Ingo erhält eine Fehlermeldung mit dem Grund.
- Der [Genehmigungsdialog](#genehmigung) nennt den Empfänger der Rechnung.

Für **Positionen** gilt:

- Neue Positionen werden fortlaufend am Ende angefügt, der Nettobetrag wird kaufmännisch auf zwei Nachkommastellen gerundet.
- Zulässig sind nur die unter [Steuersätze](../finanzen-einstellungen.md#steuersaetze) hinterlegten Sätze. Ohne Angabe gelten 19 %, sofern hinterlegt, sonst der erste hinterlegte Satz.

Das Belegdokument wird anschließend wie gewohnt in der Akte erzeugt (siehe [Rechnungen / Belege erstellen](../finanzen-rechnungen.md#rechnungen)).

### Forderungskonten {#tools-forderungskonten}

Ingo kann [Forderungskonten](../forderungskonto/index.md) einer Akte auslesen, neu anlegen und befüllen, bspw. anhand der Rechnungen und Mahnungen in der Akte.

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `list_claim_ledgers` | Listet die Forderungskonten einer Akte mit der heute offenen Forderung auf | Niedrig |
| `get_claim_ledger` | Liest ein Forderungskonto: Einstellungen, Gläubiger und Schuldner, Positionen mit Zinsregeln, Buchungen (höchstens die 200 neuesten) und Forderungsstand heute oder zu einem [Stichtag](../forderungskonto/aufstellung.md#stichtag) | Niedrig |
| `create_claim_ledger` | Legt ein leeres Forderungskonto an, optional mit Gläubiger, Schuldner und [Tilgungsmodus](../forderungskonto/anlegen.md#tilgungsreihenfolge) | Mittel |
| `add_claim_component` | Fügt eine Haupt- oder Nebenforderung hinzu, optional mit [Zinsregel](../forderungskonto/forderungen.md#zinsregeln) (fester Zinssatz oder Prozentpunkte über dem Basiszinssatz), und bucht den Betrag | Mittel |
| `book_claim_payment` | Verbucht einen Zahlungseingang | Mittel |

- **Berechnung durch j-lawyer.org**: Zinsen, die [Verteilung von Zahlungen](../forderungskonto/buchungen.md#zahlungsverteilung) und der Forderungsstand werden immer von j-lawyer.org berechnet, nicht vom KI-Modell.
- **Gläubiger und Schuldner** müssen bereits als Beteiligte in der Akte erfasst sein.
- **Überzahlung**: Übersteigt eine Zahlung die offene Forderung, wird nichts gebucht.
- **Nicht möglich** sind das Erzeugen von Mahnungen, Mahnanträgen, Vollstreckungsmaßnahmen und Forderungsaufstellungen. Dafür wird das Forderungskonto in der Akte verwendet.

### Zeiterfassung {#tools-zeiterfassung}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `get_open_timesheets` | Listet offene Zeiterfassungsprojekte auf, optional nur die einer Akte. Mit `unbilledOlderThanDays` nur Projekte mit nicht abgerechneten Zeiteinträgen, die älter als die angegebene Zahl von Tagen sind, jeweils mit Anzahl, Summe, ältestem Datum und erfassenden Benutzern | Niedrig |
| `get_timesheet_positions` | Ruft alle Zeiteinträge eines Projekts ab | Niedrig |
| `create_timesheet_position` | Erstellt einen neuen Zeiteintrag | Mittel |

### Etiketten {#tools-etiketten}

Grundlagen zu Etiketten und ihrer Konfiguration finden Sie im Kapitel [Etiketten](../etiketten.md).

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `set_tag` | Setzt oder entfernt ein Etikett an einem Dokument, einer Akte oder einem Kontakt, bei Listenetiketten mit Wert | Mittel |

Die verfügbaren Etiketten liefert [`list_reference_data`](#tools-system) (`document_tags`, `case_tags`, `contact_tags`).

!!! note "Genehmigung neu erteilen"
    Bis Version 3.5 gab es je ein Werkzeug für Dokument-, Akten- und Kontaktetiketten. Eine dafür erteilte dauerhafte Genehmigung gilt nicht für `set_tag` und muss bei Bedarf neu erteilt werden.

### Notizen und Nachrichten {#tools-notizen}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `create_note` | Erstellt eine Aktennotiz als HTML-Dokument | Mittel |
| `create_instant_message` | Erstellt eine Sofortnachricht bzw. Verfügung in einer Akte oder, ohne Akte, eine allgemeine Kanzlei-Nachricht; optional mit mehreren Empfängern | Mittel |
| `search_instant_messages` | Durchsucht Sofortnachrichten/Verfügungen (nach Akte oder Zeitraum) | Niedrig |

### E-Mail {#tools-email}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `search_emails` | Durchsucht E-Mail-Postfächer nach Betreff, Absender, Empfänger und Nachrichtentext (optional eingeschränkt auf Ordner, Zeitraum oder ungelesene Nachrichten) oder listet die neuesten E-Mails auf | Niedrig |
| `get_email` | Lädt eine E-Mail mit Nachrichtentext und Liste der Anhänge | Niedrig |
| `save_email_to_case` | Speichert eine E-Mail als .eml-Datei in einer Akte, optional in einen Ordner, mit Etiketten, Schlagworten und mit den Anhängen als zugeordnete Anlagen | Mittel |
| `send_email` | Sendet eine neue E-Mail aus einem Postfach des Benutzers, optional mit Cc/Bcc, Signatur und Dokumenten aus Akten als Anhang, und legt sie auf Wunsch in einer Akte ab. Alternativ wird die E-Mail nur als Entwurf in der Akte gespeichert. | Mittel |
| `list_email_folders` | Listet die Ordner eines Postfachs mit Art und Anzahl ungelesener Nachrichten auf | Niedrig |
| `move_email_to_folder` | Verschiebt eine E-Mail in einen anderen Ordner desselben Postfachs, bspw. nach dem Ablegen in einen Unterordner „Erledigt"; ein fehlender Ordner kann angelegt werden | Mittel |

Die Postfächer, auf die der angemeldete Benutzer Zugriff hat, liefert [`list_reference_data`](#tools-system) (`mailboxes`).

Ingo greift nur auf Postfächer zu, für die der angemeldete Benutzer in der [Nutzerverwaltung](../nutzerverwaltung.md) freigeschaltet ist.

Beim Speichern einer E-Mail in eine Akte verhält sich `save_email_to_case` wie die manuelle Ablage:

- Der Dateiname wird aus dem Betreff nach der konfigurierten Dateinamensvorschrift gebildet. Existiert der Name bereits, wird automatisch eine Nummer angehängt („(2)", „(3)" …).
- Das Dokument erhält den Betreff als Bezeichnung, das Datum der E-Mail als Eingangsdatum sowie Absender und Empfänger als Von/An – soweit möglich einem Kontakt zugeordnet.
- Anhänge bleiben in der .eml-Datei enthalten. Auf Wunsch werden sie zusätzlich als eigene Dokumente abgelegt, die der E-Mail als Anlagen zugeordnet sind.
- In archivierte Akten kann nicht gespeichert werden.

#### E-Mails versenden {#tools-email-senden}

Mit `send_email` versendet Ingo eine **neue** E-Mail. Antworten auf vorhandene Nachrichten sind damit nicht möglich.

- **Pflichtangaben**: Postfach, Empfänger (An), Betreff und Nachrichtentext
- **Optional**: Cc und Bcc, Text als HTML, Dokumente aus Akten als Anhänge. Die Signatur des Postfachs wird standardmäßig angehängt und kann weggelassen werden.
- **Ablage in der Akte** (optional): Wird eine Akte angegeben, wird die versandte E-Mail dort als .eml-Datei abgelegt, auf Wunsch in einem Ordner, mit Etiketten und Schlagworten. Der Dateiname folgt der Dateinamensvorschrift, die Bezeichnung ist der Betreff, das Eingangsdatum der Sendezeitpunkt und „An“ der erste Empfänger. In der Aktenhistorie wird der Versand vermerkt. Angehängte Dokumente erhalten die Versandinformation.

Da eine versandte E-Mail nicht zurückgeholt werden kann, prüft Ingo vor dem Versand alle Angaben:

- Zugriff auf das Postfach
- gültige Adressen, höchstens 20 Empfänger
- Anhänge zusammen höchstens 20 MB
- die Akte existiert und ist nicht archiviert, Ordner und Etiketten sind gültig
- Ordner, Etiketten und Schlagworte nur zusammen mit einer Akte

Scheitert nach einem erfolgreichen Versand die Ablage in der Akte, meldet Ingo dies, ohne die E-Mail ein zweites Mal zu senden. Die E-Mail muss dann ggf. manuell abgelegt werden.

##### Nur als Entwurf speichern {#tools-email-entwurf}

Soll eine E-Mail vor dem Versand noch geprüft oder überarbeitet werden, kann Ingo sie nur als Entwurf in der Akte speichern, bspw. mit einer Anweisung wie „Bereite eine E-Mail an den Mandanten vor, aber sende sie noch nicht“. Technisch geschieht das über den Parameter `saveDraftOnly`.

- Die E-Mail wird **nicht** versendet. Sie wird genauso aufgebaut wie beim Versand (Absender, Empfänger, Signatur, Anhänge) und als .eml-Datei in der Akte abgelegt.
- Die Angabe einer Akte ist dann Pflicht. Ohne Akte lehnt Ingo den Aufruf ab und speichert nichts.
- Der Dateiname folgt dem Schema der automatisch gespeicherten Entwürfe des Sendedialogs: `ENTWURF - <Datum Uhrzeit> - <Betreff>.eml`.
- Das Dokument erhält das Etikett **Entwurf**, zusätzlich die gewünschten Etiketten, Ordner und Schlagworte. In der Aktenhistorie wird „E-Mail-Entwurf gespeichert an …“ vermerkt.
- Angehängte Dokumente werden nicht als versendet markiert.

Um den Entwurf zu versenden, wird er in der Akte geöffnet und über **Bearbeiten** im Sendedialog fortgesetzt. Der Sendedialog arbeitet dabei auf demselben Dokument weiter und entfernt den Entwurf nach dem Versand aus der Akte, wie bei Entwürfen, die er selbst automatisch speichert.

!!! warning "Genehmigung"
    `send_email` hat die Risikostufe **Mittel**. Der Versand muss daher im Genehmigungsdialog bestätigt werden, der Empfänger und Betreff anzeigt. Auch das Speichern als Entwurf erfordert eine Genehmigung; der Dialog zeigt dann „E-Mail-Entwurf in Akte speichern“ mit dem Betreff. Es wird empfohlen, für dieses Werkzeug keine Genehmigung für die Sitzung oder dauerhaft zu erteilen, damit jede E-Mail vor dem Versand geprüft wird. Über den [MCP-Server](mcp-server.md) steht das Werkzeug nur mit der Berechtigung **Anlegen und ändern** zur Verfügung.

!!! tip "Chat aus einer geöffneten E-Mail"
    Wird der Chat aus einer geöffneten E-Mail gestartet, kennt Ingo neben dem Nachrichtentext auch Absender, Empfänger, Datum, Betreff und die Namen der Anhänge. Bei Postfächern, die in j-lawyer.org eingerichtet sind, kann Ingo die Nachricht zudem direkt adressieren – etwa mit „Speichere diese E-Mail in die Akte 25/0042 in den Ordner Korrespondenz".

### beA {#tools-bea}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `search_bea_messages` | Sucht Nachrichten in den beA-Postfächern des Benutzers (Standard: Posteingang, neueste zuerst), optional nach Ordner, Eingangszeitraum oder Absender | Niedrig |
| `get_bea_message` | Lädt eine beA-Nachricht mit Text, Absender, Empfängern, Aktenzeichen, eEB-Anforderung und Liste der Anhänge | Niedrig |
| `list_bea_folders` | Listet die beA-Postfächer des Benutzers und ihre Ordner auf | Niedrig |
| `save_bea_message_to_case` | Speichert eine beA-Nachricht als .bea-Datei mit Prüfprotokoll in einer Akte, wie das Speichern aus dem beA-Posteingang; Anhänge optional zusätzlich als eigene Dokumente | Mittel |
| `move_bea_message_to_folder` | Verschiebt eine beA-Nachricht in einen anderen Ordner desselben Postfachs; ein fehlender Ordner kann angelegt werden | Mittel |

Ingo verwendet dabei das beA-Zertifikat des angemeldeten Benutzers.

### Scans {#tools-scans}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `list_scans` | Listet die Dateien im zentralen [Scanordner](../dokumentenmanagement/scanner.md) mit Status der Texterkennung auf, neueste zuerst | Niedrig |
| `get_scan_text` | Liefert den Text eines Scans (bei PDF erst nach abgeschlossener Texterkennung) | Niedrig |
| `assign_scan_to_case` | Legt einen Scan als Dokument in einer Akte ab, optional mit neuem Dateinamen und anschließendem Löschen aus dem Scanordner | Mittel |
| `delete_scan` | Löscht einen Scan endgültig aus dem Scanordner (ohne Papierkorb) | Hoch |

### Falldatenblätter {#tools-falldatenblaetter}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `create_case_form` | Erstellt ein Falldatenblatt in einer Akte | Mittel |

Die verfügbaren Falldatenblätter liefert [`list_reference_data`](#tools-system) (`form_types`).

### Juristische Recherche {#tools-recherche}

Für die Rechtsrecherche greift Ingo direkt auf öffentliche, strukturierte Rechtsquellen zu. Die Werkzeuge sind rein lesend und liefern zitierfähige Fundstellen mit Quell-URL.

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `get_law_norm` | Liefert den aktuellen amtlichen Wortlaut einer Vorschrift des Bundesrechts von gesetze-im-internet.de, mit Überschrift, Fußnoten und Quell-URL, bspw. „§ 573c BGB“, „Art. 3 GG“, „§ 5 SGB V“ oder „Art. 229 § 6 EGBGB“ | Niedrig |
| `search_legislation` | Sucht Bundesgesetze und -verordnungen nach Stichworten und liefert Name, Abkürzung, Inkraft-Status, Fundstelle und die Vorschriften mit Treffern, bspw. um die einschlägige Norm zu finden | Niedrig |
| `search_case_law` | Sucht Gerichtsentscheidungen gleichzeitig im Rechtsinformationsportal des Bundes (Bundesgerichte) und bei Open Legal Data (alle Instanzen). Filter nach Gericht und Entscheidungsdatum sind möglich. Ein Aktenzeichen oder eine ECLI wird gezielt nachgeschlagen. | Niedrig |
| `get_court_decision` | Lädt eine Entscheidung aus der Suche oder direkt per Aktenzeichen: zunächst eine Übersicht (Normen, Vorinstanzen, Leitsatz, Tenor), auf Wunsch einzelne Abschnitte wie Tatbestand oder Gründe mit Randnummern | Niedrig |

**Quellen:**

- **Gesetze im Internet** (gesetze-im-internet.de): Wortlaut des Bundesrechts
- **Rechtsinformationsportal des Bundes** (rechtsinformationen.bund.de, „NeuRIS“): Bundesgesetze und Entscheidungen der Bundesgerichte. Das Portal befindet sich derzeit noch in einer Testphase.
- **Open Legal Data** (de.openlegaldata.io): Entscheidungen aller Instanzen, auch von Amts-, Land- und Oberlandesgerichten

!!! info "Grenzen"
    - Landesrecht ist nicht abgedeckt. EU-Recht ruft Ingo über den [Webzugriff](#tools-web) von EUR-Lex ab.
    - openJur und dejure.org werden nicht automatisiert abgefragt. Entscheidungen auf openJur lassen sich aber über die [Websuche](#tools-web) finden, bspw. mit dem Zusatz `site:openjur.de`.
    - Mandantennamen und andere personenbezogene Daten werden nicht in die Suchanfragen übernommen.
    - Ingo ist angewiesen, nur Entscheidungen zu zitieren, die ein Werkzeug tatsächlich geliefert hat. Fundstellen sollten vor einer Verwendung dennoch über die angegebene URL geprüft werden.

!!! tip "Beispiele"
    > Wie lautet § 573c BGB und welche aktuelle BGH-Rechtsprechung gibt es zur Kündigungsfrist bei Altmietverträgen?

    > Fasse die Entscheidung BGH VIII ZR 198/15 zusammen und nenne die maßgeblichen Randnummern.

### Webzugriff {#tools-web}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `web_search` | Führt eine Websuche durch und gibt Titel, URL und Auszug zurück | Niedrig |
| `fetch_url` | Lädt den Textinhalt einer Webseite | Niedrig |

### System {#tools-system}

| Werkzeug | Beschreibung | Risiko |
|----------|-------------|--------|
| `get_current_date_time` | Gibt das aktuelle Datum und die Uhrzeit zurück | Niedrig |
| `list_reference_data` | Liefert Stammdaten einer Art (`kind`), siehe unten | Niedrig |
| `load_tools` | Lädt weitere [Werkzeuggruppen](#werkzeuggruppen) nach (nur bei Prompts mit „Werkzeuge bei Bedarf nachladen") | Niedrig |

`list_reference_data` ersetzt die früheren einzelnen Listen-Werkzeuge:

| `kind` | Inhalt |
|--------|--------|
| `calendars` | Kalender |
| `event_types` | Eintragstypen (Wiedervorlage, Frist, Termin) |
| `users` | Systembenutzer (Name, Anzeigename, E-Mail) |
| `my_groups` | Gruppen des angemeldeten Nutzers |
| `invoice_pools` | Rechnungsnummernkreise |
| `folder_templates` | Ordnervorlagen |
| `form_types` | Falldatenblätter |
| `mailboxes` | E-Mail-Postfächer, auf die der Benutzer Zugriff hat |
| `letter_heads` | Briefköpfe |
| `document_tags`, `case_tags`, `contact_tags` | Dokument-, Akten- und Kontaktetiketten, inkl. Listenetiketten mit ihren Werten |

## Platzhalter in Agenten-Prompts {#platzhalter}

Wie alle [eigenen Prompts](eigene-prompts.md#platzhalter-in-prompts) können auch Agenten-Prompts Platzhalter enthalten. Besonders nützlich ist `{{USER_LOGIN}}`: Er enthält den Anmeldenamen des angemeldeten Nutzers. Werkzeuge, die einen Nutzer erwarten – bspw. den Verantwortlichen eines Kalendereintrags bei `create_event` –, benötigen genau diesen Anmeldenamen und nicht den Anzeigenamen.

> Lege für alle Fristen der nächsten zwei Wochen, die mir ({{USER_LOGIN}}) zugeordnet sind, eine Vorfrist drei Werktage vorher an. Verantwortlich für die Vorfrist bin ich ({{USER_LOGIN}}).

## Beispiel-Prompts {#beispiele}

Die folgenden Beispiele zeigen, wie agentische Prompts für typische Kanzleiaufgaben formuliert werden können. Um sie zu nutzen, legen Sie einen [eigenen Prompt](eigene-prompts.md) mit der Funktion **chat** und einem agentenfähigen Modell an.

### Akte aus einer E-Mail aufsetzen

Dieser Prompt erstellt aus dem Inhalt einer E-Mail eine vollständige neue Akte:

> Analysiere den folgenden Text einer E-Mail. Führe dann folgende Schritte aus:
>
> 1. Erstelle für jede im Text genannte Person oder Organisation einen Kontakt (vermeide dabei die Erstellung von Duplikaten).
> 2. Lege eine neue Akte an. Verwende als Aktenname eine kurze Bezeichnung des Sachverhalts (z.B. „Müller ./. Schmidt") und als Grund eine knappe Zusammenfassung.
> 3. Füge die erstellten Kontakte als Beteiligte zur Akte hinzu. Der Mandant erhält den Beteiligtentyp „Mandant", die Gegenseite „Gegner". Ermittle die Rollen aus dem Kontext der E-Mail.
> 4. Ermittle das aktuelle Datum und erstelle eine Wiedervorlage in 7 Tagen mit dem Grund „Erstberatung vorbereiten" im Kalender "Wiedervorlagen. Verantwortlich ist der angemeldete Nutzer.
> 5. Erstelle eine Aktennotiz mit einer strukturierten Zusammenfassung des Sachverhalts.
> 6. Wende die Ordnervorlage "Standardordner" in der Akte an.
> 7. Sofern aus der Anfrage Fristen hervorgehen, erstelle eine Sofortnachricht in der Akte, welche das Datum und den Grund der Frist nennt.
>
> Hier der Text der E-Mail:

### E-Mails einer Akte zuordnen

> Suche im Posteingang alle ungelesenen E-Mails der letzten 7 Tage. Ermittle für jede E-Mail anhand von Absender, Betreff und Inhalt die passende Akte. Liste mir die Zuordnungen zur Bestätigung auf und speichere die E-Mails nach meiner Freigabe jeweils inklusive Anhängen in die Akte.

### Rechnung vorbereiten

> Erstelle in dieser Akte eine Rechnung in EUR an den Mandanten mit dem Leistungszeitraum 01.11.2026 bis 30.11.2026 und einer Fälligkeit in 14 Tagen. Verwende den Standardnummernkreis. Füge eine Position „Beratung“ mit 3,5 Stunden zu je 220 EUR und 19 % Umsatzsteuer hinzu. Lies anschließend die Positionen der Rechnung aus und nenne mir die Netto- und die Bruttosumme.

### Forderungskonto aus einer Rechnung anlegen

> Lege in dieser Akte ein Forderungskonto an. Gläubiger ist der Mandant, Schuldner der Gegner. Entnimm Rechnungsnummer, Rechnungsdatum, Betrag und Fälligkeit der Rechnung in der Akte und erfasse sie als Hauptforderung mit Zinsen von 9 Prozentpunkten über dem Basiszinssatz ab dem Tag nach Fälligkeit. Nenne mir anschließend den aktuellen Forderungsstand.

### Fristenkontrolle für die nächste Woche

Dieser Prompt erstellt eine Übersicht aller anstehenden Fristen und Wiedervorlagen:

> Ermittle das heutige Datum. Suche dann alle offenen Fristen und Wiedervorlagen der nächsten 7 Tage. Erstelle eine übersichtliche Zusammenfassung, gruppiert nach Tag, mit folgenden Angaben:
>
> - Datum und Uhrzeit
> - Aktenzeichen und Aktenname
> - Art (Frist/Wiedervorlage/Termin)
> - Zusammenfassung
> - Verantwortliche Person
>
> Hebe überfällige Einträge besonders hervor.

### Recherche mit Aktenbezug

Dieser Prompt recherchiert im Web und speichert die Ergebnisse in der Akte:

> Recherchiere per Websuche aktuelle Rechtsprechung zum Thema dieser Akte. Gehe dabei wie folgt vor:
>
> 1. Führe 2-3 Websuchen mit unterschiedlichen Suchbegriffen durch.
> 2. Lade die vielversprechendsten Ergebnisse und extrahiere die relevanten Informationen.
> 3. Erstelle in der Akte eine Aktennotiz mit einer strukturierten Zusammenfassung der Rechercheergebnisse, inklusive Quellenangaben (URLs).
