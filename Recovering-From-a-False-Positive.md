# Recovering From a False Positive

A **false positive** is Protectarr acting on a download that was actually fine.

This page is an incident recovery procedure. Work through it in order. Step 3
matters even if you are in a hurry, because the later steps destroy the evidence
you would need to report the problem.

---

## Read this first: what can and cannot be recovered

> **Protectarr deletes the downloaded data, not just the torrent entry. The data
> is gone from disk and this procedure does not bring it back.**

Both remediation paths remove files:

- When Protectarr **hands the release back to the Arr**, it asks the Arr to
  remove the download from qBittorrent, and the Arr's normal behaviour is to
  delete the data with it.
- When Protectarr **deletes directly from qBittorrent** (the category fallback,
  in `allowlist` and `either` modes), it explicitly deletes the files.

What this procedure **can** recover:

- The ability for your Arr to grab that release again, by clearing the
  blocklist entry that is currently preventing it.
- A correct configuration, so it does not happen a second time.

What it **cannot** recover:

- The downloaded data. You will re-download it.
- Seeding ratio or time on a private tracker, if the torrent was removed before
  you had met the requirement. That is a real consequence and it is worth
  knowing before you enable enforcement on private tracker content.

---

## Step 1. Identify the Protectarr event

Open **History**. Use the **All** filter so that dry runs are included - if you
are still testing, the "false positive" may be one Protectarr only *would* have
made, which is excellent news and means you caught it before any harm.

Find the release. Click **Details**.

**Confirm it really is a false positive** before going further. Read the **Why**
field. It names the specific file that triggered the detection. Ask:

- Does that file genuinely exist in the release?
- Is it genuinely benign in context?

A release containing `Setup.exe` really does contain an executable. Protectarr
was not wrong about the fact. The question is whether that file was expected -
which is a question about your scope and profile configuration, not about the
detection. See [Category Scope and
Exclusions](Category-Scope-and-Exclusions).

---

## Step 2. Record the detector and finding

Write down, or screenshot:

| Field | Why you need it |
|---|---|
| **Release** name | To find it in the Arr |
| **Why** (the finding and filename) | Which detector fired, and on what |
| **Severity**, **Profile**, **Decision** | How it was judged |
| **App** (owning Arr) | Where to go to undo it |
| **Category** | Almost always the root cause |
| **Hash** | To find it in qBittorrent, if it is somehow still there |
| **Status** | How far the remediation got, which decides Step 8 |

---

## Step 3. Save the evidence, before you change anything

**Only if you intend to report this.** Skip to Step 4 if you do not.

Once you clear a blocklist entry and re-search, the trail becomes much harder to
reconstruct. Capture it now.

Download the logs:

```bash
docker cp protectarr:/config/logs ./protectarr-logs    # Docker
cp -r /var/lib/protectarr/logs ./protectarr-logs       # native
```

Or use the interface: **System** page has log download links, which work either
way.

Copy the History entry too. The API will give you the raw record:

```bash
curl -s "http://localhost:8090/api/v1/history" > history.json
```

(If you enabled authentication, add `-H "X-Api-Key: your-protectarr-api-key"`
using the key from **Settings > Administration > Security**.)

> **Logs have credentials redacted automatically**, at every log level, so they
> are safe to attach to a public issue. Still read [Reporting a
> Problem](Reporting-a-Problem) before posting - there are things other than
> credentials worth checking.

---

## Step 4. Identify the owning Arr

The **App** field from Step 2, for example `Sonarr (sonarr)`.

**If App is blank**, no Arr owned the download. It was removed by the category
fallback directly from qBittorrent. There is **no blocklist entry to clear**,
because no Arr was involved. Skip to Step 7.

---

## Step 5. Find the blocked release in that Arr

> **An Arr blocklist is a list of releases the application has decided are bad.
> A release on that list will not be selected again by automatic searches.**
> This is what stops your Arr from immediately re-grabbing the same thing.
> Clearing the entry is what allows it to be chosen again.

Protectarr asked the Arr to blocklist the release, so the entry is in the Arr,
not in Protectarr. Protectarr has no way to undo it.

### Sonarr and Radarr

1. Open the application.
2. Go to **Activity** in the left navigation.
3. Select the **Blocklist** tab.
4. Find the release by name. Sorting by date is usually quickest, since it will
   be recent.

### Lidarr and Readarr

The same path: **Activity > Blocklist**. The layout is near-identical to Sonarr
and Radarr.

### Whisparr

The same path, **Activity > Blocklist**. Whisparr is built on the same codebase
and behaves the same way.

