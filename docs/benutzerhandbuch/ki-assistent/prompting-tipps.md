# Prompting-Tipps {#prompting-tipps}

Wie gut Assistent Ingo eine Aufgabe erledigt, hängt wesentlich von der Formulierung des Prompts ab. Diese Seite sammelt typische Probleme aus der Praxis und zeigt, wie sie sich durch eine Ergänzung im Prompt lösen lassen. Die Tipps gelten für frei eingegebene Anfragen ebenso wie für [eigene Prompts](eigene-prompts.md) und [zeitgesteuerte Prompts](zeitgesteuerte-prompts.md).

## Ingo verwendet ein falsches Datum {#falsches-datum}

**Problem:** Ingo legt bspw. eine Wiedervorlage „in 7 Tagen" für einen Tag in der Vergangenheit an, sucht Fristen im falschen Zeitraum oder datiert ein Schreiben falsch.

**Ursache:** Ein KI-Modell kennt das heutige Datum nicht von sich aus. Fehlt die Angabe, rät es unter Umständen ein Datum, oft aus der Zeit, aus der seine Trainingsdaten stammen. Betroffen sind vor allem relative Angaben wie „heute", „nächste Woche" oder „in 14 Tagen".

**Lösung:** Fordern Sie Ingo im Prompt ausdrücklich auf, zuerst das aktuelle Datum zu ermitteln:

> Ermittle zuerst das aktuelle Datum. Erstelle dann in dieser Akte eine Wiedervorlage in 7 Tagen mit dem Grund „Rückmeldung Mandant prüfen".

Ingo ruft das Datum dann mit dem Werkzeug [`get_current_date_time`](agenten.md#tools-system) ab. Das setzt einen Prompt der Funktion **chat**, ein agentenfähiges Modell und die Berechtigung **KI-Agentenfunktionen** voraus (siehe [Agentische KI](agenten.md)). Bei zeitgesteuerten Prompts muss das Werkzeug außerdem [freigegeben](zeitgesteuerte-prompts.md#werkzeuge) sein; bei neuen Zeitplänen ist es vorausgewählt.

**Ohne Werkzeuge**, bspw. bei der Funktion **generate**, kann Ingo das Datum nicht selbst ermitteln. Verwenden Sie in diesem Fall in einem eigenen Prompt den [Platzhalter](eigene-prompts.md#platzhalter-in-prompts) `{{KURZDATUM}}` (bzw. `{{LANGDATUM}}` mit Wochentag). Er wird beim Aufruf des Prompts durch das aktuelle Datum ersetzt:

> Heute ist der {{KURZDATUM}}. Entwirf ein Schreiben an den Gegner und setze eine Zahlungsfrist von 14 Tagen. Nenne das konkrete Datum des Fristablaufs.

In einer frei eingetippten Anfrage werden Platzhalter nicht ersetzt; geben Sie das Datum dort direkt an. Zeitgesteuerte Prompts ersetzen Platzhalter nur, wenn das Ziel einen Aktenbezug hat.

!!! warning "Fristen immer prüfen"
    Auch mit korrektem Tagesdatum kann sich ein KI-Modell beim Rechnen mit Daten irren. Kontrollieren Sie von Ingo berechnete Fristen und Termine stets selbst.
