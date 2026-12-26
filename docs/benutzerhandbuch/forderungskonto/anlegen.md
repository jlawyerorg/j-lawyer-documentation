# Forderungskonto anlegen

Ein Forderungskonto gehört immer zu einer Akte. Es nimmt die Beteiligten der Forderung (Gläubiger und Schuldner), die einzelnen Forderungsbestandteile und alle Buchungen auf. Eine Akte kann mehrere Forderungskonten enthalten, bspw. wenn gegen verschiedene Schuldner unterschiedliche Forderungen bestehen.

## Neues Forderungskonto {#neu}

1. Akte öffnen und in den Reiter **Finanzen**, dort in den Bereich **Forderungskonto** wechseln.
2. Neben „Forderungskonten:“ auf den Button zum Hinzufügen klicken.
3. j-lawyer.org legt das Forderungskonto mit dem Namen „Forderungskonto in *Akte* (*Aktenzeichen*)“ an und öffnet es sofort.
4. Im Kopf des Dialogs **Name** und optional eine **Beschreibung** anpassen.
5. Im Reiter **Stammdaten** die Beteiligten erfassen (siehe unten), anschließend im Reiter **Positionen** die [Forderungen](forderungen.md) anlegen.
6. Mit **Speichern** übernehmen und schließen.

![Bereich Forderungskonto in der Akte mit dem Button zum Hinzufügen neben „Forderungskonten:“](../../images/forderungskonto-akte-karten.png)

