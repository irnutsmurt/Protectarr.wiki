# Remediation

> **Remediation is what Protectarr does after deciding a download is unsafe:
> removing the torrent, telling the owning Arr application to blocklist the
> release, and possibly starting a search for a replacement.**

This page describes what actually happens, in what order, and what is guaranteed
versus what is merely attempted.

**Remediation is destructive.** It removes downloads and deletes the downloaded
data. Nothing here happens while Dry Run is on.

---

## The two paths

Which path is taken depends on whether an Arr application owns the download.

### Path A: hand it back to the owning Arr

**This is the normal path**, and it is the one that produces a good outcome.

Protectarr calls the owning Arr's queue API and asks it to remove the item,
with three instructions attached:

- **Remove it from the download client.** The Arr tells qBittorrent to delete
  the torrent and its data.
- **Blocklist the release.** The Arr records this release as bad.
- **Do not redownload yet.** Protectarr will decide about a replacement itself,
  after it has verified the removal worked.

> **Blocklisting tells the owning Arr not to immediately select the same bad
> release again.** Without it, the Arr's very next search would find the same
> fake, grab it again, and you would loop.

**Why go through the Arr rather than just deleting in qBittorrent?** Because
deleting it directly leaves the Arr's queue pointing at something that no longer
exists. The Arr sits there waiting for an import that will never come, and never
searches again. Going through the Arr is what makes the cleanup complete and the
automation self-healing.

### Path B: delete directly from qBittorrent

Sometimes no Arr owns the download, but your configuration still says Protectarr
may act on it. This happens in `allowlist` and `either` safety modes, for a
download whose category or tag you allowlisted. Protectarr calls this the
**category fallback**.

Here Protectarr removes the torrent from qBittorrent itself, deleting the data.

**What does not happen on this path, and cannot:**

- **No blocklisting.** There is no Arr holding a blocklist to add to.
- **No replacement search.** There is no Arr to ask.
- **No indexer is recorded**, because there is no Arr to ask where the release
  came from. These appear as "Unknown" in the Dashboard's indexer card.

> **This path is the reason `allowlist` and `either` are flagged as higher risk
> on [Category Scope and Exclusions](Category-Scope-and-Exclusions).** It deletes
> data with no automation to repair the gap afterwards.

---

## The lifecycle

Protectarr writes down what it intends to do **before** it does it, and verifies
afterwards. The record survives restarts.

```
1. Record the intent        what is about to be done, written to disk first
2. Collect swarm evidence   peer addresses, before the torrent disappears
3. Act                      remove and blocklist through the Arr
4. Verify                   ask the Arr to prove the blocklist entry exists
5. Decide about replacing   based on whether the release is actually out yet
6. Settle                   mark the workflow finished
```

Steps 4 to 6 often happen on a **later scan**, minutes after step 3, or after a
restart. This is why one release produces several History records folded into
one row.

### The milestones

| Milestone | Shown as | Meaning |
|---|---|---|
| `pending` | **Pending** | Removed, not yet verified. |
| `removed` | **Pending** | Removal verified. Waiting on the replacement search. |
| `settled` | **Settled** | The workflow finished. |
| `failed_unverified` | **Failed Unverified** | Could not prove the blocklist entry, so it stopped. |

**Pending is normal and usually brief.** A later scan finishes it.

> **Settled does not mean a replacement was downloaded.** It means Protectarr
> finished its own workflow. Whether the Arr then found something good is the
> Arr's business.

---

## Verification, and why it can fail closed

After removing and blocklisting, Protectarr does not assume it worked. It asks
the Arr for proof: a blocklist row for this release, or a history entry
recording the failure.

**Why bother?** Because the alternative is dangerous. If the blocklist entry was
never created and Protectarr searched for a replacement anyway, the Arr's search
would find the same fake, with nothing to stop it being chosen again.

If proof cannot be obtained, the remediation is marked **Failed Unverified** and
stops there. No replacement search is issued.

> **Failed Unverified is terminal. Protectarr will not retry it, and will not
> remediate that same download again.**

That is deliberate. A remediation that could not be verified is one where
Protectarr does not know what state your system is in. Retrying blindly could
remove something twice, or trigger a search that pulls the fake straight back.
So it stops and asks you.

### What to do about a Failed Unverified

These appear in the Dashboard's **Triage Queue**, oldest first.

