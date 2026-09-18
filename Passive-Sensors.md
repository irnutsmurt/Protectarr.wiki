# Passive Sensors

A **Passive Sensor** collects security-relevant evidence **without being able to
cause destructive remediation.**

In this release there is exactly one: **Untyped Payload Classification**.

---

## The statement this whole page exists to make

> **In this release these classifications are observational only. They do not create
> enforcement findings and cannot cause Protectarr to delete or blocklist a
> release.**

This applies to every classification, including `executable_format_confirmed`.
It applies in Live mode as well as Dry Run. There is no setting that changes it.

---

## What an untyped payload is

> **An untyped payload is a downloaded file that does not have a filename or
> extension Protectarr can confidently use to determine its expected format.**

Most files announce what they are. `episode.mkv` claims to be a Matroska video,
and Protectarr can check that claim against the bytes - that is the
`content_type_mismatch` check on [Active Detectors](Active-Detectors).

Some files make no claim at all:

```
Some.Release.Name.2024/
    zx8f2h                  <- no extension. What is this?
    Sample                  <- no extension
```

These are invisible to every filename-based check. There is no extension to
compare against a blocked list, and nothing to validate a claim against, because
no claim was made.

**That is the gap this sensor exists to close.**

---

## Which files become candidates

Protectarr treats a file as a candidate for classification when **both** are
true:

1. It is **not** a padding file. (Some torrent creation tools insert small
   filler files to align data on disk. They are not content and are ignored.)
2. Its filename carries **no supported format claim** - no extension Protectarr
   recognises.

That is the entire rule. There is no minimum file size, and no cap on how many
files in a torrent may be examined. Candidates are worked through largest first,
within the same time and bandwidth budgets the Content Probe already respects.

> **The word "candidate" only means "worth looking at". It is not a suspicion.**
> Plenty of ordinary releases contain extensionless files.

---

## The classifications

Protectarr reads the opening bytes and runs every structurally applicable check.
The result is one of seven classes:

| Classification | Plain meaning |
|---|---|
| `media_format_confirmed` | The bytes are genuinely a media file. |
| `executable_format_confirmed` | The bytes are genuinely a program. |
| `ole_compound_confirmed` | The bytes are an OLE compound document. See below. |
| `archive_format_confirmed` | The bytes are a compressed archive. |
| `ambiguous_format` | **More than one** interpretation is structurally valid. |
| `format_unrecognized` | Nothing recognised the bytes. |
| `probe_data_unavailable` | The bytes that should be there could not be read yet. |

### What "OLE compound" means

> **OLE compound is a container format used by older Microsoft Office documents
> (`.doc`, `.xls`) and by Windows installer packages (`.msi`).**

Protectarr identifies it as OLE and stops there. It does **not** attempt to say
which kind of OLE file it is, because telling an installer from a Word document
requires parsing far more of the file than the sensor reads.

An OLE file with no extension inside a media download is unusual. It is not, on
its own, proof of anything.

### Ambiguous means genuinely ambiguous

`ambiguous_format` has a precise meaning: **two or more structurally valid
interpretations both survived checking.** The bytes really are a legitimate
example of more than one format at once.

It does **not** mean "we got a hint and could not confirm it". A file starting
with the two bytes `MZ`, which is how Windows programs begin, but which fails
every structural check behind that marker, is `format_unrecognized` - not
ambiguous. The record notes what was glimpsed, so you can tell that case apart
from completely random bytes, but the classification itself does not overstate
what was proved.

### Unavailable describes availability, not size

`probe_data_unavailable` means the bytes that **should** exist could not be
read - typically they have not downloaded yet. This is a temporary state and
Protectarr will try again.

Three cases people confuse:

| Situation | Classification | Retried |
|---|---|---|
| The opening bytes have not downloaded yet | `probe_data_unavailable` | Yes |
| The file is **complete** but smaller than any parser needs | `format_unrecognized` | **No** - it has all the bytes it will ever have |
| All requested bytes are present, but the format points beyond what Protectarr reads | `format_unrecognized`, with a note | **No** |

A small, fully-downloaded file is answered once and not retried forever.

---

## Why it ships observational

This is a deliberate decision, not an unfinished feature.

The probe lane is the lane that deletes things. Before anything downstream is
allowed to act on a new classifier, that classifier has to be shown to select
and classify accurately **against real downloads on real systems** - not against
test fixtures written by the same person who wrote the classifier.

So This release ships the sensor, records what it says, and acts on none of it. The
field data arrives **before** the enforcement decision rather than after it.

Enforcement is a separate decision for a future release. If it is made, it will
be stated in the release notes, and [Upgrading](Upgrading) explains why you
should re-test in Dry Run when a signal changes role.

---

## Where observations are stored

Records go to:

```
/config/observations.jsonl
```

One JSON object per line. It rotates by size: the current file plus three older
ones, 2 MiB each, for a total budget of 8 MiB.

> **Note the file extension: `.jsonl`, not `.json`.** The "l" stands for JSON
> Lines.

### It is deliberately separate from History

