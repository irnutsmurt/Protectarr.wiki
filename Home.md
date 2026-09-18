# What is Protectarr?

Protectarr is a small service that watches the downloads your media automation
apps start, looks for downloads that are not what they claim to be, and can
clean them up automatically.

This page explains what it does, what it deliberately does not do, and the
safety rules it follows. Read it before you install anything. Everything else in
this wiki assumes you have read this page.

**This documentation describes Protectarr v0.9.2.**

---

## The problem it solves

Public torrent trackers are seeded with fake releases. A typical one looks like
a normal TV episode in every way that matters to an automated system:

```
Ted.Lasso.S04E07.1080p.ATVP.WEB-DL.DDP5.1.H.264-NTb.exe   1.06 GB
```

The name is right. The size is right. But the file is a Windows program, not a
video. If Sonarr grabbed that release, qBittorrent will happily download a
gigabyte of malware and Sonarr will sit there waiting for an episode that is
never going to import.

Protectarr exists to catch that before it finishes downloading.

---

## What Protectarr does

Protectarr monitors the active download workflow between **qBittorrent** and
your **Arr applications**.

> **Arr applications** are the media automation tools that search for and manage
> your library. Protectarr currently supports **Sonarr** (TV), **Radarr**
> (movies), **Lidarr** (music), **Readarr** (books) and **Whisparr**. Throughout
> this wiki, "Arr" means any one of those five.

Roughly once every 20 seconds, Protectarr:

1. **Asks qBittorrent** what is currently downloading, and what files each
   download contains.
2. **Inspects those files** for signs that the download is not what it claims
   to be.
3. **Works out which Arr application owns** each download, by matching it
   against each Arr's queue.
4. **Judges** anything it found, taking into account what the download was
   supposed to be.
5. **Remediates** confirmed problems, if you have allowed it to.

Step 1 is the reason this works at all. qBittorrent learns a torrent's full file
list from the torrent's metadata **within seconds of adding it**, long before
any of the content downloads. Protectarr reads that list, so in the common case
it can recognise a fake release while barely any of it has been transferred.

### What "remediation" means

**Remediation** is the set of actions Protectarr can take after it decides a
download is unsafe. Depending on your configuration, that can include:

- removing the torrent from qBittorrent,
- telling the owning Arr application to **blocklist** the release, which means
  marking it as bad so the Arr does not immediately pick the same release again,
- starting a fresh search for a replacement,
- or deliberately holding off on that search when no legitimate replacement
  could exist yet.

Remediation is destructive. It deletes downloads. That is the whole reason the
rest of this page exists, and the reason Protectarr ships with remediation
turned off.

Handing the release back to the Arr, rather than just deleting it in
qBittorrent, is the important detail. If you only delete the torrent, the Arr's
queue is left pointing at something that no longer exists, and the Arr never
searches again. Protectarr goes through the Arr so the cleanup is complete.

---

## Scope boundary: what Protectarr is looking at

**Protectarr protects the download path between qBittorrent and your Arr
applications. It does not scan your existing Plex, Jellyfin, Emby, or any other
media library.**

If a bad file is already sitting in your library, Protectarr will never see it.
Protectarr only looks at downloads that are currently in qBittorrent, and by
default only at ones that are still actively downloading.

Protectarr is also **not** an intrusion prevention system. It does not sit on
your network, it does not inspect network traffic, and it does not block
connections to protect your machines. It talks to qBittorrent and to your Arr
applications over their normal APIs, the same way you would with a browser.

---

## Capability boundary: what it can actually detect

Protectarr decides whether a download is suspicious using a combination of
signals. In plain language:

- **Filename extensions.** The part of a filename after the last dot, such as
  `.exe` or `.mkv`. Protectarr keeps a list of extensions that should never
  appear inside a media download.
- **Suspicious filename patterns.** Fake releases usually ship a note file
  called something like `PASSWORD.txt` or `HOW TO PLAY.nfo`, telling you to
  visit a website to get a "password" or a "codec".
- **Archive analysis.** Checking whether a download consists entirely of
  compressed archives such as `.rar` or `.zip` files, with no actual media in
  it.
- **Structural validation.** This means Protectarr can look at the actual bytes
  inside a file rather than trusting its name. Real file formats have
  recognisable structure at the start of the file. A file called `episode.mkv`
  that does not begin like a Matroska video is lying about what it is, and no
  amount of looking at the filename could ever reveal that.
- **Correlation data.** Information about which Arr application requested the
  download, which search source it came from, and which category qBittorrent
  filed it under.

**Protectarr improves the safety of automated media downloads. It does not
guarantee that every malicious payload will be detected.** An attacker who
builds a payload that is structurally a valid video file, or who uses a file
format Protectarr does not know how to parse, will not be caught by these
checks. Treat Protectarr as one layer, not as a complete defence.

---

## Ambiguity safety: the rule that shapes everything

This is the single most important thing to understand about how Protectarr
behaves.

> **Protectarr treats uncertainty as a reason to avoid destructive remediation.
> If it cannot confidently determine which Arr application owns a download, it
> will not guess and delete it.**

The trade-off is deliberate and it runs in one direction:

**Protectarr prefers failing to remove a suspicious download over deleting
unrelated legitimate data.**

