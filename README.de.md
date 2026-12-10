🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Spam Guard

### Weniger Spam, mehr Zeit für die Mails, die zählen.

*GLX Spam Guard prüft eingehende Mails und hält Werbung, Phishing und Betrug aus deinem Posteingang.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Test_14_Tage-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-spamguard/)

---

## 📖 Über GLX Spam Guard

### 🛡️ Was es leistet

Auf deinem Mailserver liegt eine Sperrliste. Steht eine Domain darauf, weist Postfix ihre Mails schon beim Zustellversuch ab – sie erreichen dein Postfach also gar nicht erst. Das ist die härteste Stufe, die es gibt, deutlich schärfer als ein Spamfilter, der nur Punkte vergibt und markiert.

Bisher hieß Pflege dieser Liste: Terminal öffnen, verbinden, Befehle tippen. Dieses Programm nimmt dir das ab. Es verbindet sich selbst mit dem Server, trägt ein, entfernt, zeigt die Liste und räumt hinterher auf.

### ✨ Was drin steckt

🔐 Eingebaute Serververbindung Kein PuTTY, kein plink, keine Zusatzsoftware. Zugangsdaten einmal eintragen – wahlweise Kennwort oder privater Schlüssel – und den Verbindungstest drücken. Kennwörter werden mit der Windows-eigenen Verschlüsselung abgelegt, nicht im Klartext: lesen kann sie nur dein Benutzerkonto auf diesem Rechner.

✍️ Eintragen von Hand Adressen oder Domains untereinander ins Feld, fertig. Die Schreibweise ist egal – name@beispiel.de, beispiel.de oder @beispiel.de führen zum selben Ergebnis. Du kannst also eine Absenderadresse direkt aus der Mail kopieren.

📧 Eintragen aus E-Mail-Dateien Lege .eml-Dateien in den Eingangsordner, zieh sie ins Fenster oder wähle sie über einen Knopf aus. Das Programm liest den Absender selbst heraus.

🧹 Clean – Eintragen & Aufräumen Ein Klick arbeitet den ganzen Eingang ab: auslesen, auf dem Server eintragen, mit der Serverliste gegenprüfen und die erledigten Dateien nach „eingetragen“ verschieben. Verschoben wird erst NACH dem Gegencheck – so verschwindet keine Datei, ohne dass die Domain wirklich gesperrt wurde.

⏱️ Selbsttätig im Hintergrund Alle fünf Minuten schaut das Programm nach, ob neue Dateien im Eingang liegen, und erledigt sie allein. Danach erscheint eine Meldung mit den Zahlen: wie viele Mails, wie viele Domains, wie viele neu, wie lange es gedauert hat.

🔎 Spam-Liste mit Suche Die komplette Serverliste auf einen Blick, jeder Eintrag zum Aufklappen. Oben eine Zusammenfassung, ein Suchfeld für die Frage „steht diese Domain schon drauf?“ und ein Rechtsklick-Menü zum Entfernen einzelner Einträge.

📊 Verlauf und Bericht Jeder Vorgang wird mitgeschrieben, ausgewertet nach Monaten. Dazu ein Knopf, der den aktuellen Mail-Security-Bericht vom Server holt und im Browser öffnet.

🔘 Symbol in der Taskleiste Das Programm läuft im Hintergrund weiter, wenn du das Fenster schließt. Das Symbol im Infobereich zeigt mit einem farbigen Punkt, ob eine Verbindung steht, und führt über sein Menü zurück ins Programm.

### 🛡️ Zwei Sicherungen, die zählen

Eigene Domains werden NIE gesperrt. Trägst du sie versehentlich ein, weist das Programm sie ab – auch dann, wenn sie über Umwege in einer E-Mail auftauchen.

Weitergeleitete Mails werden erkannt. Leitet dein Server eine Nachricht intern weiter, schreibt er den Absender um, und in der Kopfzeile steht plötzlich deine eigene Domain. Ohne diese Erkennung würde die Sperrliste den eigenen Mailserver lahmlegen. Das Programm löst die Umschreibung auf und nimmt die echte Domain.

### 🤝 Zusammen mit dem GLX Mail Guard

