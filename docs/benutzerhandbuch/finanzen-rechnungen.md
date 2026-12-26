# Rechnungen erstellen

### Rechnungen / Belege erstellen {#rechnungen}

Rechnungen (oder Belege im Allgemeinen) können im Tab „Finanzen" einer Akte erstellt werden („+"-Button im Sub-Tab „Belege"). Nach einer Bestätigung der Belegart und des Nummernkreises (Button hinter „Typ") sind auch alle weiteren Kopfinformationen für eine Bearbeitung freigegeben.

Ein bestehender Beleg lässt sich auch ohne Kenntnis der Akte über die [globale Suche](oberflaeche.md#globale-suche) (**Strg+K**) anhand seiner Belegnummer finden.

In einem nächsten Schritt ist der Beleg mit Positionen zu befüllen. Es gibt folgende Möglichkeiten, um Positionen hinzuzufügen:

#### Beleg vorbereiten
- Gehe in einer Akte auf den Reiter oben „Finanzen".

- Gehe dort auf den Menüpunkt links „Belege".

- Klicke nun auf das Pluszeichen.

- Wähle den Typ aus (z.B. „Rechnung" für die Erstellung einer Rechnung).

- Wähle den verwendeten Nummernkreis aus. Beachte dabei, dass Rechnungsnummern nur einmalig verwendet werden können und automatisch erstellt werden. Bei einer Testrechnung solltest du also den „Testnummernkreis" anwählen, für eine „echte Rechnung" den „Standardnummernkreis".

- Zur automatischen Vergabe der Rechnungsnummer und Eröffnung der Möglichkeit, weitere Felder auszufüllen, klicke nun auf den Haken neben dem „Typ" der „Rechnung". Wird der Beleg gespeichert, ohne dass Belegart und Nummernkreis bestätigt wurden, erscheint ein Warnhinweis.

#### Position hinzufügen: manuell / vollständige händische Eingabe
- Im Reiter „Positionen" fügt man eine Rechnungsposition hinzu, indem man über das Pluszeichen eine frei eintragbare Position erstellt. Die Menge und der Preis können noch manuell angepasst werden.

#### Position hinzufügen: erfasste Zeiten abrechnen

Bevor eine Rechnung erstellt wird, erstellt man zunächst ein Zeiterfassungsprojekt und erfasst Zeiten (siehe Kapitel „Zeiterfassung").
- Im Reiter „Positionen" fügt man eine Rechnungsposition hinzu, indem man über das den Stoppuhr-Buton die zu übernehmenden Zeiten auswählt und auf „in Rechnung übernehmen" klickt. Pro Stundensatz werden Zeiten zu einer gemeinsamen Rechnungsposition zusammengefasst. Im Leistungsnachweis (der automatisch in das Rechnungsdokument aufgenommen werden kann) wird trotzdem ein detaillierter Nachweis der einzelnen Zeiten ersichtlich. Seine Darstellung wird in der Vorlage festgelegt, siehe [Platzhalter für Zeiterfassung](dokumentenmanagement/vorlagen.md#platzhalter-zeiterfassung).
- Nach der Übernahme fragt j-lawyer.org, ob der **Leistungszeitraum** des Belegs (Felder „Zeitraum") automatisch auf den frühesten und den spätesten Zeiterfassungseintrag gesetzt werden soll – bspw. „Soll der Leistungszeitraum auf 03.06.2026 - 20.06.2026 (frühester und spätester Zeiterfassungseintrag) gesetzt werden?". Berücksichtigt werden dabei alle mit dem Beleg verknüpften Zeiten, auch aus früheren Übernahmen. Bei Bestätigung werden vorhandene Werte überschrieben; übernommen wird der Zeitraum mit dem Speichern des Belegs. Stimmt der eingetragene Zeitraum bereits, entfällt die Abfrage.

#### Position hinzufügen: aus Gebührenrechner / Plugin
- Im Reiter „Positionen" oben auf das Symbol für „Positionen aus Rechnungsplugin übernehmen" klicken und einen Berechner auswählen, bspw. „Rechnung RVG Wertgebühren".

- Relevante Gebühreneingaben tätigen

- Button ganz unten nutzen: „als Rechnung". Daraufhin werden die Gebührenpositionen in den Beleg aufgenommen.

#### Belegdokument erstellen

Die verfügbaren Platzhalter für Belegvorlagen sind unter [Platzhalter für Belege / Rechnungen](dokumentenmanagement/vorlagen.md#platzhalter-fur-belege-rechnungen) dokumentiert.

- Im Reiter "Dokumente" eines Belegs klickt man auf „erstellen", wählt das gewünschte E-Rechnungs-Format und anschließend die gewünschte Rechnungsvorlage aus und geht auf „erstellen und öffnen". Hinweis: Bei der Auswahl des E-Rechnungs-Formates sollte „Elektronische Rechnung (an Unternehmen)" ausgewählt werden, wenn die Rechnung an Unternehmen oder Verbraucher gestellt wird.

- Soll der Leistungsnachweis über erfasste Zeiten nicht Teil der Rechnung sein, sondern ein eigenes Dokument, wird er im Reiter „Dokumente" neben „Leistungsnachweis" über „Erstellen" mit einer eigenen Vorlage erzeugt.

- Im nun geöffneten Rechnungsdokument kann jetzt das Layout angepasst werden. Inhaltliche Angaben, die auch im maschinenlesbaren Format enthalten sind (wie Rechnungssumme oder Rechnungsempfänger), sollten nicht mehr verändert werden.

- Nach einem speichern und schließen des Dokuments speichert man im j-lawyer das Popup des Rechnungsfensters und geht in der Akte auf Dokumente. Dort klickt man mit der rechten Maustaste auf das Rechnungsdokument und wählt aus „als pdf zur Akte speichern". Nun ist das Rechnungsdokument als pdf in der Akte.

- Auf das Rechnungsdokument als pdf klickt man nun mit einem Rechtsklick und wählt aus „@ als pdf versenden", um die Rechnung per E-Mail an den Mandanten zu senden.

### Belege einer Akte sortieren und filtern {#belege-filtern}

Im Sub-Tab „Belege“ der Akte (Tab „Finanzen“) lässt sich die Liste der Belege über der Belegliste einschränken und sortieren:

- **Textfilter**: Suchbegriff für Belegnummer, Bezeichnung, Empfänger oder Belegart. Die Liste wird bei der Eingabe gefiltert.
- **Statusfilter**:

| Auswahl | Angezeigte Belege |
|---------|-------------------|
| alle | alle Belege der Akte |
| offen (inkl. Mahnstufen) | offene Belege einschließlich aller Mahnstufen |
| überfällig | nicht bezahlte und nicht stornierte Belege, deren Fälligkeitsdatum überschritten ist |
| neu | Belege im Status „neu“ |
| bezahlt | bezahlte Belege |
| storniert | stornierte Belege |

- **Sortierung**: **Erstellt ↓** (Standard, neueste zuerst), **Erstellt ↑**, **Fällig ↓**, **Fällig ↑**, **Status** (bei gleichem Status nach Fälligkeit), **Belegnummer** und **Betrag ↓**

Ein Zähler zeigt, wie viele Belege angezeigt werden, bspw. „3 von 12 Belegen“. Sortierung und Statusfilter werden pro Benutzer gespeichert und beim Öffnen der nächsten Akte wieder angewendet.

!!! info "Hinweis"
    Gefilterte Belege werden nur ausgeblendet. Die Summen der Zahlungen, die Belegauswahl bei Buchungen im Aktenkonto und die Prüfung offener Belege beim Archivieren berücksichtigen weiterhin alle Belege der Akte.

### Elektronische Rechnungen ("E-Rechnung") {#e-rechnung}

j-lawyer.org kann Rechnungen sowohl im ZUGFeRD-Standard („Zentraler User Guide des Forums elektronische Rechnung Deutschland") als auch als Xrechnung erstellen und lesen.

ZUGFeRD kommt primär zwischen Unternehmen zum Einsatz und beinhaltet die Erstellung von PDF-Dokumenten mit einem eingebetteten „Datenschnipsel", welcher die Rechnung maschinell lesbar macht.

XRechnung wird primär für die Rechnungsstellung eines Unternehmens an einen öffentlichen Auftraggeber genutzt. Es handelt sich um ein XML-Dokument, das nur maschinell lesbar ist. In der Adressverwaltung sollte in diesen Fällen am Rechnungsempfänger eine sogenannte „Leitweg-ID" hinterlegt werden, welche den Rechnungsempfänger eindeutig kennzeichnet und ein automatisches „Routing" innerhalb der Behörden ermöglicht.

Die Rechnungserstellung findet – wie auch in den Version vor j-lawyer.org 3.0 – in der Akte im Tab „Finanzen", dort unter „Belege" statt. Nach Befüllen des Belegs wird ein Dokument generiert. Mit diesem letzten Schritt muss auch eine Entscheidung für eines der beiden obenstehenden Formate getroffen werden. Im Falle einer XRechnung wird direkt das XML-Dokument erstellt, im Fall von ZUGFeRD wird zunächst ein Dokument über das Vorlagensystem erstellt. Erst bei Konvertierung in ein PDF wird j-lawyer.org eine echte elektronische Rechnung in das PDF einbetten.

Die Struktur einer elektronischen Rechnung ist streng formalisiert. Insbesondere sind eigene Spaltenlayouts – bspw. den RVG-Faktor in separater Spalte – in den Standards nicht abbildbar.

Rechnungen, die durch j-lawyer.org generiert oder von außen empfangen und als Dokument zur Akte gespeichert worden sind, können entsprechend visualisiert werden. Im Dokumente-Tab der Akte wurden dazu verschiedene Viewer entwickelt und erweitert. So hat zum Beispiel der PDF-Viewer zusätzliche Tabs erhalten, welche einen Einblick in die Rohform der elektronischen Rechnung sowie deren Darstellung als HTML ermöglichen. Eine Rechnungskontrolle sollte niemals ausschließlich anhand eines PDFs durchgeführt werden, sondern immer die elektronische Rechnung mit einschließen. Technisch ist es möglich, dass beide – im selben Dokument vorhandenen – Daten abweichende Informationen enthalten. Eine solche Rechnung wäre zu hinterfragen.

![Abbildung 22](../images/j-lawyer-org-UserGuide-de-028.png)

### Rechnungsdokumente exportieren {#export}

Über **Finanzen → Rechnungsdokumente exportieren...** im Hauptmenü lassen sich die Dokumente aller Belege eines Zeitraums gesammelt in ein Verzeichnis exportieren, bspw. als Importordner für die Buchhaltungssoftware oder zur Übergabe an das Steuerbüro. Das Verzeichnis wird vom Client aus beschrieben. Es kann also ein lokaler Ordner oder ein Netzlaufwerk sein.

Berücksichtigt werden die Belege aller Akten, auf die der Benutzer Zugriff hat. Exportiert werden die mit dem Beleg verknüpften Dokumente, d. h. das Belegdokument und ggf. die separate elektronische Rechnung (XRechnung).

**Belege auswählen**

- **Zeitraum (Belegdatum)**: Vorgabe ist der aktuelle Monat. Zur Auswahl stehen außerdem *Vormonat*, *aktuelles Quartal*, *Vorquartal*, *aktuelles Jahr* und *Vorjahr*. Alternativ werden die Felder *von* und *bis* direkt befüllt, ein Doppelklick übernimmt das heutige Datum.
- **Belegart**, **Absender** und **Nummernkreis** schränken die Liste weiter ein.
- **Status**: Entwürfe sind standardmäßig ausgeschlossen. Alle übrigen Status (offen, offen - Mahnstufen, offen - nicht vollstreckbar, bezahlt, storniert) sind vorausgewählt. Mit *alle* bzw. *keine* lassen sich die Häkchen gesammelt setzen.

Die Vorschau zeigt je Beleg Belegnummer, Datum, Belegart, Absender, Empfänger, Akte, Netto- und Bruttobetrag, Status, die verknüpften Dokumente und das Format, in dem exportiert wird. Einzelne Belege können über das Häkchen in der ersten Spalte vom Export ausgenommen werden. Unter der Liste stehen die Anzahl der ausgewählten Belege und deren Netto- und Bruttosumme. Belege ohne Dokument sind mit „- kein Dokument -“ gekennzeichnet und werden nicht exportiert.

**Exportieren**

- **Ausgangsverzeichnis**: Zielordner des Exports. Er wird für den nächsten Export gemerkt. Existiert er nicht, bietet j-lawyer.org an, ihn anzulegen.
- **Format**:
    - *PDF (inkl. E-Rechnung)* (Standard): Belegdokumente werden wie beim Befehl „als PDF zur Akte speichern“ konvertiert. Bei umsatzwirksamen Belegarten wird dabei die [E-Rechnung](#e-rechnung) (ZUGFeRD) in das PDF eingebettet. XRechnungen (XML) und bereits vorhandene PDFs werden unverändert exportiert. Dokumente, die sich nicht in PDF umwandeln lassen, werden im Original exportiert und am Ende als Hinweis aufgeführt.
    - *Originalformat*: Die Dokumente werden so exportiert, wie sie in der Akte liegen.
- **Rechnungsliste als CSV** (Standard: an): Zusätzlich entsteht die Datei `Rechnungsliste_<von>_<bis>.csv` (UTF-8, Semikolon als Trennzeichen, deutsches Zahlenformat). Sie enthält je Datei Belegnummer, Belegdatum, Fälligkeit, Belegart, Absender, Empfänger, Aktenzeichen, Kurzrubrum, Bezeichnung, Netto, Brutto, Währung, Status, den Namen der exportierten Datei und eine Bemerkung (bspw. „PDF mit E-Rechnung“ oder „kein Dokument verknüpft“).

Die Dateinamen beginnen mit der Belegnummer, bspw. `RE-2026-0042_Rechnung Müller.pdf`, sofern der Dokumentname nicht ohnehin mit ihr beginnt. Liegt im Zielordner bereits eine Datei gleichen Namens, wird ` (2)`, ` (3)` usw. angehängt. Vorhandene Dateien werden also nie überschrieben.

Der Export läuft mit Fortschrittsanzeige und kann abgebrochen werden. Fehler bei einzelnen Belegen brechen den Export nicht ab. Zum Schluss fasst j-lawyer.org zusammen, wie viele Belege verarbeitet und wie viele Dateien exportiert wurden, und listet Belege ohne Dokument, Fehler und Hinweise auf. Auf Wunsch wird das Zielverzeichnis anschließend geöffnet.
