# Understanding Alerts and Observations

Protectarr reports several different kinds of thing, and they do not all mean
the same thing. This page defines each one, so that you can tell "Protectarr
deleted something" from "Protectarr noticed something" at a glance.

**The short version:** Protectarr can report something interesting without
taking any action, and in this release there is an entire category of signal that is
*incapable* of causing an action.

---

## The vocabulary

### Finding

> **A finding is one observation from a detector: a statement about what was
> seen in a download.**

A finding is a **fact**, not a verdict. It has no severity and no decision
attached to it. For example:

```
extension_match   file: Ted.Lasso.S04E07...NTb.exe   extension: .exe
```

That says: "a file with the extension `.exe` is present". It does not say
whether that is bad. Whether it is bad depends on what the download was supposed
to be, and the detector cannot see that.

Findings are produced by [Active Detectors](Active-Detectors).

### Policy decision

> **A policy decision is the judgement applied to a finding, taking into account
> what the download was supposed to be.**

Policy adds two things to a finding:

- **Severity**: `info`, `low`, `medium`, `high` or `critical`.
- **Decision**: `allow`, `warn` or `block`.

The same finding gets opposite judgements in different contexts:

| Finding | Under a `media` profile | Under a `software` profile |
|---|---|---|
| `extension_match` on `setup.exe` | `critical` / **block** | `info` / **allow** |

Only a decision of **block** can lead to remediation.

> **A finding whose type policy does not recognise is judged `medium` / `warn`,
> never `block`.** A new detector that arrives without its policy wired up
> cannot delete your downloads. This is deliberate.

### Enforcement event

> **An enforcement event is a record that Protectarr actually did something
> destructive**, or would have done in Dry Run.

These are what the History page shows. They carry a result: `reaped`, `partial`,
`failed`, `warned`, or `would_reap` for a dry run. See [History and Event
Details](History-and-Event-Details).

### Warning

> **A warning is a policy decision of `warn`: recorded, nothing removed.**

Protectarr saw something, judged it worth writing down, and deliberately did not
act. It appears in History with the result `warned`.

You will see warnings when a profile downgrades a finding - for example a lure
filename under a `software` profile - or when a detector produces a finding type
policy does not know about.

### Observation

> **An observation is evidence recorded by a Passive Sensor. It is not a
> finding, it never becomes a finding, and it cannot cause remediation in
> this release.**

Observations are a different category of thing entirely. They do not go through
policy. They do not appear in History. They are written to a separate file so
they cannot even compete for storage with the enforcement record.

### Passive sensor result

The Passive Sensor is **Untyped Payload Classification**. Its results are
observations, in the sense defined above.

Here is the statement that matters most on this page:

> **"Untyped payload classified as executable" in this release is an observation from
> a Passive Sensor. It is useful evidence, but it does not mean Protectarr
> attempted to delete the torrent. It means Protectarr looked at a file with no
> recognisable extension, determined from its bytes that it is a program, and
> wrote that down.**

Nothing else happened. No finding was created, no policy ran, no History entry
was written, and the download was not touched.

See [Passive Sensors](Passive-Sensors) for the full classification list and
where the observations are stored.

---

## Why something can be reported without action

There are five distinct reasons Protectarr may notice a problem and do nothing.
They are easy to confuse, and they need different responses.

| Reason | What is happening | What to do |
|---|---|---|
| **It was a Passive Sensor** | The signal is observational in this release and cannot enforce. | Nothing. This is by design. |
| **Dry Run is on** | Everything ran; the destructive step was skipped. | Nothing, unless you meant to be Live. |
| **Policy said `warn` or `allow`** | The finding was judged not serious enough in this context. | Check the profile is what you intended. |
| **The download is out of scope** | Your safety mode does not cover it. | See [Category Scope and Exclusions](Category-Scope-and-Exclusions). |
| **Ownership was uncertain** | Protectarr could not confidently say which Arr owns it, or two claimed it. | See [Ownership and Ambiguity Safety](Ownership-and-Ambiguity-Safety). |

[Troubleshooting](Troubleshooting) has a step-by-step procedure for working out
which of these applies to a specific download.

---

## Correlation is not attribution

Several things Protectarr records are **associations**: this download was
related to that thing. An association is context. It is not an accusation, and
it is not proof that the associated thing did anything wrong.

This matters in two places.

### Indexer Attribution

> **An indexer is the search source your Arr application used to find a
> release.** That might be a tracker directly, or an aggregator such as Prowlarr
> or Jackett pointing at one.

When Protectarr acts on a release, it records which indexer the owning Arr says
the release came from. That association appears in History and in the Dashboard's
**Recent Associated Indexers** card.

> **An indexer appearing in Protectarr means that Protectarr associated that
> indexer with the release. It does not mean the indexer is malicious,
> compromised, or knowingly distributing malware.**

Public trackers carry what their users upload. A fake release on a public
tracker is a statement about the person who uploaded it. Even a well-run indexer
will list fakes, because listing what exists is what an indexer does.

**Do not remove an indexer from your Arr on the strength of a single
association.** You will lose a working search source for a reason that does not
support the conclusion.

**What the association is legitimately useful for:** noticing a pattern. If one
source produces fake after fake over weeks while your others do not, that is
worth investigating. Investigating means opening History and reading the actual
releases - not acting on a count.

**Protectarr has no indexer reputation scoring, and makes no claim about indexer
trustworthiness.** If that is ever added, it will be documented as its own
feature when it genuinely exists.

**Entries labelled "Unknown"** mean Protectarr acted on a release whose origin it
cannot name, because there was no owning Arr to ask. The qBittorrent category is
deliberately **not** substituted, because a category is not an indexer.

### Swarm Observations

The **Swarm Observations** page lists peer addresses that were connected to
downloads Protectarr acted on.

The same rule applies, and more strongly:

> **An address on this page was in the swarm of a torrent Protectarr removed.
> That is all it means.** It is not a statement that the address belongs to an
> attacker. Peers in a swarm include ordinary people who also downloaded the
> fake, and addresses are frequently shared or reassigned.

This data is collected **passively**. It never bans anything on its own. The
value is recurrence over time - an address that keeps appearing across many
unrelated fakes is more interesting than one seen once.

If you decide to act on it, the **Manual IP Bans** setting under Network
Controls is a deliberate, manual step you take yourself.

> **Every label on that page describes what Protectarr's own action did. None of
> it describes the peer.**

---

## Quick reference

| You see | Can it delete something? |
|---|---|
| A finding with decision `block`, Live mode, in scope, ownership clear | **Yes** |
| A finding with decision `block`, Dry Run | No |
| A finding with decision `warn` or `allow` | No |
| An unrecognised finding type | No, judged `warn` |
| An untyped payload classification, any result | **No, not in this release** |
| A swarm observation | No |
| An indexer association | No |
