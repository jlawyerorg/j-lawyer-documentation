# Aufbau der Programmoberfläche

### Übersicht {#uebersicht}

Der Desktop ist die zentrale Anlaufstelle nach dem Start von j-lawyer.org. Er zeigt auf einen Blick alle wichtigen Informationen zu Ihrer täglichen Arbeit und ermöglicht die schnelle Navigation zu den jeweiligen Bereichen der Anwendung.

Der Desktop gliedert sich in drei Hauptbereiche:

- **Kopfzeile**: Nachrichten- und Statusindikatoren, Datum, Benutzerprofil und Schnellzugriff
- **Hauptbereich**: Konfigurierbare Panels — „Zuletzt geändert", „Fällig", „Nach Etikett", „Nachrichten an mich", „Nachrichten an andere", „Offene Rechnungen" und „Ausstehende Rechnungsbeträge"
- **Fußzeile**: Systeminformationen und Statistiken

![Abbildung 4](../images/j-lawyer-org-UserGuide-de-008.png)

### Nachrichten und Status {#nachrichten-status}

Am oberen linken Rand des Desktops zeigen Statusindikatoren den aktuellen Zustand verschiedener Kommunikationskanäle und Systembereiche. Jeder Indikator ist anklickbar und öffnet den jeweiligen Bereich direkt.

| Indikator | Beschreibung |
|-----------|-------------|
| **E-Mails** | Anzahl ungelesener Nachrichten im Posteingang. Klick öffnet den Posteingang. |
| **Scans** | Anzahl eingescannter Dokumente im Scaneingang. Klick öffnet den Scaneingang. |
| **Versandstatus** | Status der Fax-/Briefwarteschlange. Bei fehlgeschlagenen Faxen wird der Indikator rot dargestellt. |
| **beA-Nachrichten** | Anzahl ungelesener Nachrichten des besonderen elektronischen Anwaltspostfachs. Klick öffnet den beA-Posteingang. |
| **Sofortnachrichten** | Unbearbeitete Erwähnungen im Nachrichtencenter. Klick öffnet das Nachrichtencenter. |
| **Update-Status** | Zeigt verfügbare Anwendungsupdates an. |
| **Formular-Plugin-Updates** | Zeigt verfügbare Aktualisierungen für Formular-Plugins an. |
| **Neuigkeiten** | Aktuelle Neuigkeiten rund um j-lawyer.org. |

### Systeminformationen {#systeminformationen}

In der Fußzeile des Desktops werden allgemeine Systeminformationen angezeigt:

| Information | Beschreibung |
|-------------|-------------|
| **Akten** | Gesamtanzahl der vorhandenen Akten |
| **Archivierte Akten** | Anzahl der Akten im Archiv |
| **Adressen** | Anzahl der Adressbucheinträge |
| **Dokumente** | Gesamtanzahl der gespeicherten Dokumente |
| **Fax-/Druckguthaben** | Aktuelles Guthaben in EUR für den Fax- und Briefversand |
| **KI-Assistent** | Status des KI-Assistenten |

### Benutzerprofil und Schnellzugriff {#benutzerprofil}

Am oberen rechten Rand des Desktops befinden sich Benutzerprofil und Schnellzugriffe:

