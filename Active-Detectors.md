# Active Detectors

An **Active Detector** is a check whose result can lead to Protectarr removing a
download.

This page covers what each one looks for, why that is suspicious, and what it
can and cannot do. For the checks that *cannot* cause removal, see [Passive
Sensors](Passive-Sensors).

---

## How a detector's result becomes an action

Every Active Detector follows the same path, and understanding it explains most
of Protectarr's behaviour:

```
Detector       "I saw a file with the extension .exe"        a fact
   |
Policy         "In a media download that is critical,
                and the decision is block"                    a judgement
   |
Scope          "This download is in scope, and Sonarr
                owns it"                                      permission
   |
Remediation    remove it, blocklist it, maybe search again    the action
```

**A detector never decides anything.** It reports what it saw. The same `.exe`
is `critical` in a Radarr download and the entire point of a software release,
and the detector cannot tell which situation it is in. That judgement belongs to
policy, which knows what the download was supposed to be.

This is why a finding has no severity attached to it, and why you sometimes see
Protectarr detect something and deliberately do nothing.

**Every step can stop the process.** A finding that reaches policy may be judged
`warn`. A blocked finding may be on a download that is out of scope. An in-scope
download may have ambiguous ownership. See [Understanding Alerts and
Observations](Understanding-Alerts-and-Observations).

---

## The four Active Detectors in this release

| Detector | Finding it produces | On by default | Can cause removal |
|---|---|---|---|
| Blocked extensions | `extension_match` | Yes | Yes |
| Lure filenames | `lure_filename` | Yes | Yes |
| Archive with no media | `archive_no_media` | **No** | Yes, when enabled |
| Content type mismatch | `content_type_mismatch` | **No** | Yes, when enabled |

---

## Blocked extensions

### What it looks for

Any file inside the download whose extension appears in your monitored list.

> **An extension is the part of a filename after the last dot.** In
> `Ted.Lasso.S04E07.1080p.WEB-DL.x264.exe`, the extension is `.exe`.

The default list is 22 entries covering Windows executables and scripting
formats: `.exe`, `.scr`, `.bat`, `.com`, `.cmd`, `.msi`, `.pif`, `.vbs`, `.vbe`,
`.js`, `.jse`, `.jar`, `.lnk`, `.ps1`, `.apk`, `.dll`, `.msc`, `.hta`, `.url`,
`.wsf`, `.reg`, `.cpl`.

### Why it matters

This is the primary attack Protectarr was built for. A fake release is a
program named to look exactly like an episode:

```
Ted.Lasso.S04E07.1080p.ATVP.WEB-DL.DDP5.1.H.264-NTb.exe   1.06 GB
```

Sonarr asked for a video. Nothing that arrives should be a Windows program. The
check is simple, cheap, and catches the overwhelming majority of real fakes.

### An example a non-technical reader can check

Open any legitimate TV download in qBittorrent and look at its Content tab. You
will see a `.mkv` or `.mp4`, possibly subtitles, maybe an `.nfo`. You will not
see a `.exe`. That is the whole heuristic.

### What it can produce

A finding of `extension_match`, carrying the filename and the extension. Under
the default `media` profile that is judged **critical** with a decision of
**block**.

### A detail that matters

Windows silently ignores trailing dots and spaces in filenames, so `setup.exe `
and `setup.exe.` both run as `setup.exe`. Protectarr strips those from the right
before reading the extension, so that trick does not evade the check.

**What is deliberately not done:** lookalike characters. A filename using a
Unicode character that merely *resembles* a letter in `.exe` is not treated as
`.exe`. That is a real evasion on paper, but silently treating a lookalike as
the real thing would be asserting something Protectarr has not established.

### What can go wrong

Adding an extension that appears in legitimate downloads causes those downloads
to be reaped. `.iso` is the standard example and is deliberately absent from the
defaults.

---

## Lure filenames

### What it looks for

A **text-like companion file** whose name contains one of your lure keywords.

Default keywords: `password`, `passw0rd`, `how to download`, `how to play`.

### Why it matters

Fake releases ship instructions. The payload cannot deliver itself, so the
uploader includes a note pointing you at a website for a "password", a "codec"
or an "installer":

```
Movie.2024.1080p.WEB-DL/
    Movie.2024.1080p.WEB-DL.mkv.exe
    PASSWORD.txt
    HOW TO DOWNLOAD.url
```

The note is often the more reliable signal, because the payload's name changes
constantly while the social engineering does not.

### The scoping that prevents false positives

Keywords are **only** checked against text-like extensions: `.txt`, `.nfo`,
`.htm`, `.html`, `.url`, `.rtf`, `.md`, `.diz`, `.doc`.

This is deliberate and it is what makes the check safe. A legitimate film
genuinely called `Password.mkv` is never flagged, because `.mkv` is not a
text-like extension and is never examined for keywords.

### What it can produce

A finding of `lure_filename`, carrying the filename and the keyword matched.
Under the `media` profile: **high**, decision **block**.

### What can go wrong

A keyword that is too short or too common will match legitimate `.nfo` files,
which many scene releases include as a matter of course. Do not add generic
words.

---

## Archive with no media

### What it looks for

A download consisting entirely of compressed archives, with **no media file the
owning Arr could import**.

