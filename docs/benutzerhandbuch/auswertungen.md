# Auswertungen {#auswertungen}

Über die Hauptnavigation am linken Bildschirmrand gelangt man zum Modul „Auswertungen". Hier stehen verschiedene Reporte zur Verfügung, die nach Kategorien gruppiert sind.

## Berechtigungen {#berechtigungen}

Zum Ausführen von Auswertungen sind Berechtigungen notwendig. Diese können in der Nutzerverwaltung gepflegt werden. Es wird unterschieden zwischen:

- **Allgemeine Auswertungen**: Für alle Nutzer mit Auswertungsberechtigung zugänglich
- **Vertrauliche Auswertungen**: Erfordern eine zusätzliche Berechtigung. Vertrauliche Auswertungen können mitarbeiterbezogene oder umsatzbezogene Daten beinhalten.

In der Übersicht sind vertrauliche Auswertungen mit dem Hinweis „vertraulich" und einem Schloss gekennzeichnet. Fehlt dem Nutzer die Berechtigung, wird die Auswertung blass dargestellt und lässt sich nicht öffnen.

### Berechtigung je Auswertung festlegen {#berechtigung-je-auswertung}

Welche Auswertungen vertraulich sind, können Administratoren für die eigene Kanzlei festlegen. So lassen sich bspw. die kanzleiweiten Rechnungsauswertungen auf die Kanzleileitung beschränken, während angestellte Anwältinnen und Anwälte weiterhin [Meine Auswertungen](#meine-auswertungen) nutzen.

1. **Einstellungen** → **Auswertungen** öffnen
2. Im Tab **Berechtigungen** in der Spalte **Berechtigung** je Auswertung „allgemein" oder „vertraulich" wählen
3. Mit **Speichern** übernehmen

Die Spalte **Standard** zeigt die Voreinstellung. **auf Standard zurücksetzen** stellt sie für alle Auswertungen wieder her. Ohne eigene Festlegung gelten die Angaben in den Tabellen unter [Verfügbare Reporte](#reporte).

!!! warning "Kein Schutz der Aktendaten"
    Die Einstellung beschränkt nur die Auswertungen. Wer Zugriff auf eine Akte hat, sieht deren Rechnungen, Aktenkonto und Zeiten weiterhin in der Akte selbst. Vertrauliche Akten werden über Gruppenberechtigungen geschützt.

## Bedienung {#bedienung}

### Report ausführen

Die Übersicht zeigt alle Reporte als Kacheln, gruppiert nach Kategorien. Ein Klick auf eine Kachel öffnet den Report in einem eigenen Tab und führt ihn sofort aus. Die Ergebnisse werden als Tabelle und/oder Diagramm angezeigt.

- **Suchen**: Das Suchfeld filtert die Kacheln bereits während der Eingabe nach Name, Beschreibung und Kategorie.
- **Zuletzt genutzt**: Die fünf zuletzt geöffneten Reporte stehen ganz oben. Die Liste wird pro Nutzer gespeichert und gilt an jedem Arbeitsplatz.

### Zeitraum filtern

Die meisten Reporte lassen sich nach einem Zeitraum filtern. Über die Kalender-Buttons können Start- und Enddatum angepasst werden. Die Bezeichnung des Datumsbezugs (z.B. „fällig", „erstellt") wird am jeweiligen Report angezeigt. Nach Änderung des Zeitraums kann der Report über den **Aktualisieren-Button** neu geladen werden.

### Ergebnisse

Die Ergebnisse werden in zwei Bereichen dargestellt:

- **Diagramme**: Grafische Darstellung der Daten als Balkendiagramm
- **Tabellen**: Tabellarische Darstellung mit sortierbaren Spalten. Bei Reporte mit Summenzeilen werden diese am Ende der Tabelle angezeigt.

### Daten exportieren

Tabellen können per Klick auf den **Export-Button** (Tabellensymbol) als Tabellendokument exportiert werden. Je nach konfigurierter Textverarbeitung wird eine XLSX-Datei (Microsoft Office) oder ODS-Datei (LibreOffice) erzeugt. Die Datei wird automatisch geöffnet.

### Zur Akte navigieren

Bei Reporte mit Aktenbezug kann per **Rechtsklick** auf eine Tabellenzeile direkt zur zugehörigen Akte navigiert werden (Kontextmenü → „Zur Akte wechseln").

## Aktenhistorie {#aktenhistorie}

Unter **Auswertungen** → **Aktenhistorie** steht außerdem eine aktenübergreifende Recherche in der Historie aller Akten zur Verfügung, mit Filtern nach Zeitraum, Nutzer, Akte und Text sowie einem Aktivitätsdiagramm. Sie ist unter [Aktenübergreifende Historie](aktenverwaltung/historie.md#aktenuebergreifende-historie) beschrieben.

## Verfügbare Reporte {#reporte}

Die Spalte „Vertraulich" gibt die Voreinstellung an. Administratoren können sie [je Auswertung ändern](#berechtigung-je-auswertung).

### Meine Auswertungen {#meine-auswertungen}

Diese Reporte zeigen nur eigene Zahlen. Rechnungen, Einnahmen und Akten werden berücksichtigt, wenn der angemeldete Nutzer in der Akte als **Anwalt** eingetragen ist.

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Meine Rechnungen / Belege** | Rechnungen und Belege der eigenen Akten mit Summen nach Belegart und Status, filterbar nach Erstellungsdatum | Nein |
| **Meine offenen Rechnungen** | Offene Rechnungen der eigenen Akten mit Summen nach Belegart und Status sowie Diagramm nach Fälligkeit, filterbar nach Fälligkeitsdatum | Nein |
| **Meine Einnahmen** | Einnahmen, Ausgaben und Ergebnis pro Monat und Jahr sowie Ergebnis pro Akte, basierend auf den Aktenkonten der eigenen Akten, filterbar nach Buchungsdatum | Nein |
| **Meine Akten** | Neue eigene Akten pro Monat und Jahr sowie nach Sachgebiet, mit Liste der Akten, filterbar nach Erstellungsdatum der Akte | Nein |
| **Meine gebuchten Zeiten (Zeitraum)** | Eigene gebuchte Zeiten, gruppiert nach Monat/Jahr (bis Version 3.5: „Meine gebuchten Zeiten") | Nein |
| **Meine gebuchten Zeiten (heute)** | Eigene gebuchte Zeiten eines Tages mit Lücken, siehe [Tagesübersicht der eigenen Zeiten](#zeiten-heute) | Nein |

!!! note "Wechsel des Anwalts"
    Maßgeblich ist der aktuell eingetragene Anwalt. Wird eine Akte einem anderen Anwalt zugeordnet, erscheinen auch ihre früheren Rechnungen und Einnahmen in dessen Auswertungen. Akten ohne Anwalt erscheinen in keiner persönlichen Auswertung.

#### Tagesübersicht der eigenen Zeiten {#zeiten-heute}

Der Report **Meine gebuchten Zeiten (heute)** zeigt alle eigenen Buchungen eines Tages. Damit lässt sich bspw. am Ende des Arbeitstages prüfen, ob eine Tätigkeit noch nicht erfasst wurde.

Vorbelegt ist der aktuelle Tag. Für einen anderen Tag wird das Startdatum geändert und der Report aktualisiert. Ausgewertet wird immer genau ein Tag, das Enddatum im Desktop-Client hat keine Wirkung. In der Web-Oberfläche gibt es nur ein Datumsfeld.

| Bereich | Inhalt |
|---------|--------|
| **Stundenraster** (Diagramm) | Ein Balken pro Stunde mit den gebuchten Minuten je Akte; nicht gebuchte Minuten sind grau. Gezeigt werden die Stunden von 7 bis 19 Uhr, bei früheren oder späteren Buchungen entsprechend mehr. |
| **Tätigkeiten** | Alle Buchungen in zeitlicher Reihenfolge mit Beginn, Ende, Lücke zur vorherigen Buchung, Minuten, Minuten in Taktung, Akte, Projekt, Stundensatz, Beschreibung und Betrag |
| **Tagesübersicht** | Erste und letzte Buchung, Summe der Minuten und der Lücken sowie die Abdeckung in Prozent, d. h. der gebuchte Anteil der Zeit zwischen erster und letzter Buchung |
| **pro Akte** | Anzahl der Buchungen, Minuten und Umsatz (netto) je Akte |

Eine noch laufende Zeiterfassung wird bis zum aktuellen Zeitpunkt mitgezählt und in der Spalte „bis" mit „läuft" gekennzeichnet.

### Finanzen: Rechnungen {#finanzen-rechnungen}

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Offene Rechnungen** | Alle offenen Rechnungen, filterbar nach Fälligkeitsdatum | Nein |
| **Fällige Rechnungen** | Alle überfälligen Rechnungen, filterbar nach Fälligkeitsdatum | Nein |
| **Rechnungsentwürfe** | Alle Rechnungen im Entwurfsstatus, filterbar nach Erstellungsdatum | Nein |
| **Akten ohne Rechnung** | Alle Akten ohne umsatzrelevante Rechnungen, filterbar nach Erstellungsdatum der Akte | Nein |
| **Alle Rechnungen / Belege** | Alle Rechnungen und Belege unabhängig von Belegart, Status oder Erstellungsdatum | Nein |

### Finanzen: Zahlungen {#finanzen-zahlungen}

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Alle Zahlungen** | Alle Zahlungen unabhängig von Status oder Erstellungsdatum | Nein |

### Finanzen: Controlling {#finanzen-controlling}

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Umsatz pro Kunde / Kundin** | Umsätze pro Kunde/Kundin, basierend auf bezahlten Rechnungen, filterbar nach Fälligkeitsdatum | Ja |
| **Aktenkonto – Buchungen** | Alle Buchungen in Aktenkonten in einem bestimmten Zeitraum, filterbar nach Buchungsdatum | Ja |
| **Akten mit nicht ausgeglichenem Fremdgeld** | Akten mit nicht ausgeglichenem Fremdgeld, filterbar nach Erstellungsdatum der Akte | Nein |
| **Ergebnis pro Akte** | Betriebswirtschaftliches Ergebnis pro Akte basierend auf Aktenkonten, filterbar nach Erstellungsdatum der Akte | Ja |

### Zeiterfassung {#zeiterfassung}

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Offene Zeiterfassungsprojekte (Übersicht)** | Alle offenen Zeiterfassungsprojekte, sortiert nach letzter Buchung | Nein |
| **Offene Zeiterfassungsprojekte (Buchungen)** | Alle offenen Zeiterfassungsprojekte mit deren Buchungen, gruppiert nach Projekt | Nein |
| **Gebuchte Zeiten pro Mitarbeiter** | Werte aller gebuchten Zeiten, gruppiert nach Person und Monat/Jahr | Ja |
| **Mitarbeiterreport** | Aktenaktivitäten einer Person basierend auf der Aktenhistorie, gestaffelt nach Kalendertagen. Der Report dient zur Orientierung und ersetzt keine detaillierte Mitarbeiter-Zeiterfassung. | Ja |

### Unternehmensentwicklung {#unternehmensentwicklung}

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Akten pro Monat** | Aktenaufkommen pro Monat für einen ausgewählten Zeitraum (tabellarisch und grafisch) | Ja |
| **Akten pro Jahr** | Aktenaufkommen pro Jahr (tabellarisch und grafisch) | Nein |

### Systemwartung {#systemwartung}

| Report | Beschreibung | Vertraulich |
|--------|-------------|:-----------:|
| **Akten nach Größe / Speicherbelegung** | Die 500 größten Akten nach Speicherbelegung | Nein |
| **Akten ohne Zugriffsbeschränkungen** | Alle Akten, für die keine Zugriffsbeschränkungen konfiguriert sind | Nein |
