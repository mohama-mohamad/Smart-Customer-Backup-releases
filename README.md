# Smart Customer Backup

**Copies a customer's personal files to an external drive before a format — and proves every copy by reading it back.**

[![Latest release](https://img.shields.io/github/v/release/mohama-mohamad/Smart-Customer-Backup-releases?label=latest%20release&color=0089A7)](https://github.com/mohama-mohamad/Smart-Customer-Backup-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0C223E)](#requirements)
[![Developer](https://img.shields.io/badge/developer-Mohamad%20Mohamad-00C8E6)](https://www.mmouhamad.com/)

This repository hosts only the **ready-to-run application** for download. It is not the source
code repository — the project itself is developed privately and does not live here.

---

## The problem it solves

Before formatting a customer's PC, a technician has to remember every folder that might hold
something personal — Desktop, Documents, a folder they created themselves, browser bookmarks,
a mail archive — and tell it apart from Windows and program files that don't need copying at all.
Forgetting one means lost files; copying everything wastes hours on an external drive full of
program junk.

Smart Customer Backup scans the PC, shows only what is personal with its size, and copies the
chosen folders to an external drive inside a folder named after the customer, the device and the
date. Every copy is then read back and checked against the original, so nothing is marked done
until it is verified.

## Screenshots

| Who is it for | Choose what to copy |
|:---:|:---:|
| ![Customer](images/customer.png) | ![Choose files](images/choose-files.png) |

| PC information | Browse drives |
|:---:|:---:|
| ![PC information](images/pc-information.png) | ![Browse drives](images/browse.png) |

| Device info |
|:---:|
| ![Device info](images/device-info.png) |

| Destination | Copying and verifying |
|:---:|:---:|
| ![Destination](images/destination.png) | ![Progress](images/progress.png) |

| Result | Restore after formatting |
|:---:|:---:|
| ![Result](images/result.png) | ![Restore](images/restore.png) |

| About |
|:---:|
| ![About](images/about.png) |

## Features

- **Read-only scanning** — nothing on the PC is changed until Copy and verify is pressed.
- **Finds what is easy to forget** — Desktop, Documents, Downloads, Pictures, Videos, Music,
  Favorites, browser bookmarks, mail archives, a folder the customer created in an unusual place,
  even the Public folder and accounting/database files found by type.
- **Browse any drive** — tick single folders or files from C:, D: or any other drive, with files shown
  or hidden.
- **Device info** — the Windows key stored in the firmware, manufacturer, model, serial number and BIOS
  version, with copy buttons and a link to the maker's support page.
- **SHA-256 verification** — every file is read back from the destination disk and compared to the
  source; a report is saved with the backup.
- **Resilient copying** — a failed file is retried, a file held open by another program is read
  from a Windows shadow copy, and a damaged disk area is salvaged as far as it can still be read.
- **Resumable** — an interrupted backup continues where it stopped instead of starting over.
- **Disk-health and BitLocker checks** — warns about a failing disk before it is trusted, and saves
  BitLocker recovery keys so an encrypted drive can still be unlocked after the reinstall.
- **Safe restore** — puts files back into the signed-in user's folders and never overwrites an
  existing file; a damaged or incomplete backup can be verified with **Check backup** before it is
  relied on, and a folder holding several backups lets you pick which one to restore.
- **PC information** — the installed-program list, Windows/Office product keys, BitLocker keys, and
  optionally Wi-Fi passwords and device drivers, saved with the files or on their own.
- **Printable handover receipt** — with your shop's name and logo, for the customer to sign.
- **Signed automatic updates** — the app checks for new releases in the background and installs
  them silently; only a release signed with the developer's private key is ever accepted.

## Download

Get the latest version from the **[Releases page](https://github.com/mohama-mohamad/Smart-Customer-Backup-releases/releases/latest)**:

- `SmartCustomerBackup.exe` — the desktop application.

No installer is required — download and run (it asks for administrator rights, needed to read every
user's files). The app keeps itself updated afterward.

## Requirements

Windows 10 or 11, with .NET Framework 4.8 (included in Windows by default).

## Good to know

- Saved browser passwords and the programs themselves are **not** part of a backup — ask the
  customer to sync or export passwords before formatting.
- The application is not code-signed with a commercial certificate, so Windows SmartScreen may warn
  on first run. Updates, once installed, are verified against a private signing key before they are
  ever applied.
- An encrypted Wi-Fi or product-key export is saved readable inside the backup folder: treat that
  folder as private, and remove it once the customer has their files back.

## Developer

[Mohamad Mohamad](https://www.mmouhamad.com/)