Hast du eine Nextcloud, gibt es dazu die App GLX Mail Guard. Beide gleichen ihre Sperrlisten ab, und der Mail Guard räumt auch die Mailkonten auf, die Nextcloud von anderen Anbietern abholt. Es gibt ihn auf glx-tools.de.

### ⚖️ Und was es nicht macht

Es verändert nichts an deinen Mails und liest keine Inhalte. Aus einer .eml wird ausschließlich die Absenderadresse gelesen, mehr nicht. Die Sperrlogik selbst bleibt dort, wo sie hingehört: auf dem Server.

---

## 📸 Überblick & Screenshots

### 1️⃣ Übersicht: Mailserver, Postfächer und Protokoll

<p align="center"><img src="screenshots/01.png" alt="Übersicht: Mailserver, Postfächer und Protokoll" width="850"></p>

### 2️⃣ Absender und Domains sperren

<p align="center"><img src="screenshots/02.png" alt="Absender und Domains sperren" width="850"></p>

### 3️⃣ Mail-Security-Bericht

<p align="center"><img src="screenshots/03.png" alt="Mail-Security-Bericht" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Automatische Spam-Prüfung:** Eingehende Mails werden geprüft. Werbung, Phishing und Betrugsmails landen nicht mehr in deinem Posteingang.
- 🧩 **Einmal melden, für immer gesperrt:** Melde einen Absender einmal, und Spam Guard merkt es sich.
- ⚙️ **Sperr- und Erlaubt-Listen:** Ganze Domains sperren oder vertrauenswürdige Absender immer durchlassen, mit Suche und Seitenumschaltung.
- 🔒 **Einfach korrigieren:** Falsch einsortierte Mails korrigierst du mit einem Klick.
- 📂 **Schalter pro Postfach:** Die Spam-Prüfung lässt sich für jedes Postfach einzeln ein- und ausschalten.
- ⚡ **Arbeitet mit GLX Mail Guard:** Gemeinsame Sperrliste mit GLX Mail Guard und GLX Mail, damit alle davon profitieren.
- 🎨 **Mail-Sicherheitsbericht:** Gesperrte Mails, häufigste Domains, zuletzt Gesperrtes und Dienststatus auf einen Blick, auch auf dem Handy.
- 🌍 **Leicht und leise:** Läuft im Hintergrund und bremst deinen PC nicht aus. Hinweise im GLX-Stil.
- 🛠️ **Privat:** Deine Mails bleiben auf deinem eigenen System. Ohne dein Zutun wird nichts hochgeladen.
- 📊 **12 Designs, zwei Sprachen:** Deutsch und Englisch, eingebaute Hilfe, 14 Tage kostenlos testen.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

### 🧭 Welches der vier Programme ist für dich?

GLX Spam Guard, GLX MailGuard Server, GLX Mail Guard und GLX Mail Reload bilden zusammen den GLX Spamschutz. Jedes läuft an einer anderen Stelle:

| Programm | Läuft auf | Gedacht für | Kurz gesagt |
|---|---|---|---|
| 💠 **GLX Spam Guard** | Windows-PC (Windows 10 oder 11, 64 Bit) | Wer seinen eigenen Mailserver (Plesk oder Linux mit Postfix) bequem vom Windows-PC aus pflegen will | Sperrt Absender per SSH direkt auf dem Mailserver, räumt Postfächer auf, holt den Mail-Security-Bericht |
| 🖥️ **GLX MailGuard Server** | Eigener Mailserver (Linux mit Plesk und Postfix, PHP 8.2, MariaDB) | Wer einen eigenen Mailserver betreibt, auch mit Kunden-Domains, und alles als Web-App im Browser verwalten will (GLX Browser, Chrome, Edge, Firefox oder Safari, auch am Handy) | Blacklist und Whitelist des Servers, Domains und Postfächer aus Plesk, Regeln, Entsperranträge, Spam-Check und Bericht |
| ☁️ **GLX Mail Guard** | Nextcloud 30 bis 34 mit der App Nextcloud Mail | Wer in Nextcloud Mail Konten bei Gmail, web.de, GMX oder anderen Anbietern abruft | Eine Sperrliste für alle Konten, Mails gesperrter Absender wandern in den Papierkorb |
| 🔄 **GLX Mail Reload** | Nextcloud 31 bis 34 mit der App Nextcloud Mail | Alle, die Nextcloud Mail benutzen | Zeigt neue Mails ohne Neuladen der Seite und kopiert die Absender-Domain per Rechtsklick |

