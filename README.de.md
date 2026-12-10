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
