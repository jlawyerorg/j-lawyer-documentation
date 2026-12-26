# Forderungen und Vollstreckung über alle Akten

Forderungskonten werden in der jeweiligen Akte geführt. Für den Überblick über den gesamten Bestand gibt es das Fenster **Forderungen und Vollstreckung**. Es wird über das Menü **Finanzen → Forderungen und Vollstreckung** geöffnet und zeigt in vier Reitern alle Forderungskonten, gerichtlichen Mahnverfahren, Vollstreckungsmaßnahmen und Titel.

!!! abstract "Typische Fragen"
    - [Welcher Vollstreckungsbescheid kann beantragt werden?](#vb-faellig)
    - [Welche Titel liegen brach?](#titel-brach)
    - [Was ist für einen Mandanten offen?](#offen-mandant)

## Gemeinsame Funktionen {#funktionen}

- **Berechtigungen:** Jede Liste zeigt nur Akten, auf die der angemeldete Benutzer Zugriff hat.
- **Archivierte Akten** werden in allen Reitern nur mit **auch archivierte Akten** angezeigt. Das gilt auch für laufende Mahnverfahren mit offenen oder überfälligen Fristen.
- **Aktualisieren** wendet die Filter an und lädt die Liste neu.
- **Sortieren:** Ein Klick auf eine Spaltenüberschrift sortiert die Liste.
- **Akte öffnen** zeigt die Akte im Hauptfenster.
- **Doppelklick** auf eine Zeile öffnet das Forderungskonto direkt im passenden Reiter. Nach dem Schließen wird die Liste neu geladen.
- **CSV exportieren** speichert die Liste als CSV-Datei (Semikolon als Trennzeichen, UTF-8).

## Saldenliste {#saldenliste}

Die Saldenliste zeigt jedes Forderungskonto mit Gläubiger, Schuldner, Anwalt, **Stand**, Hauptforderung, Zinsen, Kosten, **Offen gesamt**, Titulierung und frühester Verjährung. Unter der Liste steht die Summe über alle angezeigten Konten.

| Filter | Bedeutung |
|---|---|
| Gläubiger, Schuldner | Name des Beteiligten |
| Akte | Aktenzeichen oder Bezeichnung der Akte |
| Anwalt | Anwalt der Akte |
| Stand | Station im [Prozess](index.md#prozess): offen, gemahnt, Mahnbescheid, tituliert, Vollstreckung oder erledigt |
| offen ab (EUR) | Mindestbetrag der offenen Forderung |
| nur titulierte | nur Konten, für die ein Titel vorliegt |
| Stichtag | Tag, auf den die Beträge berechnet werden; leer = heute |

!!! info "Stand und Stichtag"
    Der Stichtag gilt nur für die Beträge. Der Stand zeigt immer, wo die Forderung heute steht.

## Mahnverfahren {#mahnverfahren}

Der Reiter zeigt die [gerichtlichen Mahnverfahren](mahnverfahren.md) mit Mahngericht, Geschäftsnummer, Status, Betrag und nächster offener Frist. Die dringendste Frist steht oben.

| Filter | Bedeutung |
|---|---|
| Status | Status des Verfahrens |
| Mahngericht | Teil des Namens des Mahngerichts |
| Anwalt | Anwalt der Akte |
| Widerspruchsfrist abgelaufen, VB noch nicht beantragt | Verfahren, in denen der Vollstreckungsbescheid beantragt werden kann |
| nur überfällige Fristen | Verfahren mit versäumter Frist |
| auch abgeschlossene Verfahren | bezieht abgeschlossene Verfahren ein |
| auch archivierte Akten | bezieht Verfahren archivierter Akten ein |

- **Mahnverfahren öffnen** öffnet das Forderungskonto im Reiter *Mahnverfahren* mit dem gewählten Verfahren.
- **Vollstreckungsbescheid beantragen** startet dort sofort den [Antrag auf Vollstreckungsbescheid](mahnverfahren.md#vollstreckungsbescheid), mit denselben Rückfragen und Prüfungen wie im Forderungskonto. Die Schaltfläche ist nur aktiv, wenn der Mahnbescheid zugestellt ist.

## Vollstreckungsmaßnahmen {#massnahmen}

Der Reiter zeigt die [Vollstreckungsmaßnahmen](zwangsvollstreckung.md) mit Titel, Maßnahmeart, Auftrags- und Versanddatum, Status, Ergebnis und offenem Betrag des Forderungskontos. Die jüngste Maßnahme steht oben.

| Filter | Bedeutung |
|---|---|
| Maßnahme | [Maßnahmeart](zwangsvollstreckung.md#massnahmearten) |
| Ergebnis | [Ergebnis](zwangsvollstreckung.md#ergebnis) der Maßnahme |
| nur offene | Maßnahmen ohne abschließendes Ergebnis (offen oder einstweilen eingestellt) |
| Schuldner, Anwalt | Name des Schuldners, Anwalt der Akte |
| beauftragt von / bis | Zeitraum der Beauftragung |

**Maßnahme öffnen** öffnet das Forderungskonto im Reiter *Zwangsvollstreckung* mit der gewählten Maßnahme.

## Titel {#titel}

Der Reiter zeigt die [Titel](titel.md) mit Vollstreckbarkeit, Verjährung, letzter Maßnahme, Anzahl der Maßnahmen und offenem Betrag des Forderungskontos. Die früheste Verjährung steht oben.

| Filter | Bedeutung |
|---|---|
| Schuldner, Anwalt | Name des Schuldners, Anwalt der Akte |
| nur mit offenem Betrag | blendet Titel ausgeglichener Konten aus |
| ohne Maßnahme seit … Monaten | Titel, aus denen seit dieser Zeit oder noch nie vollstreckt wurde (vorbelegt: 12 Monate) |
| Verjährung bis | Titel, die bis zu diesem Tag verjähren |

- **Titel öffnen** öffnet das Forderungskonto im Reiter *Titel* mit dem gewählten Titel.
- **Maßnahme anlegen** öffnet den Dialog für eine [neue Vollstreckungsmaßnahme](zwangsvollstreckung.md#massnahme-anlegen), in dem der Titel bereits ausgewählt ist.

!!! info "Spalte „offen (Konto)“"
    Bei Maßnahmen und Titeln wird der heute offene Gesamtbetrag des Forderungskontos angezeigt. Erfasst ein Titel nur einen Teil der Positionen, kann der daraus vollstreckbare Betrag kleiner sein. Er ergibt sich aus der Forderungsaufstellung der [Vollstreckungsformulare](zwangsvollstreckung.md#formulare).

## Typische Fragen {#fragen}

### Welcher Vollstreckungsbescheid kann beantragt werden? {#vb-faellig}

Im Reiter **Mahnverfahren** den Filter **Widerspruchsfrist abgelaufen, VB noch nicht beantragt** setzen und **Aktualisieren** klicken. Die Frist wird aus dem Zustelldatum berechnet und stimmt daher auch, wenn keine Wiedervorlage vorhanden ist.

### Welche Titel liegen brach? {#titel-brach}

Im Reiter **Titel** die Filter **ohne Maßnahme seit** und **nur mit offenem Betrag** setzen. Aus einem gefundenen Titel lässt sich mit **Maßnahme anlegen** direkt vollstrecken.

### Was ist für einen Mandanten offen? {#offen-mandant}

In der **Saldenliste** den Namen unter **Gläubiger** eintragen. Die Summenzeile nennt den offenen Gesamtbetrag.
