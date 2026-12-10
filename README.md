🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Spam Guard

### Less spam, more time for the mail that matters.

*GLX Spam Guard checks your incoming email and keeps advertising, phishing and scam out of your inbox.* ⚡

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-spamguard/)

---

## 📖 About GLX Spam Guard

### What it does

Your mail server has a block list. If a domain is on it, Postfix rejects its mails already at the delivery attempt, so they never reach your mailbox. That is the hardest level there is, much stricter than a spam filter that only gives points and marks.

Until now, maintaining this list meant: open a terminal, connect, type commands. This program does it for you. It connects to the server itself, adds, removes, shows the list and cleans up afterwards.

### What is inside

Built-in server connection: no PuTTY, no plink, no extra software. Enter your login once, password or private key, and press the connection test. Passwords are stored with Windows' own encryption, not in plain text: only your user account on this computer can read them.

Add by hand: addresses or domains one per line, done. The spelling does not matter: name@example.com, example.com or @example.com all lead to the same result, so you can copy a sender address straight from the mail.

Add from email files: put .eml files into the inbox folder, drag them into the window or pick them with a button. The program reads the sender itself.

Clean, add and tidy up: one click works through the whole inbox: read, add on the server, cross-check with the server list and move finished files to "eingetragen". Files are only moved AFTER the cross-check, so no file disappears without the domain really being blocked.

Automatic in the background: every five minutes the program checks for new files in the inbox and handles them on its own. Afterwards a message shows the numbers: how many mails, how many domains, how many new, how long it took.

Spam list with search: the complete server list at a glance, every entry expandable. A summary at the top, a search field for "is this domain already on it?" and a right-click menu to remove single entries.

History and report: every action is logged and evaluated by month. Plus a button that fetches the current mail security report from the server and opens it in the browser.

Tray icon: the program keeps running in the background when you close the window. The icon in the notification area shows with a coloured dot whether a connection is up, and its menu leads back into the program.

### Two safeguards that matter

Your own domains are NEVER blocked. If you add them by mistake, the program rejects them, even when they turn up in an email by a detour.

Forwarded mails are recognised. When your server forwards a message internally, it rewrites the sender, and suddenly your own domain is in the header. Without this detection the block list would cripple your own mail server. The program resolves the rewrite and takes the real domain.

### Together with GLX Mail Guard

If you have a Nextcloud, there is the app GLX Mail Guard. Both sync their block lists, and Mail Guard also cleans up the mail accounts that Nextcloud fetches from other providers. It is available at glx-tools.de.

### And what it does not do

It changes nothing in your mails and reads no content. Only the sender address is read from an .eml file, nothing more. The blocking logic itself stays where it belongs: on the server.

---

## 📸 Overview & Screenshots

### 1️⃣ Overview: mail server, mailboxes and log

<p align="center"><img src="screenshots/01.png" alt="Overview: mail server, mailboxes and log" width="850"></p>

### 2️⃣ Block senders and domains

<p align="center"><img src="screenshots/02.png" alt="Block senders and domains" width="850"></p>

### 3️⃣ Mail security report

<p align="center"><img src="screenshots/03.png" alt="Mail security report" width="850"></p>

---

## ✨ Features

- 🚀 **Automatic spam check:** Incoming mail is checked and advertising, phishing and scam messages are kept out of the inbox.
- 🧩 **Report once, blocked forever:** Report a sender one time and Spam Guard remembers it.
- ⚙️ **Block and allow lists:** Block whole domains or always let trusted senders through, with search and paging.
- 🔒 **One-click correction:** Wrongly sorted mail is fixed with a single click.
- 📂 **Per-mailbox switch:** Turn the spam check on or off for every mailbox.
- ⚡ **Works with GLX Mail Guard:** Shared blocklist with GLX Mail Guard and GLX Mail, so every user benefits.
- 🎨 **Mail security report:** Blocked mails, top domains, last blocks and service status at a glance, also on phones.
- 🌍 **Light and quiet:** Runs in the background without slowing down your computer; notifications in GLX style.
- 🛠️ **Private:** Your mails stay on your own system; nothing is uploaded without your action.
- 📊 **12 designs, two languages:** German and English, built-in help, free 14-day trial.

---

## 🧩 Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft WebView2 (included in Windows 11)

---

## 🧪 Trial & License

Free for 14 days, then a licence from [glx-tools.de](https://glx-tools.de).

---

## 🔐 Privacy

Your mails stay on your own system. Nothing is uploaded without your action.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-spamguard/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Spam Guard belongs to these GLX program groups:

**GLX Mail & spam protection** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-mail&type=repositories)
- [GLX Mail Server](https://github.com/Dreamdancer100/GLX-Mail-Server) – high-end mail server for your external mail accounts
- [GLX Mail Windows](https://github.com/Dreamdancer100/GLX-Mail-Windows) – mail client for Windows with calendar and address book
- [GLX Mail Postfach](https://github.com/Dreamdancer100/GLX-Mail-Postfach-Mailbox-) – your own GLX mailbox with calendar, address book and backup
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud app: one block list for all mail accounts
- [GLX MailGuard Server](https://github.com/Dreamdancer100/GLX-MailGuard-Server) – self-hosted spam and mail protection for your mail server
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud app that keeps Nextcloud Mail up to date

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
