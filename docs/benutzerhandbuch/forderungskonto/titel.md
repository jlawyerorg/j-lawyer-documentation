# Titel

Die Zwangsvollstreckung setzt einen **vollstreckbaren Titel** voraus, der mit der **Vollstreckungsklausel** versehen und dem Schuldner **zugestellt** ist (§§ 704, 724, 750 ZPO). Im Reiter **Titel** des Forderungskontos werden die Titel erfasst, die für die Forderung vorliegen. j-lawyer.org prüft, ob die Vollstreckungsvoraussetzungen vollständig sind, und überwacht die Verjährung des titulierten Anspruchs.

!!! abstract "Auf einen Blick"
    - **Voraussetzungen:** Ein Titel liegt vor, bspw. aus dem [gerichtlichen Mahnverfahren](mahnverfahren.md) (Vollstreckungsbescheid, [vorbelegt aus der Mahnsache](#aus-vollstreckungsbescheid)) oder aus einem Klageverfahren (Urteil).
    - **Ergebnis:** Titel mit Klausel und Zustellung im Forderungskonto, Wiedervorlage vor Ablauf der Verjährung.
    - **Prozessleiste:** Station **Tituliert**, sobald ein Titel erfasst ist.
    - **Nächster Schritt:** [Zwangsvollstreckung](zwangsvollstreckung.md).

## Titel erfassen {#titel-erfassen}

1. Forderungskonto öffnen und in den Reiter **Titel** wechseln.
2. Auf **Titel erfassen** klicken.
3. Die Angaben zum Titel eintragen (siehe unten) und **Speichern**.

| Feld | Bedeutung |
|---|---|
| Titelart | Art des Titels (siehe unten) |
| Erlassende Stelle | Gericht, Notar oder Behörde, die den Titel erlassen hat |
| Aktenzeichen | Aktenzeichen des Titels |
| Erlassdatum | Ausstellungsdatum des Titels |
| Rechtskraft am | Tag der Rechtskraft; ab hier läuft die 30-jährige Verjährung (§ 201 BGB). Leer lassen, wenn unbekannt; dann wird vorläufig ab Erlass gerechnet. |
| Vollstreckbare Ausfertigung | Datum der Vollstreckungsklausel (§ 724 ZPO); beim Vollstreckungsbescheid nur bei Rechtsnachfolge nötig |
| Zustellung an Schuldner | Datum der Zustellung des Titels an den Schuldner (§ 750 Abs. 1 ZPO) |
| Gegenstand | Was tituliert ist, als Freitext |
| Wiedervorlage (Tage vorher) | Wie viele Tage vor Ablauf der Verjährung die Wiedervorlage eingetragen wird (Standard: 90) |
| Titulierte Positionen | Die Positionen des Forderungskontos, die der Titel erfasst. Sie bestimmen, was in der Forderungsaufstellung der [Vollstreckungsformulare](zwangsvollstreckung.md#formulare) (Anlagen 6 bis 8) als tituliert ausgewiesen wird. |

![Reiter Titel mit zwei Titeln und geöffnetem Dialog: beim Kostenfestsetzungsbeschluss fehlen noch Klausel und Zustellung](../../images/forderungskonto-titel.png)

Als **Titelarten** stehen zur Verfügung:

- Vollstreckungsbescheid
- Urteil
- Kostenfestsetzungsbeschluss
- Prozessvergleich
- notarielle Urkunde
- Anerkenntnis
- sonstiger Titel

## Titel aus dem Vollstreckungsbescheid {#aus-vollstreckungsbescheid}

Ist im [Mahnverfahren](mahnverfahren.md) der Vollstreckungsbescheid erlassen, muss er nicht von Hand erfasst werden. j-lawyer.org legt den Titel vorbelegt aus der Mahnsache an:

- **beim Einlesen der Gerichtsnachricht:** Meldet das Mahngericht den Erlass des Vollstreckungsbescheids, fragt j-lawyer.org „Soll er jetzt als Titel erfasst werden? Die Angaben werden aus der Mahnsache vorbelegt.“
- **über die Schaltfläche Titel...** im Reiter **Mahnverfahren**, sobald der Vollstreckungsbescheid erlassen ist.

Der Titeldialog öffnet sich im Reiter **Titel** mit Titelart *Vollstreckungsbescheid*, dem Mahngericht als erlassender Stelle, dessen Aktenzeichen sowie Erlass- und Zustelldatum aus der Mahnsache. Als titulierte Positionen sind alle Positionen außer den Kosten der Zwangsvollstreckung vorgeschlagen, denn welche Positionen der Antrag enthielt, wird an der Mahnsache nicht gespeichert; die Auswahl ist zu prüfen. Gespeichert wird erst mit **Speichern**.

Je Mahnsache wird höchstens ein Titel erfasst. Ist er bereits angelegt, öffnet **Titel...** den gespeicherten Titel.

## Vollstreckungsvoraussetzungen {#voraussetzungen}

Während der Eingabe zeigt der Dialog, ob alle Voraussetzungen erfüllt sind:

- „Vollstreckungsvoraussetzungen vollständig (Titel, Klausel, Zustellung).“
- Beim Vollstreckungsbescheid: „Vollstreckungsvoraussetzungen vollständig (Titel, Zustellung; eine Klausel braucht der Vollstreckungsbescheid nur bei Rechtsnachfolge, § 796 Abs. 1 ZPO).“
- „Es fehlt noch: … – ohne diese Angaben ist eine Zwangsvollstreckung nicht zulässig.“

Ein Titel kann auch unvollständig gespeichert werden, bspw. wenn die vollstreckbare Ausfertigung noch aussteht. Die fehlenden Angaben werden nachgetragen, sobald sie vorliegen.

Die Tabelle im Reiter zeigt alle Titel mit **Titelart**, **Erlassende Stelle**, **Aktenzeichen**, **Erlass**, **Klausel**, **Zustellung**, **Verjährung** und **Status**. Der Status lautet „vollstreckbar“ oder „es fehlt: …“. Ein Hinweis über der Tabelle fasst zusammen, ob die Titel vollständig sind:

- Ohne Titel: „Für dieses Forderungskonto ist kein Titel erfasst. … Ohne Titel, Klausel und Zustellung ist keine Zwangsvollstreckung möglich.“
- Bei unvollständigen Titeln: „… Titel unvollständig – aus diesen kann nicht vollstreckt werden.“

Unvollständige Titel erscheinen auch in der Statuszeile der [Karte in der Akte](index.md#akte) als „Titel unvollständig“.

!!! info "Auswirkung auf die Zwangsvollstreckung"
    Beim Anlegen einer [Vollstreckungsmaßnahme](zwangsvollstreckung.md#massnahme-anlegen) wird der Titel gewählt, aus dem vollstreckt wird. Fehlen Klausel oder Zustellung, bietet j-lawyer.org die Maßnahmen, die einen Titel erfordern, nicht an und nennt den Grund.

## Verjährung {#verjaehrung}

Rechtskräftig festgestellte Ansprüche und Ansprüche aus vollstreckbaren Titeln verjähren in **30 Jahren** (§ 197 Abs. 1 Nr. 3, 4 BGB). Die Frist beginnt mit der Rechtskraft der Entscheidung bzw. der Errichtung des Titels (§ 201 BGB). j-lawyer.org zeigt das Verjährungsdatum im Dialog als „Verjährung des Titels: *Datum*“ an und rechnet:

| Titel | Beginn der Verjährung |
|---|---|
| Vollstreckungsbescheid, Urteil, Kostenfestsetzungsbeschluss, Anerkenntnis, sonstiger Titel | Datum **Rechtskraft am**. Fehlt es, wird vorläufig ab Erlass gerechnet und der Dialog bittet, das Datum der Rechtskraft zu erfassen. |
| Prozessvergleich, notarielle Urkunde | Erlassdatum (Errichtung des Titels) |

Beim Speichern wird eine **Wiedervorlage** zur Verjährung in der Akte eingetragen, die festgelegte Anzahl von Tagen vor dem Verjährungsdatum. Ändert sich das Erlass- oder Rechtskraftdatum, wird die Wiedervorlage angepasst. Wird der Titel entfernt, wird auch die Wiedervorlage zur Verjährung entfernt.

Das nächste Verjährungsdatum erscheint in der Statuszeile der Karte in der Akte („Verjährung *Datum*“).

!!! warning "Wiederkehrende Leistungen"
    Für künftig fällig werdende, regelmäßig wiederkehrende Leistungen gilt statt 30 Jahren die regelmäßige Verjährung von drei Jahren (§ 197 Abs. 2 i. V. m. §§ 195, 199 BGB). Erfasst der Titel eine *laufende monatliche Hauptforderung*, weist der Dialog darauf hin. Diese Fristen werden nicht automatisch berechnet; die Wiedervorlage sollte geprüft und ggf. angepasst werden.

!!! tip "Titel aller Akten"
    Titel, aus denen länger nicht vollstreckt wurde oder die bald verjähren, zeigt die [Titelübersicht über alle Akten](alle-akten.md#titel).

## Titel bearbeiten und entfernen {#bearbeiten}

- **Bearbeiten** öffnet den markierten Titel, bspw. um das Datum der Zustellung nachzutragen.
- **Entfernen** löscht den markierten Titel nach einer Rückfrage. Die Wiedervorlage zur Verjährung wird mit entfernt.