Observations do **not** go into `events.jsonl`, the History store, and this
separation is intentional.

History is a rotating audit record of things Protectarr actually did. It retains
a long time precisely because very little is written to it. A high-volume stream
of sensor observations sharing that space would shorten how far back your
remediation history goes, in exchange for data that is not about remediation at
all.

So the sensor gets its own budget, which it cannot exceed and which cannot eat
into the record of what Protectarr did to your downloads.

### Nothing in the interface reads it

There is no page, no card and no API endpoint for observations in this release. The
file is written and nothing else. To look at it:

```bash
docker exec protectarr tail -n 5 /config/observations.jsonl   # Docker
tail -n 5 /var/lib/protectarr/observations.jsonl              # native
```

Or, more readably, if you have `jq`:

```bash
docker exec protectarr cat /config/observations.jsonl | jq -r \
  '[.at, .candidate, .state, (.format // .hint // "-")] | @tsv' | tail -20
```

Natively, read the file directly with the same `jq` filter. Substitute your own
state directory for `/var/lib/protectarr` throughout - see [Running Without
Docker](Running-Without-Docker#choose-where-state-lives).

### What a record contains

| Field | Meaning |
|---|---|
| `at`, `first_seen`, `resolved` | When it was written, first looked at, and answered |
| `infohash` | Which torrent |
| `file`, `file_hash` | The filename (length-bounded) and a hash of the full original name |
| `size` | The file's size |
| `state` | The classification, from the table above |
| `format`, `hint` | What was proved, or what was merely glimpsed |
| `attempts`, `piece_waits`, `steered` | How much work the answer took |
| `requested_span`, `bytes_examined` | How many bytes were asked for, and how many were actually read |
| `protectarr_version`, `classifier_version` | So an old record is not mistaken for a current one |
| `observation_id` | Stable identifier derived from the torrent and file path |

A record is written **once**, when a candidate reaches an answer that will not
change. The retryable `probe_data_unavailable` state is never written, which is
what stops the file filling with retries.

### Safety of the store

Filenames come from torrents, and torrents come from whoever published them.
That makes every filename attacker-controlled, so the store is built on the
assumption that someone will try to abuse it:

- Everything is written through a JSON encoder, so a filename containing
  newlines or control characters cannot forge an extra record or corrupt the
  file.
- Filenames are bounded in length, with a hash of the complete original name
  retained so nothing is silently lost.
- **Every write is best-effort.** If the file cannot be opened, written or
  rotated, the failure is logged and scanning, detection, ownership and
  remediation all continue unaffected. A diagnostic file is never allowed to
  interrupt the work.

---

## It only runs if the Content Probe is on

**This is the thing most people miss.**

Untyped Payload Classification runs as part of the Content Probe lane. The
Content Probe is **off by default**.

> **If you have not enabled the Content Probe, no classification happens and
> `observations.jsonl` will not exist.** A missing file is the expected state on
> a default installation, not a fault.

To turn it on: **Settings > Detection & Remediation > Content Probe**. Read
[Content Probing and Private Trackers](Content-Probing-and-Private-Trackers)
first - it explains what the probe does to your torrents and the private tracker
implications.

---

## Known limitations

Stated plainly, because incomplete data is easy to misread as complete data.
**None of these affects the classifier's verdict or causes any remediation.**
They affect only how complete the collected evidence is.

1. **A candidate whose torrent finishes or is removed before it resolves is
   never recorded.** Its in-progress state is discarded. Protectarr cannot
   currently prove a torrent has genuinely disappeared, because the list it
   scans is filtered to downloads still acquiring data - a torrent that simply
   finished looks identical to one that was removed. Rather than invent a rule
   that would fire on nearly every healthy download, this case is left open.

2. **Restarting Protectarr loses in-flight counters.** A candidate being tracked
   when the container stops starts again from zero. The classification will
   still be right; the `attempts` and `first_seen` figures will understate the
   work.

3. **Short-term memory is cleared wholesale past 2,000 torrents.** Protectarr
   remembers which files it has already looked at. Past that many torrents, the
   whole memory is cleared at once rather than the oldest entries being dropped.
   On a busy system that is roughly every ten days.

4. **There is no interface for the data.** As above.

5. **Nothing consumes the observations.** They are collected for the enforcement
   decision, and nothing in this release reads them back.

---

## Frequently asked

**Can I turn on enforcement for this sensor?**
No. There is no setting. It is not implemented in this release.

**It classified a file as a confirmed executable. Is my system at risk?**
Protectarr did not remove it, so the file is still there. Whether it is a threat
depends on whether anything ever executes it - downloading a program does not
run it. If the file also has a suspicious extension, the extension detector is
active and would have acted independently. If you are concerned, remove the
download yourself.

**Why not just act on it? It says "confirmed".**
Because "confirmed" is the classifier's word for its own confidence, and this
release is measuring whether that confidence is warranted on real downloads. The
whole point is to find out before the answer is wired to something that deletes
files.

**Will my observations be sent anywhere?**
No. Protectarr has no telemetry. The file stays in your `/config` directory.