### 🔗 So spielen die vier zusammen

- 💠 ⇄ ☁️ **Spam Guard und Mail Guard** gleichen ihre Sperrlisten in beide Richtungen ab. Was in einem gesperrt oder freigegeben wird, steht danach auch im anderen.
- 💠 ⇄ 🖥️ **Spam Guard und MailGuard Server** arbeiten mit derselben Sperrliste auf dem Mailserver. Seit MailGuard Server 0.2.6 verbindet sich der Spam Guard auch direkt mit ihm: Adresse eintragen, mit dem MailGuard-Konto anmelden, Zugriff erlauben, ein Token ist nicht nötig.
- ☁️ ➜ 🖥️ **Mail Guard** sperrt Domains auf Wunsch per SSH auch auf dem Mailserver. Dafür nutzt er das Serverskript `spam-blacklist`, das mit dem Spam Guard kommt. Eine Sperrliste aus der Nextcloud (TXT) lässt sich im MailGuard Server importieren.
- 🔄 ➜ 💠 **Mail Reload** legt per Rechtsklick in Nextcloud Mail die Absender-Domain (`@beispiel.de`) oder die ganze Adresse in die Zwischenablage. Im Spam Guard sperrst du sie dann mit „Aus Zwischenablage sperren“.
- ✉️ **GLX Mail** (Windows und macOS): Ein Rechtsklick im Spam-Ordner setzt den Absender auf die Server-Blacklist. Das landet im Mail Guard und im MailGuard Server.

### 🗂️ 11 Seiten in 5 Bereichen

| Bereich | Seite | Was du dort machst |
|---|---|---|
| 🏠 Start | **Übersicht** | Server, Postfächer, Mail Guard, letzter Spam-Check und Protokoll auf einen Blick |
| 🚫 Sperren | **Absender sperren** | Adressen oder Domains eintippen, aus E-Mail-Dateien lesen oder aus der Zwischenablage holen |
| 🚫 Sperren | **Eingang** | Spam-Mails als `.eml` ablegen oder ins Fenster ziehen: Absender werden ausgelesen, gesperrt, die Dateien danach weggeräumt |
| 🚫 Sperren | **Blacklist** | Alle gesperrten Domains und Adressen, mit Suche, Details, Freigeben, Export und Import |
| 🚫 Sperren | **Whitelist** | IP-Adressen und Netze, die der Mailserver nie sperrt (z. B. das eigene Büro) |
| 📬 Postfächer | **Postfächer** | Eigene IMAP-Postfächer bei anderen Anbietern (z. B. Gmail) und alle Postfächer auf dem Server mit Schalter „Spam-Check an/aus“ |
| 📬 Postfächer | **Mail Guard** | Abgleich mit GLX Mail Guard in der Nextcloud, Sperrliste in beide Richtungen |
| 📊 Auswertung | **Mail-Security-Bericht** | Spam, Viren, Blacklist, SPF, DKIM und DMARC, direkt im Programm |
| 📊 Auswertung | **Verlauf und Protokoll** | Was wann gesperrt und aufgeräumt wurde, nach Monaten ausgewertet |
| 🖥️ Server | **Domains und Postfächer** | Alle Domains, Subdomains und Postfächer vom Mailserver (Plesk), geholt beim Start und alle 6 Stunden; per Häkchen auswählen, was geprüft wird |
| 🖥️ Server | **Verbindung** | SSH-Zugang zum Mailserver, Schlüssel, eigene Domains, Server-Skript einspielen |

### 🚫 So wird gesperrt

