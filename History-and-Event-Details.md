# History and Event Details

History is the record of everything Protectarr has detected and done. It is
where you go to answer "what happened to this release, and why?"

---

## The three filters

At the top of the page:

| Filter | Shows |
|---|---|
| **Live** | Real actions Protectarr took. **This is the default.** |
| **Dry Run** | What Protectarr would have done, had it been allowed. |
| **All** | Both together. |

**Live is the default deliberately.** A burst of dry-run testing should not be
able to make the page look like Protectarr stopped three hundred attacks.

While you are onboarding, you want **Dry Run**. See [Testing and Dry
Run](Testing-and-Dry-Run).

---

## One release is one row

A single remediation writes several records over its life: the detection, the
removal, and then whatever a later scan or a restart discovers about it.

History folds all of those into **one row per release**, joined on an internal
remediation identifier. The row's **status** comes from the newest record and
its **detail** comes from the original detection.

This is why a row can say "Settled" and still show you the finding that started
it. The full sequence is in the row's Details dialog as a timeline.

---

## Reading a row: a worked example

Suppose you open History and find this:

```
Ted.Lasso.S04E07.1080p.ATVP.WEB-DL.DDP5.1.H.264-NTb    Settled    Sonarr
```

Click **Details**. Work down the dialog in this order.

### 1. What was it?

| Field | Meaning |
|---|---|
| **Release** | The torrent name, as qBittorrent reported it. |
| **Media** | What the Arr thought it was getting: the series and episode, or the movie. |
| **Size** | How large the download was. |
| **Category** | The qBittorrent category. Check this matches your expectations. |
| **Hash** | The torrent's infohash, its unique identifier. You need this if you go looking in qBittorrent. |

### 2. Who owned it?

| Field | Meaning |
|---|---|
| **App** | Which Arr application owned it, and its type, for example `Sonarr (sonarr)`. |
| **Indexer** | The search source the release came from. |

> **The indexer is context, not blame.** It tells you where the release was
> found. It is not a statement that the indexer is malicious. See
> [Understanding Alerts and
> Observations](Understanding-Alerts-and-Observations).

If **App** is blank, no Arr owned this download. In `allowlist` or `either`
mode that can still result in a direct deletion from qBittorrent, and there will
be no indexer either, because there was no Arr to ask.

### 3. Why did Protectarr react?

| Field | Meaning |
|---|---|
| **Why** | The finding that drove the decision, in plain English, naming the file. For example `executable extension .exe: Ted.Lasso...NTb.exe`. |
| **Also** | Any other findings on the same download that were not the decisive one. |
| **Severity** | How serious this finding was judged to be: `info`, `low`, `medium`, `high` or `critical`. |
| **Profile** | Which judging profile was applied, normally `media`. |
| **Decision** | What policy concluded: `allow`, `warn` or `block`. |

**Severity is not a property of the finding.** The same `.exe` is `critical`
under a media profile and `info` under a software profile, because what matters
is whether an executable belongs in this download. See
[Active Detectors](Active-Detectors).

If **Why** says *"Detection event no longer retained"*, the original detection
has aged out of the rotating history file while the remediation record survived.
The outcome is still accurate; the evidence behind it is simply gone.

### 4. What did Protectarr do?

| Field | Meaning |
|---|---|
| **Status** | Where the remediation got to. See the table below. |
| **Queue delete** | Whether the Arr was asked to remove the item from its queue. |
| **Verification** | How Protectarr checked its own work, in words. |
| **History event** / **Blocklist row** | Identifiers of the records Protectarr found inside the Arr proving the action took effect. |
| **Error** | If something failed, what failed. |
| **Recovered** | `true` if this remediation outlived the Protectarr process that started it - it was picked up again after a crash or restart. |

### 5. Did a replacement get searched for?

| Field | Meaning |
|---|---|
| **Requeue** | The replacement-search decision, in plain English. |
| **Search command** / **state** / **result** / **message** | The Arr's own search command and how it ended. |

The requeue decision is one of:

| You will see | What it means |
|---|---|
| `searched again (already aired/released)` | The episode or film is already out, so a legitimate release could exist. Protectarr asked the Arr to search. |
| `held - not out yet` | **This is Protectarr working correctly.** The episode has not aired. Nothing legitimate can exist yet, so searching would only find another fake. The date it airs is shown. |
| `held - no air/release date known` | The Arr could not tell Protectarr when it comes out, so Protectarr held rather than guessing. |
| `requeue turned off in Safety settings` | You disabled replacement searches. |
| `search command failed` | The search was attempted and the Arr rejected it. |
| `unknown - the check after removal failed` | Protectarr could not verify the removal, so it never got as far as deciding. |

> **"Settled" does not mean a replacement was downloaded.** It means Protectarr
> finished its own workflow. Whether the Arr then found something good is the
> Arr's business, and you check that in the Arr.

### 6. The timeline

At the bottom, oldest first, every record that folded into this row with its
timestamp. This is where you see the actual sequence: the detection, then the
removal, then the verification, then the settling - possibly minutes or a
restart apart.

---

## Status values, in plain language

These are the **remediation milestones**. There are four internally; the page
shows three labels, because two of them mean the same thing to you.

| Shown | Internally | What it means |
|---|---|---|
| **Pending** | `pending` | The removal has happened but has not been verified yet. |
| **Pending** | `removed` | Removal **is** verified. Waiting for the replacement search to finish. |
| **Settled** | `settled` | Protectarr finished the workflow. **This does not mean a replacement was downloaded.** |
| **Failed Unverified** | `failed_unverified` | **Protectarr could not prove the release was blocklisted, so it stopped rather than searching for a replacement.** |

**Pending is normal and usually brief.** A later scan finishes it. Only if it
persists across many scans is it worth looking at.

**Failed Unverified is terminal and needs you.** Protectarr will not retry it,
and it will not remediate that same download again. These are the rows that
appear in the Dashboard's Triage Queue. See [Remediation](Remediation) for what
to do.

---

## Result values

Separately from the milestone, the detection record carries what the action
actually did:

| Result | Meaning |
|---|---|
| `would_reap` | A dry run. Nothing happened. |
| `warned` | Policy decided `warn`. Recorded, nothing removed. |
| `reaped` | Removed successfully. |
| `partial` | The destructive half succeeded and a follow-up step did not. Something **was** removed. |
| `failed` | The attempt failed. |

---

## Timestamps

Every record carries the time it was written, in the timezone you configured.

**What exists:**

- The **detection** time, on the original event.
- A timestamp on **every lifecycle record** in the timeline - so you can see
  when the removal happened, when verification completed, and when it settled.

**What does not exist:** there is no single field called "removed at" or
"settled at" on the row. Those times are in the timeline entries, which is where
you read them from. The timeline is the authority on when each step happened.

---

## How much History is kept

History is stored in `/config/events.jsonl`, which rotates by size: the current
file plus two older ones, 5 MiB each. When the newest fills, the oldest is
discarded.

In normal use that is a very long time - many months - because a healthy setup
writes few events. A very busy or misconfigured setup writes more and therefore
retains less.

The page itself shows the most recent 250 rows.

> **Passive Sensor observations are not in History.** Untyped Payload
> Classification writes to a completely separate file so it cannot compete for
> this space. See [Passive Sensors](Passive-Sensors).

---

## If a row looks wrong

If you believe Protectarr acted on a legitimate release, do not start undoing
things yet. Read [Recovering From a False
Positive](Recovering-From-a-False-Positive) first - it tells you what to capture
before you change anything, which matters if you intend to report it.
