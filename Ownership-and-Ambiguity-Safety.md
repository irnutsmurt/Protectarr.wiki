# Ownership and Ambiguity Safety

Before Protectarr does anything destructive, it works out **which Arr
application owns the download**. If it cannot establish that confidently, it
does nothing.

This page explains what ownership means, what the five states are, and why
"Protectarr saw the problem and did nothing" is very often this system working
correctly.

---

## What ownership means

> **Ownership means Protectarr has enough evidence to associate a qBittorrent
> download with a specific item in a Sonarr, Radarr, Lidarr, Readarr or Whisparr
> queue.**

An Arr application keeps a **queue**: the list of things it has asked a download
client to fetch and is waiting to import. When Sonarr grabs an episode, that
episode appears in Sonarr's queue with the torrent's identifier attached.

Protectarr reads each Arr's queue and matches entries against what qBittorrent
is downloading. A match means that Arr owns that download.

**Why it matters:** remediation works by asking the owning Arr to remove and
blocklist the release. Asking the wrong application does nothing useful. Asking
*an* application about a download it does not own could remove a queue item for
something entirely legitimate.

---

## Ownership is remembered, not re-guessed

This is the part that makes the whole system trustworthy, and it is worth
understanding.

Protectarr does **not** rebuild ownership from scratch on each pass. A naive
implementation would, and it would be wrong in three ways that are all silent:

**Two applications claiming one download is a real situation.** The same release
can legitimately satisfy two Arr instances. Resolving that by taking whichever
application appears first in your configuration file is a coin toss dressed up
as a decision - and the losing side gets a queue item deleted out from under it.

**A queue that could not be read looks exactly like a queue that does not claim
it.** If Sonarr is down for one pass, every download Sonarr owned would appear
unowned. In `allowlist` mode, an unowned download in an allowlisted category is
one Protectarr may delete outright. A Sonarr restart would become a deletion
event.

**A download that leaves a queue leaves no trace.** The Arr forgets it, so
nothing remembers it was ever Arr-owned, and it quietly becomes an ordinary
category match.

So ownership is **durable**:

- A claim is only ever recorded from a queue Protectarr **actually read**.
- Absence only counts when the owner's queue was read and it was not there.
- A download that was owned stays accounted for until something positive says
  otherwise.

---

## The five states

You can see these on the **Active Downloads** page in the **Ownership** column.

### Provisional

Protectarr has seen this download but has not established who owns it yet.
**Every download starts here.**

**What it usually is:** something that has only just appeared. An Arr publishes
a release it grabbed to its own queue roughly five seconds after handing it to
qBittorrent, so a scan landing in that gap sees a download nobody appears to
claim. It is not unowned. It is unestablished.

**What Protectarr does:** nothing destructive. Before it could remove a
download like this directly from qBittorrent, it asks every configured Arr to
re-read its download client, waits for each to finish, and then checks both
their queues and their grab histories for that exact torrent. Only if every
application answered, every refresh completed, and none of them knows anything
about it can the download be removed.

If any part of that fails - an application is down, a refresh does not finish,
a queue cannot be read - the download stays where it is.

> **Protectarr never concludes that a download was "never owned".** The most it
> will say is that after checking with every application, no current ownership
> could be established. Those are different claims, and only the second one is
> something an API can actually show.

**If an Arr's history says it grabbed the release**, Protectarr remembers that
and will not remove the download directly from then on, even if the application
later forgets about it. Deleting a series or movie erases its history while the
torrent carries on downloading, so a later check finding nothing does not undo
what was already seen.

### Untracked

No Arr has ever been seen claiming this download.

**What it usually is:** something you added to qBittorrent by hand.

**What Protectarr does:** in the default `arr_tracked` mode, nothing. It is out
of scope. This is exactly how hand-added downloads are protected.

> **A download can be Provisional or Untracked even when an Arr can see it.** If you add
> something to qBittorrent by hand using a category one of your Arrs manages,
> that Arr will list it as an "unknown download": it can see the download
> sitting in its category but has no record of what it is for. Protectarr does
> not count that as ownership, because an Arr that cannot name what a download
> is for cannot blocklist it or search for a replacement either. The same
> applies to a download whose series or movie you have since deleted from the
> Arr.
>
> This is why it matters: if Protectarr handed such a download to the Arr, the
> Arr would delete the data and then do none of the rest. Nothing blocklisted,
> nothing searched for, and a remediation stuck in the Triage Queue that could
> never be resolved. Since v0.9.3 it does not do that.

### Owned

One Arr owns it. **This is the normal state** for everything your automation
started.

**What Protectarr does:** remediation is permitted, if the download is in scope
and a finding is produced. It is handed back to the owning Arr, which
blocklists the release and searches for a replacement.

There are two ways a download can be Owned, and the difference matters:

- **An Arr claimed it on this scan.** The ordinary case. Protectarr has the
  Arr's queue entry in hand and can act through it immediately.
- **An Arr owned it, and no queue named it on this scan.** The ownership record
  still names the owner, but nothing confirmed it just now.

The second happens more often than you might expect. A download you **paused**
leaves its Arr's queue; so does one whose Arr was briefly unreachable; so does
one whose Arr you removed from Protectarr's Applications page.

> **Protectarr will not delete a download directly from qBittorrent while its
> ownership record still names an Arr.** It shows as **Blocked** on Active
> Downloads, saying "previously owned by Sonarr; ownership was not re-confirmed
> this scan". It is not deleted, not blocklisted and not searched for.

That refusal is not permanent. The moment an Arr's queue claims the download
again, it goes back to being ordinary Owned and normal remediation resumes.