- ✍️ **Jede Schreibweise geht:** `name@beispiel.de`, `beispiel.de` oder `@beispiel.de`.
- 📥 **Vier Wege hinein:** von Hand, aus `.eml`-Dateien (Eingang, Ziehen ins Fenster, Knopf), aus der Zwischenablage und per Import.
- 🎯 **Adresse bleibt Adresse:** Eine einzelne Adresse sperrt nur diese Adresse. Große Anbieter wie gmail.com, gmx.de oder web.de werden nie als ganze Domain gesperrt.
- 🧱 **Dreifach auf dem Mailserver:** Sender-Liste von Postfix, Kopfzeilen-Prüfung (Absenderzeile) und globale Plesk-Liste. Die Mails werden schon beim Einliefern abgewiesen.
- 🗣️ **Abweisung in zwei Sprachen:** „Abgewiesen: Absender steht auf der Sperrliste“ / „Rejected: sender is on the block list“.
- 🛡️ **Eigene Domains sind tabu:** Eigene Domains und ihre Subdomains werden nie gesperrt. Alle Domains auf dem Server gelten automatisch als eigene.
- ↪️ **Weiterleitungen erkannt:** Schreibt der Server den Absender beim Weiterleiten um, nimmt GLX Spam Guard die echte Domain statt der eigenen.
- 🔎 **Details zu jedem Eintrag:** Art, Datum und Uhrzeit, Grund oder Vermerk, Quelle (von Hand, Mail Guard, GLX Mail, Eingang, Import), in welchen Listen er steht, wie oft der Mailserver ihn abgewiesen hat, die letzten Abweisungen und der Verlauf auf dem Server. Dazu „Kopieren“, „Freigeben“ und „In Plesk global eintragen“.
- 📤 **Export und Import:** Blacklist und Whitelist als CSV für Excel (mit Datum, Grund und Quelle) oder als Textdatei.

### 🧹 Spam-Check in den Postfächern

- 🖥️ **Auf dem eigenen Server:** Die angehakten Postfächer werden per SSH direkt auf dem Server durchsucht, ganz ohne Kennwort.
- 🌍 **Bei anderen Anbietern:** Eigene Postfächer per IMAP, zum Beispiel bei Gmail.
- 🗑️ **Papierkorb statt Löschen:** Mails von gesperrten Absendern kommen in den Papierkorb. Papierkorb, Gesendet, Entwürfe und Spam-Ordner bleiben unberührt.
- ⏱️ **Von selbst:** Postfächer automatisch prüfen (Takt in Minuten einstellbar), Eingangsordner automatisch abarbeiten, dazu „Spam-Check jetzt“ (F5) und „Spam-Check abbrechen“.
- 🔔 **Meldung unten rechts:** Nach einem Lauf mit Funden, im eingestellten Design, nimmt keinem Fenster den Fokus.

### 📊 Der Mail-Security-Bericht

GLX Spam Guard meldet sich per SSH an und liest die Daten nur. Auf dem Server wird nichts installiert, kein Skript und kein Zeitplan bleibt zurück.

| Teil des Berichts | Was du siehst |
|---|---|
| 📈 Kacheln | Angenommene, abgewiesene und als Spam erkannte Mails, dazu „Geblockt“ |
| 🌐 Top-Domains heute | Die häufigsten Absender-Domains mit Anzahl |
| ⛔ Letzte Blockierungen | Domain, Anzahl und Uhrzeit |
| 🧪 SpamAssassin | Als Spam erkannte Mails |
| 🦠 ClamAV | Gefundene Viren und das Alter der Virensignaturen |
| 🚫 Blacklist | Die Sperrliste und ihre Treffer |
| 🔏 DNS | SPF, DKIM und DMARC je Domain und Subdomain, mit Zahl der Postfächer und Hinweisen, was fehlt |
| 📨 DMARC-Reports | Die Auswertungen aus dem DMARC-Postfach |
| ⚙️ Dienste | Zustand von Postfix, Dovecot, SpamAssassin und ClamAV |

Auf Wunsch kommt der Bericht jeden Tag zur eingestellten Uhrzeit per Mail an den Empfänger deiner Wahl (Domains, DKIM-Selektor und DMARC-Postfach einstellbar). Die Ansicht passt auch aufs Handy.

### 🔐 Verbindung zum Mailserver

- 🔑 Anmeldung mit Kennwort oder privatem Schlüssel. Einen ed25519-Schlüssel erzeugt das Programm mit einem Klick, samt fertigem Befehl für den Server zum Kopieren.
- 🧷 Der Schlüssel des Servers wird beim ersten Verbinden gemerkt und danach jedes Mal geprüft.
- 🔒 Kennwörter liegen mit der Windows-eigenen Verschlüsselung ab, lesbar nur für dein Benutzerkonto.
- 📜 Das Serverskript `spam-blacklist` spielt GLX Spam Guard selbst per SSH ein („Server-Skript einspielen“). Die alte Fassung bleibt als Sicherung daneben. Beim Start prüft das Programm, ob auf dem Server eine ältere Fassung liegt.

