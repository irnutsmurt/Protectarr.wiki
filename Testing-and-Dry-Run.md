# Testing and Dry Run

Dry Run is how you find out what Protectarr will do to your system before it is
allowed to do it. This page is part of normal onboarding. Do not skip it.

---

## What Dry Run actually is

> **Dry Run means Protectarr detects problems and records exactly what it would
> have done, without deleting or blocklisting anything.**

Everything runs normally except the destructive part:

| Step | In Dry Run | Live |
|---|---|---|
| Read qBittorrent's downloads | Yes | Yes |
| Run detectors over the file lists | Yes | Yes |
| Work out which Arr owns each download | Yes | Yes |
| Decide what should happen | Yes | Yes |
| Write a record to History | Yes | Yes |
| **Remove the torrent** | **No** | Yes |
| **Blocklist the release in the Arr** | **No** | Yes |
| **Search for a replacement** | **No** | Yes |

So a Dry Run record answers the question "what would have happened here?" with
real data from your real downloads, not a simulation.

**Dry Run is on by default.** A fresh installation cannot delete anything.

---

## Where the setting is

**Settings > Detection & Remediation > Reaping Rules**, at the top of the card.

The card states its current state in words, so there is no ambiguity:

- **"Currently: Dry run - nothing will be reaped."**
- **"Currently: Live - fakes will be removed for real."**

The checkbox takes effect on the next scan, which is within about 20 seconds. No
restart is needed.

> If you set `PROTECTARR_DRY_RUN` as an environment variable in your Compose
> file, that value is applied on every start and will override what you set
> here. If the checkbox does not seem to stick, check your Compose file.

---

## The process

### 1. Confirm Dry Run is on

Check the Reaping Rules card says "Dry run". Do this even on a fresh install.

### 2. Let normal downloads run

Use your setup exactly as you normally would. Let Sonarr and Radarr grab
episodes and movies for a while. You want Protectarr to see **real traffic**,
including ordinary downloads that should not be flagged at all. Those are as
important as the bad ones, because they are what tells you Protectarr is not
over-reacting.

Do not go looking for fake releases to test with. If your setup is normal, one
will turn up on its own, and in the meantime the useful signal is that hundreds
of legitimate downloads were left alone.

### 3. Review History

Open **History**. At the top are three filters:

| Filter | Shows |
|---|---|
| **Live** | Real actions Protectarr took. **This is the default.** |
| **Dry Run** | What Protectarr would have done. |
| **All** | Both. |

**While testing, you want the Dry Run filter.** The page defaults to Live
deliberately, so that a burst of dry-run testing cannot make Protectarr look
like it stopped three hundred attacks.

> **Do not use the Dashboard for this.** The Dashboard's Recent Activity card
> deliberately excludes dry runs, so during testing it will look quiet even when
> Protectarr has plenty to say. The Recent Findings card does count dry-run
> detections, so it is useful, but History is where the detail is.

### 4. Work through what you find

For each entry, open its **Details**. See [History and Event
Details](History-and-Event-Details) for a full walkthrough of what every field
means. The checklist below is what you are actually deciding.

---

## What to look for

Go through these in order. Each one is a different way for the setup to be
wrong.

### Is the correct Arr identified?

The event names an owning application. A TV episode should be owned by Sonarr, a
movie by Radarr.

**If the owner is wrong**, Protectarr would hand the release to the wrong
application. **If the owner is missing**, Protectarr may not be permitted to act
at all, depending on your safety mode.

Either of those is worth fixing before going Live. Check that every Arr you run
is configured in Protectarr, and see [Ownership and Ambiguity
Safety](Ownership-and-Ambiguity-Safety).

### Is the qBittorrent category correct?

The category shown should match what your Arr assigns. If a Sonarr download
shows an unexpected category, your Arr's download client settings and your
Protectarr scope assumptions are out of step. Revisit [Category Scope and
Exclusions](Category-Scope-and-Exclusions).

### Are normal media files being left alone?

