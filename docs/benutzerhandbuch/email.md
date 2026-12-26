# E-Mail-Integration



E-Mail-Postfächer können im Menü „Einstellungen“ – „E-Mail – Postfächer“ konfiguriert werden. Die Zugangs- und Verbindungsdaten werden dort an zentraler Stelle hinterlegt.

Über die Nutzerverwaltung („Einstellungen" – „Nutzer") kann einem oder mehreren Nutzern Zugriff auf eines oder mehrere zentral konfigurierte Postfächer gewährt werden.

### Anbindung von IMAP-Postfächern {#imap-postfaecher}

Für die Anbindung eines Standard-IMAP- oder POP3-Postfachs (z. B. bei IONOS, Strato, All-Inkl oder einem eigenen Mailserver) benötigen Sie lediglich die Zugangsdaten Ihres E-Mail-Anbieters. Die Einrichtung erfolgt im Menü **Einstellungen** → **E-Mail – Postfächer**.

#### Übersicht des Dialogs

Der Konfigurationsdialog ist zweigeteilt:

- **Linke Seite**: Liste aller konfigurierten Postfächer mit den Schaltflächen **+** (neues Postfach anlegen), **Entfernen** und **Duplizieren**.
- **Rechte Seite**: Tabs mit den Einstellungen des ausgewählten Postfachs.

#### Schritt 1: Neues Postfach anlegen

Klicken Sie auf **+**, um ein neues Postfach anzulegen. Wechseln Sie anschließend zum Tab **Postfach** und füllen Sie die folgenden Felder aus:

| Feld | Beschreibung |
|------|-------------|
| Postfachname | Anzeigename des Postfachs in der Postfachliste |
| E-Mail-Adresse | Die E-Mail-Adresse des Postfachs (Pflichtfeld) |
| Absendername | Name, der beim Empfänger als Absender angezeigt wird |
| Antwort an (Reply-To) | Optional: feste Antwortadresse für alle E-Mails aus diesem Postfach, siehe [Feste Antwortadresse](#reply-to) |

#### Schritt 2: Verbindungsdaten konfigurieren

Wechseln Sie zum Tab **Verbindung**. Hier konfigurieren Sie die Server für den Posteingang und den Postausgang.

**Posteingang**

| Feld | Beschreibung |
|------|-------------|
| Eingangsserver | Hostname des IMAP- oder POP3-Servers (Pflichtfeld) |
| Nutzername | Benutzername für die Anmeldung am Eingangsserver (Pflichtfeld) |
| Kontentyp | Protokoll des Eingangsservers: `imap` oder `pop3`. IMAP ist die bevorzugte Variante. |
| Passwort | Passwort für die Anmeldung am Eingangsserver (Pflichtfeld) |
| SSL/TLS | Verschlüsselte Verbindung verwenden (Standard: aktiv) |

**Postausgang**

| Feld | Beschreibung |
|------|-------------|
| Ausgangsserver | Hostname des SMTP-Servers |
| Nutzername | Benutzername für die Anmeldung am Ausgangsserver |
| Port (optional) | SMTP-Port, falls vom Standard abweichend |
| Passwort | Passwort für die Anmeldung am Ausgangsserver |
| StartTLS | StartTLS-Verschlüsselung verwenden |
| SSL/TLS | SSL/TLS-Verschlüsselung verwenden (Standard: aktiv) |

!!! note "Office 365"
    Für die Anbindung von Office 365-Postfächern nutzen Sie die Felder im Bereich „Office 365" desselben Tabs. Die ausführliche Anleitung finden Sie im Abschnitt [Anbindung von Postfächern mit Azure AD](#azure-ad).

Über die Schaltfläche **Einstellungen testen** können Sie die eingegebenen Verbindungsdaten prüfen. j-lawyer.org versucht dabei, eine Verbindung zum Eingangs- und Ausgangsserver aufzubauen und meldet Erfolg oder Fehler.

#### Schritt 3: Signaturen einrichten (optional)

Im Tab **Signatur (HTML)** können Sie eine HTML-formatierte Signatur erstellen, die beim Verfassen neuer E-Mails automatisch angefügt wird. Der integrierte Editor bietet grundlegende Formatierungsmöglichkeiten.

Alternativ oder ergänzend können Sie im Tab **Signatur (Text)** eine reine Textsignatur hinterlegen, die in reinen Textnachrichten verwendet wird.

Beim Verfassen einer E-Mail kann die Signatur des gewählten Absender-Postfachs zusätzlich jederzeit an der Cursor-Position eingefügt werden – über den Button **Signatur an Cursor-Position einfügen** (letzter Button der oberen Werkzeugleiste im Dialog „E-Mail senden"). Das ist bspw. hilfreich, wenn beim Antworten oberhalb des zitierten Textes geschrieben oder der Absender nachträglich gewechselt wird. Im HTML-Modus wird die HTML-Signatur, im Textmodus die Text-Signatur eingefügt; ist für den aktuellen Modus keine Signatur hinterlegt, ist der Button deaktiviert.

#### Schritt 4: Erweiterte Einstellungen (optional)

Der Tab **Erweitert** bietet jeweils einen Bereich für **Posteingang** und **Postausgang**, in dem benutzerdefinierte Konfigurationsparameter im Java-Properties-Format hinterlegt werden können. Dies ist nur in Ausnahmefällen notwendig, z. B. bei ungewöhnlichen Serverkonfigurationen.

#### Schritt 5: Speichern und Zugriff freigeben

Klicken Sie auf **Übernehmen**, um die Einstellungen zu speichern. Damit andere Nutzer auf das Postfach zugreifen können, muss der Zugriff anschließend in der Nutzerverwaltung (**Einstellungen** → **Nutzer**) freigegeben werden.

#### Typische Servereinstellungen

Die folgende Tabelle listet die Serveradressen gängiger deutscher E-Mail-Anbieter auf:

| Anbieter | Eingangsserver (IMAP) | Ausgangsserver (SMTP) |
|----------|----------------------|----------------------|
| IONOS (1&1) | imap.ionos.de | smtp.ionos.de |
| Strato | imap.strato.de | smtp.strato.de |
| All-Inkl | imap.all-inkl.com | smtp.all-inkl.com |
| T-Online | secureimap.t-online.de | securesmtp.t-online.de |

Bei allen Anbietern sollte **SSL/TLS** aktiviert sein. Benutzername und Passwort entsprechen in der Regel den Zugangsdaten, die Sie von Ihrem Anbieter erhalten haben.

### Anbindung von Postfächern mit Azure AD (Office 365) {#azure-ad}

j-lawyer.org bindet Office 365-Postfächer über die **Microsoft Graph API** mit dem **Client Credentials Flow** (OAuth 2.0) an. Die Anwendung greift dabei als App (nicht im Namen eines Benutzers) auf die Postfächer zu. Dafür muss in Azure eine App-Registrierung erstellt und konfiguriert werden.

Eine separate Aktivierung von IMAP oder SMTP im Microsoft 365 Admin Center ist **nicht** erforderlich – der Zugriff erfolgt ausschließlich über die Graph API.

!!! note "Update von j-lawyer.org Version 3.4 → 3.5"
    Ist die App-Registrierung aus der Vorversion bereits vorhanden, muss sie nicht neu angelegt werden. Es genügt:

    1. In der bestehenden App-Registrierung in Azure unter **API-Berechtigungen** → **Berechtigung hinzufügen** → **Microsoft Graph** → **Anwendungsberechtigungen** die beiden Berechtigungen **Mail.ReadWrite** und **Mail.Send** hinzufügen und anschließend **Administratorzustimmung erteilen** (vgl. Schritt 2).
    2. Im j-lawyer.org Client im Tab **Verbindung** neben dem Feld **Client-ID** den Button **Authentifizierung zurücksetzen** klicken, damit das zwischengespeicherte Token aus der alten Anbindung verworfen und beim nächsten Zugriff per Client Credentials Flow neu geholt wird.

    Tenant-ID, Client-ID und Client-Secret bleiben unverändert. Die in der Vorversion konfigurierten delegierten Berechtigungen (IMAP, SMTP.Send, openid …) können in der App-Registrierung verbleiben, werden aber nicht mehr verwendet.

#### Schritt 1: App-Registrierung erstellen

1. Im [Azure Portal](https://portal.azure.com) anmelden
2. Zu **Microsoft Entra ID** (ehemals Azure Active Directory) navigieren
3. Im linken Menü **App-Registrierungen** auswählen
4. **Neue Registrierung** klicken
5. Konfiguration:
    - **Name**: z. B. „j-lawyer Mailzugriff"
    - **Unterstützte Kontotypen**: *Nur Konten in diesem Organisationsverzeichnis* (Single Tenant)
    - **Umleitungs-URI**: kann leer bleiben (wird nicht benötigt)
6. **Registrieren** klicken

![App-Registrierung in Microsoft Entra ID](../images/azure-app-registrierung.png)

#### Schritt 2: API-Berechtigungen konfigurieren

1. In der erstellten App-Registrierung auf **API-Berechtigungen** klicken
2. **Berechtigung hinzufügen** → **Microsoft Graph** → **Anwendungsberechtigungen** (nicht „Delegierte Berechtigungen"!)
3. Folgende Berechtigungen hinzufügen:
    - **Mail.ReadWrite** – Lesen, Verschieben, Löschen und Aktualisieren von E-Mails und Ordnern
    - **Mail.Send** – Versenden von E-Mails
4. **Administratorzustimmung erteilen** klicken (erfordert Global Admin oder Privileged Role Admin)

!!! warning "Wichtig"
    Es müssen **Anwendungsberechtigungen** (Application Permissions) sein, keine delegierten Berechtigungen. j-lawyer.org authentifiziert sich per Client Credentials, nicht im Namen eines Benutzers.

![Auswahl Anwendungsberechtigungen](../images/azure-anwendungsberechtigungen.png)

![API-Berechtigungen mit Mail.ReadWrite und Mail.Send](../images/azure-api-berechtigungen.png)

#### Schritt 3: Client Secret erstellen

1. Im linken Menü **Zertifikate & Geheimnisse** auswählen
2. **Neuer geheimer Clientschlüssel** klicken
3. Beschreibung eingeben (z. B. „j-lawyer") und Ablaufdatum wählen
4. **Hinzufügen** klicken
5. Den **Wert** des Geheimnisses sofort kopieren – er wird nur einmal angezeigt! Relevant ist der „Wert", nicht die „Geheime ID".
6. Das Ablaufdatum notieren – nach Ablauf muss ein neues Secret erstellt und in j-lawyer.org hinterlegt werden.

!!! tip "Ablauf im Blick behalten"
    Wer Aufwand sparen möchte, nutzt die maximal möglichen 24 Monate und trägt sich einen Kalendertermin einige Wochen vor Ablauf ein („Azure AD Client Secret erneuern"). j-lawyer.org warnt anhand des im Client hinterlegten Ablaufdatums rechtzeitig vor dem Auslaufen.

![Neuer Clientschlüssel mit Wert](../images/azure-client-secret.png)

#### Schritt 4: IDs ermitteln

Auf der Übersicht der App-Registrierung finden sich die benötigten Werte:

| Azure-Portal | Feld in j-lawyer.org |
|---|---|
| Anwendungs-ID (Client-ID) | Client-ID |
| Verzeichnis-ID (Mandanten-ID) | Mandanten-ID |
| Geheimer Clientschlüssel (Wert aus Schritt 3) | Client-Secret |
| Ablaufdatum des Secrets (aus Schritt 3) | Ablaufdatum |

![Anwendungs-ID und Verzeichnis-ID in der App-Übersicht](../images/azure-ids.png)

#### Schritt 5: In j-lawyer.org eintragen

Im Client unter **Einstellungen** → **E-Mail – Postfächer** wird über den **+**-Knopf ein neues Postfach angelegt. Im Tab **Postfach** die **E-Mail-Adresse** eintragen, d. h. die vollständige Adresse des Office 365-Postfachs (z. B. `anwalt@kanzlei.de`).

Anschließend im Tab **Verbindung** folgende Felder ausfüllen:

- Checkbox **Office 365** aktivieren
- **Mandanten-ID**: Verzeichnis-ID (Mandanten-ID) aus Azure
- **Client-ID**: Anwendungs-ID (Client-ID) aus Azure
- **Client-Secret**: der geheime Clientschlüssel (Wert) aus Schritt 3
- **Ablaufdatum**: das in Schritt 3 gewählte Ablaufdatum des Client Secrets

Optional kann im Tab **Postfach** unter **Antwort an (Reply-To)** eine [feste Antwortadresse](#reply-to) hinterlegt werden.

![Postfachkonfiguration in j-lawyer.org mit aktiviertem Office 365](../images/jlawyer-postfach-office365.png)

#### Schritt 6: Verbindung testen

Nach dem Speichern der Konfiguration ("Übernehmen") und der ersten Authentifizierung (Button hinter der Client-ID) kann über die Schaltfläche **Einstellungen testen** die Verbindung geprüft werden.

Anschließend kann das Postfach über die Nutzerverwaltung (**Einstellungen** → **Nutzer**) für die gewünschten j-lawyer.org-Nutzer freigegeben und nach Neustart des Clients genutzt werden.

### Anbindung von Google Mail-Postfächern {#google-mail}



Google Mail-Postfächer können mittels eines sogenannten App-Passworts angebunden werden. Bedingung ist, dass für den Account eine 2-Faktor-Authentifizierung (2FA) aktiv ist.

2FA aktivieren
- Zu den Kontoeinstellungen wechseln: <https://myaccount.google.com/>

- Wählen Sie „Sicherheit“ aus

- Wählen Sie unter „Bei Google anmelden“ die Option für 2-Faktor-Authentifizierung aus

Ist die Einstellung bei Google Workspace-Konten nicht zu finden, so muss sie vorab vom Administrator aktiviert / freigegeben werden (<https://admin.google.com/ac/security/2sv>).

App-Passwort erstellen
- Öffnen Sie die Seite zur Erstellung von App-Passwörtern: <https://myaccount.google.com/apppasswords>

- Nutzen Sie einen leicht identifizierbaren Namen für das App-Passwort. Es sollte den Zweck widerspiegeln, bspw. „j-lawyer-mail“.

- Nach Klick auf „Erstellen“ wird das App-Passwort angezeigt. Es besteht aus 4 Gruppen mit je 4 Zeichen, getrennt durch Leerzeichen und sollte in die Zwischenablage übernommen oder anderweitig gespeichert werden.

- Abschließend nutzen Sie dieses App-Passwort anstelle des Google-Account-Passworts in den Einstellen des E-Mail-Postfaches im j-lawyer.org Client.

### Bei Verbindungsproblemen: Mailserver als vertrauenswürdig deklarieren {#mailserver-vertrauen}



Unter Windows gibt es verschiedene Hersteller von „Sicherheitssoftware", deren Produkte verschlüsselte Verbindungen aufbrechen um darin nach Viren etc. zu suchen. Der j-lawyer.org Client vertraut den dabei untergeschobenen SSL-Zertifikaten nicht und verwehrt eine Verbindung.

Ist man sich sicher, dass eine Verbindung zu einem Mailserver vertrauenswürdig ist, kann man über eine Konfiguration den jeweiligen Server whitelisten: Menü „Administration" – „Administrator-Konsole". Dort folgenden Befehl eingeben:

```bash
setsetting mail.imaps.ssl.trust NAMEDESMAILSERVERS
```

NAMEDESMAILSERVERS durch den Namen des SMTP / IMAP-Servers ersetzen, bspw.

```bash
setsetting mail.imaps.ssl.trust mail.your-server.de
```

Es können – durch Komma getrennt – mehrere Server angegeben werden.

### Automatische Veraktung {#automatische-veraktung}

j-lawyer.org kann E-Mails automatisch zur passenden Akte speichern. Der Server prüft regelmäßig die konfigurierten Postfächer und ordnet eingehende E-Mails anhand verschiedener Kriterien der richtigen Akte zu.

#### Einstellungen in der Postfachkonfiguration

Die automatische Veraktung wird pro Postfach im Menü **Einstellungen** → **E-Mail – Postfächer** konfiguriert. Wählen Sie ein Postfach aus und wechseln Sie zum Tab **Automation**.

| Einstellung | Beschreibung |
|-------------|--------------|
| Posteingang scannen | Aktiviert die automatische Veraktung für dieses Postfach |
| Zeitraum (Tage) | Nur E-Mails der letzten X Tage werden geprüft (Standard: 2 Tage) |
| Dokumenten-Etiketten | [Etiketten](etiketten.md), die automatisch gespeicherten Dokumenten zugewiesen werden |
| Blacklist Dateitypen | Anhang-Dateitypen, die nicht gespeichert werden sollen (z.B. exe, bat) |
| Ausschlussliste | E-Mail-Adressen, die vom Scan ausgeschlossen werden (Absender oder Empfänger) |
| Mindestgröße Anhänge | Anhänge unterhalb dieser Größe werden ignoriert |
| Inline-Anhänge ignorieren | Eingebettete Bilder in der E-Mail nicht als separate Dokumente speichern |
| Standard-Akte | Fallback-Akte für E-Mails, die keiner Akte zugeordnet werden können |

#### Wie die Aktenzuordnung funktioniert

Der Server versucht, eingehende E-Mails automatisch einer Akte zuzuordnen. Dabei werden folgende Kriterien in dieser Reihenfolge geprüft:

1. **Aktenzeichen im Betreff**: Enthält der Betreff ein bekanntes Aktenzeichen, wird die E-Mail dieser Akte zugeordnet.

2. **Aktenzeichen im Text**: Enthält der E-Mail-Text ein bekanntes Aktenzeichen, wird die E-Mail dieser Akte zugeordnet.

3. **Absender (FROM)**: Ist die Absender-Adresse eindeutig einem Kontakt zugeordnet, der nur in einer aktiven Akte beteiligt ist, wird die E-Mail dieser Akte zugeordnet.

4. **CC-Empfänger**: Ist eine CC-Adresse eindeutig einem Kontakt zugeordnet, der nur in einer aktiven Akte beteiligt ist, wird die E-Mail dieser Akte zugeordnet.

5. **TO-Empfänger**: Ist eine Empfänger-Adresse eindeutig einem Kontakt zugeordnet, der nur in einer aktiven Akte beteiligt ist, wird die E-Mail dieser Akte zugeordnet.

6. **Standard-Akte**: Kann keine Zuordnung gefunden werden und ist eine Standard-Akte konfiguriert, wird die E-Mail dort gespeichert.

Archivierte Akten werden bei der Zuordnung nicht berücksichtigt.

#### Verarbeitung und Ablage

Nach erfolgreicher Zuordnung wird die E-Mail:

- Als .eml-Datei in der Akte gespeichert
- Mit den konfigurierten Dokumenten-Etiketten versehen. Zusätzlich greift die [Etiketten-Automatik](etiketten.md#etiketten-automatik), die anhand des Dateinamens weitere Etiketten vergeben kann
- Anhänge werden als separate Dokumente gespeichert (sofern nicht auf der Blacklist oder zu klein)
- Im Postfach in den Unterordner **in Akte importiert** verschoben

#### Tipps für die Praxis

- Bitten Sie Mandanten und Gegner, das Aktenzeichen im Betreff anzugeben – dies ermöglicht die zuverlässigste Zuordnung
- Nutzen Sie die Ausschlussliste für Newsletter oder Systembenachrichtigungen
- Konfigurieren Sie passende Dokumenten-Etiketten wie „E-Mail" oder „Eingang", um importierte E-Mails schnell zu erkennen
- Prüfen Sie regelmäßig den Ordner „in Akte importiert" im Postfach, um die korrekte Zuordnung zu kontrollieren
- Einzelne E-Mails, die nicht automatisch zugeordnet wurden, lassen sich auch per [Assistent Ingo](ki-assistent/agenten.md#tools-email) in eine Akte speichern

## Neue Akte aus einer E-Mail anlegen {#akte-anlegen}

Kommt ein neues Mandat per E-Mail herein, kann direkt aus der Nachricht eine Akte angelegt werden – inklusive aller Beteiligten. In der Seitenleiste des E-Mail-Posteingangs steht dazu bei jeder Nachricht die Aktion **neue Akte erstellen** zur Verfügung. Sie startet einen Assistenten mit folgenden Schritten:

| Schritt | Inhalt |
|---------|--------|
| **neue Akte erstellen** | Kopfdaten der Akte: Rubrum (vorbelegt mit dem Namen des Absenders), wegen (vorbelegt mit dem Betreff), Anwalt, Sachbearbeiter, Sachgebiet und Gruppe |
| **Adressdaten extrahieren** | Optional: Assistent Ingo analysiert eine Textpassage – bspw. die Signatur – und schlägt daraus Kontaktdaten vor (**Text analysieren**) |
| **Beteiligte vervollständigen** | Die vorgeschlagenen Kontaktdaten prüfen und ergänzen (Anrede, Name, Firma, Anschrift, Telefon, E-Mail usw.) |
| **Beteiligte auswählen** | Die Beteiligten der neuen Akte festlegen – jeweils mit Rolle (bspw. Mandant, Gegner) und Zeichen |
| **Kalendereintrag erstellen** | Optional: eine Wiedervorlage für die neue Akte vormerken |
| **Erstellen** | Akte, neue Adressen, Beteiligte und Kalendereintrag werden angelegt; der Status wird angezeigt |

### Beteiligte festlegen {#akte-anlegen-beteiligte}

Im Schritt **Beteiligte auswählen** können beliebig viele Beteiligte zusammengestellt werden:

- **Beteiligten übernehmen**: übernimmt einen der angebotenen Kontakte – bspw. den Absender, sofern er bereits im Adressbuch erfasst ist, oder die im vorherigen Schritt extrahierte Adresse – mit der unter **als:** gewählten Rolle
- **Bestehende Adresse hinzufügen**: sucht einen beliebigen Kontakt im Adressbuch und fügt ihn hinzu – bspw. das zuständige Gericht oder den Gegneranwalt
- **Weitere Beteiligte aus Signatur extrahieren**: kehrt zum Schritt **Adressdaten extrahieren** zurück, um einen weiteren Kontakt aus dem Text der Nachricht zu gewinnen

Die bereits erfassten Beteiligten werden unter **Ausgewählte Beteiligte** aufgelistet; dort lassen sich Rolle und Zeichen anpassen oder Einträge wieder entfernen. Ein Kontakt kann nur einmal als Beteiligter erfasst werden.

!!! tip "Auch aus dem beA-Posteingang und dem Scaneingang"
    Derselbe Assistent steht auch im [beA-Posteingang](addon-bea.md#akte-anlegen) und im [Scaneingang](dokumentenmanagement/scanner.md#akte-anlegen) zur Verfügung. Im beA-Posteingang werden die Daten eines unbekannten Absenders aus dem beA-Verzeichnis vorgeschlagen, im Scaneingang werden die Kontaktdaten aus dem erkannten Text des Dokuments extrahiert.

## Reihenfolge der Postfächer {#postfach-reihenfolge}

Standardmäßig werden die Postfächer alphabetisch nach E-Mail-Adresse aufgelistet. Jeder Nutzer kann die Reihenfolge seiner Postfächer selbst festlegen, bspw. um das täglich genutzte Postfach nach oben zu holen:

1. Im E-Mail-Posteingang per Rechtsklick in die Postfachliste **Postfächer sortieren...** wählen
2. Im Dialog die Postfächer mit **nach oben** und **nach unten** anordnen – **alphabetisch** stellt die alphabetische Sortierung wieder her
3. Mit **OK** übernehmen

Die Reihenfolge wird pro Nutzer gespeichert und gilt an jedem Arbeitsplatz sowie in der Web-Oberfläche (dort per Drag & Drop an den Postfach-Kopfzeilen änderbar). Sie wirkt überall, wo Postfächer aufgelistet werden – auch in der Absender-Auswahl beim E-Mail-Versand. Neu hinzukommende Postfächer werden am Ende angefügt.

Die Reihenfolge der [beA-Postfächer](addon-bea.md#ordnerverwaltung) wird auf dieselbe Weise festgelegt.

## Feste Antwortadresse (Reply-To) {#reply-to}

Für jedes Postfach kann eine feste Antwortadresse hinterlegt werden. Antwortet ein Empfänger auf eine E-Mail aus diesem Postfach, adressiert sein E-Mail-Programm die Antwort an die hinterlegte Adresse statt an die Absenderadresse. So gehen Antworten bspw. immer an das zentrale Kanzleipostfach, auch wenn die E-Mail aus einem persönlichen Postfach versendet wurde.

1. **Einstellungen** → **E-Mail – Postfächer** öffnen und das Postfach auswählen
2. Im Tab **Postfach** die Adresse in das Feld **Antwort an (Reply-To)** eintragen
3. Mit **Übernehmen** speichern

| Eingabe | Beispiel |
|---------|----------|
| Eine Adresse | `info@kanzlei.de` |
| Adresse mit Anzeigename | `"Kanzlei Muster" <info@kanzlei.de>` |
| Mehrere Adressen, durch Komma getrennt | `info@kanzlei.de, sekretariat@kanzlei.de` |
| Leer | Keine feste Antwortadresse, Antworten gehen an die Absenderadresse |

Ungültige Adressen werden beim Speichern mit einer Meldung abgewiesen.

Die Antwortadresse gilt für alle Nutzer des Postfachs und für jede daraus versendete E-Mail, auch beim verschlüsselten Versand sowie beim Versand über die Web-Oberfläche, die REST-API oder [Assistent Ingo](ki-assistent/agenten.md#tools-email-senden). Sie wird bei IMAP/SMTP-Postfächern und bei [Office-365-Postfächern](#azure-ad) unterstützt und ist auch in der zur Akte gespeicherten E-Mail enthalten. Im Dialog **E-Mail senden** wird sie nicht angezeigt und kann dort nicht für einzelne E-Mails geändert werden.

!!! note "Empfänger entscheidet"
    Die Antwortadresse ist eine Vorgabe für das E-Mail-Programm des Empfängers. Gängige Programme übernehmen sie automatisch, der Empfänger kann die Adresse vor dem Absenden seiner Antwort aber ändern.

## Anhänge vor dem Versand in PDF konvertieren {#anhaenge-pdf}

Anhänge lassen sich noch im Dialog **E-Mail senden** in PDF umwandeln, bspw. wenn ein Schriftsatz als Word-Dokument angehängt wurde. Der bereits geschriebene Text bleibt dabei erhalten.

1. In der Liste der Anhänge einen oder mehrere Einträge markieren
2. Per Rechtsklick **in PDF konvertieren** wählen

Das PDF ersetzt den ursprünglichen Anhang. Das Dokument in der Akte bleibt unverändert. Bei mehreren Anhängen kann der Vorgang abgebrochen werden; bereits konvertierte Anhänge bleiben dann als PDF in der Liste.

- **Nicht konvertierbare Anhänge**: Der Menüpunkt ist deaktiviert, wenn alle markierten Anhänge bereits PDFs sind oder ihr Format nicht unterstützt wird.
- **Fehler**: Schlägt eine Konvertierung fehl oder gibt es bereits einen Anhang mit dem Namen des PDFs, bleibt der ursprüngliche Anhang erhalten und es erscheint eine Meldung.
- **Rechnungen**: Ist ein Dokument aus der Akte mit einem Beleg verknüpft, entsteht wie bei „als PDF senden" eine [E-Rechnung](finanzen-rechnungen.md#e-rechnung).
- **Verschlüsselung**: Der [verschlüsselte Versand](dokumentenmanagement/verschluesselung.md) setzt voraus, dass alle Anhänge PDFs sind. Ist das nach der Konvertierung der Fall, steht er zur Verfügung.

## Lese- und Übermittlungsbestätigung {#bestaetigungen}

Beim Versand einer E-Mail können im Dialog **E-Mail senden** über zwei Checkboxen Bestätigungen angefordert werden. Beide Optionen lassen sich einzeln oder gemeinsam nutzen und stehen auch beim verschlüsselten Versand zur Verfügung.

| Option | Wer bestätigt? | Was wird bestätigt? |
|--------|----------------|---------------------|
| **Lesebestätigung** | Das E-Mail-Programm des Empfängers | Der Empfänger hat die Nachricht geöffnet |
| **Übermittlungsbestätigung** | Der Mailserver | Die Nachricht wurde dem Postfach des Empfängers zugestellt, konnte nicht zugestellt werden oder verzögert sich |

Die Bestätigungen gehen als E-Mail im Postfach des Absenders ein.

### Lesebestätigung {#lesebestaetigung}

Die Lesebestätigung ist eine Bitte an den Empfänger. Ob sie verschickt wird, entscheidet der Empfänger bzw. dessen E-Mail-Programm. Viele Empfänger lehnen Lesebestätigungen ab oder haben sie generell deaktiviert. Eine ausbleibende Lesebestätigung bedeutet daher nicht, dass die Nachricht nicht gelesen wurde.

Erhält man in j-lawyer.org selbst eine E-Mail mit der Bitte um Lesebestätigung, fragt j-lawyer.org beim ersten Öffnen der ungelesenen Nachricht nach, ob die Lesebestätigung jetzt gesendet werden soll.

### Übermittlungsbestätigung {#uebermittlungsbestaetigung}

Die Übermittlungsbestätigung (Delivery Status Notification, DSN) wird nicht vom Empfänger, sondern von den beteiligten Mailservern erzeugt. Sie gibt Auskunft darüber, ob die Nachricht dem Empfängerpostfach zugestellt wurde. Benachrichtigt wird bei

- erfolgreicher Zustellung,
- fehlgeschlagener Zustellung und
- verzögerter Zustellung.

Die Bestätigung enthält nur die Kopfdaten der ursprünglichen Nachricht, nicht deren Inhalt oder Anhänge.

!!! warning "Unterstützung durch den Mailserver erforderlich"
    Bei IMAP/SMTP-Postfächern wird die Übermittlungsbestätigung nur angefordert, wenn der SMTP-Server des Absenders diese Funktion (DSN) unterstützt. Ist das nicht der Fall, wird die E-Mail **ohne Hinweis** normal versendet – es kommt dann schlicht keine Bestätigung. Auch Mailserver auf Empfängerseite unterstützen DSN nicht durchgängig. Eine fehlende Übermittlungsbestätigung ist daher kein Beleg dafür, dass die Nachricht nicht zugestellt wurde.

Bei [Office-365-Postfächern](#azure-ad) wird die Übermittlungsbestätigung über Microsoft 365 angefordert und funktioniert ohne weitere Konfiguration.

!!! info "Kein Zugangsnachweis"
    Eine Übermittlungsbestätigung belegt die technische Zustellung in das Empfängerpostfach. Sie ersetzt keinen rechtssicheren Zugangsnachweis, wie ihn bspw. das [beA](addon-bea.md) bietet.

## Termineinladungen aus E-Mails übernehmen {#termineinladungen}

Enthält eine E-Mail eine Termineinladung (ICS-Datei als Anhang), wird diese automatisch erkannt und oberhalb des E-Mail-Inhalts als Hinweisleiste angezeigt. Die Leiste zeigt:

- **Zusammenfassung** des Termins
- **Datum und Uhrzeit** (Beginn und Ende)
- **Ort** (sofern angegeben)

Per Klick auf „als Kalendereintrag übernehmen" wird der Termin als neuer Kalendereintrag angelegt. Dabei werden Zusammenfassung, Beschreibung, Ort sowie Beginn und Ende aus der Einladung übernommen. Wurde die E-Mail bereits einer Akte zugeordnet, wird der Termin direkt in dieser Akte erstellt. Andernfalls öffnet sich ein Suchedialog zur Auswahl der Zielakte.

## Thunderbird-Erweiterung {#thunderbird}

Für den E-Mail-Client Thunderbird steht eine Erweiterung zur Verfügung, die eine direkte Integration mit j-lawyer.org ermöglicht. Mit dieser Erweiterung können E-Mails direkt aus Thunderbird an den j-lawyer.org Server gesendet und dort in Akten gespeichert werden.

### Funktionen

- **E-Mail-Veraktung**: Komplette Nachricht inkl. Anhänge, nur Nachricht oder nur Anhänge in eine Akte hochladen
- **Mehrfachauswahl**: Mehrere markierte Nachrichten per Rechtsklick an eine Akte senden
- **Bildverarbeitung**: Bilder zuschneiden, Reihenfolge festlegen, umbenennen und als ein PDF zusammenfassen
- **Automatische Tags**: Gespeicherte Nachrichten werden automatisch mit dem Tag „veraktet" versehen
- **Zielordner-Auswahl**: Dokumente können in bestimmte Ordner innerhalb der Aktenstruktur abgelegt werden
- **Kalenderintegration** (ab j-lawyer.org 2.6): Termine, Fristen und Wiedervorlagen direkt aus Thunderbird erstellen
- **Vorlagen im Verfassen-Modus**: Beim Schreiben von E-Mails Vorlagen mit Platzhaltern einfügen und Dokumente aus der Akte als Anhang hinzufügen
- **Automatische Aktenzeichen-Erkennung**: Aktenzeichen in der Betreffzeile werden automatisch erkannt
- **Datensynchronisation**: Automatischer täglicher Datenabgleich mit dem j-lawyer.org Server
- **Optionales Aufräumen**: E-Mails nach dem Upload automatisch verschieben oder löschen

### Installation

Die Erweiterung ist im offiziellen Thunderbird Add-ons-Verzeichnis verfügbar:

<https://services.addons.thunderbird.net/de/thunderbird/addon/j-lawyer-org-tb-extension/>

**Systemvoraussetzungen:** Thunderbird 125.0 oder neuer

### Quellcode

Der Quellcode der Erweiterung ist öffentlich auf GitHub verfügbar:

<https://github.com/jlawyerorg/j-lawyer-tbaddon>
