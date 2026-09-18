# Settings and Configuration

Protectarr's settings live under three pages, reachable from **Settings** in the
navigation:

| Page | Covers |
|---|---|
| **Detection & Remediation** | What flags a download, what Protectarr may do about it, and the optional content probe. |
| **Network Controls** | Peer filtering applied to qBittorrent. |
| **Administration** | Authentication for this interface, and logging. |

Settings take effect on the next scan, roughly 20 seconds later. **No setting on
these pages requires a container restart**, with one exception noted below for
hand-edited configuration.

Settings marked **[DESTRUCTIVE]** below affect whether and how Protectarr
deletes things.

---

# Detection & Remediation

## File Detection

### Monitored extensions **[DESTRUCTIVE]**

**What it does.** A list of filename extensions. If any file inside a download
has one of these extensions, Protectarr records a finding. Under the default
`media` profile that finding is judged **critical** and the decision is
**block**, which means remediation.

**Format.** One per line, or comma-separated. A leading dot is added if you
leave it off, so `exe` and `.exe` are the same.

**Default.** 22 extensions covering Windows executables and scripting formats:

```
.exe  .scr  .bat  .com  .cmd  .msi  .pif  .vbs  .vbe  .js  .jse
.jar  .lnk  .ps1  .apk  .dll  .msc  .hta  .url  .wsf  .reg  .cpl
```

**When you would change it.** Rarely. The default list is the point of the
product. You might **add** an extension if you know of a format being abused
that is not listed.

**What can go wrong.** Adding an extension that appears in legitimate downloads
will cause those downloads to be reaped. `.iso` is the classic example: it is
deliberately **not** in the default list, because disc images are legitimate
media for some people.

> **Removing every extension does not disable this check safely.** If you clear
> the box entirely, the saved list is left unchanged rather than emptied, so the
> previous list stays in force. To genuinely stop acting on findings, use Dry
> Run or narrow your scope instead.

**Recommendation:** leave at the default.

---

### Only scan downloading torrents

**What it does.** Limits Protectarr to downloads that are still acquiring data,
skipping anything that has finished and is seeding.

**Default.** On.

**When you would change it.** Almost never.

**Why on is right.** The entire point is to catch a fake **before** it finishes.
A fake that already completed is past the point of catching, and scanning a
large library of finished seeds on every pass is slow for no benefit. Sonarr and
Radarr's own "Fail Downloads" handling remains the backstop for anything that
completes between passes.

**What can go wrong if you turn it off.** Every scan becomes much more
expensive on a large library. It also widens what Protectarr may act on to
include completed downloads that are seeding, which is a larger blast radius
than most people intend.

**Destructive?** Indirectly, yes: it widens what is in scope.

---

### Lure keywords **[DESTRUCTIVE]**

**What it does.** Fake releases ship a note file telling you to visit a website
for a "password" or "codec". This setting lists substrings to look for in the
**names of text-like companion files**.

**Format.** One keyword per line or comma-separated. Matching is
case-insensitive and matches anywhere in the filename.

**Default.** `password`, `passw0rd`, `how to download`, `how to play`

**Important scoping detail.** Keywords are only checked against text-like files:
`.txt`, `.nfo`, `.htm`, `.html`, `.url`, `.rtf`, `.md`, `.diz`, `.doc`. This is
why a legitimate film genuinely called `Password.mkv` is never a false positive.

**When you would change it.** If you see a fake using a lure filename the
defaults miss.

**What can go wrong.** A very short or common keyword will match legitimate
`.nfo` files, which scene releases routinely include. Do not add something like
`read` or `info`.

**Recommendation:** leave at the default unless you have seen a specific miss.

---

### Archive Detection **[DESTRUCTIVE]**

**What it does.** Flags a download that consists entirely of compressed archives
(`.rar`, `.zip`, `.7z` and similar) with **no media file** the owning Arr could
import.

**Default.** **Off**, with no indexers selected.

**Why it is off by default.** Plenty of legitimate releases ship as RAR sets.
This check would flag them. It is genuinely risky and that is why it is opt-in.

**Three conditions must all hold before it can fire:**

1. The check is enabled.
2. The download is tracked by one of your Arr applications.
3. The indexer the release came from is in the **"Apply only to these
   indexers"** list.

That third condition is the safety valve. The list is presented as a selection
of the indexers your Arr applications actually report, so you cannot mistype
one.

**When you would change it.** If you use a specific public indexer where
archive-only releases are always fake, add just that indexer.

**What can go wrong.** Enabling it for a private tracker where RAR releases are
the norm will reap legitimate downloads. Do not enable it globally.

**Recommendation:** leave off unless you have a specific indexer in mind.

