# Reporting a Problem

Issues go to the GitHub repository:
<https://github.com/irnutsmurt/protectarr/issues>

Protectarr deletes downloads. A vague report about deletion behaviour is very
hard to act on, and the difference between a useful and useless report is
usually four or five facts that take a couple of minutes to gather.

---

## Before you open an issue

**Check [Troubleshooting](Troubleshooting) first.** Most reports turn out to be
one of the entries there, particularly:

- Protectarr saw something and did nothing (usually Dry Run, scope, or a Passive
  Sensor).
- An observation said "executable" and nothing happened (correct in this release).
- A probe that cannot read files (a path mapping problem).

**If you are reporting a false positive**, read [Recovering From a False
Positive](Recovering-From-a-False-Positive) first, and capture the evidence
**before** you undo anything. Step 3 of that page explains what to save.

---

## What to include

### Protectarr version

The single most useful fact. Get it from:

```bash
curl http://localhost:8090/ping
```

which returns `{"app":"Protectarr","status":"ok","version":"0.9.3"}`.

Or look at the footer of any page in the interface, or the **System** page.

> **Report the version the running container actually is**, not the tag in your
> compose file. If you use the `latest` tag they can differ, and that difference
> is sometimes the whole bug.

### How you installed it, and which build

Say whether you run Protectarr **in Docker** or **natively**. It changes which
answers make sense.

**Docker** - the image and tag, from your compose file or:

```bash
docker inspect --format '{{.Config.Image}}' protectarr
```

**Native** - your Python version and which commit you are on:

```bash
python3 --version
cd /opt/protectarr && git describe --tags --always
```

### qBittorrent version

Relevant for anything involving connection problems, the content probe, or
priorities. Find it in qBittorrent under **Help > About**, or in Protectarr:
the **Test** button on the Applications page reports it.

### Which Arr application

Sonarr, Radarr, Lidarr, Readarr or Whisparr, **and its version**. Find the
version in the Arr under **System > Status**.

If you run more than one instance, say which one and whether the others behaved
differently.

### The relevant category

The qBittorrent category on the affected download. Visible on Protectarr's
**Active Downloads** page and in the History event details.

This is worth including even when it seems irrelevant. A surprising number of
reports resolve to a scope question.

### Live or Dry Run

From **Settings > Detection & Remediation > Reaping Rules**, which states it in
words. Say which mode was active **at the time of the problem**, not now.

### The History event

The most valuable single attachment. Open **History**, find the release, click
**Details**, and copy what it shows. Include at minimum:

- Release name
- Why (the finding, with the filename)
- Severity, Profile, Decision
- Status
- Requeue
- The timeline

To get the raw record instead:

```bash
curl -s "http://localhost:8090/api/v1/history" > history.json
```

(If you enabled authentication, add `-H "X-Api-Key: your-protectarr-api-key"`
using the key from **Settings > Administration > Security**.)

### Relevant timestamps

When it happened, **with your timezone**. This lets a maintainer line up your
Protectarr log with your Arr's log.

If your timestamps look wrong, check the `TZ` setting - see [Settings and
Configuration](Settings-and-Configuration).

### Logs

```bash
docker cp protectarr:/config/logs ./protectarr-logs    # Docker
cp -r /var/lib/protectarr/logs ./protectarr-logs       # native
```

Or use the download links on the **System** page, which work either way.

For a native install, `sudo journalctl -u protectarr --since "1 hour ago"` is
also useful, and catches anything from before logging was configured.

**Turning on debug logging first** produces a much more useful log if you can
reproduce the problem: **Settings > Administration > Logging**, set **Log
level** to `debug`, reproduce it, then attach the log. Turn it back to `info`
afterwards.

### Expected behaviour and actual behaviour

State both separately. "It deleted my download" is an observation. What is
missing is what you expected instead, and why.

A good pair reads like:

> **Expected:** Protectarr to ignore the download, because it is in the
> `software` category and my safety mode is `arr_tracked`, so no Arr is
> tracking it.
>
> **Actual:** it was reaped, and History shows the owning app as Sonarr.

That version tells the maintainer where to look. "It deleted my stuff" does not.

---

## Security: what to remove before posting

**Protectarr redacts credentials from every log sink automatically**, at every
log level, precisely because users attach logs to public issues. That covers
your API keys and passwords in Protectarr's own logs.

It does not cover everything you might paste by hand. Before posting, check
your text, screenshots and any file you pulled from `/config` for:

- **API keys** - Arr keys, qBittorrent keys, Protectarr's own key
- **Passwords** - qBittorrent, Protectarr's login
- **Session tokens or cookies**
- **Webhook secrets** and notification service URLs
- **Private URLs** - a personal tracker announce URL, or a public hostname you
  would rather not publish
- **External IP addresses**, if you would rather not share them

> **`config.yaml` contains your secrets in plain text.** Do not attach it
> wholesale. Quote the specific section you need to show, with values replaced
> by placeholders like `your-sonarr-api-key`.

**Screenshots** are the usual leak. The Applications page and the Security
settings card both show fields that may be populated. Crop or blank them.

> **If you do post a real credential by accident**, rotate it immediately -
> regenerate the API key in the Arr, change the password in qBittorrent - and
> then edit the issue. Editing alone is not enough, because the original content
> stays in the edit history and may already be indexed.

---

## Issue template

Copy this into your issue and fill it in.

```markdown
### Summary
One sentence describing what went wrong.

### Environment
- Protectarr version:            (from /ping)
- Installed via:                 Docker / native Python
- Docker image/tag, or Python version + git tag:
- qBittorrent version:
- Arr application and version:
- Host OS / platform:

### Configuration
- Mode:                          Live / Dry Run
- Safety mode:                   arr_tracked / either / both / allowlist
- Affected qBittorrent category:
- Content Probe:                 enabled / disabled
- Archive detection:             enabled / disabled
- Any hand-edited config.yaml settings (profiles, etc.):

### What happened
- Release name:
- Timestamp (with timezone):
- History status:
- Finding shown in "Why":
- Owning application:

### Expected behaviour

### Actual behaviour

### Steps to reproduce
1.
2.
3.

### Logs
(Attach the log files. Credentials are redacted automatically.
Check screenshots by hand.)
```

---

## Reporting a suspected missed detection

If Protectarr let a fake through, that is valuable and worth reporting. Include:

- The **release name** and **which indexer** it came from.
- **The file list** of the torrent. This is the key evidence - it is what
  Protectarr sees. Copy it from qBittorrent's Content tab.
- Whether the **Content Probe** was enabled.
- Anything in `observations.jsonl` for it, if the probe was on:
  ```bash
  docker exec protectarr grep -i "part-of-the-release-name" /config/observations.jsonl
  # native: grep -i "part-of-the-release-name" /var/lib/protectarr/observations.jsonl
  ```

> **Please do not attach the payload itself**, and do not link to the torrent or
> magnet. A description of the file list is what is needed.

**One thing to check before reporting a miss:** was the file extensionless or
otherwise unrecognisable? If so, Protectarr may well have classified it
correctly and simply not acted, because Untyped Payload Classification is
observational in this release. That is a known limitation of this release rather than
a missed detection. See [Passive Sensors](Passive-Sensors).

---

## Feature requests

Say what you are trying to achieve rather than the mechanism you have in mind.
The per-torrent bypass discussed on [Recovering From a False
Positive](Recovering-From-a-False-Positive#is-there-a-per-torrent-bypass) is a
good example: the underlying need is usually "keep this content away from
Protectarr", and there may be a way to do that today with scope configuration.
