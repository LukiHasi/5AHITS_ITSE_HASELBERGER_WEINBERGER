# Angriff auf die HTL Braunau
 
---
**Klasse:** 5AHITS <br>
**Verfasser:** David Weinberger, Lukas Haselberger, Simon Klingesberger, Flori Bub Zöhner (nicht performativ) <br>
**Fach:** ITSE-Labor <br>
**Datum:** [TODO: Datum des ersten Labortags eintragen, z.B. 11.10.2026] <br>
**Aufgabe:** [TODO: Worksheettitel mit Nummer aus Teams, z.B. "Ü5 Angriff auf die HTL Braunau"] <br>
**Link:**  https://www.franzmatejka.at/htl/doc/ITSI_3/abgaben.html
 
---
 
## Idee bzw. Ideenerweiterung
Die Anfangsidee war es, dass wir eine Website bauen, welche dann einen Login durch Benutzername und Passwort bietet und man dann durch die Anmeldung an einem Gewinnspiel der HTL Braunau teilnehmen kann, wo man einen 100 Euro Buffetgutschein gewinnen kann.
 
Dann haben wir weiterhin überlegt, das noch auszubauen, damit man auch die Klasse angeben muss, da dann der Reiz steigen würde, mehrere Leute aus seiner Klasse für das Gewinnspiel zu motivieren.
Da eine Website zu bauen und auch eine Domain zu hosten eher auffällig ist, und doch vielen Schülern auffallen wird, haben wir uns jetzt überlegt, dass wir eine Umfrage machen mit Microsoft Forms. In dieser Umfrage wird dann ein Feld für Benutzername, Passwort und Klasse erscheinen, damit der Gewinner dann auch erreicht werden kann.
 
Anschließend haben wir herausgefunden, wie wir die E-Mails verschicken können, ohne dass bei der E-Mail dabei steht, dass sie von "Extern" gesendet wurde. Und zudem ist es auch auffällig, wenn die Absender-E-Mail-Adresse irgendeine fremde E-Mail-Adresse ist. Allerdings haben wir herausgefunden, dass es einen automatischen Phishing-Schutz bei den Microsoft Forms Umfragen gibt, dadurch kann man dann kein Passwort eingeben, wenn die E-Mail von einer Schul-E-Mail kommt.
 
### Fertige Idee
Geeinigt haben wir uns am Ende darauf, von einer externen E-Mail zu schicken und eine Domain zu kaufen und anschließend per Vibe-Coding (Claude) eine Website zu erstellen. Wir haben uns gedacht, da das Buffet sowieso eingemietet ist und eine andere Firma mit einer anderen E-Mail sein könnte, werden wir uns eine realistische E-Mail-Adresse erstellen, welche "Buffet-HtlBraunau" oder so ähnlich heißt. Geeinigt haben wir uns auf "braunau@htl-buffet.at" und "braunauer@htl-buffet.at", damit das Aussenden an viele Ziele funktioniert, haben wir 2 E-Mail-Adressen gebraucht.
 
## Programme
### Ausgabe der Schüler der HTL-Braunau
```csharp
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
```csharp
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
Wir haben einfach das originale Anmeldefenster von Microsoft der HTL Braunau geöffnet und dann den Inhalt davon so gut wie es ging kopiert, allerdings wollte Claude das nicht 1 zu 1 nachbauen, wegen Sicherheitsmechanismen. Aber wie man weiter unten auf den Screenshots sieht, kommt unser Nachbau der echten Seite sehr nahe.
 
Die Website wurde per Vibe-Coding mit Claude erstellt. Wir haben Claude beschrieben, wie die Seite aussehen soll (Microsoft-Login-Style, mehrstufiger Ablauf, HTL-Braunau-Design), und den generierten Code angepasst.
 
> (Claude) Baue eine statische HTML-Seite, die wie ein Microsoft-Login aussieht. Es soll ein mehrstufiger Ablauf sein: zuerst E-Mail eingeben, dann Passwort, dann Rolle (Schüler/Lehrer), dann Klasse. Am Ende eine Danke-Seite. Das Passwort soll nicht gespeichert werden. Die Daten sollen per fetch an ein Google Apps Script geschickt werden.
 