> If you cannot find a Blocklist tab, check the application's version. The tab
> is present in all current releases of these applications.

---

## Step 6. Remove the blocklist entry

Select the release and use the **Remove** control. In Sonarr and Radarr this is
a small button at the right of the row; there is also a **Clear** option to
empty the whole blocklist.

**Remove only the specific entry.** Clearing the entire blocklist also discards
genuinely bad releases that your Arr correctly rejected for its own reasons,
which will cause it to try them again.

**Verify:** the entry is gone from the Blocklist tab.

---

## Step 7. Trigger a new search

With the blocklist entry cleared, the release can be selected again.

### Sonarr

- **One episode:** Series > the series > the season > the search icon on the
  episode row.
- **Manual selection**, so you can pick the exact release: the same row's
  **Manual Search** (the magnifying glass with a person icon), then choose the
  release from the list.

### Radarr

- **Movies** > the film > the **Search** button, or **Manual Search** to choose
  a specific release.

### Lidarr and Readarr

- Navigate to the album or book and use its search control. Both offer manual
  search in the same place.

**Manual search is the better choice here.** It lets you pick the release
deliberately rather than hoping the automatic search finds the same one, and it
shows you the list of what is available.

---

## Step 8. Work out whether the data still exists

This depends on how far the remediation got. Check the **Status** you recorded
in Step 2.

| Status | What happened | Does the data exist? |
|---|---|---|
| **Settled** | The full workflow completed | **No.** Removed and deleted. |
| **Pending** | Removal happened, verification incomplete | **Almost certainly not.** The removal is the first step. |
| **Failed Unverified** | Removed, but the blocklist could not be verified | **No.** The removal still happened. |
| Dry run (`would_reap`) | Nothing was done | **Yes.** Everything is untouched. |

**Check qBittorrent directly** using the hash from Step 2. If the torrent is
still listed, the data may still be on disk and you can simply resume it.

> **Failed Unverified needs one extra step.** Protectarr stopped because it could
> not prove the blocklist entry was created. So before you re-search, **check
> whether the blocklist entry exists at all**. If it does, clear it as in Step 6.
> If it does not, there is nothing to clear and you can search immediately.

---

## Step 9. Fix the cause before retrying

If you re-search without changing anything, Protectarr will make the same
decision about the same release.

Work through these in order of likelihood:

### Is the category in scope when it should not be?

**By far the most common cause.** A download containing legitimate executables
sat in a category Protectarr was allowed to act on.

**Fix:** move that content to a category no Arr manages, and confirm your safety
mode is `arr_tracked`. See [Category Scope and
Exclusions](Category-Scope-and-Exclusions).

### Is archive detection enabled for the wrong indexer?

Legitimate releases ship as RAR sets on many trackers.

**Fix:** Settings > Detection & Remediation > Archive Detection. Remove that
indexer from the list, or turn the check off entirely. It is off by default.

### Did you add an extension that appears in legitimate downloads?

**Fix:** Settings > Detection & Remediation > Monitored extensions. Remove it.

### Do you genuinely need executables in a monitored category?

Then you need a **profile**, which in this release means hand-editing `config.yaml`.
See [Settings and
Configuration](Settings-and-Configuration#settings-that-only-exist-in-the-configuration-file).

### Consider going back to Dry Run

If you are not confident you have found the cause, turn Dry Run back on. It
stops further action immediately from the next scan, and lets you watch what
Protectarr *would* do while you investigate.

---

## Is there a per-torrent bypass?

**No. In this release there is no way to mark an individual download as exempt.**

There is no bypass tag, no ignore button, and no allowlist of individual
torrents. Do not go looking for one, and be sceptical of any guide that claims
otherwise.

**What actually exists today:** scope configuration. If you need particular
content kept outside Protectarr's reach, put it in a qBittorrent category that
no Arr application manages, and leave the safety mode at the default
`arr_tracked`. Protectarr never touches downloads no Arr is tracking.

That is a coarse instrument, and it works at the level of a category rather than
a single download. It is, however, the only supported mechanism in this release.

---

## After recovery

Once the release is downloading again:

1. **Watch it through.** Confirm Protectarr leaves it alone this time. Active
   Downloads should show it as covered but untouched.
2. **Check History stays empty** for it.
3. **Consider reporting it**, especially if you believe the detection was wrong
   rather than your configuration being wrong. Those are genuinely different
   problems and the project wants to know about the first kind. See [Reporting a
   Problem](Reporting-a-Problem).
