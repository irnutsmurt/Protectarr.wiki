# Content Probing and Private Trackers

The **Content Probe** is Protectarr's optional deep-inspection feature. It is
**off by default**.

Read this page before enabling it. It changes how Protectarr interacts with your
torrents, and it has implications on private trackers that you need to decide
about for yourself.

---

## What content probing means

> **Content probing allows Protectarr to inspect enough of a partially
> downloaded file to identify its actual structure, before the whole torrent
> has finished downloading.**

Without it, Protectarr works entirely from the torrent's **metadata** - the file
list, with names and sizes, which qBittorrent learns within seconds of adding a
torrent. That is fast, free, and catches the overwhelming majority of fakes.

What metadata cannot catch is a payload wearing a **genuine** media extension:

```
Ted.Lasso.S04E07.1080p.ATVP.WEB-DL.DDP5.1.H.264-NTb.mkv     1.06 GB
```

Nothing in that file list is lying. The name is right, the extension is right,
the size is right. The only way to know it is really a Windows program is to
look at the bytes inside it.

**The bet the probe makes** is that it only needs the **first piece of one
file** - a few megabytes of a multi-gigabyte download. That is usually enough to
give a verdict at well under 1% downloaded.

---

## How it works, in two passes

### Pass 1: the free pass

A torrent that is downloading already has some pieces on disk. Pieces straddle
file boundaries, so the opening bytes of a file are frequently already there by
chance.

Reading them **costs nothing and changes nothing**. No extra bandwidth, no
settings touched, no effect on your torrent at all.

**Most verdicts land here.** If you want probing with absolutely no side
effects, you can stop after this pass: uncheck **Steer** in the settings.

### Pass 2: the steered pass

For files the free pass could not resolve, Protectarr can ask qBittorrent to
prioritise fetching the piece it needs.

To do that it temporarily:

- raises the target file to maximum priority,
- lowers the other **wanted** files to normal priority,
- turns on **sequential download**,
- turns on **first and last piece priority**.

Then it waits for the opening piece to arrive, reads it, and **puts everything
back**.

---

## The guarantees

These are things Protectarr controls and is built to honour.

### Your file selection is never changed

> **Protectarr does not change which files are wanted or unwanted.**

If you set a file to "do not download", it stays at priority 0. It is not
Protectarr's to switch on, and qBittorrent would never write it to disk to be
read anyway.

Every other **wanted** file stays wanted, at normal priority. It is lowered, not
switched off.

**This matters more than it sounds, and it was measured.** An earlier design
switched the other files off entirely. On a live 460-file, 149.70 GiB torrent,
that made qBittorrent recompute the torrent's size, completed bytes and
progress against only the remaining files - and **the owning Arr believes the
recomputed figure**. One run reported the torrent as 90.95% complete, fifteen
seconds in, with 2 of 460 files wanted.

Lowering the other files to priority 1 instead steers just as effectively - in
under twenty seconds on the same torrent - and the accounting never moves at
all. **Your Arr sees nothing change.**

### Priority changes are always restored

> **The original values are written to disk *before* the first change is made.**

The record lives in `/config/probe.json`. Restoration happens in a cleanup block
that runs whether the probe succeeded, failed, timed out or threw an error.

If Protectarr is killed mid-probe, the record survives and restoration runs at
the next startup - **including when you have since turned the probe off**.
Disabling a feature must not leave a torrent with its settings altered.

Restoration is **reconciling, not replaying**: it writes the recorded values as
they should now be, so running it twice is identical to running it once, and a
torrent that has since vanished is simply dropped.

If the record on disk is ever unreadable, steering is disabled for the rest of
the process rather than risking more torrents whose originals cannot be
recovered.

### Only verified data is read

> **Protectarr only reads pieces qBittorrent has already hash-checked.**

Every torrent piece has a hash in the torrent file. qBittorrent marks a piece
verified only once its hash checks out.

**Why this matters:** if Protectarr read bytes before verification, a hostile
peer could feed junk into the opening bytes of a **legitimate** release, and
Protectarr would classify that release as a payload and blocklist it. Waiting
for verification closes that off entirely.

### Work is bounded

Probing is constrained by budgets you control:

| Limit | Default |
|---|---|
| Torrents steered per scan | 1 |
| Seconds per torrent | 120 |
| Seconds per scan, all torrents | 120 |
| Minutes before re-probing the same torrent | 15 |
| Give up after no progress for | 30 seconds |
| Minimum speed worth steering | 20 KiB/s |

**The free pass is not capped** - it costs nothing. These bound only the steered
half.

Protectarr also refuses in advance when the work plainly cannot fit. If one
piece needs 340 seconds at the current speed and the budget is 120, it does not
start. See the "Probe timeout predicted" entry in
[Troubleshooting](Troubleshooting).

