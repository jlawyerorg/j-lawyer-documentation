# Zeitgesteuerte Prompts {#zeitgesteuerte-prompts}

Prompts von Assistent Ingo können zeitgesteuert oder beim Eingang neuer Nachrichten automatisch auf dem Server ausgeführt werden – ohne dass ein Client geöffnet sein muss. So lassen sich wiederkehrende Kontroll- und Organisationsaufgaben automatisieren.

## Überblick {#ueberblick}

Typische Einsatzzwecke sind bspw.:

- jeden Morgen eine Übersicht über die Fristen der nächsten Tage als Sofortnachricht
- jede Woche für bestimmte Akten prüfen, ob sich etwas getan hat, und bei Bedarf eine Wiedervorlage anlegen
- neue E-Mails, beA-Nachrichten oder Scans automatisch der passenden Akte zuordnen
- einen Sachstandsbericht an den Mandanten als E-Mail-Entwurf in der Akte ablegen

Jeder Lauf erfolgt **im Namen und mit den Berechtigungen des Eigentümers** des Zeitplans: Ingo sieht und ändert nur, was dieser Benutzer auch selbst sehen und ändern darf. Änderungen erscheinen in der Aktenhistorie unter seinem Namen. E-Mails werden **nie automatisch versendet**, sondern höchstens als Entwurf in der Akte abgelegt.