This is the one people forget, and it is the most important.

Your legitimate downloads should produce **no entries at all**. If ordinary
episodes are generating findings, something is wrong with your configuration,
and going Live would start deleting real downloads. Stop and investigate.

### Are suspicious files being detected as expected?

If a genuine fake release comes through, you should see an entry for it naming
the detector that fired and the file that triggered it. Read the finding and
satisfy yourself that it is describing something genuinely wrong.

### Are any legitimate downloads unexpectedly flagged?

The usual causes, in order of likelihood:

1. **A category containing legitimate software is in scope.** By far the most
   common. See [Category Scope and
   Exclusions](Category-Scope-and-Exclusions).
2. **Archive detection is enabled for an indexer where archives are normal.**
   Plenty of legitimate releases ship as `.rar` files. This check is off by
   default for exactly this reason.
3. **A blocked extension is too broad for your usage.** For instance `.iso` is
   not in the default list, but if you added it and also download disc images
   legitimately, you will get hits.

### Does the proposed remediation match what you intended?

Read what the event says would have happened. Ask yourself specifically:

- Would it have been **handed back to the Arr** (removed and blocklisted, with
  the Arr able to search again)? That is the normal, intended outcome.
- Would it have been **deleted directly from qBittorrent**? That happens only
  in `allowlist` and `either` modes for downloads no Arr owns, and it means no
  blocklisting and no replacement search. If you see this and did not expect it,
  revisit your safety mode.
- Would a **replacement search have been held**? If the episode has not aired
  yet, Protectarr deliberately does not search, because no legitimate release
  can exist. This is correct behaviour.

---

## Checking without waiting: the preview API

If you would rather not wait for the next scan, Protectarr can tell you what it
would do against the current downloads right now:

```bash
curl http://localhost:8090/api/v1/preview
```

This runs an observational pass and returns the actions that would be taken. It
never performs them, and it never steers downloads, regardless of whether Dry
Run is on.

> **If you have enabled authentication** under **Settings > Administration >
> Security**, add Protectarr's own API key from that page:
> `curl -H "X-Api-Key: your-protectarr-api-key" ...`. On a default installation
> no authentication is configured and no key is needed - which is also worth
> knowing for its own sake, since it means anyone who can reach the port can
> call this.

---

## How long to test

**This wiki will not give you a number of days, and you should be suspicious of
any documentation that does.** A week on an idle setup proves less than an
afternoon on a busy one.

Go Live when you can answer yes to all of these:

- You have seen a meaningful number of **ordinary** downloads pass through
  untouched.
- Every entry in Dry Run History is one you understand and agree with.
- The owning application is correct on every entry you checked.
- Your category scope shows the downloads you do not want touched as **not
  covered**.
- You know what would have been deleted directly versus handed back to an Arr.

If any of those is a no, keep testing. The cost of waiting is that Protectarr
might miss a fake. The cost of going Live too early is deleted data.

---

## Turning Live on

**Settings > Detection & Remediation > Reaping Rules**, uncheck Dry Run, Save.
The card will change to "Currently: Live - fakes will be removed for real."

From the next scan, Protectarr can remove downloads.

### If it goes wrong

Two things to know before you flip the switch:

1. **Turning Dry Run back on stops further action immediately**, from the next
   scan. It does not undo anything already done.
2. **A false positive is recoverable**, but not automatically, and not always
   completely. Read [Recovering From a False
   Positive](Recovering-From-a-False-Positive) *before* you need it, so you
   know what the procedure involves.

---

## What Protectarr will and will not do once Live

Worth restating, because it is the most common misunderstanding:

> **The Untyped Payload Classification sensor is observational in this release and
> cannot delete anything, even in Live mode.** If you see an observation saying
> a file was classified as a confirmed executable, Protectarr did not act on it
> and will not. See [Passive Sensors](Passive-Sensors).

Only the Active Detectors can trigger remediation. They are listed on [Active
Detectors](Active-Detectors).