> **An archive is a container holding other files in compressed form** - `.rar`,
> `.zip`, `.7z` and similar. Large releases are sometimes split across numbered
> volumes such as `release.part01.rar` or `release.001`.

### Why it matters

If Sonarr asked for an episode and the download contains only archives, Sonarr
cannot import anything from it. Either the real content is hidden inside
(requiring you to extract it by hand, which is what the lure note is for), or
there is no episode at all.

### Why it is off by default

**Plenty of legitimate releases ship as RAR sets.** On many private trackers
that is the normal format. This check would flag every one of them.

It is genuinely risky, which is why **three** conditions must all hold before it
can fire:

1. You enabled it.
2. The download is tracked by one of your Arr applications.
3. The indexer it came from is in your **"Apply only to these indexers"** list.

The third condition is the safety valve. It lets you enable the check for one
specific public indexer where archive-only releases are always fake, while
leaving private trackers untouched.

### What counts as media

This depends on the owning application's type, which is why choosing the right
type when you add an application matters:

| Application | Counts as media |
|---|---|
| Sonarr, Radarr, Whisparr | Video: `.mkv`, `.mp4`, `.avi`, `.m4v`, `.mov` and similar |
| Lidarr | Audio: `.flac`, `.mp3`, `.m4a`, `.opus` and similar |
| Readarr | Books: `.epub`, `.mobi`, `.azw3`, `.pdf`, `.cbz` and similar |

**If any real media is present, the check stops immediately** and produces
nothing. It is looking for archives *instead of* media, not archives *alongside*
it.

### A subtlety worth knowing

Deciding whether `.001` means "split archive volume" is harder than it looks.
The two commonest tokens in a scene video name are `H.264` and `H.265`, which
end in three digits. An episode named
`Yellowjackets.S03E02.1080p.WEB-DL.DDP5.1.H.264` would read as an archive under
a naive rule, and could earn a finding that blocks.

So a three-digit suffix alone proves nothing. Protectarr requires one of:

- the name already claims an archive, as in `release.7z.001`, or
- there is a contiguous family starting where split sets actually start - `.264`
  next to `.265` is one release in two codecs, not a volume set, or
- a sibling that genuinely is an archive, as in `archive.rar` beside
  `archive.001`.

### What it can produce

A finding of `archive_no_media`, carrying the first archive filename and the
indexer. Under the `media` profile: **high**, decision **block**.

---

## Content type mismatch

This one is part of the **Content Probe**, which is off by default and has its
own page: [Content Probing and Private
Trackers](Content-Probing-and-Private-Trackers). Read that page before enabling
it, because it changes how Protectarr interacts with your torrents.

### What it looks for

A file whose **extension claims one format** but whose **actual bytes are
something else entirely**.

> **Structural validation means looking at the actual bytes inside a file rather
> than trusting its name.** Real file formats have recognisable structure at the
> start. A Matroska video begins with a specific marker; a Windows program
> begins with a different one. Reading the first few thousand bytes is enough to
> tell.

### Why it matters

This catches the attack that nothing else can see:

```
Ted.Lasso.S04E07.1080p.WEB-DL.mkv     1.06 GB
```

That filename is perfect. The extension is right, the size is right, no lure
file is present, and it is not an archive. Every other detector passes it. Only
opening the file and looking at the bytes reveals that it is a Windows
executable wearing a `.mkv` name.

### The design choice that keeps it safe

Protectarr asks **"does this look like what it claims?"** rather than **"does
this look bad?"**

A list of known-bad signatures grows forever and an attacker can iterate against
it. "Does this parse as Matroska?" is one question that stays true however the
payload changes.

There are three possible answers, and **only one of them produces a finding**:

| Answer | Meaning | Produces a finding |
|---|---|---|
| **Valid** | The bytes match the claim | No |
| **Invalid** | The bytes are confidently something else, and something a media file could never be | **Yes** |
| **Unknown** | Cannot tell | No |

**Unknown is returned liberally and on purpose.** Excessive caution degrades to
saying nothing. The opposite degrades to accusing real downloads, and a false
accusation here means Protectarr deletes somebody's legitimate release.

### The other half of that caution

An `.mkv` whose bytes are really an AVI is a **bad rename, not an attack**. It
is never accused. Only a payload that is not media **in any container** can
produce a finding.

This matters because renaming between container formats is common and harmless.
Protectarr will not delete your download over it.

### What it can produce

A finding of `content_type_mismatch`, carrying the filename, the claimed type,
the detected type, and the first 16 bytes in hexadecimal so you can check the
work yourself. Under the `media` profile: **critical**, decision **block**.

---

## What is deliberately not an Active Detector

**Untyped Payload Classification** - the check that examines files with no
recognisable extension - is a Passive Sensor in this release. It cannot produce a
finding and cannot cause removal, even when it confirms a file is an executable.

That is not an oversight. See [Passive Sensors](Passive-Sensors) for why it
shipped that way.

---

## How a new detector is prevented from surprising you

If a detector produces a finding type that policy does not recognise, that
finding is judged **`medium` severity with a `warn` decision** - never `block`.

A detector that arrives in a future release without its policy wired up cannot
delete your downloads. It can only write something down.