### ⚙️ Einstellungen

<details><summary>6 Seiten: Design, Sprache, Automatik und Windows, Täglicher Bericht, Lizenz, Updates</summary>

| Seite | Was du einstellst |
|---|---|
| 🎨 Design | 12 Designs: GLX Neon, Dunkel, Hell, Schwarz, Ozean, Wald, Abendrot, Rubin, Sand, Lavendel, Silbermuschel und Hoher Kontrast |
| 🌍 Sprache | Deutsch oder Englisch, gilt auch für das Menü im Infobereich, die Meldungen und den Bericht |
| 🪟 Automatik und Windows | Postfächer automatisch prüfen, Eingang automatisch abarbeiten, Meldung nach jedem Lauf, Vermerk beim Sperren, beim Schließen im Infobereich weiterlaufen, mit Windows starten (still im Infobereich), Hauptfenster beim Windows-Start anzeigen |
| 📨 Täglicher Bericht | Bericht jeden Tag verschicken, Uhrzeit, Empfänger, Domains, DKIM-Selektor, DMARC-Postfach |
| 🔑 Lizenz | GLX-Token eintragen, prüfen oder entfernen |
| ⬇️ Updates | Alle 6 Stunden bei glx-tools.de nachfragen; Updates sind digital unterschrieben und werden vor dem Start geprüft |

</details>

### 🧰 Bedienung

- 🪟 Titelleiste, Menüs (Datei, Sperren, Bericht, Extras, Hilfe), Werkzeugleiste, Seitenleiste und Statusleiste wie in GLX Mail für Windows.
- ↔️ Alle Bereiche und Tabellenspalten lassen sich verschieben, die Größen bleiben gespeichert.
- 🔘 Symbol im Infobereich mit farbigem Punkt für den Verbindungsstatus.
- ⌨️ Tasten: **F1** Hilfe · **F5** Spam-Check jetzt · **Strg+,** Einstellungen · **Esc** Pop-up oder Menü schließen.
- 📖 Eingebaute Hilfe mit Suche in 10 Themen: Erste Schritte, Absender sperren, Eingang, Blacklist und Whitelist, Postfächer und Spam-Check, Mail Guard (Nextcloud), Mail-Security-Bericht, Verbindung und SSH-Schlüssel, Lizenz und Testzeit, Tasten.
- 🧪 14 Tage alle Funktionen. Danach sammelt und zeigt GLX Spam Guard weiter, Funde werden vorgemerkt und nach dem Freischalten mit einem Klick gesperrt.
<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Windows 10 oder Windows 11 (64 Bit)
- Microsoft WebView2 (in Windows 11 enthalten)

---

## 🧪 Testzeitraum & Lizenz

14 Tage kostenlos, danach Lizenz über [glx-tools.de](https://glx-tools.de).

---

## 🔐 Datenschutz

Deine Mails bleiben auf deinem eigenen System. Ohne dein Zutun wird nichts hochgeladen.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-spamguard/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Spam Guard gehört zu diesen GLX Programmgruppen:

**GLX Mail & Spamschutz** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Server](https://github.com/Dreamdancer100/GLX-Mail-Server) – Mailserver für deine externen E-Mail-Konten
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – E-Mail-Programm für Windows mit Kalender und Adressbuch
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – dein eigenes GLX Postfach mit Kalender, Adressbuch und Sicherung
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud-App: eine Sperrliste für alle Mailkonten
- [GLX MailGuard Server](https://github.com/Dreamdancer100/GLX-MailGuard-Server) – Spam- und Mailschutz für deinen eigenen Mailserver
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud-App, die Nextcloud Mail aktuell hält

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann. Alle Rechte vorbehalten.  
Dies ist proprietäre kommerzielle Software. Es wird keine Open-Source-Lizenz gewährt. Dieses Repository enthält nur Release-Downloads und Dokumentation; der Quelltext wird nicht veröffentlicht.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
