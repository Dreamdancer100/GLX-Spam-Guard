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

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🧭 Which of the four programs is right for you?

GLX Spam Guard, GLX MailGuard Server, GLX Mail Guard and GLX Mail Reload together make up the GLX spam protection. Each one runs in a different place:

| Program | Runs on | Made for | In short |
|---|---|---|---|
| 💠 **GLX Spam Guard** | Windows PC (Windows 10 or 11, 64-bit) | Anyone who wants to manage their own mail server (Plesk or Linux with Postfix) comfortably from a Windows PC | Blocks senders directly on the mail server via SSH, cleans up mailboxes, fetches the mail security report |
| 🖥️ **GLX MailGuard Server** | Your own mail server (Linux with Plesk and Postfix, PHP 8.2, MariaDB) | Anyone running their own mail server, also with customer domains, who wants to manage everything as a web app in the browser (GLX Browser, Chrome, Edge, Firefox or Safari, also on the phone) | Server blacklist and whitelist, domains and mailboxes from Plesk, rules, unblock requests, spam check and report |
| ☁️ **GLX Mail Guard** | Nextcloud 30 to 34 with the Nextcloud Mail app | Anyone who fetches accounts from Gmail, web.de, GMX or other providers in Nextcloud Mail | One block list for all accounts, mail from blocked senders goes to the trash |
| 🔄 **GLX Mail Reload** | Nextcloud 31 to 34 with the Nextcloud Mail app | Everyone using Nextcloud Mail | Shows new mail without reloading the page and copies the sender domain with a right-click |

### 🔗 How the four work together

- 💠 ⇄ ☁️ **Spam Guard and Mail Guard** sync their block lists in both directions. Whatever is blocked or released in one then shows up in the other.
- 💠 ⇄ 🖥️ **Spam Guard and MailGuard Server** work with the same block list on the mail server. Since MailGuard Server 0.2.6, Spam Guard can also connect to it directly: enter the address, sign in with the MailGuard account, allow access, no token needed.
- ☁️ ➜ 🖥️ **Mail Guard** can also block domains on the mail server via SSH. It uses the server script `spam-blacklist` that comes with Spam Guard. A block list from Nextcloud (TXT) can be imported into MailGuard Server.
- 🔄 ➜ 💠 **Mail Reload** puts the sender domain (`@example.com`) or the full address on the clipboard with a right-click in Nextcloud Mail. In Spam Guard you then block it with “Block from clipboard”.
- ✉️ **GLX Mail** (Windows and macOS): a right-click in the spam folder puts the sender on the server blacklist. It lands in Mail Guard and in MailGuard Server.

### 🗂️ 11 pages in 5 sections

| Section | Page | What you do there |
|---|---|---|
| 🏠 Start | **Overview** | Server, mailboxes, Mail Guard, last spam check and the log at a glance |
| 🚫 Block | **Block senders** | Type addresses or domains, read them from email files or take them from the clipboard |
| 🚫 Block | **Inbox** | Drop spam mails as `.eml` or drag them into the window: senders are read, blocked and the files tidied away |
| 🚫 Block | **Blacklist** | All blocked domains and addresses, with search, details, unblocking, export and import |
| 🚫 Block | **Whitelist** | IP addresses and networks the mail server never blocks (e.g. your own office) |
| 📬 Mailboxes | **Mailboxes** | Your own IMAP mailboxes at other providers (e.g. Gmail) and all mailboxes on the server with a “spam check on/off” switch |
| 📬 Mailboxes | **Mail Guard** | Sync with GLX Mail Guard in Nextcloud, block list in both directions |
| 📊 Analysis | **Mail security report** | Spam, viruses, blacklist, SPF, DKIM and DMARC, right inside the program |
| 📊 Analysis | **History and log** | What was blocked and cleaned up when, analysed by month |
| 🖥️ Server | **Domains and mailboxes** | All domains, subdomains and mailboxes from the mail server (Plesk), fetched at start and every 6 hours; tick what gets checked |
| 🖥️ Server | **Connection** | SSH access to the mail server, key, own domains, install the server script |

### 🚫 How blocking works