!!! tip "Mit Assistent Ingo anlegen"
    Ingo kann ein Forderungskonto auch anhand der Unterlagen in der Akte anlegen und befüllen, siehe [Werkzeuge für Forderungskonten](../ki-assistent/agenten.md#tools-forderungskonten).

### Kopfbereich des Forderungskontos {#kopfbereich}

| Feld | Bedeutung |
|---|---|
| Name | Bezeichnung des Forderungskontos, wird auf der Karte in der Akte angezeigt |
| Beschreibung | Freitext, erscheint als Tooltip auf der Karte |
| Forderungen | Summe aller Forderungen und Kosten |
| Offen | Noch offener Betrag zum Stichtag |
| Stichtag | Datum, auf das Summen, Zinsen und Aufstellung berechnet werden (siehe [Salden & Aufstellung](aufstellung.md#stichtag)) |

Unter dem Kopfbereich zeigt die [Prozessleiste](index.md#prozess) die aktuelle Station der Forderung.

## Stammdaten: Gläubiger und Schuldner {#stammdaten}

Im Reiter **Stammdaten** werden die Beteiligten des Forderungskontos erfasst. Sie sind unabhängig von den Beteiligten der Akte, werden aber aus den Adressen gewählt. Gläubiger und Schuldner werden für das [gerichtliche Mahnverfahren](mahnverfahren.md) und die [Zwangsvollstreckung](zwangsvollstreckung.md) benötigt.

!!! warning "Ohne Beteiligte kein Mahnantrag"
    Ohne Gläubiger und Schuldner kann kein Mahnantrag erzeugt werden. Für reine Forderungsaufstellungen und das vorgerichtliche Mahnwesen sind die Stammdaten nicht zwingend erforderlich, aber empfehlenswert.

Die Tabelle der Beteiligten zeigt die Spalten **Rolle**, **Beteiligter**, **Verbraucher** und **Bezeichnung festgeschrieben**.

| Button | Funktion |
|---|---|
| Beteiligten hinzufügen | Öffnet den Dialog „Beteiligter des Forderungskontos“ |
| Bearbeiten | Ändert den markierten Beteiligten |
| Entfernen | Entfernt den markierten Beteiligten aus dem Forderungskonto |
| Aus Akte vorbelegen | Schlägt den Mandanten der Akte als Gläubiger und den Gegner als Schuldner vor |

**Aus Akte vorbelegen** ist nur für ein Forderungskonto ohne Beteiligte möglich. Es werden die Beteiligten der Akte in den Rollen *Mandant* und *Gegner* übernommen.

Unterhalb der Tabelle fasst ein Hinweis die Beteiligten zusammen, bspw. „1 Gläubiger, 2 Schuldner“. Mehrere Schuldner haften **gesamtschuldnerisch**, sofern eine Buchung nicht ausdrücklich einem einzelnen Schuldner zugewiesen wird.

### Dialog „Beteiligter des Forderungskontos“ {#beteiligter}

| Feld | Bedeutung |
|---|---|
| Rolle | *Gläubiger* oder *Schuldner* |
| Kontakt | Der Beteiligte aus den Adressen |
| Reihenfolge | Reihenfolge innerhalb der Rolle, bspw. für mehrere Antragsgegner im Mahnantrag |
| Verbraucher | Kennzeichnet den Beteiligten als Verbraucher. Für Verbraucher gilt: keine Pauschale nach § 288 Abs. 5 BGB, Verzugszinsen nach § 288 Abs. 1 BGB (5 Prozentpunkte über dem Basiszinssatz). |
| Prozessgericht | Nur für Schuldner: das Gericht, das bei Widerspruch das streitige Verfahren führt (§ 690 Abs. 1 Nr. 5 ZPO). Gerichtsart, Postleitzahl und Ort, siehe [Prozessgericht wählen](#prozessgericht). |
| Gesetzl. Vertreter | Nur auszufüllen, wenn die Partei nicht selbst handeln kann, bspw. eine GmbH (vertreten durch den Geschäftsführer). |

#### Prozessgericht wählen {#prozessgericht}

Im Mahnantrag wird das Prozessgericht nur mit Gerichtsart, Postleitzahl und Ort bezeichnet. Die Schaltfläche **aus der Liste der Amts- und Landgerichte wählen** öffnet den Dialog **Prozessgericht auswählen** mit einer mitgelieferten Liste aller Amts- und Landgerichte mit Postleitzahl, Ort, Bundesland und XJustiz-Kennung (Quelle: Orts- und Gerichtsverzeichnis der Justiz).

- Die **Suche** ist mit dem Ort des Schuldners vorbelegt. Gesucht wird in Name, Ort, Postleitzahl und Bundesland; mehrere Wörter müssen alle passen, bspw. „Landgericht Stuttgart“.
- **Übernehmen** setzt Gerichtsart, Postleitzahl und Ort. Beide Felder bleiben danach von Hand änderbar.

Die Liste ist unabhängig von den [Gerichtsstammdaten](einrichtung.md#gerichte) und enthält keine Mahngerichte. Die Postleitzahl ist die der Hausanschrift des Gerichts; eine Großempfänger-Postleitzahl der Postanschrift führt zur Monierung.

Als Gerichtsart stehen zur Verfügung: Amtsgericht (Zivilabteilung), Landgericht (Zivilkammer), Landgericht – Kammer für Handelssachen, Amtsgericht – Familiengericht und Sozialgericht.

!!! tip "Wohnraummiete und Wohnungseigentum"
    Für Ansprüche aus Wohnraummiete und Wohnungseigentum ist ausschließlich das Amtsgericht zuständig, in dessen Bezirk die Wohnung liegt (§ 29a ZPO, § 43 WEG). Die [Prüfung des Mahnantrags](mahnverfahren.md#antrag-pruefen) weist darauf hin, wenn das Prozessgericht kein Amtsgericht ist oder an einem anderen Ort als die Wohnung liegt.

#### Gesetzliche Vertreter {#gesetzliche-vertreter}

Die gesetzlichen Vertreter bilden eine **Vertretungskette** von außen nach innen mit bis zu sechs Stufen. Beispiel: Eine GmbH & Co. KG wird vertreten durch die Komplementär-GmbH, diese durch ihren Geschäftsführer.

- Vertreter werden mit „Vertreter aus den Adressen hinzufügen“ ergänzt; der Vertreter muss zuvor in den Adressen angelegt sein.
- Mit den Pfeil-Buttons wird die Reihenfolge in der Kette geändert.
- In der Spalte **Stellung / Funktion** wird die Funktion des Vertreters gewählt (bspw. Geschäftsführer). Die Mahngerichte akzeptieren nur Funktionen aus ihrem Verzeichnis. Eine frei eingetragene Funktion kann gespeichert werden, j-lawyer.org weist aber darauf hin, dass das Mahngericht sie beanstanden kann.
- Fehlt einem Vertreter die Stellung, kann kein Mahnantrag erzeugt werden.

!!! warning "Rechtsform von Unternehmen"
    Bei Unternehmen muss im Adressbuch die **Rechtsform** eingetragen sein, bspw. GmbH. Ohne sie hält das Mahngericht die Bezeichnung für unvollständig; die [Prüfung des Mahnantrags](mahnverfahren.md#antrag-pruefen) meldet dies als Fehler.

### Festgeschriebene Bezeichnung {#festgeschrieben}

Die Spalte **Bezeichnung festgeschrieben** zeigt, ob Name und Anschrift eines Beteiligten für dieses Forderungskonto eingefroren sind. Eine festgeschriebene Bezeichnung bleibt unverändert erhalten, auch wenn der Kontakt in den Adressen später geändert wird, und der Kontakt kann im Dialog nicht mehr gegen einen anderen getauscht werden. So bleibt nachvollziehbar, unter welcher Bezeichnung ein Beteiligter gegenüber einem Gericht aufgetreten ist. j-lawyer.org schreibt die Bezeichnungen aller Beteiligten automatisch fest, sobald ein [Mahnbescheidsantrag](mahnverfahren.md#eda-datei) erzeugt und in der Akte abgelegt wird.

## Einstellungen zur Tilgung {#tilgungsreihenfolge}

Im unteren Bereich der Stammdaten wird festgelegt, wie Zahlungen auf die Forderung verrechnet werden.

| Einstellung | Bedeutung |
|---|---|
| Tilgungsreihenfolge | Reihenfolge, in der Zahlungen auf Kosten, Zinsen und Hauptforderung angerechnet werden (siehe unten) |
| Überschuss | Umgang mit Zahlungen, die eine Position übersteigen: „nach §§ 366, 367 BGB weiterverteilen“ oder „auf die nächste Position vortragen“ |
| Anzahl Gläubiger (Nr. 1008 VV RVG) | Anzahl der Auftraggeber, aus der sich die Erhöhung der Verfahrensgebühr ergibt |
| Unterkonto von | Ordnet das Forderungskonto einem anderen Forderungskonto derselben Akte unter. Ein Unterkonto wird in der [Forderungsaufstellung](aufstellung.md#forderungsaufstellung) des übergeordneten Kontos gesondert mit ausgewiesen, wenn dort „Unterkonten einbeziehen“ gewählt ist. Standard: „- keines (eigenständiges Konto) -“ |
| Verbraucherdarlehen (§ 497 Abs. 3 BGB) | Kennzeichnet die Forderung als Verbraucherdarlehen und stellt die Tilgungsreihenfolge entsprechend um |
| Vertrag vom | Nur bei Verbraucherdarlehen: Tag des Vertragsschlusses. Der Mahnbescheidsantrag muss ihn angeben (§ 690 Abs. 1 Nr. 3 ZPO). |
| anfänglicher effektiver Jahreszins | Nur bei Verbraucherdarlehen: der effektive Jahreszins laut Vertrag, ebenfalls Pflichtangabe im Antrag |

!!! warning "Verbraucherdarlehen im Mahnverfahren"
    Liegt der effektive Jahreszins eines Verbraucherdarlehens mehr als 12 Prozentpunkte über dem Basiszinssatz bei Vertragsschluss, findet das Mahnverfahren nicht statt (§ 688 Abs. 2 Nr. 1 ZPO); der Anspruch ist im Klageweg geltend zu machen. Außerdem dürfen die Verzugszinsen höchstens 5 Prozentpunkte über dem Basiszinssatz liegen (§ 497 Abs. 1 BGB). Die [Prüfung des Mahnantrags](mahnverfahren.md#antrag-pruefen) meldet beides als Fehler.

| Tilgungsreihenfolge | Verrechnung |
|---|---|
| gesetzlich (§§ 366, 367 BGB) | Kosten, dann Zinsen, dann Hauptforderung (Standard) |
| Verbraucherdarlehen (§ 497 Abs. 3 BGB) | Kosten der Rechtsverfolgung, dann Hauptforderung, dann Verzugszinsen |
| gezielte Tilgung | Eine bestimmte Position wird vorrangig getilgt (§ 366 Abs. 1 BGB) |
| auf einen Schuldner | Die Zahlung wird nur auf Positionen eines einzelnen Schuldners verrechnet |
| manuell | Die Verteilung wird von Hand festgelegt |

Die gewählte Tilgungsreihenfolge wird bei der automatischen Verbuchung von Zahlungen angewendet, bspw. bei Zahlungen eines [Drittschuldners](zwangsvollstreckung.md#drittschuldner). Weicht sie von der gesetzlichen Reihenfolge ab, vermerkt j-lawyer.org dies in der Buchung. Wie Zahlungen im Reiter *Buchungen* verteilt werden, beschreibt [Buchungen & Zahlungen](buchungen.md#zahlungsverteilung).

## Forderungskonto löschen {#loeschen}

Ein Forderungskonto wird über den Löschen-Button auf seiner Karte in der Akte entfernt. Das Löschen kann nicht rückgängig gemacht werden. Dokumente, die aus dem Forderungskonto heraus erzeugt wurden (Mahnschreiben, Mahnanträge, Formulare), bleiben in der Akte erhalten.
