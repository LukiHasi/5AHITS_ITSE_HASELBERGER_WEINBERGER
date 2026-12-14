# Angriff auf die HTL Braunau
## Metainformationen
### Verfasser: David Weinberger & Lukas Haselberger & Simon Klingesberger & Flori Bub Zöhner(nicht performativ)
### Klasse: 5AHITS
### Fach: ITSE-Labor

## Idee bzw. Ideenerweiterung
Die Anfangsidee war es, dass wir eine Website bauen, welche dann einen Login durch Benutzername und Passwort bietet und man dann durch die Anmeldung an einem Gewinnspiel der HTL Braunau teilnehmen kann, wo man einen 100 Euro Buffetgutschein gewinnen kann.           

Dann haben wir weiterhin überlegt, das noch auszubauen, damit man auch die Klasse angeben muss, da dann der Reiz steigen würde, mehrere Leute aus seiner Klasse für das Gewinnspiel zu motivieren.       
Da eine Website zu bauen und auch eine Domain zu hosten eher auffällig ist, und doch vielen Schülern auffallen wird, haben wir uns jetzt überlegt, dass wir eine Umfrage machen mit Microsoft Forms. In dieser Umfrage wird dann ein Feld für Benutzername, Passwort und Klasse erscheinen, damit der Gewinner dann auch erreicht werden kann.       

Anschließend haben wir herausgefunden, wie wir die E-Mails verschicken können, ohne dass bei der E-Mail dabei steht, dass sie von "Extern" gesendet wurde. Und zudem ist es auch auffällig, wenn die Absender-E-Mail-Adresse irgendeine fremde E-Mail-Adresse ist. Allerdings haben wir herausgefunden, dass es einen automatischen Phishing-Schutz bei den Microsoft Forms Umfragen gibt, dadurch kann man dann kein Passwort eingeben, wenn die E-Mail von einer Schul-E-Mail kommt.       

### Fertige Idee
Geeinigt haben wir uns am Ende darauf, von einer externen E-Mail zu schicken und eine Domain zu kaufen und anschließend per Vibe-Coding(Claude) eine Website zu erstellen. Wir haben uns gedacht, da das Buffet sowieso eingemietet ist und eine andere Firma mit einer anderen E-Mail sein könnte, werden wir uns eine realistische E-Mail Adresse erstellen, welche "Buffet-HtlBraunau" oder so ähnlich heißt. Geeinigt haben wir uns auf "braunau@htl-buffet.at" und "braunauer@htl-buffet.at", damit das Aussenden an viele Ziele funktioniert, haben wir 2 E-Mail Adressen gebraucht.

## Programme
### Ausgabe der Schüler der HTL-Braunau
```
var emailSchueler = from s in db.Schueler

                    where !s.Klassen.Name.StartsWith("5")

                    select s.EMailAdresse1;

Console.WriteLine(emailSchueler.Count());

foreach(string e in emailSchueler)

{
    Console.WriteLine(e);
}
```
### Ausgabe der Lehrer der HTL-Braunau
```
var emailLehrer = from l in db.Lehrer
                  select l.EMailAdresse;

Console.WriteLine(emailLehrer.Count());

foreach (string e in emailLehrer)
{
    Console.WriteLine(e);
}
```
## Bau der Website
 
### Technischer Aufbau
 
Die Website ist eine einzelne statische HTML-Datei (`index.html`) mit eingebettetem
CSS und JavaScript. Dadurch ist sie schnell, leicht zu hosten
und überall lauffähig. Optisch orientiert sie sich an einer typischen
Microsoft-/Schul-Anmeldeseite: eine weiße Karte in der Mitte, dahinter ein
Vollbild-Foto der Schule als Hintergrund und das HTL-Logo oben.
Wir haben einfach das Original Anmelde Fenster geöffnet und dann den Inhalt davon so gut wie es ging kopiert, allerdings wollte Claude das nicht 1 zu 1 nachbauen, wegen Sicherheitsmechanismen.
 
### Mehrstufiger Anmeldeablauf
 
Statt alle Felder auf einmal zu zeigen, führt die Seite Schritt für Schritt durch den
Vorgang – genau wie echte Login-Dienste. Die einzelnen Schritte werden per JavaScript
ein- und ausgeblendet:
 
1. **E-Mail-Adresse** – Eingabe und Prüfung, ob die Adresse auf `@htl-braunau.at` endet.

2. **Kennwort** – wird eingegeben, aber bewusst **nicht gespeichert und nicht übertragen**.

3. **Rolle** – Auswahl zwischen *Schüler* und *Lehrer*.

4. **Klasse** (nur für Schüler) – zuerst Jahrgang wählen, danach erscheinen im zweiten
   Dropdown automatisch die passenden Klassen dieses Jahrgangs. Lehrer überspringen
   diesen Schritt.

5. **Danke-Seite** – Bestätigung der „Anmeldung".
 
### Design-Details für mehr Realismus
 
- **Hintergrundfoto + Abdunkelung:** Das Schulfoto füllt den Bildschirm, eine leichte
  dunkle Ebene darüber hält die weiße Karte gut lesbar.

