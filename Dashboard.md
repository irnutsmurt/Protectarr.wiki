# Dashboard

The Dashboard answers four questions, in this order:

1. Is Protectarr healthy?
2. Does anything need me?
3. What has it done recently?
4. What has been turning up?

**A quiet Dashboard means nothing needs doing.** That is the design. If you look
at this page and it is boring, that is the correct outcome and you can close the
tab.

---

## The four vitals across the top

### System Health

Shows one entry per service Protectarr depends on: qBittorrent, and each Arr
application you configured. Each gets an indicator.

**What it represents:** whether Protectarr could reach that service just now.
Nothing more. It is a single cheap call per service - `app/version` for
qBittorrent and `system/status` for an Arr - which is the same call the **Test**
buttons on the Applications page use.

**What normal looks like:** every service reachable.

**What should get your attention:** any service showing as unreachable. That
means Protectarr is currently blind to it, and blindness has consequences: an
Arr whose queue cannot be read makes ownership unknown for its downloads, and
Protectarr will decline to act rather than guess. See [Ownership and Ambiguity
Safety](Ownership-and-Ambiguity-Safety).

**Does it require action?** Yes, if something is unreachable. Start at the
Applications page and use the **Test** button for that service to get the full
error.

> **This is a reachability check, not a correctness check.** A green indicator
> means Protectarr could talk to that application. It does not promise the
> application is configured the way you intended, and the page does not pretend
> otherwise.

**Where to click for more detail:** the Applications page, and the System page
for the live log.

---

### Attention Required

A count of things that genuinely need a human. It is deliberately hard to make
this number non-zero, so when it is not zero, look.

**What it counts.** Two separate classes:

- **Remediation problems** - releases where Protectarr stopped and needs a
  decision. These appear in the Triage Queue below.
- **System problems** - Protectarr itself unable to work properly. Currently:
  the last scan failed, the evidence store is unusable or is losing writes, or
  the remediation state file is unusable.

**What normal looks like:** zero. The card is styled to catch your eye when it
is not.

**What it does not count:** anything transient. A remediation that is part-way
through is not a problem, it is a remediation in progress, and it resolves on
the next scan without anyone being told.

**Does it require action?** Yes. That is what the card is for.

**Where to click:** remediation problems are detailed in the Triage Queue on
this page. System problems are named directly on the card, and the System page
has the log.

---

### 24h Remediations

How many downloads Protectarr actually removed in the last 24 hours.

**What it represents:** completed removals only. Specifically, remediations
whose result was `reaped` or `partial`.

`partial` is counted here on purpose: the destructive half went through and a
follow-up step did not. Something was removed, so it belongs in this number.

**What it does not count:**

- **Dry runs.** A dry run removes nothing, so it is not a remediation.
- **Warnings.** Nothing was removed.

> **During Dry Run testing this number stays at zero even when Protectarr is
> finding plenty.** That is correct. Use the History page with the Dry Run
> filter instead. See [Testing and Dry Run](Testing-and-Dry-Run).

**What normal looks like:** for most people, zero most days, with occasional
small numbers. Fakes are not that common on a well-configured setup.

**What should get your attention:** a sudden large number. That is either a
genuine burst of fake releases from one search source, or a misconfiguration
causing legitimate downloads to be reaped. Open History and read the entries
before assuming the former.

**A note on the number's accuracy:** if it displays with a trailing `+`, such as
`643+`, the history walk hit its internal limit and the real number is at least
that. This only happens on a very large volume of recent events.

---

### Last Remediation

When Protectarr last removed something.

**What normal looks like:** a timestamp from whenever the last fake turned up,
or nothing at all on a new or quiet installation.

**Does it require action?** No. It is orientation, not an alert. It answers "is
this thing actually doing anything?" at a glance.

---

## Triage Queue

**This is the card that matters most.**

**What it represents:** remediations that Protectarr **stopped part-way through
and will not retry on its own**. Each row is one release that needs you to make
a decision.

Only one situation lands here: a remediation whose milestone is **Failed
Unverified**. In plain language:

> Protectarr removed a download and asked the owning Arr to blocklist it, but it
> could not **prove** the blocklist entry was actually created. Rather than
> assume it worked and search for a replacement - which could pull the same bad
> release straight back in - it stopped and flagged it for you.

Each row shows when it was opened, the release name, which application owned it,
and the specific reason verification failed. It is never blank: a triage row
with no stated issue would be a row nobody could act on.

**Rows are ordered oldest first.** This is a work queue, not a feed. The one
waiting longest is the one to deal with.

**What normal looks like:** empty.

**What should get your attention:** any row at all.

**Does it require action?** Yes. Protectarr will not clear these by itself, and
it will not attempt to remediate that same download again.

**Where to click:** each row has a **Details** button opening the same dialog
as the History page, so you can see the original finding and the full timeline.
See [History and Event Details](History-and-Event-Details), and
[Remediation](Remediation) for what Failed Unverified means and what to do.

> **Why in-progress remediations are not listed here.** A remediation that is
> `pending` or `removed` is transient by design and finishes on the next scan.
> Listing them would turn the normal few seconds between removing a download and
> verifying it into a queue of things that look broken.

---

## Recent Activity

The last few things Protectarr did, most recent first.

**What it represents:** a folded view of recent History. Each row is one
release, with its detection and any remediation steps collapsed together, so one
release is one line rather than four.

**Important:** this card shows **live events only**. Dry runs are excluded.

**What normal looks like:** on a healthy setup, this card is often empty or
shows something from days ago.

**Where to click:** each row opens the same Details dialog as History. The
History page itself has the full list with filters.

---

## Recent Findings

A ranked count of what has been detected over the last seven days, grouped by
the kind of finding.

**What it represents:** how many times each type of detection fired. The
categories correspond to the Active Detectors: an executable extension, a lure
filename, an archive with no media, or a file whose contents do not match its
name.

**Unlike Recent Activity, this card counts dry runs too.** So it is useful
during testing: it tells you Protectarr is finding things even while it is
forbidden from acting on them.

**What normal looks like:** empty, or a small number.

**What should get your attention:** a category you did not expect. For example,
a lot of `archive_no_media` when you thought archive detection was off, or
executable detections on a setup that only downloads TV.

**Does it require action?** Not directly. It is a pattern view. Use History to
see the individual events behind a count.

**A limitation to know:** this is a **top eight** ranked list, not an exhaustive
one. It is sized to fit the card.

---

## Recent Associated Indexers

A ranked count of which search sources were associated with downloads Protectarr
acted on, over the last seven days.

> **An indexer is the search source your Arr application used to find a
> release** - a tracker, or an aggregator like Prowlarr or Jackett pointing at
> one.

**This is the card most likely to be misread, so read this carefully:**

> **An indexer appearing here means Protectarr associated that indexer with a
> release it acted on. It does not mean the indexer is malicious, compromised,
> or knowingly distributing malware.**

Public trackers carry what people upload to them. A fake release appearing on
one says something about the uploader, not necessarily about the tracker. This
card is **provenance and context, not a reputation verdict.**

**Do not remove an indexer from your Arr on the strength of a single
association.** See [Understanding Alerts and
Observations](Understanding-Alerts-and-Observations) for the full explanation.

**What normal looks like:** empty, or a small number spread across sources.

**What should get your attention:** a single source appearing repeatedly over a
long period while others do not. That is a pattern worth investigating - but
investigating means looking at the actual releases in History, not acting on the
count.

**Entries labelled "Unknown":** the release was acted on but Protectarr cannot
name where it came from. This happens when there is no owning Arr to ask, which
is the case for a download deleted directly from qBittorrent in `allowlist` or
`either` mode. The category is deliberately **not** used as a substitute, because
a category is not an indexer.

---

## What the Dashboard does not show

- **Current downloads.** That is [Active Downloads](Initial-Setup#4-verify-protectarr-can-see-your-downloads).
- **Passive Sensor observations.** Untyped Payload Classification results are
  written to a file and are not surfaced in the interface at all in this release. See
  [Passive Sensors](Passive-Sensors).
- **Anything older than seven days.** The findings and indexer cards use a
  seven-day window. History holds far more.
