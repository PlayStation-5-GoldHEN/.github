<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=PS5+%2F%2F+GOLDHEN;PAYLOAD+%2F%2F+PACKAGE+QUEUE;UPDATE+BLOCKER+%2F%2F+BACKUPS" alt="PlayStation 5 GoldHEN">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+SCANNING+HOST...;%3E+PAYLOAD+STAGED;%3E+QUEUE+ARMED;%3E+CONSOLE+LINKED" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ ONE PC // ONE CONSOLE // NO USB WALK ✦</h2>

<p align="center">
  A free Windows companion for GoldHEN. Payload upload over the local network, a package queue that installs one item at a time, update blocking and a backup folder you can actually find.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

The console part is the easy part. The messy part is everything around it: carrying a payload on a stick, remembering which package is which, hoping an update banner does not land mid-session. The companion keeps it on the PC side where files belong. It finds the console on the network, stages the payload and reports the response, so a failed send is visible as a failed send.

Packages get a queue instead of a folder shuffle. Files are read for title, size and version before anything installs, duplicate versions are flagged, and the queue stays on one item until the console confirms it.

Backups and updates close the loop: saves copied off on a schedule, updates blocked by entry so a firmware prompt waits for you. One free build, Windows 10 or 11, run as Administrator.

<details>
<summary>📑 Contents</summary>

1. [Payload Link](#-payload-link)
2. [Package Queue](#-package-queue)
3. [Backups and Updates](#-backups-and-updates)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About GoldHEN](#-about-goldhen)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-PAYLOAD_LINK-00C853?style=for-the-badge"> PAYLOAD LINK

- 🌐 **Network Discovery** — the tool finds the console on the local network and shows the address it will use.
- 📤 **Payload Staging** — the binary is staged on the PC and sent over the link, with the console response logged line by line.
- 🧾 **Result Report** — a clear success or failure per attempt, with the port and the exact reply, so a silent miss is obvious.
- 🔁 **Reuse** — the last working setup is kept, so the second console of the night is a click.

### <img src="https://img.shields.io/badge/02-PACKAGE_QUEUE-00B8D4?style=for-the-badge"> PACKAGE QUEUE

- 📦 **Read Before Install** — title, version and size are parsed from the file before it goes anywhere.
- 🧮 **Duplicate Flag** — two packages with the same title and version are marked, so a second install is a decision.
- ⏳ **One at a Time** — the queue holds each item until the console confirms, instead of pushing everything at once.
- 📝 **Install Log** — what went in, when, and from which folder.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-BACKUPS_%26_UPDATES-7C4DFF?style=for-the-badge"> BACKUPS AND UPDATES

- 💾 **Save Backup** — saves pulled from the console into a dated folder, with a manifest of what was copied.
- 🔒 **Update Blocker** — update entries held so a firmware prompt waits for a manual decision.
- 🗂️ **Homebrew List** — installed homebrew with launch notes and the payload version it was tested against.
- 🧹 **Space Report** — console storage usage per category, with the largest items named.

<p align="center">
  <img src="https://img.shields.io/badge/SAVE-MANIFEST-FF00D4?style=flat-square">
  <img src="https://img.shields.io/badge/UPDATE-HOLD-00D9FF?style=flat-square">
  <img src="https://img.shields.io/badge/STORAGE-MAP-00FF88?style=flat-square">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF9100,50:FF00D4,100:7C4DFF&height=3&section=header" width="100%">
</p>

## 📋 MODULE OVERVIEW

| Module | What it does | Hotkey |
|--------|--------------|--------|
| Network Scan | Finds the console on the LAN | F1 |
| Payload Send | Stages and sends the binary | F2 |
| Result Report | Logs the console reply per attempt | F3 |
| Package Queue | Installs one item at a time | F4 |
| Duplicate Flag | Marks same title and version | F5 |
| Install Log | Records what went in and when | F6 |
| Save Backup | Copies saves with a manifest | F7 |
| Update Blocker | Holds update entries | F8 |
| Homebrew List | Installed items with launch notes | Mouse4 |
| Storage Map | Usage per category | Mouse5 |
| Profile Switch | Keeps the last working setup | INSERT |

## 🚀 WHY CHOOSE PLAYSTATION 5 GOLDHEN

- ✅ Files stay on the PC, where they can be checked, moved and backed up.
- ✅ The package queue installs in order instead of pushing everything at once.
- ✅ Backup manifests make a restore a list, not a guess.
- ✅ Every module is open on a free install, with no paid tier.

## 💡 Why Use It

- 🎮 A failed payload is reported as a failure instead of a silent nothing.
- 🔍 Title and version are read before install, so a duplicate is visible first.
- 🧭 Update holds keep a session from ending in the middle of a firmware prompt.
- ⚡ Backups in dated folders make a lost save a small setback.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,100:00FF88&height=3&section=header" width="100%">
</p>

## 🎮 ABOUT GOLDHEN

| Field | Details |
|-------|---------|
| Project | GoldHEN |
| Type | Homebrew enabler payload |
| Scope | Homebrew, package installs, save management |
| Companion | Windows PC tool |
| Platform | PlayStation 5 console, Windows PC |
| Format | Network payload over LAN |

GoldHEN is the widely used homebrew enabler for PlayStation consoles, and the Windows companion keeps its payload, packages and backups organised from the PC.

## ❓ FAQ

**Do I need to run it as Administrator?**
Yes — admin rights are required for the network writes and the file work.

**Does the tool include the payload?**
No, it manages and sends a payload you already have; the console side stays the same.

**Is it free?**
Yes, every module downloads at no cost and nothing sits behind a paid version.

**Which firmware is supported?**
The support list follows the payload you load, and the app shows the version the setup was tested against.

**Does it run on Windows 11?**
Yes, it targets Windows 10 and 11 on 64-bit builds.

## 🔎 SEO KEYWORDS

ps5 goldhen, playstation 5 goldhen, goldhen payload, ps5 payload sender, ps5 package installer, ps5 update blocker, ps5 save backup, goldhen windows tool, ps5 homebrew manager, ps5 pkg queue, goldhen companion, ps5 payload upload, ps5 network payload, goldhen tool windows, ps5 homebrew list, ps5 storage map, ps5 backup manifest, goldhen free tool, ps5 companion, playstation 5 goldhen download

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:FF00D4&height=4&section=header" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=27&duration=2000&pause=500&color=00FF88&center=true&vCenter=true&width=750&lines=READY+TO+DOWNLOAD%3F;PS5+GOLDHEN;SEND+%2F%2F+QUEUE+%2F%2F+BACKUP" alt="Download now">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">⬇ Get PlayStation 5 GoldHEN</a>
</p>