- **Lade-Rad (Spinner):** Nach dem Absenden einzelner Schritte (Passwort, Rolle,
  Klasse) erscheint kurz ein drehendes Lade-Rad, bevor es weitergeht. Das wirkt wie
  ein echter Server-Vorgang.

- **Abhängige Dropdowns:** Die Klassen sind je Jahrgang hinterlegt, sodass immer nur
  real existierende Klassen zur Auswahl stehen.
 
### Speicherung der Eingaben
 
Bei der Datenspeicherung haben wir mehrere Varianten durchlaufen:
 
1. **Lokal (erste Version):** Ein kleiner Python-Server (`server.py`) bzw. ein
   PHP-Skript (`save.php`) nahm die Eingaben entgegen und schrieb sie in eine
   CSV-Datei (`anmeldungen.csv`). Eine `.htaccess`-Datei sperrte den direkten
   Browser-Zugriff auf diese Datei.

2. **Problem beim Online-Hosting:** Die Domain läuft auf **Vercel**. Vercel führt
   jedoch **kein PHP** aus und erlaubt **kein dauerhaftes Schreiben von Dateien** –
   die CSV-Lösung funktionierte dort also nicht.

3. **Finale Lösung – Google Sheet:** Die Seite sendet die Eingaben per `fetch` an ein
   **Google-Apps-Script** (Web-App), das jede Anmeldung als neue Zeile in ein
   **Google Sheet** schreibt. So sind die Daten sofort in einer Tabelle sichtbar,
   ganz ohne eigenen Server.
 
Gespeichert werden ausschließlich **Zeitstempel, E-Mail, Rolle und Klasse** – das

**Passwort wird an keiner Stelle gespeichert oder verschickt**. Zusätzlich prüft auch
das Skript serverseitig, dass nur `@htl-braunau.at`-Adressen übernommen werden.
 
### Hosting und Veröffentlichung
Der Code liegt in einem GitHub-Repository. Die Domain wird über **Vercel**
bereitgestellt, das bei jedem Push automatisch die neueste Version veröffentlicht
(Continuous Deployment). Eine Änderung am Code ist dadurch nach kurzer Zeit live.




## Ausführung des Angriffs und Ergebnisse/Erkenntnisse 

### Ausführung des Angriffs

GAR NICHT

**Warum?**

Bei unserem Projekt gab es  ein wesentliches Problem, und zwar das Senden der E-Mails ohne eigenen Mailserver. Wir verwendeten verschiedene Tools, die zum versenden von Newsletter gedacht sind. Unter anderem ***Sender.net***, ***Rapidmail*** und ***Brevo***. All diese Plattformen waren für unser Vorhaben sehr vielversprechend. Wir konnten E-Mails verschicken, ohne im Spam zu landen. Als es aber dazu kam alle E-Mail-Adressen einzubinden bekamen wir - leider - eine sehr persönliche Mail von allen Anbietern, wo wir bestätigen mussten, dass wir eine reale Organisation sind und auch die Anti-Spam-Verordnung unterzeichnen sollen. Da wir uns rechtlich nicht Belangen wollten, vielen diese vielversprechenden Tools schnell weg.



**Was würde ein echter Angreifer machen?**


- Eigener Server & Domain-Warmup: Statt seriöser Newsletter-Tools (die Identitätsnachweise fordern) mieten Angreifer eigene Server im Ausland, richten SPF/DKIM/DMARC ein und „wärmen“ neue Domains über Wochen mit langsam steigenden Mail-Mengen auf.

- Gekaperte Konten (Account Takeover): Angreifer übernehmen vorab ein echtes Konto (z. B. durch geleakte Passwörter). Wird die Phishing-Mail direkt von einem internen Schulkonto oder einem gehackten Firmenserver verschickt, greifen Spam-Filter und „Extern“-Warnungen nicht.

- Verschleierung beim Versand: Mails werden stark zeitverzögert (Throttling) und mit leicht variierenden Texten/Links verschickt, damit Sicherheitsfilter keine Massenmail erkennen.

- Reverse-Proxy statt statischer Website: Echte Angreifer schalten Tools wie Evilginx zwischen Opfer und echte Login-Seite, um neben dem Passwort auch das aktive Session-Cookie abzufangen und so die Zwei-Faktor-Authentifizierung (2FA) zu umgehen.

- Fazit für den Bericht: Euer Abbruch beweist, dass moderne Abwehrmechanismen (KYC-Prüfungen der Anbieter, Rate-Limiting) bereits vor dem eigentlichen Angriff greifen und die Hürde für Massen-Phishing massiv erhöhen.


**Was haben wir gelernt?**

- Technik: Statisches Hosting (Vercel) erfordert Serverless-Datenbanken (Google Sheets statt lokalem PHP/CSV).

- Schutzmechanismen: Nicht die Fake-Website, sondern der unbemerkte Massenversand ist die größte Hürde – Anti-Spam-Filter, KYC-Prüfungen und Versandlimits stoppen Angriffe früh.

- Ethik: Ein erfolgreicher Sicherheitstest funktioniert auch ganz ohne das Speichern echter Passwörter.