### No verdict never means block

> **Budget exhaustion, a stalled torrent, an unreadable path and an
> unrecognised header all end the same way: restore everything, say so in the
> log, and find nothing.**

A probe that could not reach an answer never produces a finding.

### Torrents are not abandoned to inspect them

Protectarr does not stop, pause or remove a torrent in order to probe it. It
adjusts priorities and puts them back. The torrent continues downloading
throughout.

---

## Private trackers: what you need to decide

Private trackers enforce rules about ratio, seeding time and "hit and run"
behaviour. Those rules are set by each tracker and are evaluated by the
**tracker**, using data the tracker collects.

### What Protectarr can honestly promise

- It does not reduce your wanted file set, so the torrent's reported size and
  progress do not change.
- It does not pause, stop or remove a torrent in order to probe it.
- It restores every setting it changed.
- Its work is bounded by budgets you configure.

### What Protectarr cannot promise

> **Protectarr cannot guarantee compliance with any particular private tracker's
> rules, and it cannot promise you will never trip a hit-and-run rule.**

Being specific about why:

**Tracker rules differ and change.** Each tracker sets its own thresholds. No
piece of software can promise compliance with rules it cannot read.

**Some behaviour is outside Protectarr's control.** Sequential download changes
the order pieces are requested. That is visible to peers and, indirectly, to
trackers that analyse swarm behaviour. Protectarr turns it on temporarily and
turns it off again, but it cannot control how a tracker interprets what it saw.

**Remediation removes torrents.** This is the significant one, and it is
separate from probing. When Protectarr reaps a fake, that torrent stops seeding
immediately. If it was a private tracker torrent and you had not met the seeding
requirement, **that is a hit and run by that tracker's definition**, regardless
of the download being malicious.

### Practical guidance

**Fakes of this kind are overwhelmingly a public tracker problem.** Private
trackers have upload vetting and a reputation system that makes this attack far
less common. Consider whether you need Protectarr acting on private tracker
content at all.

If you want the protection without the risk to your ratio:

- **Use Dry Run** for a long time and look at what it *would* have done to
  private tracker content.
- **Scope Protectarr away from private tracker categories.** Put them in
  categories no Arr manages, with the default `arr_tracked` mode. See [Category
  Scope and Exclusions](Category-Scope-and-Exclusions).
- **Leave archive detection off** for private trackers. RAR releases are normal
  there, and this check is off by default for exactly that reason.
- **Uncheck Steer** to keep the free pass only. You still get verdicts on
  torrents whose headers happen to be downloaded, with no changes to any torrent
  at any point.

---

## What it needs from you to work

The probe must **read the files qBittorrent is writing**. Two things have to be
true.

### 1. The download directory is mounted into the container

Read-only is correct and is all it needs:

```yaml
    volumes:
      - ./config:/config
      - /your/downloads:/downloads:ro
```

The probe only ever reads bytes. It steers qBittorrent through its API, never
through the filesystem.

### 2. The paths line up

The path qBittorrent reports is often **not** the path Protectarr sees, because
the two containers mount the same storage at different places.

**The easy option:** make the path inside the Protectarr container identical to
what qBittorrent reports, and no mapping is needed.

**The other option:** mount it anywhere and add a mapping under **Settings >
Detection & Remediation > Content Probe > Path Mapping**.

> **Do not guess which path qBittorrent reports.** It is often not the host
> path. Use the **"Test against current downloads"** button on that card - it
> prints the path qBittorrent reports next to the path Protectarr looked at, for
> a live download, so a mismatch is obvious.

---

## Enabling it also enables the Passive Sensor

> **Untyped Payload Classification runs as part of the probe lane.** If the
> Content Probe is off, no classification happens and `observations.jsonl` is
> never created.

That sensor is observational in this release and cannot cause remediation. See
[Passive Sensors](Passive-Sensors).

The **enforcement-capable** half of the probe is the `content_type_mismatch`
check on [Active Detectors](Active-Detectors), which compares a file's bytes
against the format its extension claims. That one **can** cause a download to be
removed.

---

## Should you enable it?

**Arguments for:** it closes the one gap nothing else can see - a payload with a
genuine media extension. If you use public trackers heavily, that gap is real.

**Arguments against:** it needs filesystem access and correct path mapping,
which is the fiddliest part of configuring Protectarr. It costs some bandwidth.
On private trackers, sequential download and priority changes are behaviour you
may prefer to avoid.

**A reasonable middle course:** enable the probe, but uncheck **Steer**. You get
free-pass verdicts on torrents whose opening bytes have already arrived, at zero
cost and with nothing changed on any torrent. Fewer downloads resolve, but the
side effects are genuinely nil.