**What to do about it:** usually nothing. A paused download you meant to pause
is exactly where you left it. If you are seeing this for a download you expect
Protectarr to handle, the question to ask is why its Arr is not listing it:
check that the Arr is reachable on the Applications page, and that you have not
removed the application that owns it.

> **A note on removing an application.** If you delete an Arr from Protectarr's
> configuration, the downloads it owned keep their ownership record, and
> Protectarr will keep refusing to remove them. Nothing can confirm or deny
> that ownership any more, so it does not guess. Removing those downloads is a
> decision for you, in qBittorrent.

### Orphaned

It **was** owned, and the owner's queue has since been read and does not claim
it any more.

**What it usually is:** the Arr decided the release failed and dropped it. The
download is still in qBittorrent, still using bandwidth, owned by nobody.

**What Protectarr does:** it waits. An orphan is only actionable once it has
been **continuously and verifiably absent** for the **Orphan dwell** period,
which defaults to 10 minutes.

> **Only passes where the owner's queue was actually read count towards the
> dwell.** An Arr that is down does not age its own downloads into orphans. The
> clock measures confirmed absence, not elapsed time.

The Active Downloads page shows progress towards the dwell, for example `6m /
10m`. If absence could not be verified on some pass - the owner was unreachable,
or you paused the download - the page says so rather than drawing a progress bar
from a number nobody measured.

**Even after dwelling, an orphan is only acted on if your safety mode covers
it.** In the default `arr_tracked` mode it never is, because the mode requires
an Arr to be tracking it and no Arr is. That is why `either` exists.

### Conflicted

Two or more Arr applications claim it in the same pass, **or** a claim moved
between applications and Protectarr could not read the previous owner's queue to
confirm it let go.

**What Protectarr does: nothing, ever, automatically.**

> **A conflict is never resolved automatically.** Picking one means deleting a
> queue item from an application that may be downloading it perfectly
> legitimately.

A conflict outranks everything else, including a safety mode that would not have
covered the download anyway. It is the one state that needs a human, and it is
also the reason no Arr appears to own the download.

**How to resolve one:** decide which application should have it, and remove the
queue item from the other one. Protectarr picks up the change on the next pass.

**A common legitimate cause:** running a 1080p and a 4K Sonarr that both grabbed
the same release.

---

## What "ownership unknown" means

Separately from the five states, a whole pass can have **unknown** ownership for
some downloads: an Arr's queue could not be read at all.

> **Absence from a queue we never managed to fetch is not evidence that nothing
> owns the download.**

While an Arr is unreachable:

- Its downloads have unknown ownership.
- Protectarr will **not** delete them directly, even in `allowlist` or `either`
  mode.
- Orphan dwell timers do not advance.
- In-flight remediations for that Arr cannot be verified and sit at **Pending**.

The consequence of an unreachable Arr is always that Protectarr does **less**.

---

## A worked example of why this protects you

Suppose you run Sonarr and Radarr, your safety mode is `either`, and `tv` and
`movies` are allowlisted.

Sonarr grabs an episode. It appears in qBittorrent under `tv`, and in Sonarr's
queue. Protectarr records: **owned by Sonarr**.

Now Sonarr's container restarts for an update. It is down for ninety seconds,
which covers four of Protectarr's scans.

**Without durable ownership**, each of those scans would see a download in an
allowlisted category that no Arr claims. That is the exact condition for the
category fallback: delete it directly from qBittorrent, data and all. Four
scans, and a perfectly healthy download is gone - along with every other
download Sonarr owned.

**With durable ownership**, Protectarr knows Sonarr's queue could not be read.
It does not convert "unreadable" into "unowned". It records ownership as unknown
for those downloads and declines to act. Sonarr comes back, the queue reads
normally, and the download continues.

**Nothing happened. That is the correct outcome**, and it is what "uncertainty
fails safe" means in practice.

---

## Category fallback, in context

The outline term for Path B on [Remediation](Remediation) is **category
fallback**: acting on a download based on its qBittorrent category or tag when
stronger ownership evidence is not available.

> **Category fallback lets Protectarr treat a download as in-scope based on its
> configured category when stronger ownership information is unavailable. It
> helps handle downloads that cannot otherwise be matched, but it also broadens
> the conditions under which Protectarr may act, and on this path the download
> is deleted directly from qBittorrent with no blocklisting and no replacement
> search. Make sure your qBittorrent categories are unique and correctly
> assigned before enabling it.**

It is only reachable in the `allowlist` and `either` safety modes. It is **not**
available in the default `arr_tracked` mode.

The safety condition attached to it: it requires ownership to be **known** and
to be "nothing". A pass that could not read an Arr's queue does not qualify.

---

## What Protectarr will not tell you

Protectarr reports what is known and how it came to be known. It does not
speculate.

If the Ownership column says a download is conflicted, Protectarr is not
withholding a judgement it could have made. There genuinely is not enough
evidence to name a single owner, and the honest answer is the one you are given.

---

## Reading the Active Downloads page

Two columns work together:

**Ownership** - one of the five states above, plus the evidence behind it.

**Protectarr** - what your safety mode says about this download, independently
of ownership:

| Shown | Meaning |
|---|---|
| **Permitted** | In scope. If something is found here, Protectarr may act. **Not a verdict on the download.** |
| **Waiting** | An orphan that has not been absent long enough yet. |
| **Blocked** | Ownership says do not act. Either two Arrs claim it, or its record still names an owner that no queue confirmed this scan. The row itself says which. |
| **Not covered** | Your safety mode does not extend to this download. |

Most of a healthy library sits at **Permitted** forever and is never touched.