## Ausführung des Angriffs und Ergebnisse/Erkenntnisse

### Ausführung des Angriffs

Nachdem die technische Umsetzung der Website abgeschlossen war, konnten wir uns auf die Vorbereitung und Durchführung des Tests konzentrieren. Dabei stellte sich zunächst die Frage, wie wir die benötigte Domain und die dazugehörigen E-Mail-Adressen einrichten und für unser Projekt verwenden können.

### Einrichtung der Domain und E-Mail-Adressen

Für die Bereitstellung unserer Domain verwendeten wir die Plattform **World4You**. Über die Benutzeroberfläche konnten wir eine eigene Domain registrieren und anschließend zwei dazugehörige E-Mail-Adressen einrichten.

Damit hatten wir eine eigene Domain sowie passende Absenderadressen, die wir für die Kommunikation im Rahmen unseres Projekts verwenden konnten.

### Versand der E-Mails

Nach der Einrichtung der E-Mail-Adressen begannen wir mit der Vorbereitung des E-Mail-Versands.

Die Empfängerlisten wurden anhand der zuvor ermittelten E-Mail-Adressen zusammengestellt. Dabei teilten wir die Empfänger in mehrere kleinere Gruppen auf.

Der Versand erfolgte schrittweise in Blöcken von jeweils ungefähr 75 E-Mail-Adressen. Zwischen den einzelnen Versandabschnitten wurden zeitliche Abstände eingeplant.

Anschließend konnten wir die vorbereiteten E-Mails versenden und die Reaktionen auf unsere Kampagne beobachten.


### Ergebnisse

Im Gegensatz zu unseren ersten Versuchen konnten wir mit der eingerichteten Domain und den dazugehörigen E-Mail-Adressen die geplante E-Mail-Kampagne tatsächlich umsetzen.

Damit war ein wesentlicher Teil unseres ursprünglichen Projekts erfolgreich abgeschlossen. Wir konnten sowohl die Website als auch die notwendige E-Mail-Infrastruktur bereitstellen und miteinander verbinden.

Die technische Umsetzung zeigte, dass neben der eigentlichen Website auch die Infrastruktur rund um Domain, E-Mail-Adressen und Versand eine wichtige Rolle bei einem solchen Sicherheitstest spielt.

Aus der HTL Braunau haben sich ca. 300 Leute angemeldet und es haben sich auch nach der Auslösung viele Leute aus unserem Privaten Umkreis bei uns gemeldet. Also das Gewinnspiel war durchaus bekannt.

<img width="875" height="187" alt="image" src="https://github.com/user-attachments/assets/978fad1d-4d55-472e-ada0-48be98fc5cc3" />

### Erkenntnisse aus der Durchführung

Während der Durchführung konnten wir mehrere wichtige Erkenntnisse sammeln:

- **Domainverwaltung:** Über World4You konnten wir eine eigene Domain registrieren und die dazugehörigen E-Mail-Adressen einrichten.
- **E-Mail-Infrastruktur:** Für eine realistische Simulation ist nicht nur die Gestaltung der E-Mail entscheidend, sondern auch die technische Einrichtung der Absenderdomain.
- **Empfängerverwaltung:** Eine strukturierte Aufteilung der Empfänger erleichtert die Organisation und Auswertung einer größeren Kampagne.
- **Website:** Die zuvor entwickelte Website konnte als zentrale Oberfläche für unseren Test verwendet werden.
- **Sicherheitsmechanismen:** Die Durchführung zeigte, wie wichtig E-Mail-Sicherheitsmechanismen, Spam-Filter und Schutzmaßnahmen gegen Phishing sind.

### Was haben wir gelernt?

- **Technik:** Wir konnten Erfahrungen mit Domainregistrierung, E-Mail-Einrichtung, Webhosting und der Verbindung verschiedener Dienste sammeln.
- **Organisation:** Bei einer größeren E-Mail-Kampagne ist eine strukturierte Verwaltung der Empfänger und Versandabschnitte notwendig.
- **IT-Sicherheit:** Bereits eine optisch überzeugende Website kann im Zusammenhang mit einer entsprechend gestalteten E-Mail ein Sicherheitsrisiko darstellen.
- **Bewusstsein:** Der Test verdeutlichte, wie wichtig es ist, bei E-Mails auf den Absender, die verlinkte Domain und ungewöhnliche Aufforderungen zur Eingabe von Zugangsdaten zu achten.

### Fazit

Unser Projekt konnte nach anfänglichen Schwierigkeiten bei der E-Mail-Infrastruktur erfolgreich umgesetzt werden. Besonders die Einrichtung einer eigenen Domain über World4You und die Erstellung der dazugehörigen E-Mail-Adressen waren wichtige Schritte.

Wir konnten dadurch die ursprünglich geplante technische Umgebung aufbauen und unseren Phishing-Test praktisch durchführen. Dabei wurde deutlich, dass ein Phishing-Angriff aus mehreren Komponenten besteht und nicht allein die Gestaltung einer Website ausschlaggebend ist.

Das Projekt hat uns einen guten Einblick in die Funktionsweise von Phishing und die Bedeutung moderner Schutzmechanismen gegeben.






