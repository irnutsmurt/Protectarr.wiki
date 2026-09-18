# Troubleshooting

Organised by what you are seeing, not by what is broken internally.

Every entry follows the same shape: what you are seeing, what it usually means,
what to check, how to fix it, how to verify the fix.

**Two things to have open before you start:**

- The **System** page, which has the live log.
- `docker logs protectarr`, for anything from before the interface came up.

> **Commands on this page assume Docker.** If you installed Protectarr
> natively, substitute `sudo journalctl -u protectarr` for `docker logs
> protectarr`, drop the `docker exec protectarr` prefix from file commands, and
> read `/config/` as your state directory. The [full
> table](Running-Without-Docker#differences-from-the-docker-instructions) has
> the rest.

---

## Protectarr sees my torrent but does nothing

**What you are seeing.** A download is listed on Active Downloads. You believe
it is suspicious. Nothing happens to it.

**What it usually means.** One of six things, and they are easy to confuse.
Work through them **in this order** - the list is ordered so that the cheapest
check comes first.

### 1. Is Dry Run on?

**Check.** Settings > Detection & Remediation > Reaping Rules. The card states
it in words.

**Fix.** If you intended to be Live, uncheck Dry Run. If you are still testing,
this is correct behaviour and you should be looking at History with the **Dry
Run** filter, not at the Dashboard.

**Verify.** The card reads "Currently: Live - fakes will be removed for real."

### 2. Was the signal a Passive Sensor rather than an Active Detector?

**Check.** Did you see the conclusion in the **log** or in `observations.jsonl`,
rather than on the **History** page?

**What it means.** Untyped Payload Classification is observational in this release. It
**cannot** delete anything, even a file it classified as a confirmed executable,
and even in Live mode. See [Passive Sensors](Passive-Sensors).

**Fix.** None available. This is the designed behaviour of this release.

**Verify.** Nothing to verify. If the only evidence is a classification, no
action was ever going to be taken.

### 3. Is the download in scope?

**Check.** Active Downloads, the **Protectarr** column for that row. If it says
the download is **not covered**, your safety mode does not extend to it.

**Fix.** See [Category Scope and Exclusions](Category-Scope-and-Exclusions).
Usually this is correct and intentional: in the default `arr_tracked` mode,
anything no Arr is tracking is out of scope by design.

**Verify.** The column changes to **permitted**.

### 4. Is ownership uncertain?

**Check.** The **Ownership** column. Three answers matter:

- **Conflicted** - two Arr applications claim it. Protectarr will never resolve
  this automatically.
- **Orphaned, waiting** - it left its owner's queue but has not been absent long
  enough yet.
- **Unknown** - an Arr queue could not be read this pass.

**Fix.** See [Ownership and Ambiguity
Safety](Ownership-and-Ambiguity-Safety). For "unknown", fix the unreachable Arr
first - check the Dashboard's System Health card.

**Verify.** The Ownership column resolves to a single named application.

### 5. Did policy decide not to act?

**Check.** History, with the **All** filter, and open the entry's Details. Look
at **Decision**.

- `block` means it would act.
- `warn` or `allow` means it deliberately did not.

**Fix.** If the decision is `warn` or `allow` and you expected `block`, look at
the **Profile** field. If it says anything other than `media`, a profile is
downgrading the finding. See the profiles section of [Settings and
Configuration](Settings-and-Configuration#settings-that-only-exist-in-the-configuration-file).

**Verify.** A new detection on a similar download shows `block`.

### 6. Is it about release state rather than detection?

**What you are seeing.** It *was* removed, but nothing was searched for
afterwards.

**Check.** The **Requeue** field in the event's Details.

**What it means.** `held - not out yet` means the episode has not aired. No
legitimate release can exist, so searching would only find another fake. **This
is correct behaviour, not a failure.**

**Fix.** None needed. The Arr's normal RSS will pick up the real release when it
appears.

---

## The Arr blocked a release but qBittorrent still has it

**What you are seeing.** Sonarr or Radarr shows the release as blocklisted, but
the torrent is still sitting in qBittorrent.

**What it usually means.** The remediation is part-way through, or it stopped.

**What to check.**

1. Open **History** and find the release. Look at its **Status**.
2. **Pending** - normal and usually brief. A later scan finishes it. Wait a
   couple of scans, about a minute.
3. **Failed Unverified** - Protectarr stopped deliberately. It appears in the
   Dashboard's **Triage Queue**.
4. Check the **Error** and **Verification** fields in Details for the specific
   reason.

**How to fix it.**

- For **Pending** that never advances: check the Arr is reachable (Dashboard >
  System Health). Protectarr cannot verify its own work against an application
  it cannot talk to.
- For **Failed Unverified**: Protectarr will not retry, and will not remediate
  that download again. You finish it by hand - remove the torrent in
  qBittorrent yourself, and confirm the blocklist entry exists in the Arr. See
  [Remediation](Remediation).

**How to verify.** The torrent is gone from qBittorrent and the Arr shows the
release in its blocklist.

---

## Protectarr cannot determine ownership

**What you are seeing.** The Owner column is blank, or Ownership says unknown or
conflicted.

**What it usually means.** Protectarr matches a download to an Arr by finding it
in that Arr's queue. Anything that stops it reading a queue, or that makes two
queues match, produces this.

**What to check.**

1. **Is every Arr configured in Protectarr?** An Arr you did not add is an Arr
   whose downloads look ownerless. Applications page.
2. **Is every Arr reachable?** Dashboard > System Health. An Arr that is down
   makes ownership *unknown*, not *absent* - Protectarr will not guess.
3. **Do you run two instances that could both claim it?** A 1080p and a 4K
   Sonarr can genuinely both have the same release. That is a **conflict**, and
   Protectarr will never resolve it automatically.
4. **Has the item left the Arr's queue?** If the Arr failed the release and
   dropped it, nothing owns it any more. That is an **orphan**.

**How to fix it.**

- Missing application: add it, then Test.
- Unreachable: fix connectivity. See the connection failure table in [Initial
  Setup](Initial-Setup).
- Conflict: resolve it in the Arr applications by removing the queue item from
  whichever one should not have it. Protectarr will pick up the change.
- Orphan: this is normal. In the default `arr_tracked` mode orphans are out of
  scope. If you want them handled, see the `either` mode on [Category Scope and
  Exclusions](Category-Scope-and-Exclusions).

**How to verify.** Active Downloads shows a single named owner.

---

## Category mismatch

**What you are seeing.** The category on Active Downloads is not what you
expected, or is empty.

**What it usually means.** The category is set by whoever added the torrent -
normally your Arr, through its download client settings. Protectarr only reads
it.

**What to check.**

1. In **Sonarr or Radarr**: Settings > Download Clients > your qBittorrent
   entry. There is a **Category** field. That value is what gets applied.
2. In **qBittorrent**: does that category exist, and is the download filed under
   it?
3. An **empty** category usually means the download was added by hand, or the
   Arr's download client entry has no category set.

**How to fix it.** Set the category in the Arr's download client settings.
Existing downloads keep whatever they were given; you can change one in
qBittorrent by right-clicking it.

**How to verify.** Start a new download from the Arr and confirm the category
appears correctly on Active Downloads.

> **Why this matters.** Category feeds your scope decisions. If you use
> `allowlist`, `both` or `either` mode, a wrong category directly changes what
> Protectarr may act on.

---

## An Arr API is unavailable

**What you are seeing.** Dashboard > System Health shows an application as
unreachable, or the log shows connection errors naming it.

**What it usually means.** Wrong address, wrong API key, the application is
down, or a firewall.

**What Protectarr does about it - this is the important part.**

> **Protectarr fails safe. A queue it could not read is not evidence that
> nothing owns a download.**

Concretely, while an Arr is unreachable:

- Downloads owned by that Arr have **unknown** ownership.
- Protectarr will **not** delete them directly, even in `allowlist` or `either`
  mode, because it cannot tell "nothing owns this" from "the owner is down".
- Orphan dwell timers do **not** advance, because absence cannot be verified.
  An Arr being down cannot age its own downloads into orphans.
- Remediations already in flight for that Arr cannot be verified, and will sit
  at **Pending** until it returns.

So the consequence of an unreachable Arr is that Protectarr does **less**, never
more.

**What to check.** Applications page, **Test** button for that application. The
error message names the cause. See the table in [Initial Setup](Initial-Setup).

**How to verify.** System Health shows it reachable, and Pending remediations
advance on the next scan.

---

## Content probe unavailable

**What you are seeing.** The probe is enabled but resolves nothing, or the log
says a file could not be read.

**What it usually means.** Protectarr must **read the files qBittorrent is
writing**. That needs two separate things to be true: the directory must be
mounted into the Protectarr container, and the paths must line up.

**What to check.** The log messages are specific. Match yours:

| Message | Meaning | Fix |
|---|---|---|
| `not readable at <path> (check the probe path mapping)` | Protectarr looked and there was nothing there | The mount is missing or the mapping is wrong |
| `no path could be worked out for this file` | Protectarr could not even construct a path | Path mapping missing entirely |
| `file exists but is empty` | The file is there, nothing written yet | Normal early on; it retries |
| `reads back as zeros (sparse or not yet flushed)` | qBittorrent preallocated the file but has not written the opening bytes | Normal; it retries |

**How to fix it.**

1. **Mount the download directory into Protectarr, read-only.** Add to your
   compose file:
   ```yaml
       volumes:
         - ./config:/config
         - /your/downloads:/downloads:ro
   ```
   then `docker compose up -d`.

2. **Find out what path qBittorrent reports.** Do not guess. Settings >
   Detection & Remediation > Content Probe > **"Test against current
   downloads"**. It prints the path qBittorrent reports next to the path
   Protectarr looked at, so a mismatch is obvious.

3. **Add a mapping** if they differ, or make the container path identical to
   what qBittorrent reports so no mapping is needed.

**How to verify.** Run "Test against current downloads" again. Both paths match
and the file is readable.

> The bottom two rows of that table are **not faults**. They mean the bytes have
> not arrived yet, and Protectarr will come back. See [Content Probing and
> Private Trackers](Content-Probing-and-Private-Trackers).

---

## Probe timeout predicted

**What you are seeing.** A log line such as:

```
one 16 MiB piece needs at least 340s at 48 KiB/s, and the probe budget is 120s
```

**What it usually means.** Protectarr worked out in advance that the piece it
needs cannot possibly arrive inside the time budget, so it declined to try.

**This is a deliberate refusal, not a failure.** Steering only influences which
piece qBittorrent asks for next. Spending the whole budget on a download too slow
to deliver a piece would starve every other candidate for nothing.

Related refusals you may see:

| Message | Meaning |
|---|---|
| `downloading at N KiB/s, below the M KiB/s needed to steer it` | Too slow to be worth steering |
| `only N connected seed(s)` | Below your minimum seed count |
| `already complete` | Nothing left to steer |
| `state is <something>` | Paused, checking, or otherwise not actively downloading |

**What to check.** Whether the download is genuinely slow. If it is, nothing is
wrong.

**How to fix it, if you want these probed anyway.**

- Raise **Seconds per scan** and **Seconds per torrent**.
- Lower **Minimum download speed to bother steering**.
- Both cost more time per scan. The defaults are deliberately modest.

**How to verify.** The refusal stops appearing for that download.

> Passing the check predicts nothing. A download can pass and still never
> deliver the piece, which is what the **Give up after no progress** setting is
> for.

---

## Permission problems

**What you are seeing.** Protectarr will not start, exits immediately, or logs
errors mentioning permission denied.

**What it usually means.** Protectarr cannot write to its state directory
(`/config` under Docker), or cannot read the downloads directory.

> **Running natively?** Skip to [the native section](#natively) below. The
> causes are different, and more likely.

**Some background if you are new to this.** Every file on Linux has an owner and
a set of permissions controlling who may read or write it. A container runs as
some user, and if that user lacks permission, the operation fails. Protectarr
runs as **root** inside its container and does **not** support the `PUID`/`PGID`
variables that some media containers use.

**What to check.**

1. **Does the container start at all?**
   ```bash
   docker ps -a --filter name=protectarr
   docker logs protectarr
   ```

2. **Does the host directory exist and can it be written?**
   ```bash
   ls -ld ./config
   ```
   You want a directory that exists. Because Protectarr runs as root, it can
   normally write regardless of the owner shown.

3. **Is the path in your compose file actually what you think?** A relative path
   like `./config` is relative to the directory containing the compose file. A
   common mistake is running `docker compose` from somewhere else and creating a
   second, empty config directory.

4. **For the Content Probe**, can the container read the downloads?
   ```bash
   docker exec protectarr ls -l "/downloads"
   ```
   Replace `/downloads` with the path *inside* the container. If that errors,
   the mount is missing or misnamed.

**How to fix it.**

- Create the directory first if it does not exist:
  ```bash
  mkdir -p ./config
  ```
- If the volume is on a network share (NFS, SMB), permissions are controlled by
  the share's export options, not by local ownership. Make sure the share allows
  writes from your Docker host.
- If you previously ran Protectarr and files are owned by root, that is expected.
  To read them as yourself, use `sudo`. To remove the directory, `sudo rm -rf`.

**How to verify.**

```bash
docker exec protectarr touch /config/permission-test && \
docker exec protectarr rm /config/permission-test && echo "writable"
```

Then confirm the service is healthy:

```bash
curl http://localhost:8090/ping
```

### Natively

Permission problems are **more** likely in a native install than under Docker,
because Protectarr runs as an unprivileged user rather than as root.

**Check the service user can write the state directory:**

```bash
sudo -u protectarr touch /var/lib/protectarr/permission-test && \
sudo -u protectarr rm /var/lib/protectarr/permission-test && echo "writable"
```

Replace `protectarr` with whatever `User=` is in your service file, and the path
with your state directory.

**If that fails**, give the service user ownership:

```bash
sudo chown -R protectarr: /var/lib/protectarr
```

**For the Content Probe**, the service user must be able to *read* qBittorrent's
download directory, which is often owned by a different service user:

```bash
sudo -u protectarr ls -l /path/to/downloads
```

If that fails, add both users to a shared group and make the directory
group-readable, or run Protectarr as a user that already has access. Read-only
is all it needs. See [Running Without
Docker](Running-Without-Docker#permissions-if-you-use-the-content-probe).

**Check the service is not failing on startup:**

```bash
systemctl status protectarr
sudo journalctl -u protectarr -n 50
```

A unit that will not start at all usually has a wrong `ExecStart` path or a
`WorkingDirectory` that does not exist, both of which journalctl names directly.

---

## Observation says executable but Protectarr did not delete it

**What you are seeing.** A log line or a record in `observations.jsonl` saying a
file was classified as `executable_format_confirmed`, and nothing happened.

**What it means.**

> **This is Protectarr behaving exactly as designed. Untyped Payload Classification
> is a Passive Sensor. It cannot create a finding, it cannot reach policy, and
> it cannot cause remediation - in Dry Run or in Live.**

The sensor exists to prove it selects and classifies accurately against real
downloads **before** anything downstream is allowed to act on it. Shipping it as
an observer first is the deliberate order of work, because the alternative is
trusting an unproven classifier on a lane that deletes things.

**What to check.** Nothing is broken. If you want to see what it recorded:

```bash
docker exec protectarr tail -n 5 /config/observations.jsonl
```

**Can I turn on enforcement for it?** No. There is no setting. It is not
implemented in this release.

**What you can do instead.** If the file also has a suspicious **extension**, the
extension detector is an Active Detector and would have acted on it
independently. A file with *no* recognisable extension is exactly the case the
Active Detectors cannot see, which is why the sensor exists.

**How to verify the distinction.** Open **History**. If there is no entry for
that download, no finding was ever created - confirming this was an observation
and nothing more.

---

## Nothing at all appears on Active Downloads

**What you are seeing.** The page is empty while qBittorrent is clearly busy.

**What to check, in order.**

1. **Does the page say "no snapshot"?** Protectarr has not completed a scan
   since starting. Normal for the first 20 seconds. If it persists, check the
   System page log.
2. **Does it say "stale"?** A scan has failed. The error is shown; it usually
   names qBittorrent.
3. **Is qBittorrent reachable?** Dashboard > System Health.
4. **Is "Only scan downloading torrents" on, with everything finished?** By
   default Protectarr only looks at downloads still acquiring data. If
   everything is seeding, there is legitimately nothing to show.

**How to verify.** Start a download and watch it appear within about 20 seconds.

---

## Still stuck

Collect the details listed on [Reporting a Problem](Reporting-a-Problem) before
opening an issue. Logs are redacted of credentials, so they are safe to attach,
but read that page for what else to check first.