1. Open its **Details** and read the **Verification** and **Error** fields.
2. **Check the Arr's blocklist** (Activity > Blocklist) for the release.
   - **Present:** the blocklist worked and only the proof failed. Nothing more
     to do unless you want a replacement, in which case search manually.
   - **Absent:** add it to the blocklist yourself, or accept that the Arr may
     grab the release again.
3. **Check qBittorrent** for the torrent by its hash. Remove it by hand if it is
   still there.

**The most common cause is the Arr being unreachable** at the moment
verification was attempted. Check the Dashboard's System Health card.

---

## The replacement search, and when it is withheld

Once removal is verified, Protectarr decides whether to ask the Arr to search
again. It does **not** always search, and the reasons are worth understanding
because they look like failures and are not.

| Decision | What it means |
|---|---|
| `searched again (already aired/released)` | The episode or film is out, so a legitimate release could exist. A search was requested. |
| `held - not out yet` | **Correct behaviour.** The episode has not aired. Nothing legitimate can exist yet, so searching would only find another fake. The air date is shown. |
| `held - no air/release date known` | The Arr could not say when it comes out. Protectarr held rather than guessing. |
| `requeue turned off in Safety settings` | You disabled replacement searches. |
| `search command failed` | The search was attempted and the Arr rejected it. |
| `unknown - the check after removal failed` | Verification failed, so it never got this far. |

**`held - not out yet` is Protectarr working, not failing.** When a fake appears
for an episode that has not aired, every other release for that episode is also
fake, because the real one does not exist. Protectarr blocklists the fake and
lets the Arr's normal RSS pick up the genuine release when it drops.

The **Air-date grace (hours)** setting adds a buffer for web releases that land
after the broadcast slot.

---

## What can prevent remediation entirely

Even with a `block` decision, remediation is withheld when any of these are
true:

| Condition | Why |
|---|---|
| **Dry Run is on** | Everything runs except the destructive step. |
| **The download is out of scope** | Your safety mode does not cover it. |
| **Ownership is conflicted** | Two Arr applications claim it. Never resolved automatically. |
| **Ownership is unknown** | A queue could not be read. Absence from a queue never read is not evidence. |
| **An orphan has not dwelled long enough** | It left its owner's queue too recently to be called abandoned. |

See [Ownership and Ambiguity Safety](Ownership-and-Ambiguity-Safety).

---

## What is and is not guaranteed

Being precise here matters, because remediation touches several systems that can
fail independently.

### What is guaranteed

- **The intent is written to disk before anything is removed.** If Protectarr is
  killed mid-remediation, the record survives and is picked up on restart.
- **A remediation that cannot be verified is never treated as successful.** It
  becomes Failed Unverified.
- **A replacement search is never issued on an unverified removal.**
- **Probe priority changes are always restored**, including after a crash. See
  [Content Probing and Private
  Trackers](Content-Probing-and-Private-Trackers).

### What is not guaranteed

> **Remediation is not atomic.** It is several operations against two separate
> systems - your Arr and qBittorrent - and they can fail independently. There is
> no transaction and no rollback.

Concretely, these outcomes are possible:

- **`partial`**: the destructive half succeeded and a follow-up step did not.
  Something **was** removed. This counts towards the Dashboard's 24h
  Remediations figure, because a removal happened.
- **The Arr removes the queue item but qBittorrent keeps the torrent**, if
  qBittorrent was unreachable at that moment.
- **The torrent is removed but the blocklist entry is not created**, which is
  exactly what Failed Unverified exists to catch.

**Protectarr's guarantee is that it will tell you**, not that every step
succeeded. Every one of these states is recorded in History with the reason, and
the ones needing a human appear in the Triage Queue.

---

## Recovery after a crash or restart

On startup Protectarr reads its record of in-flight remediations and tries to
finish them.

- A remediation it can verify is completed normally and marked as **recovered**
  in its History record.
- A remediation it **cannot** verify becomes **Failed Unverified** rather than
  being retried.

**After an upgrade, check the Triage Queue.** A new entry timed at the moment of
the upgrade is a remediation that was caught mid-flight. See
[Upgrading](Upgrading).

---

## Swarm evidence

Before removing a torrent, Protectarr records the peer addresses currently
connected to it, because once the torrent is gone that information cannot be
recovered.

These appear on the **Swarm Observations** page.

> **This is passive. It never bans anything on its own, and an address appearing
> there is not an accusation** - swarms contain ordinary people who downloaded
> the same fake. See [Understanding Alerts and
> Observations](Understanding-Alerts-and-Observations).