---

## Reaping Rules

This card is covered in depth on [Category Scope and
Exclusions](Category-Scope-and-Exclusions), which explains the safety model
rather than just the fields. What follows is the reference.

### Dry run **[DESTRUCTIVE]**

**What it does.** When on, Protectarr detects and records but never removes or
blocklists anything.

**Default.** **On.**

**Turning it off allows Protectarr to delete downloads.** Read [Testing and Dry
Run](Testing-and-Dry-Run) first.

The card states the current state in words: "Currently: Dry run - nothing will
be reaped", or "Currently: Live - fakes will be removed for real."

> If `PROTECTARR_DRY_RUN` is set in your Docker environment, it is applied on
> every start and overrides this checkbox.

### Which torrents may be reaped? **[DESTRUCTIVE]**

**Default.** `arr_tracked`.

| Option | Scope | Risk |
|---|---|---|
| `arr_tracked` | Only downloads an Arr is tracking | **Lowest. The safe default.** |
| `either` | Tracked **or** allowlisted | Can delete directly from qBittorrent |
| `both` | Tracked **and** allowlisted | Narrowest of all |
| `allowlist` | Any download in an allowed category or tag | Can delete directly from qBittorrent |

See [Category Scope and Exclusions](Category-Scope-and-Exclusions) for what each
one actually means and when to use it.

### Allowed categories / Allowed tags **[DESTRUCTIVE]**

**What they do.** Define the allowlist used by the `allowlist`, `both` and
`either` modes. **Ignored entirely in the default `arr_tracked` mode.**

**Format.** Checkboxes, populated from what your qBittorrent actually reports. A
previously-saved value qBittorrent no longer reports is still shown and marked,
so saving cannot silently drop it.

**Default.** Empty.

### Orphan dwell (minutes)

**What it does.** How long a download must be **continuously and verifiably
absent** from its owning Arr's queue before Protectarr treats it as abandoned.

**Default.** 10 minutes. **Range:** 0 to 1440.

**Why it exists.** An Arr that is restarting, or moving an item between queues,
produces a brief absence that is not abandonment. Acting immediately would
delete downloads during ordinary Sonarr restarts.

**Crucially:** only passes where the Arr's queue was **actually read** count
towards the dwell. An Arr that is down does not age its own downloads into
orphans.

**When you would change it.** Raise it if your Arr applications restart often.
Lowering it to 0 means "act as soon as absence is confirmed", which is a
legitimate choice but removes the buffer.

**Destructive?** Yes, indirectly - it gates when an orphan becomes actionable,
which only matters in `either` and `allowlist` modes.

### Requeue after air date

**What it does.** After removing a fake, search for a replacement **only if** the
episode or film has already aired or been released.

**Default.** On.

**Why.** If an episode has not aired, no legitimate release can exist. Searching
again would only find another fake. Protectarr holds and lets the Arr's normal
RSS pick up the real one when it appears.

**Turning it off** means Protectarr never searches for a replacement. It removes
and blocklists only. Use this if you would rather trigger searches yourself.

### Air-date grace (hours)

**What it does.** How long to wait past the air time before considering
something "out".

**Default.** 0. **Range:** 0 to 8760 (one year).

**When you would change it.** Web releases often land some hours after the
broadcast slot. Setting 2 or 3 avoids a pointless immediate search that finds
nothing.

**What can go wrong.** A large value delays legitimate replacement searches.

---

## Content Probe

**Default: off.** This is the optional deep-inspection feature. It has its own
page: [Content Probing and Private
Trackers](Content-Probing-and-Private-Trackers), which explains what it does to
your torrents and the private tracker implications. **Read that page before
enabling it.**

> **Enabling the Content Probe also enables the v0.9.0 Passive Sensor.** Untyped
> Payload Classification runs as part of the probe lane, so if the probe is off,
> no observations are recorded at all. See [Passive Sensors](Passive-Sensors).

Reference for the fields:

| Field | Default | Range | What it does |
|---|---|---|---|
| **Content Probe** (enable) | Off | - | Master switch. **[DESTRUCTIVE]** - the probe can produce a finding that blocks. |
| **Path Mapping** | Empty | - | Translates the path qBittorrent reports into the path Protectarr can read it at. See below. |
| **Steer** | On | - | Allow Protectarr to temporarily raise a file's download priority to get its opening bytes. Unchecking limits it to reading data already downloaded, which costs nothing but resolves fewer downloads. |
| **Torrents steered per scan** | 1 | 0-20 | How many downloads may be steered per pass. |
| **Seconds per torrent** | 120 | 5-900 | Time limit for one download. |
| **Seconds per scan, all torrents** | 120 | 5-1800 | Total time budget for the steered half of a pass. |
| **Minutes before re-probing a torrent** | 15 | 1-1440 | Do not re-steer the same download more often than this. |
| **Give up after no progress for (seconds)** | 30 | 0-900 | Abandon a steer qBittorrent is plainly ignoring. |
| **Minimum download speed to bother steering (KiB/s)** | 20 | 0-1048576 | Do not spend budget on a download too slow to fetch the piece in time. |