- ✍️ **Any spelling works:** `name@example.com`, `example.com` or `@example.com`.
- 📥 **Four ways in:** by hand, from `.eml` files (inbox, drag into the window, button), from the clipboard and by import.
- 🎯 **An address stays an address:** a single address only blocks that address. Large providers such as gmail.com, gmx.de or web.de are never blocked as a whole domain.
- 🧱 **Three places on the mail server:** Postfix sender list, header check (From line) and the global Plesk list. Mails are rejected right at delivery.
- 🗣️ **Rejection in two languages:** “Abgewiesen: Absender steht auf der Sperrliste” / “Rejected: sender is on the block list”.
- 🛡️ **Own domains are off limits:** your own domains and their subdomains are never blocked. All domains on the server automatically count as your own.
- ↪️ **Forwarding detected:** if the server rewrites the sender when forwarding, GLX Spam Guard takes the real domain instead of your own.
- 🔎 **Details for every entry:** type, date and time, reason or note, source (by hand, Mail Guard, GLX Mail, inbox, import), which lists it is in, how often the mail server rejected it, the latest rejections and the history on the server. Plus “Copy”, “Unblock” and “Add to Plesk global”.
- 📤 **Export and import:** blacklist and whitelist as CSV for Excel (with date, reason and source) or as a text file.

### 🧹 Spam check in the mailboxes

- 🖥️ **On your own server:** ticked mailboxes are searched directly on the server via SSH, without any password.
- 🌍 **At other providers:** your own mailboxes via IMAP, for example at Gmail.
- 🗑️ **Trash instead of deleting:** mails from blocked senders go to the trash. Trash, Sent, Drafts and spam folders are left alone.
- ⏱️ **On its own:** check mailboxes automatically (interval in minutes), process the inbox folder automatically, plus “Spam check now” (F5) and “Cancel spam check”.
- 🔔 **Message bottom right:** after a run with findings, in the chosen design, without stealing focus from any window.

### 📊 The mail security report

GLX Spam Guard signs in via SSH and only reads the data. Nothing is installed on the server, no script and no schedule remains.

| Part of the report | What you see |
|---|---|
| 📈 Tiles | Accepted, rejected and spam-flagged mails, plus “Blocked” |
| 🌐 Top domains today | The most frequent sender domains with count |
| ⛔ Latest blocks | Domain, count and time |
| 🧪 SpamAssassin | Mails detected as spam |
| 🦠 ClamAV | Viruses found and the age of the virus signatures |
| 🚫 Blacklist | The block list and its hits |
| 🔏 DNS | SPF, DKIM and DMARC per domain and subdomain, with number of mailboxes and hints on what is missing |
| 📨 DMARC reports | The reports from the DMARC mailbox |
| ⚙️ Services | State of Postfix, Dovecot, SpamAssassin and ClamAV |

If you like, the report arrives by mail every day at the set time to the recipient of your choice (domains, DKIM selector and DMARC mailbox adjustable). The view also fits on a phone.

### 🔐 Connection to the mail server

- 🔑 Sign in with password or private key. The program creates an ed25519 key with one click, together with the ready-made command for the server to copy.
- 🧷 The server's host key is remembered on the first connection and checked every time after that.
- 🔒 Passwords are stored with Windows' own encryption, readable only by your user account.
- 📜 GLX Spam Guard installs the server script `spam-blacklist` itself via SSH (“Install server script”). The old version is kept as a backup. At start the program checks whether an older version is on the server.

### ⚙️ Settings

<details><summary>6 pages: Design, Language, Automation and Windows, Daily report, Licence, Updates</summary>

| Page | What you set |
|---|---|
| 🎨 Design | 12 designs: GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silver Shell and High contrast |
| 🌍 Language | German or English, also applies to the notification area menu, the messages and the report |
| 🪟 Automation and Windows | Check mailboxes automatically, process inbox automatically, message after each run, note when blocking, keep running in the notification area when closed, start with Windows (quietly in the notification area), show main window when Windows starts |
| 📨 Daily report | Send the report every day, time, recipient, domains, DKIM selector, DMARC mailbox |
| 🔑 Licence | Enter, check or remove the GLX token |
| ⬇️ Updates | Ask glx-tools.de every 6 hours; updates are digitally signed and checked before they start |

</details>

### 🧰 Handling

- 🪟 Title bar, menus (File, Block, Report, Extras, Help), toolbar, sidebar and status bar like GLX Mail for Windows.
- ↔️ All panes and table columns can be resized, sizes are remembered.
- 🔘 Notification area icon with a coloured dot for the connection state.
- ⌨️ Keys: **F1** help · **F5** spam check now · **Ctrl+,** settings · **Esc** close pop-up or menu.
- 📖 Built-in help with search in 10 topics: Getting started, Block senders, Inbox, Blacklist and whitelist, Mailboxes and spam check, Mail Guard (Nextcloud), Mail security report, Connection and SSH key, Licence and trial, Keys.
- 🧪 All functions for 14 days. After that GLX Spam Guard keeps collecting and showing; findings are noted and blocked with one click after activation.
<!-- glx-inhalt:end -->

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