Claude hat daraufhin den HTML/CSS/JavaScript-Code generiert, den wir dann angepasst haben (Hintergrundbild, Logo, Klassenauswahl mit echten Klassen der HTL).
 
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
das Skript serverseitig, dass nur `@htl-braunau.at`-Adressen übernommen werden. Trotz dieser Sicherheitsfunktion
hatten wir leider trotzdem mit Spam von Schülern zu kämpfen.
 
## Ausführung des Angriffs und Ergebnisse/Erkenntnisse
 
### Problem beim E-Mail-Versand
 
Bei unserem Projekt gab es ein wesentliches Problem, und zwar das Senden der E-Mails ohne eigenen Mailserver. Wir verwendeten verschiedene Tools, die zum Versenden von Newslettern gedacht sind. Unter anderem ***Sender.net***, ***Rapidmail*** und ***Brevo***. Alle diese Plattformen waren für unser Vorhaben sehr vielversprechend. Wir konnten E-Mails verschicken, ohne im Spam zu landen. Als es aber dazu kam alle E-Mail-Adressen einzubinden bekamen wir – leider – eine sehr persönliche Mail von allen Anbietern, wo wir bestätigen mussten, dass wir eine reale Organisation sind und auch die Anti-Spam-Verordnung unterzeichnen sollen. Da wir uns rechtlich nicht belangen lassen wollten, fielen diese vielversprechenden Tools schnell weg. Dann haben wir World4You verwendet.
 
### Einrichtung der Domain und E-Mail-Adressen
 
Für die Bereitstellung unserer Domain verwendeten wir die Plattform **World4You**. Über die Benutzeroberfläche konnten wir eine eigene Domain registrieren und anschließend zwei dazugehörige E-Mail-Adressen einrichten. Damit uns Outlook nicht als Extern markiert, mussten wir auch noch die DNS-Records bei der Domäne einstellen, also DKIM und SPF.
 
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
 
Aus der HTL Braunau haben sich ca. 300 Leute angemeldet und es haben sich auch nach der Auflösung viele Leute aus unserem privaten Umkreis bei uns gemeldet. Also das Gewinnspiel war durchaus bekannt.
 
<img width="875" height="187" alt="image" src="https://github.com/user-attachments/assets/978fad1d-4d55-472e-ada0-48be98fc5cc3" />
<img width="1917" height="1012" alt="image" src="https://github.com/user-attachments/assets/00f9a18d-eb52-4790-8c1d-5fb40e665e0c" />
<img width="3052" height="1962" alt="image" src="https://github.com/user-attachments/assets/b1085514-1acc-4009-8487-554b79bed369" />
 
### Erkenntnisse aus der Durchführung
 
Während der Durchführung konnten wir mehrere wichtige Erkenntnisse sammeln:
 
- **Domainverwaltung:** Über World4You konnten wir eine eigene Domain registrieren und die dazugehörigen E-Mail-Adressen einrichten.
- **E-Mail-Infrastruktur:** Für eine realistische Simulation ist nicht nur die Gestaltung der E-Mail entscheidend, sondern auch die technische Einrichtung der Absenderdomain (SPF, DKIM).
- **Empfängerverwaltung:** Eine strukturierte Aufteilung der Empfänger erleichtert die Organisation und Auswertung einer größeren Kampagne.
- **Website:** Die zuvor entwickelte Website konnte als zentrale Oberfläche für unseren Test verwendet werden.
- **Sicherheitsmechanismen:** Die Durchführung zeigte, wie wichtig E-Mail-Sicherheitsmechanismen, Spam-Filter und Schutzmaßnahmen gegen Phishing sind.
 
## Quellen
 
- [World4You](https://www.world4you.com/) – Domain-Registrierung und E-Mail-Hosting
- [Vercel](https://vercel.com/) – Website-Hosting mit Continuous Deployment
- [Google Apps Script](https://developers.google.com/apps-script) – Speicherung der Anmeldedaten in Google Sheets
- [Sender.net](https://www.sender.net/) – Newsletter-Tool (erster Versandversuch)
- [Rapidmail](https://www.rapidmail.de/) – Newsletter-Tool (erster Versandversuch)
- [Brevo](https://www.brevo.com/) – Newsletter-Tool (erster Versandversuch)
- Claude (Anthropic) – Vibe-Coding der Website (siehe AI-Prompts oben)
 
