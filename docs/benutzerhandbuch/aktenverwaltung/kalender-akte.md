# Kalender {#kalender-akte}

Der Tab "Kalender" zeigt alle Termine, Wiedervorlagen und Fristen, die zu dieser Akte gehören. Oben steht die Tabelle der Einträge, darunter die [Detailansicht](#detailansicht) des ausgewählten Eintrags.

## Eintragstypen

| Typ | Beschreibung |
|-----|--------------|
| **Termin** | Gerichtstermine, Besprechungen, etc. mit konkretem Datum und Uhrzeit |
| **Wiedervorlage** | Erinnerung zur erneuten Bearbeitung der Akte |
| **Frist** | Rechtliche Fristen mit Fälligkeitsdatum |

## Neuen Eintrag erstellen

1. Klicken Sie auf das **+**-Symbol oder den entsprechenden Button
2. Wählen Sie den Eintragstyp (Termin, Wiedervorlage, Frist)
3. Geben Sie Beginn- und Enddatum, Uhrzeit und Grund ein
4. Optional: Beschreibung, Ort (nur bei Terminen) und verantwortliche Person
5. Optional: Über **Dokumente...** Dokumente der Akte [mit dem Eintrag verknüpfen](#dokumente-verknuepfen)
6. Speichern Sie den Eintrag

### Schnellauswahlen für Datum

Neben dem Datumsfeld stehen Schnellauswahlen zur Verfügung, die eine Anzahl von Tagen, Wochen, Monaten oder Jahren addieren:

| Gruppe | Schaltflächen |
|--------|---------------|
| **T:** Tage | +1, +2 |
| **W:** Wochen | +1, +2, +3, +4 |
| **M:** Monate | +1, +3, +6 |
| **J:** Jahre | +1 |

Gerechnet wird ab dem Datum, das im Datumsfeld steht. Ist das Feld leer, wird ab dem heutigen Tag gerechnet.

!!! example "Beispiel: Frist ab Zugang"
    Ein Schreiben mit der Frist „binnen 4 Wochen ab Zugang" ist am 01.11. eingegangen, bearbeitet wird es am 03.11. Tragen Sie zunächst den 01.11. in das Datumsfeld ein und klicken Sie dann unter **W:** auf **+4** – das Datum wird auf den 29.11. gesetzt.

!!! info "Hinweise"
    - Jeder Klick rechnet vom Datum, das gerade im Feld steht – auch von einem Ergebnis einer vorherigen Schnellauswahl. Soll von einem anderen Ausgangsdatum gerechnet werden, tragen Sie dieses vorher erneut ein.
    - Ein zweiter Klick auf die gerade aktive Schaltfläche leert das Datumsfeld.

### Automatische Verschiebung bei Feiertagen

Fällt ein gewähltes Datum auf einen Wochenendtag oder Feiertag, erscheint ein Dialog mit folgenden Optionen:

- **Ausgewählten Tag**: Das Datum unverändert übernehmen
- **Nächstmöglichen Werktag**: Auf den nächsten Werktag verschieben
- **Vorhergehenden Werktag**: Auf den vorhergehenden Werktag verschieben
- **Abbrechen**: Datumsauswahl abbrechen

## Kalendereinträge verwalten

### Eintrag bearbeiten: Detailansicht {#detailansicht}

Ein Klick auf einen Eintrag zeigt ihn unterhalb der Tabelle in der Detailansicht, einschließlich der vollständigen, mehrzeiligen Beschreibung. Die Höhe der Detailansicht lässt sich über den Trennbalken anpassen und bleibt gespeichert.

Die Detailansicht besteht aus drei Bereichen:

| Bereich | Inhalt |
|---------|--------|
| **Kopf** | Typ, Grund und Status („heute fällig", „in 5 Tagen fällig", „seit 3 Tagen überfällig", „erledigt"), Kalender und Ersteller. Der Kopf ist in der Farbe des Kalenders getönt. |
| **Felder** | Kalender, Grund, Beginn, Ende, Erinnerung, verantwortliche Person, erledigt, Ort und Beschreibung |
| **Verknüpfte Dokumente** | Dokumente der Akte, die [mit dem Eintrag verknüpft](#dokumente-verknuepfen) sind |

Einträge werden seit Version 4.0 direkt in der Detailansicht bearbeitet, ein eigener Dialog öffnet sich dafür nicht mehr:

1. Klicken Sie auf den Eintrag. Ein **Doppelklick** oder Rechtsklick → **bearbeiten** setzt den Cursor direkt in das Feld „Grund".
2. Ändern Sie die gewünschten Felder. Im Kopf erscheint der Hinweis „ungespeicherte Änderungen".
3. Klicken Sie auf **Speichern** oder stellen Sie mit **Verwerfen** den gespeicherten Stand wieder her.

Wird mit ungespeicherten Änderungen ein anderer Eintrag ausgewählt, fragt j-lawyer.org, ob gespeichert werden soll. Bei „Nein" werden die Änderungen verworfen.

!!! info "Hinweise"
    - Uhrzeit, Ende, Ort und Erinnerung sind nur bei Terminen bearbeitbar. Der Typ eines Eintrags lässt sich nicht ändern.
    - Änderungen werden nur über **Speichern** in der Detailansicht übernommen. Speichern Sie, bevor Sie die Akte verlassen.
    - Sind mehrere Einträge oder ist kein Eintrag ausgewählt, bleibt die Detailansicht leer.
    - In archivierten oder schreibgeschützt geöffneten Akten ist die Detailansicht nur lesbar.

### Eintrag als erledigt markieren

- Aktivieren Sie das Kontrollkästchen in der Spalte "erledigt"
- Oder: Rechtsklick → **Als erledigt markieren**

!!! warning "Warnung bei letztem offenen Eintrag"
    Beim Schließen des letzten offenen Kalendereintrags einer Akte wird eine Warnung angezeigt. Dies dient der Vermeidung von Haftungsrisiken, da Akten ohne offene Kalendereinträge leicht in Vergessenheit geraten können.

### Eintrag löschen

- Rechtsklick auf den Eintrag → **Löschen**
- Bestätigen Sie die Löschung

## Dokumente mit Kalendereinträgen verknüpfen {#dokumente-verknuepfen}

Eine Frist oder Wiedervorlage betrifft meist ein bestimmtes Dokument, bspw. die Klageschrift, auf die zu erwidern ist, oder das Schreiben, dessen Beantwortung überwacht wird. Seit Version 4.0 lassen sich Kalendereinträge mit Dokumenten derselben Akte verknüpfen, um bei Fälligkeit ohne Suche zum richtigen Dokument zu gelangen. Ein Eintrag kann beliebig viele Dokumente haben, ein Dokument kann zu mehreren Einträgen gehören, bspw. zu Frist und Vorfrist.

### Verknüpfung herstellen

| Ausgangspunkt | Vorgehen |
|---------------|----------|
| **Neuer Eintrag** | Beim Anlegen auf **Dokumente...** klicken und die Dokumente auswählen |
| **Bestehender Eintrag** | Eintrag im Tab „Kalender" auswählen, in der Detailansicht auf **Verknüpfen...** klicken |
| **Dokument, neuer Eintrag** | Im Tab „Dokumente" ein oder mehrere Dokumente markieren, Rechtsklick → **Neuer Kalendereintrag…** |
| **Dokument, bestehender Eintrag** | Dokumente markieren, Rechtsklick → **Mit Kalendereintrag verknüpfen…** und einen offenen Eintrag der Akte wählen. Bereits verknüpfte Dokumente bleiben erhalten. |
| **Dokument aus Vorlage** | Wird beim [Erstellen eines Dokuments](../dokumentenmanagement/dokumente-erstellen.md#wiedervorlage-frist) eine Wiedervorlage oder Frist gesetzt, ist sie automatisch mit dem neuen Dokument verknüpft |

Die Dokumentauswahl zeigt alle Dokumente der Akte mit Ordner und Änderungsdatum. Über das Feld **Filter** lässt sie sich nach Dokument- oder Ordnername eingrenzen; bereits ausgewählte Dokumente bleiben dabei ausgewählt.

Zum Lösen einer Verknüpfung markieren Sie das Dokument in der Detailansicht und klicken auf **Entfernen**. Das Dokument selbst bleibt erhalten. Hinzugefügte und entfernte Verknüpfungen werden sofort gespeichert und in der Historie der Akte vermerkt.

### Mit verknüpften Dokumenten arbeiten

**In Akte zeigen** wechselt in den Tab „Dokumente", [filtert die Liste auf den Kalendereintrag](dokumente.md#kalenderfilter) und markiert die verknüpften Dokumente. Dort stehen alle Aktionen wie gewohnt zur Verfügung, bspw. der gemeinsame Versand per beA oder E-Mail. Sind in der Detailansicht nur einzelne Dokumente ausgewählt, werden nur diese markiert. Ein Doppelklick auf ein Dokument in der Detailansicht hat dieselbe Wirkung für dieses eine Dokument.

!!! warning "Kein automatisches Erledigen"
    Der Versand verknüpfter Dokumente setzt den Kalendereintrag nicht auf „erledigt".

### Büroklammer {#bueroklammer}

Einträge mit verknüpften Dokumenten sind mit einer Büroklammer gekennzeichnet. Der Tooltip nennt die Dokumente (höchstens zehn, darüber hinaus deren Anzahl).

| Ort | Verhalten |
|-----|-----------|
| Tab „Kalender" der Akte | Büroklammer in der Spalte mit dem Grund |
| Desktop, Bereich [„Fällig"](../oberflaeche.md#faellig-aktionen) | Klick öffnet die Akte mit dem ausgewählten Kalendereintrag |
| [Erinnerungsfenster](#erinnerungen) | „2 verknüpfte Dokumente"; Klick öffnet die Akte mit dem ausgewählten Kalendereintrag |
| [Kalenderblatt](../kalender/chronologisch.md#kalenderblatt) | Büroklammer in Tages- und Wochenansicht; der Tooltip eines Eintrags nennt die Dokumente in allen Ansichten |

### Was passiert mit Verknüpfungen, wenn …

| Vorgang | Auswirkung |
|---------|------------|
| Dokument wird in den Papierkorb verschoben | Verknüpfung wird ausgeblendet und erscheint nach dem Wiederherstellen erneut |
| Dokument wird endgültig gelöscht | Verknüpfung entfällt, der Kalendereintrag bleibt |
| Dokument wird in eine andere Akte verschoben | Verknüpfung entfällt, der Kalendereintrag bleibt |
| Dokument wird kopiert oder dupliziert | Die Kopie ist nicht verknüpft |
| Eintrag wird erledigt oder auf ein anderes Datum verschoben | Verknüpfungen bleiben erhalten |
| Eintrag wird dupliziert | Verknüpfungen werden übernommen und können im Dialog über **Dokumente...** geändert werden |
| Eintrag wird in eine andere Akte verschoben | Verknüpfungen entfallen nach einer Rückfrage |
| Eintrag wird gelöscht | Die Dokumente bleiben erhalten |

Bei eingerichteter [Nextcloud-Synchronisation](../addon-nextcloud.md#kalender-dokumente) stehen die Namen der verknüpften Dokumente auch in der Beschreibung des Nextcloud-Termins. [Assistent Ingo](../ki-assistent/agenten.md#tools-kalender) kann Verknüpfungen lesen und setzen.

## Terminkonflikte

Terminkonflikte werden direkt in der Akte angezeigt. Ein Konflikt besteht, wenn zwei Termine zur gleichen Zeit stattfinden.

## Verantwortlichkeit

Jedem Kalendereintrag kann eine verantwortliche Person zugewiesen werden. Standardmäßig wird bei Fristen der Anwalt der Akte als Verantwortlicher eingetragen.

## Kalenderzuordnung

Bei mehreren konfigurierten Kalendern kann beim Erstellen eines Eintrags der Zielkalender ausgewählt werden. Die Zuordnung bestimmt:

- In welchem Kalender der Eintrag erscheint
- Die farbliche Darstellung im Kalenderblatt
- Welche Nutzer den Eintrag sehen können (bei Kalender-Synchronisation)

## Erinnerungen {#erinnerungen}

Für Termine (nicht für Wiedervorlagen oder Fristen) können Erinnerungen konfiguriert werden. Eine Erinnerung benachrichtigt den verantwortlichen Nutzer vor Beginn des Termins direkt in j-lawyer.org. Ist kein Verantwortlicher eingetragen, wird jeder angemeldete Nutzer erinnert.

### Erinnerung konfigurieren

Beim Erstellen, Bearbeiten oder Duplizieren eines Termins steht ein Glocken-Button (Tooltip „Erinnerung") zur Verfügung:

- **Blaue Glocke**: Keine Erinnerung aktiv
- **Grüne Glocke**: Erinnerung aktiv

Per Klick auf die Glocke öffnet sich ein Menü mit folgenden Vorlaufzeiten:

| Option | Vorlaufzeit |
|--------|-------------|
| Bei Beginn | Zum Zeitpunkt des Termins |
| 5 Min. | 5 Minuten vorher |
| 10 Min. | 10 Minuten vorher |
| 15 Min. | 15 Minuten vorher |
| 30 Min. | 30 Minuten vorher |
| 1 Std. | 1 Stunde vorher |
| 2 Std. | 2 Stunden vorher |
| 1 Tag | 1 Tag vorher |
| Keine Erinnerung | Erinnerung deaktivieren |

!!! info "Hinweis"
    Der Glocken-Button ist nur bei Terminen verfügbar. Bei Wiedervorlagen und Fristen ist er deaktiviert.

### Benachrichtigung

Wenn eine Erinnerung fällig wird, erscheint ein Benachrichtigungsfenster am unteren rechten Bildschirmrand. Dieses zeigt:

- **Zusammenfassung** des Termins
- **Beginn** mit Datum und Uhrzeit
- **Ort** (sofern angegeben)
- **Aktenzeichen** als klickbarer Link – ein Klick öffnet die zugehörige Akte

Über den Bestätigen-Button kann jede Erinnerung einzeln quittiert werden. Alternativ werden alle angezeigten Erinnerungen über „Alle bestätigen" auf einmal quittiert. Ist ein Ort angegeben, kann dieser über „Ort kopieren" in die Zwischenablage übernommen werden.

Das Quittieren einer Erinnerung markiert den Termin nicht als erledigt.

!!! info "Hinweis"
    Erinnerungen werden nur angezeigt, wenn der j-lawyer Client geöffnet ist. Der Client prüft einmal pro Minute auf fällige Erinnerungen. Quittierte Erinnerungen erscheinen in derselben Sitzung nicht erneut, können aber nach einem Neustart des Clients wieder angezeigt werden.

### Erinnerungen und Nextcloud-Synchronisation

Ist eine Nextcloud-Kalender-Synchronisation konfiguriert, werden Erinnerungen automatisch als Kalender-Alarme (VALARM) an Nextcloud übertragen. Dadurch können auch Nextcloud-kompatible Kalender-Apps (z.B. auf dem Smartphone) die Erinnerungen anzeigen.

Erinnerungen können auch über [Assistent Ingo](../ki-assistent/agenten.md#tools-kalender) gesetzt, geändert oder entfernt werden.