### Path Mapping

**What it does.** Protectarr must **read** the files qBittorrent is writing. The
path qBittorrent reports is often not the path Protectarr sees, because the two
containers mount the same storage at different places.

**Format.** Two fields per row: **"Path qBittorrent reports"** and **"Same
folder, as Protectarr sees it"**.

**Example.** On a Synology, storage at `/volume2/General Storage/torrents` that
qBittorrent reports as `/General Storage/torrents`, mounted into Protectarr at
`/downloads`:

```
Path qBittorrent reports:  /General Storage/torrents
As Protectarr sees it:     /downloads
```

**The easier option** is to make the path inside the Protectarr container
identical to what qBittorrent reports, in which case no mapping is needed at
all:

```yaml
    volumes:
      - ./config:/config
      - "/volume2/General Storage/torrents:/General Storage/torrents:ro"
```

The `:ro` makes it read-only, which is correct: the probe only ever reads.

**Do not guess which path qBittorrent reports.** The Content Probe card has a
**"Test against current downloads"** button that prints the path qBittorrent
reports next to the path Protectarr looked at, for a live download. A mismatch
is then obvious.

**What can go wrong.** A wrong or missing mapping means every probe read fails.
Protectarr handles that safely - it cannot confirm anything, so it accuses
nothing - but the feature does nothing for you.

---

# Network Controls

These settings apply peer filtering **inside qBittorrent**. They do not detect
fakes and they do not remove downloads.

## Peer IP Blocklist

**What it does.** Downloads a published list of peer addresses and writes it to
a file, then optionally tells qBittorrent to use that file as its IP filter.

**Default.** Off.

| Field | Default | Notes |
|---|---|---|
| **Blocklist URL** | The Naunter/BT_BlockLists compiled list | Any qBittorrent-compatible list URL |
| **File path** | `/blocklist/ipfilter.p2p` | **qBittorrent must be able to read this exact path** |
| **Update every (hours)** | 24 | Range 1 to 8760 |
| Apply to qBittorrent | On | Sets qBittorrent's filter path and enables it |
| Block trackers | Off | Also applies the filter to tracker connections |

**The requirement people miss:** the file must be visible to **both** containers
at the **same path**. In Docker that means a shared volume mounted into both:

```yaml
    volumes:
      - ./blocklist:/blocklist       # and the identical line in qBittorrent
```

**What can go wrong.** If qBittorrent cannot read the path, the filter silently
does nothing. Blocking trackers can also break connectivity on private trackers
whose tracker addresses overlap the list, which is why it is off by default.

**Destructive?** No. It never removes downloads. It can degrade connectivity.

## Manual IP Bans

**What it does.** Pushes a short hand-curated list of addresses to qBittorrent's
"manually banned IPs" through its API. No shared file needed.

**Default.** Off, empty list.

**Merge with existing** (default on) unions your list with whatever qBittorrent
already has, rather than replacing it. **Turning it off will discard bans you
added directly in qBittorrent.**

**Format.** One address per line or comma-separated.

---

# Administration

## Security

### Authentication

**What it does.** Controls who may use Protectarr's web interface.

**Default.** `None`.

| Option | Behaviour |
|---|---|
| **None** | No login. Anyone who can reach the address has full control. |
| **Basic (browser popup)** | The browser's own username/password prompt. |
| **Forms (login page)** | A normal login page with a session cookie. |

> **The default is no authentication.** Anyone who can reach Protectarr can turn
> off Dry Run and change what it is allowed to delete. On a home network behind a
> router this is usually acceptable. **If Protectarr is reachable from the
> internet, or the network is shared, set up authentication.**

**Recommendation:** Forms, if you enable authentication at all.

### Authentication required

**Default.** `Enabled`.

| Option | Behaviour |
|---|---|
| **Enabled** | Always require authentication. |
| **Disabled for Local Addresses** | Skip authentication for requests that appear to come from a private or loopback address. |

> **A serious caveat for Docker users.** "Disabled for Local Addresses" decides
> based on the address the request appears to come from. If Protectarr sits
> behind a reverse proxy, or traffic reaches it through Docker's bridge network,
> **every request can arrive stamped with an internal address that counts as
> local** - in which case authentication is bypassed for everyone, including
> from outside your network.
>
> If you use this option and anything proxies to Protectarr, you **must** also
> set Trusted proxies below. If you are not sure, choose **Enabled** instead.