- **Benutzername und -icon**: Zeigt den angemeldeten Nutzer. Klick öffnet das [Nutzerprofil](nutzerprofil.md), über das Sie z.B. Ihr Profilbild, Benachrichtigungen und weitere persönliche Einstellungen anpassen können.
- **Aktuelles Datum**: Das heutige Datum mit Wochentag wird in der Mitte der Kopfzeile angezeigt.
- **Globale Suche**: Über die Lupe oder die Tastenkombination **Strg+K** (macOS: **Cmd+K**) öffnen Sie die globale Suche, mit der Sie aktenübergreifend nach Inhalten suchen können.
- **Desktop anpassen**: Über den Layout-Button können Sie das Layout des Desktops nach Ihren Wünschen anpassen (siehe Abschnitt [Layout anpassen](#layout-anpassen)).
- **Frag Ingo! (Handbuch)**: Der grüne Hilfe-Button ganz rechts startet einen Chat mit Assistent Ingo, der Fragen zur Bedienung anhand dieses Handbuchs beantwortet (siehe [Fragen zur Bedienung](ki-assistent/support-chat.md)).

### Bereich "Zuletzt geändert" {#zuletzt-geaendert}

Dieser Bereich zeigt die zuletzt bearbeiteten Akten in chronologischer Reihenfolge. Für jede Akte werden folgende Informationen dargestellt:

- **Aktenzeichen und Name** der Akte
- **Grund** der letzten Änderung
- **Verantwortlicher Anwalt** (mit Profilbild)
- **Sachbearbeiter** (mit Profilbild)
- **Etiketten** der Akte

Ein Verweilen mit der Maus über einem Eintrag blendet weitere Details ein. Per Klick auf einen Eintrag navigieren Sie direkt zur jeweiligen Akte.

Über die Schaltflächen in der Kopfleiste des Bereichs stehen folgende Funktionen zur Verfügung:

- **Aktualisieren**: Manuelles Neuladen der Anzeige
- **Benutzerfilter**: Filtert die Anzeige nach verantwortlichen Nutzern. Über ein Auswahlmenü können Sie gezielt einzelne Nutzer ein- oder ausblenden.

### Bereich "Fällig" {#faellig}

Der Bereich „Fällig" zeigt fällige und überfällige Fristen, Wiedervorlagen und Termine, gruppiert nach Akten und sortiert nach Fälligkeitsdatum.

#### Farbliche Kennzeichnung {#faellig-farben}

| Formatierung | Bedeutung |
|--------------|-----------|
| schwarze/weiße Beschriftung | heute fällig |
| rote Beschriftung | überfällige Frist |
| orangefarbene Beschriftung | überfällige Wiedervorlage oder überfälliger Termin |

#### Icons nach Ereignistyp {#faellig-icons}

Die Einträge werden nach Ereignistyp gruppiert und durch farbige Abschnittsüberschriften getrennt:

| Icon/Farbe | Bedeutung |
|------------|-----------|
| Rot | Fristen |
| Blau | Termine |
| Grün | Wiedervorlagen |

Innerhalb jeder Gruppe werden die Einträge nach Akte und Tag zusammengefasst. Jede Aktengruppe zeigt Aktenzeichen, Name, Grund und zugeordnete Etiketten.

#### Tabs nach Ereignistyp {#faellig-tabs}

Am unteren Rand des Bereichs befinden sich Tabs zur Filterung:

- **alle**: Zeigt alle Ereignistypen
- Weitere Tabs werden dynamisch pro Ereignistyp (Fristen, Wiedervorlagen, Termine) angezeigt

#### Funktionen {#faellig-funktionen}

Über die Schaltflächen in der Kopfleiste stehen folgende Funktionen zur Verfügung:

- **Aktualisieren**: Manuelles Neuladen der Anzeige
- **Suchfeld**: Echtzeit-Filterung der Einträge (mindestens 2 Zeichen eingeben). Durchsucht werden Aktenzeichen, Aktenname, Grund und verantwortliche Person.
- **Kompaktansicht**: Blendet Etiketten und den Aktengrund in den Gruppenüberschriften ein oder aus, um eine platzsparendere Darstellung zu ermöglichen.
- **Zeitraumfilter**: Über das Kalender-Symbol legen Sie fest, wie viele Tage in die Vergangenheit und in die Zukunft angezeigt werden – getrennt für Termine, Fristen und Wiedervorlagen (siehe [Zeitraum je Eintragstyp](#faellig-zeitraum)).
- **Benutzerfilter**: Filtert die Anzeige nach verantwortlichen Nutzern.

#### Zeitraum je Eintragstyp {#faellig-zeitraum}

Fristen möchte man meist weit im Voraus sehen, Wiedervorlagen dagegen eher tagesaktuell. Der angezeigte Zeitraum kann daher für jeden Eintragstyp getrennt eingestellt werden. Das Menü am Kalender-Symbol enthält dazu die Untermenüs **Termine**, **Fristen** und **Wiedervorlagen** mit jeweils folgender Auswahl:

| Gruppe | Auswahl |
|--------|---------|
| **Tage in die Vergangenheit** | 1, 3, 7, 14, 31, 180, 365 |
| **Tage in die Zukunft** | 0, 1, 3, 7, 14, 31 |

Neben dem Symbol wird der eingestellte Zeitraum angezeigt, bspw. `-7 .. +14`. Weichen die Einstellungen der Eintragstypen voneinander ab, wird der Gesamtzeitraum mit einem nachgestellten `*` angezeigt; der Tooltip nennt dann die Werte je Eintragstyp.

Die Einstellung wird pro Nutzer gespeichert. Wurde der Zeitraum vor Version 4.0 eingestellt, gilt dieser Wert für alle Eintragstypen, bis für einen Typ ein eigener Wert gewählt wird.

#### Aktionen auf Einträgen {#faellig-aktionen}

- **Doppelklick** auf einen Eintrag öffnet die zugehörige Akte.
- **Erledigt-Checkbox**: Markiert eine Frist oder Wiedervorlage als erledigt. Bei Fristen wird eine Sicherheitsabfrage angezeigt. Der Eintrag verschwindet beim nächsten Laden aus dem Arbeitsvorrat.
- **Verschieben**: Über das Kalender-Symbol an einem Eintrag kann der Termin auf ein späteres Datum verschoben werden (nicht verfügbar für Fristen).
- **Büroklammer**: Der Eintrag ist [mit Dokumenten verknüpft](aktenverwaltung/kalender-akte.md#dokumente-verknuepfen). Der Tooltip nennt die Dokumente, ein Klick öffnet die Akte mit dem ausgewählten Kalendereintrag.
- Ein Verweilen mit der Maus über einem Eintrag blendet weitere Informationen ein (Fälligkeitsdatum, Beschreibung, zugehörige Akte, verantwortliche Person).

### Bereich "Nach Etikett" {#nach-etikett}

Dieser Bereich zeigt Akten und Dokumente gefiltert nach Etiketten. So können Sie bestimmte Arbeitsvorgänge im Blick behalten, indem Sie die relevanten Etiketten abonnieren.

Das Abonnement erfolgt über die Etiketten-Schaltflächen in der Kopfleiste und wird pro Nutzer gespeichert – siehe [Etiketten abonnieren](etiketten.md#etiketten-abonnieren).

Am unteren Rand des Bereichs befinden sich Tabs:

- **alle**: Zeigt alle Einträge unabhängig vom Etikett
- Weitere Tabs werden dynamisch pro Etikett angezeigt

Über die Schaltflächen in der Kopfleiste stehen folgende Filter zur Verfügung:

- **Akten-Etiketten**: Filtert nach Etiketten, die Akten zugeordnet sind
- **Dokument-Etiketten**: Filtert nach Etiketten, die Dokumenten zugeordnet sind
- **Benutzerfilter**: Filtert die Anzeige nach verantwortlichen Nutzern. Ist gar kein Nutzer ausgewählt, werden alle Elemente angezeigt.

!!! info "Hinweis zum Benutzerfilter"
    Ein Element wird angezeigt, wenn:

    - der Anwalt der Akte in der Auswahl enthalten ist, ODER
    - der Sachbearbeiter der Akte in der Auswahl enthalten ist, ODER
    - die Akte weder Anwalt noch Sachbearbeiter zugewiesen hat (beide leer)

### Bereich "Nachrichten an mich" {#nachrichten-an-mich}

Dieser Bereich zeigt [Sofortnachrichten](messaging.md), in denen der angemeldete Nutzer erwähnt wurde und deren Erwähnung noch nicht als erledigt markiert ist. Die neuesten Nachrichten werden oben angezeigt.

Wird eine Erwähnung als erledigt markiert, verschwindet die zugehörige Nachricht nach kurzer Verzögerung automatisch aus dem Bereich. Gelöschte Nachrichten verschwinden sofort.

Es werden alle Nachrichten mit offenen Erwähnungen aus dem konfigurierten Zeitraum angezeigt (Standard: 30 Tage, einstellbar in den [Nachrichteneinstellungen](messaging.md)).

### Bereich "Nachrichten an andere" {#nachrichten-an-andere}

Dieser Bereich zeigt [Sofortnachrichten](messaging.md), die der angemeldete Nutzer selbst gesendet hat und in denen andere Nutzer noch offene (unbestätigte) Erwähnungen haben. So lässt sich nachverfolgen, welche eigenen Nachrichten noch nicht von den Empfängern bestätigt wurden.

Auch hier werden die neuesten Nachrichten oben dargestellt. Gelöschte Nachrichten verschwinden sofort aus dem Bereich.

!!! tip "Aktivierung"
    Die Bereiche „Nachrichten an mich" und „Nachrichten an andere" sind standardmäßig nicht sichtbar. Um sie zu aktivieren, klicken Sie auf den Layout-Button und wählen „Layout anpassen…". In der Grid-Zuweisung stehen die neuen Bereiche zur Auswahl. Alternativ können sie über das Kontextmenü unter „Bereiche anzeigen" ein- und ausgeblendet werden.

### Bereich "Offene Rechnungen" {#offene-rechnungen}

Dieser Bereich gibt einen schnellen Überblick über offene [Rechnungen](finanzen-rechnungen.md). Angezeigt werden zwei Karten mit jeweils Anzahl und Bruttosumme:

| Karte | Bedeutung |
|-------|-----------|
| **Noch nicht fällig** (grünes Badge) | Offene Rechnungen, die heute oder später fällig werden oder kein Fälligkeitsdatum haben |
| **Fällig / Überfällig** (rotes Badge) | Offene Rechnungen, deren Fälligkeitsdatum überschritten ist, sowie alle Rechnungen in einer Mahnstufe oder mit dem Status „nicht vollstreckbar" |

Unter jeder Karte wird die Bruttosumme der zugehörigen Rechnungen in Euro ausgewiesen. Teilzahlungen werden dabei nicht abgezogen; den tatsächlich noch offenen Betrag zeigt der Bereich [Ausstehende Rechnungsbeträge](#ausstehende-rechnungsbetraege).

Über die Schaltfläche **Aktualisieren** in der Kopfleiste lässt sich die Anzeige jederzeit neu laden. Die Werte werden zusätzlich regelmäßig im Hintergrund aktualisiert.

!!! tip "Aktivierung"
    Der Bereich „Offene Rechnungen" ist standardmäßig nicht sichtbar. Zum Aktivieren auf den Layout-Button klicken und „Layout anpassen…" wählen — in der Grid-Zuweisung steht der Bereich zur Auswahl. Alternativ lässt er sich über das Kontextmenü unter „Bereiche anzeigen" ein- und ausblenden.

### Bereich "Ausstehende Rechnungsbeträge" {#ausstehende-rechnungsbetraege}

Dieser Bereich zeigt, wie viel Geld tatsächlich noch aussteht. Er ist aufgebaut wie der Bereich [Offene Rechnungen](#offene-rechnungen) und verwendet dieselben beiden Karten, berücksichtigt aber bereits eingegangene Zahlungen:

| Bereich | Angezeigter Betrag | Beispiel: Rechnung über 1.000 EUR, davon 600 EUR bezahlt |
|---------|--------------------|-----------------------------------------------------------|
| **Offene Rechnungen** | Bruttosumme der Rechnungen | 1.000 EUR |
| **Ausstehende Rechnungsbeträge** | Bruttosumme abzüglich der Zahlungen | 400 EUR |

Als Zahlung zählen die Buchungen im Aktenkonto, die mit der Rechnung verknüpft sind. Ist eine Rechnung vollständig bezahlt, ihr Status aber noch offen, wird sie hier weder gezählt noch summiert.

In beiden Bereichen werden nur Rechnungen aus Akten berücksichtigt, auf die der Nutzer Zugriff hat, und nur Belegarten, die in den Einstellungen mit „zur Offene Posten-Liste" gekennzeichnet sind.

!!! tip "Aktivierung"
    Der Bereich „Ausstehende Rechnungsbeträge" ist standardmäßig nicht sichtbar. Er wird auf dieselbe Weise aktiviert wie der Bereich „Offene Rechnungen": über „Layout anpassen…" oder über das Kontextmenü unter „Bereiche anzeigen". Beide Bereiche können gleichzeitig angezeigt werden.

### Dateien per Drag & Drop zu einer Akte hinzufügen {#drag-drop}

Dateien können direkt auf dem Desktop einer Akte hinzugefügt werden, ohne die Akte zu öffnen. Dazu werden sie aus dem Dateimanager oder aus dem klassischen Outlook auf einen Eintrag mit Aktenbezug gezogen:

| Bereich | Mögliche Ziele |
|---------|----------------|
| [Zuletzt geändert](#zuletzt-geaendert) | jeder Akteneintrag |
| [Fällig](#faellig) | einzelne Kalendereinträge und die Kopfzeilen der Akten |
| [Nach Etikett](#nach-etikett) | Akten sowie Dokumente – bei Dokumenten werden die Dateien der Akte des Dokuments hinzugefügt |
| [Nachrichten an mich](#nachrichten-an-mich) / [an andere](#nachrichten-an-andere) | Nachrichten mit Aktenbezug |

Das gilt auch in den Tabs nach Etikett bzw. Eintragstyp. Während die Dateien über einen Eintrag gezogen werden, wird dieser hervorgehoben und hinter seinem Symbol erscheint ein „+".

Beim Loslassen werden die Dateien sofort in den **Wurzelordner** der Akte hochgeladen. Ein Fortschrittsdialog zeigt den Upload an und erlaubt den Abbruch; bei gleichnamigen Dateien erscheint wie gewohnt der Dialog zum Umbenennen. Ordner werden als Unterordner übernommen. Abschließend bestätigt ein Hinweis, wie viele Dokumente der Akte hinzugefügt wurden. Ist die Akte parallel geöffnet, erscheinen die neuen Dokumente dort ohne Neuladen.

!!! info "Einschränkungen"
    - Dokumente können nur mit Schreibrecht für Akten hinzugefügt werden.
    - Archivierten Akten können keine Dokumente hinzugefügt werden.
    - E-Mails aus dem „neuen Outlook", aus Outlook im Browser (OWA) oder über eine Remotedesktop-Verbindung können nicht direkt abgelegt werden – es erscheint ein Hinweis mit einer Alternative.
    - Im Nachrichtencenter, in separaten Messenger-Fenstern und im Nachrichten-Reiter der Akte ist das Ablegen auf Nachrichten nicht möglich.

### Layout anpassen {#layout-anpassen}

Über den Layout-Button in der Kopfzeile des Desktops können Sie das Erscheinungsbild des Hauptbereichs anpassen. Es stehen vier Layout-Vorlagen zur Auswahl:

| Vorlage | Beschreibung |
|---------|-------------|
| **Klassisch** | „Zuletzt geändert" und „Nach Etikett" links, „Fällig" rechts (2x2-Raster) |
| **Horizontal** | Alle drei Bereiche nebeneinander |
| **Vertikal** | Alle drei Bereiche übereinander gestapelt |
| **Kompakt (Tabs)** | Alle Bereiche als Tabs dargestellt — nur ein Bereich gleichzeitig sichtbar |

Zusätzlich können Sie unter „Bereiche anzeigen" die Sichtbarkeit der einzelnen Panels ein- und ausschalten. Mindestens ein Bereich muss sichtbar bleiben.

!!! warning "Hinweis"
    Die Layout-Einstellungen werden pro Benutzer gespeichert und stehen nach erneutem Anmelden wieder zur Verfügung.

### Globale Suche {#globale-suche}

Die globale Suche ermöglicht eine schnelle, aktenübergreifende Suche nach Akten, Adressen, Kalendereinträgen und Belegen. Sie wird über die Lupe in der Kopfzeile des Desktops oder die Tastenkombination **Strg+K** (macOS: **Cmd+K**) geöffnet und steht von überall in der Anwendung zur Verfügung.

#### Suchbare Bereiche

| Bereich | Beschreibung | Sortierung |
|---------|-------------|------------|
| **Akten** | Aktive Akten – zeigt Aktenzeichen, Name und Grund | Nach Änderungsdatum (neueste zuerst) |
| **Kalender** | Offene Kalendereinträge – durchsucht Zusammenfassung, Beschreibung und zugehörige Akte | Nach Beginndatum (neueste zuerst) |
| **Adressen** | Adressbucheinträge – zeigt Name, Firma und Ort | Alphabetisch nach Name |
| **Archiviert** | Archivierte Akten – zeigt Aktenzeichen, Name und Grund | Nach Änderungsdatum (neueste zuerst) |
| **Belege** | Belege in allen Status (Entwurf, offen, Mahnstufen, bezahlt, storniert …) – durchsucht Belegnummer und Belegbezeichnung. Zeigt Belegnummer und Belegart, darunter Aktenzeichen, Rubrum, Status und Bruttobetrag | Nach Erstellungsdatum (neueste zuerst), max. 100 Treffer |

!!! info "Belege einblenden"
    Der Bereich **Belege** ist standardmäßig ausgeblendet und muss einmalig über den Filterbutton **Belege** aktiviert werden. Angezeigt werden nur Belege aus Akten, auf die der Nutzer Zugriff hat.

#### Bedienung

1. Suchbegriff eingeben und mit **Enter** bestätigen
2. Die Ergebnisse werden nach Bereichen gruppiert angezeigt
3. Über die Filterbuttons am oberen Rand können einzelne Bereiche ein- oder ausgeblendet werden – die Filtereinstellungen werden pro Nutzer gespeichert
4. Doppelklick oder **Enter** auf einem Ergebnis öffnet die zugehörige Akte bzw. Adresse – bei Belegen direkt im Tab „Finanzen" → „Belege"
5. Mit den **Pfeiltasten** lässt sich in der Ergebnisliste navigieren
6. **Esc** schließt die Suche

In der Statuszeile am unteren Rand des Suchdialogs wird die Anzahl der Treffer pro Bereich angezeigt.

### Automatische Aktualisierung {#automatische-aktualisierung}

Alle Bereiche des Desktops werden automatisch im Hintergrund aktualisiert, sodass Sie stets aktuelle Informationen sehen. Darüber hinaus kann jeder Bereich jederzeit über seinen Aktualisieren-Button manuell neu geladen werden.

Bestimmte Ereignisse lösen zusätzlich eine sofortige Aktualisierung aus — beispielsweise wird der Bereich „Fällig" automatisch aktualisiert, wenn eine Frist oder Wiedervorlage angelegt oder geändert wird.