In practice that means all of the following are normal, correct behaviour, not
faults:

- Sonarr is offline for a few minutes, so Protectarr cannot read its queue.
  Protectarr does **not** conclude that nothing owns those downloads. It leaves
  them alone until it can check properly.
- Two Arr applications both appear to claim the same download. Protectarr does
  **not** pick one. It reports a conflict and does nothing, because choosing
  wrongly would delete a queue item from an application that was downloading
  something perfectly legitimate.
- A download vanished from its owner's queue moments ago. Protectarr does
  **not** treat that as abandonment straight away, because an Arr that is
  restarting or moving an item between queues produces exactly the same brief
  absence.

If you find yourself thinking "Protectarr saw the problem but did nothing", the
answer is very often one of these safety rules working as designed. The
[Troubleshooting](Troubleshooting) page walks through how to tell which one.

---

## Active Detectors and Passive Sensors

Protectarr's checks fall into two groups, and the difference matters enormously
because only one of them can delete your downloads.

### Active Detectors

An **Active Detector** produces a finding that goes into policy evaluation and
can, if your configuration allows it, trigger automated remediation.

In the current release the Active Detectors are the blocked-extension check, the lure
filename check, the archive-with-no-media check, and the content probe's
"does this file match the format its name claims" check. They are documented on
the [Active Detectors](Active-Detectors) page.

### Passive Sensors

A **Passive Sensor** collects evidence and records observations, but **cannot
trigger destructive remediation in the current release**. It is there so that
you, and the project, can see what a signal would have said before anyone trusts
it enough to act on it.

In the current release there is one Passive Sensor: **Untyped Payload Classification**. It is
documented on the [Passive Sensors](Passive-Sensors) page.

This is worth stating bluntly, because it surprises people:

> Even a classification of **"confirmed executable"** from the Untyped Payload
> Classification sensor cannot cause Protectarr to delete or blocklist anything
> in this release. It is recorded as an observation and nothing else happens.

### These are roles, not permanent properties

> **"Active" and "Passive" describe how Protectarr uses a signal in the current
> release. They are functional roles, not fixed properties of the signal. A
> signal may change role in a future release if its enforcement behaviour
> changes.**

This is why the [Upgrading](Upgrading) page tells you to read the release notes
before upgrading. A future version may promote Untyped Payload Classification
from observation to enforcement, and that would change what Protectarr is
capable of deleting on your system.

---

## Dry Run

> **Dry Run lets Protectarr detect problems and record exactly what it would
> have done, without actually deleting or blocklisting anything.**

Dry Run is **on by default**. A fresh installation cannot delete anything until
you deliberately turn it off.

Everything else works normally while Dry Run is on. Detection runs, ownership is
worked out, policy makes its decision, and a full record is written to the
History page. The only thing that does not happen is the destructive part.

### The recommended path to going live

```
Install
   -> Configure qBittorrent and your Arr applications
   -> Decide which qBittorrent categories are in scope
   -> Leave Dry Run on
   -> Let normal downloads run
   -> Review History
   -> Turn Dry Run off when what you see matches what you expected
```

This wiki deliberately does **not** tell you to wait a specific number of days.
A number would be a false promise. What matters is whether you have seen enough
real downloads pass through to be confident, and that depends entirely on how
busy your setup is. The [Testing and Dry Run](Testing-and-Dry-Run) page explains
exactly what to look for.

---

## What Protectarr does NOT do

Stated plainly, so there is no room for misunderstanding:

- **It is not antivirus software.** It does not scan file contents for malware
  signatures, it has no threat database, and it cannot tell you whether a
  particular executable is harmful. It detects that a file *is* an executable
  where an executable does not belong.
- **It does not scan your existing media library.** Only active downloads in
  qBittorrent.
- **It does not guarantee detection of all malware.** See the capability
  boundary above.
- **It does not judge indexers.** If a bad release came through a particular
  search source, Protectarr records that association as context. That is not an
  accusation, and it is not evidence that the indexer is malicious or
  compromised. See [Understanding Alerts and
  Observations](Understanding-Alerts-and-Observations).
- **It does not currently provide a per-torrent bypass.** There is no "ignore
  this one download" button or tag.  If you need something kept outside
  Protectarr's reach, that is a matter of scope configuration. See [Category
  Scope and Exclusions](Category-Scope-and-Exclusions).

---

## Where to go next

| If you want to | Read |
|---|---|
| Install Protectarr with Docker | [Installation](Installation) |
| Install it without Docker | [Running Without Docker](Running-Without-Docker) |
| Connect it to qBittorrent and your Arrs | [Initial Setup](Initial-Setup) |
| Make sure it only touches what it should | [Category Scope and Exclusions](Category-Scope-and-Exclusions) |
| Safely decide whether to enable enforcement | [Testing and Dry Run](Testing-and-Dry-Run) |
| Understand what a page in the UI is telling you | [Dashboard](Dashboard), [History and Event Details](History-and-Event-Details) |
| Understand a specific setting | [Settings and Configuration](Settings-and-Configuration) |
| Work out why nothing happened | [Troubleshooting](Troubleshooting) |
| Undo something Protectarr got wrong | [Recovering From a False Positive](Recovering-From-a-False-Positive) |