!!! warning "Wichtig: Der Prompt läuft pro Ziel"
    Viele Auslöser und Ziele führen den Prompt **für jedes einzelne Ziel getrennt** aus, bspw. für jede Akte mit einem Etikett, jedes neue Dokument oder jede neue E-Mail. Der Prompt muss deshalb aus Sicht **eines einzelnen** Zielobjekts formuliert sein. Siehe [Der Prompt läuft pro Ziel](#pro-ziel).

## Voraussetzungen {#voraussetzungen}

- Der Benutzer benötigt das Recht **KI-Agentenfunktionen** (siehe [Nutzerverwaltung](../nutzerverwaltung.md#berechtigungen-integrationen)).
- Ein Administrator muss die Funktion für den Server eingeschaltet haben (siehe [Einstellungen für Administratoren](#administration)). Bis dahin weist der Dialog darauf hin, dass zeitgesteuerte Prompts auf diesem Server deaktiviert sind.
- Ausgeführt werden [eigene Prompts](eigene-prompts.md). Werkzeuge stehen nur Prompts der Funktion **chat** zur Verfügung. Prompts der Funktionen transcribe und vision können nicht zeitgesteuert ausgeführt werden.

## Zeitpläne verwalten {#verwalten}

Die Zeitpläne werden im Dialog **Assistent Ingo: zeitgesteuerte Prompts** verwaltet. Er öffnet sich über:

- **Einstellungen** → **Assistent Ingo** → **zeitgesteuerte Prompts...**
- den Eintrag **Prompt zeitgesteuert ausführen...** in den Ingo-Menüs, bspw. in der Akte oder im Kontextmenü eines Dokuments. Akte bzw. Dokument sind dann als Ziel bereits eingetragen.

Der Dialog listet die eigenen Zeitpläne. Administratoren sehen und verwalten hier die Zeitpläne aller Benutzer. Zur Verfügung stehen:

| Schaltfläche | Funktion |
|---|---|
| **Neu** | Legt einen Zeitplan an (siehe [Zeitplan anlegen](#anlegen)) |
| **Bearbeiten** | Öffnet den ausgewählten Zeitplan im Editor |
| **Löschen** | Löscht den Zeitplan |
| **Pausieren** | Pausiert den Zeitplan oder setzt ihn fort |
| **Jetzt ausführen** | Stellt den Zeitplan sofort in die Warteschlange, unabhängig vom nächsten Termin |
| **Aktualisieren** | Lädt Zeitpläne und Ausführungen neu |

Unter der Liste stehen die [Ausführungen](#ergebnisse) des ausgewählten Zeitplans.

## Zeitplan anlegen {#anlegen}

Im Editor werden festgelegt:

- **Prompt**: der auszuführende eigene Prompt
- **Name**: Bezeichnung des Zeitplans
- **Assistent**: die Ingo-Konfiguration, über die der Prompt läuft (nur wählbar, wenn mehrere in Frage kommen)
- **Aktiv**: inaktive Zeitpläne werden nicht ausgeführt
- **Bei Erfolg benachrichtigen**: nach jedem erfolgreichen Lauf eine Sofortnachricht mit einer Zusammenfassung erhalten (Standard: aus)
- Auslöser, Ziel und erlaubte Werkzeuge, siehe unten

### Auslöser {#ausloeser}

| Auslöser | Einstellungen |
|---|---|
| **Einmalig** | Datum und Uhrzeit |
| **Täglich** | Uhrzeit und Wochentage, bspw. nur Mo–Fr |
| **Monatlich** | Tag im Monat und Uhrzeit |
| **Alle N Stunden** | Intervall in Stunden |
| **Bei neuer E-Mail** | optional nur bestimmte Postfächer; sonst alle Postfächer, auf die der Eigentümer Zugriff hat |
| **Bei neuer beA-Nachricht** | optional nur bestimmte beA-Postfächer des Eigentümers |
| **Bei neuem Scan** | zentraler [Scanordner](../dokumentenmanagement/scanner.md) |

Uhrzeiten sind in 5-Minuten-Schritten wählbar. Ein fälliger Lauf startet spätestens ca. 5 Minuten nach dem eingestellten Zeitpunkt. War der Server zu diesem Zeitpunkt nicht erreichbar, wird ein verpasster Lauf genau einmal nachgeholt.

Die Auslöser für neue E-Mails, beA-Nachrichten und Scans werden alle 5 Minuten geprüft:

- Ziel ist jeweils die neue Nachricht bzw. der neue Scan. Jede wird in einem eigenen Lauf mit eigenem Chat verarbeitet, mit ihren Metadaten und ihrem Text als Kontext (siehe [Der Prompt läuft pro Ziel](#pro-ziel)).
- Beim ersten Lauf wird nur der Ausgangspunkt gesetzt: Was sich bereits im Postfach oder im Scanordner befindet, wird nicht verarbeitet. Dasselbe gilt nach einer Änderung des Auslösers oder der gewählten Postfächer.
- Scans werden erst verarbeitet, wenn die Texterkennung abgeschlossen ist. Für beA-Nachrichten wird das beA-Zertifikat des Eigentümers verwendet.
- Ein erfolgreich verarbeiteter Eingang wird nicht ein zweites Mal verarbeitet. Prüfungen ohne neue Eingänge erzeugen keinen Eintrag in den Ausführungen.

### Ziel {#ziele}

Das Ziel legt fest, in welchem Kontext der Prompt läuft:

| Ziel | Bedeutung |
|---|---|
| **Ohne Kontext** | Der Prompt läuft einmal, ohne Bezug zu einer Akte, bspw. für kanzleiweite Übersichten |
| **Akte** | eine bestimmte Akte |
| **Akten mit Etikett** | jede Akte mit einem der gewählten Akten-Etiketten, optional ohne archivierte Akten (**Archivierte Akten ausschließen**) |
| **Dokument** | ein bestimmtes Dokument; wählbar nur über das Kontextmenü eines Dokuments in der Akte |
| **Neue Dokumente** | jedes Dokument, das seit dem letzten erfolgreichen Lauf hinzugekommen ist, entweder in einer Akte oder in Akten mit Etikett, optional eingeschränkt auf Dokument-Etiketten |

Bei mehreren Akten oder Dokumenten erhält jedes Ziel einen eigenen Lauf und einen eigenen Chat. Platzhalter im Prompt werden für die jeweilige Akte ersetzt, bei Dokumenten wird das Dokument als Eingabe übergeben. Der Name des ausführenden Benutzers wird Ingo als Hinweis mitgegeben (siehe [Der Prompt läuft pro Ziel](#pro-ziel)).

In den Etikettenfiltern erscheinen [Listenetiketten](../etiketten.md#listenetiketten) mit jedem ihrer Werte als eigene Zeile und können nur mit einem bestimmten Wert gewählt werden.

!!! note "Etiketten mit Komma oder Gleichheitszeichen"
    Etiketten, deren Name oder Wert ein Komma oder ein Gleichheitszeichen enthält, können nicht als Filter verwendet werden.

### Der Prompt läuft pro Ziel {#pro-ziel}

!!! danger "Wichtig: Prompt aus Sicht eines einzelnen Ziels formulieren"
    Umfasst ein Zeitplan mehrere Akten, Dokumente, Nachrichten oder Scans, wird der Prompt **für jedes Ziel einzeln** ausgeführt – jeweils in einem eigenen Lauf mit eigenem Chat. Ingo erhält in jedem Lauf **nur dieses eine Ziel** als Kontext und weiß nichts von den übrigen Zielen.

    Formulieren Sie den Prompt daher immer so, als ginge es um genau **eine** Akte, **ein** Dokument, **eine** Nachricht bzw. **einen** Scan.

| Auslöser bzw. Ziel | Wie oft läuft der Prompt? |
|---|---|
| Ziel **Ohne Kontext** | einmal pro Auslösung, ohne Bezug zu einer Akte |
| Ziel **Akte** | einmal, für diese Akte |
| Ziel **Dokument** | einmal, für dieses Dokument |
| Ziel **Akten mit Etikett** | **einmal pro passender Akte** |
| Ziel **Neue Dokumente** | **einmal pro neuem Dokument** |
| Auslöser **Bei neuer E-Mail / beA-Nachricht / neuem Scan** | **einmal pro neuer Nachricht bzw. neuem Scan** |

| Ungeeignet | Geeignet |
|---|---|
| „Prüfe alle Akten mit dem Etikett ‚Mahnung' auf ablaufende Fristen." | „Prüfe in dieser Akte, ob in den nächsten 7 Tagen eine Frist abläuft." |
| „Ordne die neuen E-Mails den passenden Akten zu." | „Ordne diese E-Mail der passenden Akte zu." |
| „Fasse die neuen Dokumente zusammen." | „Fasse dieses Dokument in drei Sätzen zusammen." |

Daraus folgt:

- **Kanzleiweite Übersichten** in einer einzigen Nachricht, bspw. alle Fristen der Woche über alle Akten, sind nur mit dem Ziel **Ohne Kontext** möglich. Ingo sucht die Daten dann selbst über [Werkzeuge](agenten.md#werkzeuge).
- **Meldungen entstehen pro Ziel:** Ein Zeitplan für 30 Akten mit Etikett kann bis zu 30 Sofortnachrichten oder Wiedervorlagen erzeugen. Formulieren Sie den Prompt so, dass er nur bei Auffälligkeiten etwas meldet oder anlegt.
- **Kosten und Laufzeit** wachsen mit der Zahl der Ziele. Die Höchstzahl begrenzt die Einstellung **max. Ziele pro Lauf** (siehe [Einstellungen für Administratoren](#administration)).

Die [mitgelieferten Prompts](#mitgeliefert) sind bereits pro Ziel formuliert und eignen sich als Muster.

### Erlaubte Werkzeuge {#werkzeuge}

Ein zeitgesteuerter Prompt läuft ohne Rückfragen. Statt der [Genehmigungsdialoge](agenten.md#genehmigung) im Chat legt deshalb die Tabelle **Werkzeuge, die der Prompt ohne Rückfrage verwenden darf** fest, welche [Werkzeuge](agenten.md#werkzeuge) Ingo nutzen darf. Nur diese werden dem KI-Modell überhaupt angeboten – je weniger, desto kleiner die Anfrage.

- Die Spalte **Art** zeigt, ob ein Werkzeug nur **liest** oder Daten ändert (**schreibt**). Lesende Werkzeuge sind bei einem neuen Zeitplan vorausgewählt, schreibende müssen einzeln freigegeben werden.
- Mit **alle** und **keine** lässt sich die Auswahl schnell setzen.
- Bei den Auslösern für neue E-Mails, beA-Nachrichten und Scans schlägt der Editor die passenden Werkzeuge vor, bspw. `save_email_to_case` und `move_email_to_folder`.

Folgende Werkzeuge stehen zeitgesteuerten Prompts **nie** zur Verfügung:

- Versand von E-Mails (`send_email`)
- Löschen von Dokumenten und Verschieben in andere Akten (`delete_document`, `move_document_to_case`)
- Anlegen von Rechnungen, Rechnungspositionen und Zeiteinträgen
- Anlegen und Befüllen von [Forderungskonten](agenten.md#tools-forderungskonten) sowie Verbuchen von Zahlungen; das Auslesen ist möglich
- Websuche und Abruf von Webseiten

Nur in zeitgesteuerten Prompts gibt es dagegen `save_email_draft_to_case`: Es legt eine E-Mail als Entwurf (.eml mit dem Etikett **Entwurf**) in der Akte ab, ohne sie zu versenden – wie der [Entwurfsmodus von `send_email`](agenten.md#tools-email-entwurf). Den Entwurf prüft und versendet anschließend ein Mensch.

`delete_scan` (endgültiges Löschen eines Scans) wird nie vorgeschlagen und nur ausgeführt, wenn es ausdrücklich freigegeben wurde.

## Mit einem Klick für Akte oder Dokument aktivieren {#schnellauswahl}

Soll dieselbe Routine für viele Akten oder Dokumente laufen, muss sie nicht jedes Mal im Editor eingerichtet werden. In der Akte (Ingo-Menü) und im Kontextmenü eines Dokuments gibt es das Untermenü **Zeitgesteuerte Prompts**:

- Als Vorlagen dienen vorhandene Zeitpläne beliebiger Benutzer, deren Ziel eine einzelne Akte (auch mit „Neue Dokumente" in dieser Akte) bzw. ein einzelnes Dokument ist. Zeitpläne mit gleichem Prompt und gleichem Auslöser ergeben einen Eintrag, bspw. „Fristenprüfung, täglich 07:00 Mo–Fr".
- Ein Häkchen legt eine Kopie des Zeitplans für diese Akte bzw. dieses Dokument an, mit dem angemeldeten Benutzer als Eigentümer. Das Entfernen des Häkchens löscht sie wieder.
- Hat nur ein anderer Benutzer den Eintrag für diese Akte aktiviert, erscheint er abgehakt, aber ausgegraut. Der Tooltip nennt die Eigentümer.
- Einmalige Zeitpläne und Zeitpläne mit Etikettenfilter werden hier nicht angeboten.

Der letzte Eintrag des Untermenüs, **Prompt zeitgesteuert ausführen...**, öffnet die ausführliche Konfiguration.

## Ergebnisse und Ausführungen {#ergebnisse}

Jeder Lauf wird als [gespeicherter Chat](chats.md) des Eigentümers abgelegt: bei einer Akte oder einem Dokument als Chat dieser Akte, sonst als privater Chat. Solche Chats sind in der Chatliste mit **geplant** gekennzeichnet, der Tooltip nennt den Zeitplan. Sie lassen sich wie jeder andere Chat öffnen und fortsetzen. Ein bereits geöffneter Client zeigt neue Chats erst nach dem Neuladen der Liste.

Im Verwaltungsdialog stehen unter jedem Zeitplan seine Ausführungen. Ein Lauf zeigt eine Zusammenfassung, bspw. „3 Ziele (2 erfolgreich, 1 fehlgeschlagen)", darunter die einzelnen Ziele. Ein Doppelklick auf einen Eintrag mit Chat öffnet den Chat. Ausführungen werden nach **14 Tagen** automatisch gelöscht. Die Chats aus zeitgesteuerten Prompts werden nach einer einstellbaren Zahl von Tagen ohne Aktivität ebenfalls automatisch gelöscht, standardmäßig nach **90 Tagen** (siehe [Einstellungen für Administratoren](#administration)). Ergebnisse, die dauerhaft benötigt werden, sollten daher bspw. als Notiz oder Dokument in der Akte gesichert werden.

## Sicherheit und Grenzen {#sicherheit}

- **Keine parallelen Läufe:** Auf dem Server läuft immer höchstens ein zeitgesteuerter Prompt. Weitere fällige Läufe warten in einer Warteschlange in der Reihenfolge ihrer Fälligkeit. Damit nicht alle Installationen gleichzeitig Anfragen an Ingo senden, beginnt die Prüfung nach jedem Serverstart mit einem zufälligen Versatz.
- **Obergrenzen** für Ziele pro Lauf, Werkzeugrunden pro Ziel und die Laufzeit (siehe [Einstellungen für Administratoren](#administration)). Hängende Läufe werden nach der maximalen Laufzeit abgebrochen.
- **Automatische Pause:** Nach drei fehlgeschlagenen Läufen in Folge pausiert sich ein Zeitplan selbst. Das gilt auch, wenn der Eigentümer, sein Recht **KI-Agentenfunktionen** oder der Prompt nicht mehr vorhanden sind. Der Eigentümer erhält in diesem Fall immer eine Sofortnachricht.
- **Aufräumen:** Wird die Zielakte oder das Zieldokument gelöscht, werden die zugehörigen Zeitpläne ebenfalls gelöscht.

!!! tip "Erst testen, dann aktivieren"
    Neue Zeitpläne zunächst mit wenigen Zielen und **Jetzt ausführen** testen und das Ergebnis im Chat prüfen. Schreibende Werkzeuge erst freigeben, wenn der Prompt zuverlässig das Gewünschte tut.

## Mitgelieferte Prompts {#mitgeliefert}

j-lawyer.org bringt eine Reihe von Prompts für typische Kanzleiroutinen mit. Sie sind als **Nur zeitgesteuert ausführbar** gekennzeichnet, verwenden das Standardmodell von Assistent Ingo und teilen sich einen System Prompt mit Regeln für unbeaufsichtigte Läufe, bspw. keine Doppelungen und keine Ausgabe, wenn nichts zu melden ist. Zeitpläne werden **nicht** automatisch angelegt: Auslöser, Ziel und Werkzeuge legt jede Kanzlei selbst fest. Die Tabelle nennt die empfohlene Einrichtung und die zusätzlich zu den lesenden Werkzeugen freizugebenden schreibenden Werkzeuge.

| Prompt | Untermenü | Empfohlener Auslöser und Ziel | Schreibende Werkzeuge |
|---|---|---|---|
| Fristen-Frühwarnung | Zeitgesteuert | ohne Kontext, täglich 07:30 Mo–Fr | `create_instant_message` |
| Wochenrückblick | Zeitgesteuert | ohne Kontext, Fr 15:00 | `create_instant_message` |
| Überfällige Wiedervorlagen | Zeitgesteuert | ohne Kontext, täglich 08:00 | `create_instant_message` |
| Nicht abgerechnete Zeiterfassung | Zeitgesteuert | ohne Kontext, Mo 08:00 | `create_instant_message` |
| Sachstand als E-Mail-Entwurf | Zeitgesteuert/Akte | Akte, Mo 07:00 | `save_email_draft_to_case` |
| Untätigkeits-Check | Zeitgesteuert/Akte | Akte, wöchentlich | `create_event`, `set_tag` |
| Mandanten-Zwischenbericht | Zeitgesteuert/Akte | Akte, monatlich am 1. | `save_email_draft_to_case` |
| Verjährungsprüfung | Zeitgesteuert/Akte | Akte, monatlich | `create_note`, `create_event` |
| Posteingang klassifizieren | Zeitgesteuert/Dokument | Neue Dokumente, stündlich | `update_document_metadata`, `set_tag` |
| Fristen aus Posteingang | Zeitgesteuert/Dokument | Neue Dokumente, stündlich | `create_event` |
| Eingangszusammenfassung | Zeitgesteuert/Dokument | Neue Dokumente, stündlich | `create_instant_message` |
| Antwortentwurf auf Gegnerschreiben | Zeitgesteuert/Dokument | Neue Dokumente, täglich | `save_email_draft_to_case` |
| Kostenrechnung erkennen | Zeitgesteuert/Dokument | Neue Dokumente, stündlich | `create_event`, `create_instant_message` |
| Eingang E-Mail verakten | Zeitgesteuert/Eingang | Bei neuer E-Mail | `save_email_to_case`, `set_tag`, `move_email_to_folder` |
| Eingang beA verakten | Zeitgesteuert/Eingang | Bei neuer beA-Nachricht | `save_bea_message_to_case`, `set_tag`, `move_bea_message_to_folder`, `create_instant_message` |
| Eingang Scan verakten | Zeitgesteuert/Eingang | Bei neuem Scan | `assign_scan_to_case`, `set_tag` |

Die Prompts lassen sich unter [eigene Prompts](eigene-prompts.md) anpassen oder als Ausgangspunkt für eigene Prompts duplizieren.

### Beispiel: Posteingang automatisch verakten {#beispiel-verakten}

Die drei Prompts „Eingang … verakten" ordnen neue E-Mails, beA-Nachrichten und Scans der passenden Akte zu:

- Kann ein Eingang **genau einer** Akte zugeordnet werden, legt Ingo ihn dort ab und setzt das Dokument-Etikett **Posteingang**, sofern es angelegt ist.
- Abgelegte E-Mails und beA-Nachrichten werden in den Unterordner **Veraktet** des Posteingangs verschoben, der bei Bedarf angelegt wird. Abgelegte Scans werden aus dem Scanordner entfernt.
- Was nicht eindeutig zugeordnet werden kann, bleibt unverändert liegen. Im Posteingang und im Scanordner bleibt so nur, was noch eine Entscheidung erfordert.

## Einstellungen für Administratoren {#administration}

Die serverweiten Einstellungen befinden sich unter **Einstellungen** → **Assistent Ingo** → **Ingo-Server**:

| Einstellung | Bedeutung | Standard |
|---|---|---|
| **Zeitgesteuerte Prompts aktivieren** | Erlaubt Nutzern mit dem Recht KI-Agentenfunktionen, Prompts zeitgesteuert auf dem Server ausführen zu lassen | aus |
| **max. Ziele pro Lauf** | Höchstzahl an Akten bzw. Dokumenten, die ein Lauf verarbeitet | 50 |
| **max. Werkzeugrunden** | Höchstzahl an Werkzeugaufrufrunden je Ziel | 15 |
| **max. Laufzeit (Minuten)** | Danach wird ein Lauf abgebrochen | 30 |
| **Chats aufbewahren (Tage, 0 = unbegrenzt)** | Chats aus zeitgesteuerten Prompts werden nach dieser Zahl von Tagen ohne Aktivität automatisch gelöscht (stündliche Prüfung); 0 = nie löschen | 90 |

Der Server protokolliert Beginn und Ende jedes Laufs mit Zeitplan, Prompt, Eigentümer, Ergebnis und Dauer im Serverprotokoll.