### Username and Password

Used by both Basic and Forms. The password is stored as a hash, never in plain
text.

**Established credentials render blank.** Blank means "keep the stored value".
There are no asterisk placeholders, and the stored secret is never sent back to
your browser.

### Trusted proxies

**What it does.** A list of network ranges belonging to reverse proxies whose
`X-Forwarded-For` header Protectarr should believe when deciding whether a
request is "local".

**Format.** CIDR ranges, comma or newline separated. For example
`192.168.1.0/24`, or `172.18.0.0/16` for a Docker network.

**Default.** Empty.

**Why it matters.** Without this, a client could set that header themselves and
claim to be local. Protectarr therefore only honours the header when the
immediate connection came from a range you listed here.

**When you would change it.** Whenever Protectarr sits behind nginx, Traefik,
Caddy, SWAG or similar **and** you use "Disabled for Local Addresses".

**What can go wrong.** Listing too broad a range - `0.0.0.0/0` for example -
means anyone can claim any address, defeating the check entirely.

### API key

Protectarr's own key, for scripting against its HTTP API. Send it as an
`X-Api-Key` header.

This field has a Reveal and Copy control, because it is Protectarr's own key
and you need to be able to read it back. **No other secret field in Protectarr
behaves this way** - Arr and qBittorrent credentials are never displayed back.

## Logging

| Field | Default | Notes |
|---|---|---|
| **Log level** | `info` | `debug`, `info`, `warning`, `error`. Applies to the log file and the in-app log. |
| **Console level** | `info` | What `docker logs` shows, or `journalctl` on a native install. Lets the file be verbose while the console stays readable. |
| **Timezone** | Blank (uses `TZ`) | IANA zone name. Applies to every timestamp Protectarr writes. |
| **Log directory** | Blank (`/config/logs`) | Where log files are written. |
| **Keep for** | 14 days | Files are rotated at midnight, gzipped, then deleted after this. |

**Credentials are redacted from every log sink**, so a log is safe to attach to
a GitHub issue. This holds at every level.

> **A note on `debug`.** At debug level, web-request logging becomes verbose and
> includes full request URLs. Redaction still applies, but debug is best used
> while diagnosing something rather than left on permanently.

---

# Settings that only exist in the configuration file

Some options have no interface control in v0.9.0. To use them, edit
`config.yaml` in your state directory - `/config/config.yaml` under Docker,
or wherever `PROTECTARR_CONFIG` points on a native install - and then **restart
Protectarr** (`docker restart protectarr`, or `sudo systemctl restart
protectarr`).

### Detection profiles

A profile decides **how severely** a finding is judged, separately from what
Protectarr may touch. Two are built in: `media` (the default, everything blocks)
and `software` (an executable is expected and allowed).

```yaml
detection:
  profile: media            # global fallback
safety:
  category_profiles:        # qBittorrent category -> profile
    software: software
    games: software
```

You can also define your own, or override individual rules:

```yaml
detection:
  profiles:
    media:
      lure_filename: {severity: medium, decision: warn}
```

> **A per-application `profile:` key added by hand to an entry under `arrs:`
> will be silently discarded if you later edit and save that application in the
> web interface**, because the form rebuilds the entry from its own fields. If
> you use one, re-check `config.yaml` after any change made in the interface.

### Probe internals

`header_bytes` (default 4096, minimum 64), `min_seeds` (0), `poll_seconds` (3)
and `stall_checks` (5) exist under `detection.probe` but have no interface
control. The defaults are measured values and there is rarely a reason to
change them.

### Swarm observation retention

```yaml
harvest:
  enabled: true
  detail_encounters: 2000
  single_profile_days: 90
  recurring_profile_days: 365
```

These are deliberately configuration-only. They came out of a growth model
measured against real data, and they are not choices anyone can make well from a
form.

### Poll interval

```yaml
poll_interval: 20      # seconds between scans
```

---

## Environment variables

See [Installation](Installation#supplying-secrets-through-the-environment-optional)
for the full table. In summary: `TZ`, `PROTECTARR_CONFIG`,
`PROTECTARR_QBIT_URL`, `PROTECTARR_QBIT_API_KEY`, `PROTECTARR_QBIT_USERNAME`,
`PROTECTARR_QBIT_PASSWORD`, `PROTECTARR_WEB_API_KEY`, and **`PROTECTARR_DRY_RUN`
[DESTRUCTIVE]**.

An environment variable overrides the configuration file on every start. A
variable set to an empty value is treated as "not provided" and will not blank
out a stored credential.
