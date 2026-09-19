# Upgrading

Upgrading Protectarr means pulling a newer image and recreating the container.
Your configuration and history survive, provided `/config` is on a volume.

> **Running natively rather than in Docker?** Everything on this page applies -
> especially the release-notes section immediately below, which is the part that
> matters most. Only the commands differ: see [upgrading a native
> install](Running-Without-Docker#upgrading-a-native-install).

---

## Before you upgrade: read the release notes

<https://github.com/irnutsmurt/protectarr/releases>

This is not boilerplate advice for this particular product.

> **Protectarr deletes downloads. A release can change what it is capable of
> deleting.** The release notes are where that is stated.

Look specifically for:

### Has a signal changed from Passive to Active?

This is the one that matters most, and it is unique to how Protectarr is built.

A **Passive Sensor** collects evidence but cannot trigger destructive
remediation. An **Active Detector** produces findings that can. **These are
roles in a given release, not permanent properties of a signal.**

In the current release, **Untyped Payload Classification** is a Passive Sensor. It classifies
files with no recognisable extension and does nothing with the answer.

If a future release promotes it to an Active Detector, then after that upgrade
Protectarr will be able to delete downloads it currently only writes notes
about. Your configuration will not have changed. Its effect will have.

**If a release note says a signal became enforcement-capable:**

1. **Turn Dry Run back on before upgrading.**
2. Upgrade.
3. Watch History with the **Dry Run** filter for a while, exactly as you did
   during first setup. See [Testing and Dry Run](Testing-and-Dry-Run).
4. Go Live again once you are satisfied.

### Other things to check in the notes

- **Breaking changes**, including settings that were renamed or removed.
- **New detectors**, which broaden what is flagged.
- **Changed defaults.** A default that changes affects anyone who never set that
  option explicitly.
- **Migrations.** See below.

---

## The upgrade

### Docker Compose

Edit `docker-compose.yml` and change the tag:

```yaml
    image: ghcr.io/irnutsmurt/protectarr:0.9.3
```

Then, from the directory containing that file:

```bash
docker compose pull
docker compose up -d
```

**What those commands do:**

- **`pull`** downloads the image for the tag you specified. It does not touch
  the running container.
- **`up -d`** notices the image changed, **destroys the old container and
  creates a new one** from the new image, then starts it detached.

That destruction is normal and is why the `/config` volume matters. Everything
inside the container is discarded; everything in `/config` is on your host and
survives.

> **If you use the `latest` or `0.9` tags**, you do not edit anything - `pull`
> fetches whatever those now point at. That convenience is also the drawback:
> you can upgrade without having read what changed. Pinning an exact version is
> the safer habit for a tool that deletes things.

### docker run

```bash
docker pull ghcr.io/irnutsmurt/protectarr:0.9.3
docker stop protectarr
docker rm protectarr
docker run -d \
  --name protectarr \
  --restart unless-stopped \
  -p 8090:8090 \
  -v /srv/protectarr/config:/config \
  -e TZ=America/Los_Angeles \
  ghcr.io/irnutsmurt/protectarr:0.9.3
```

`docker rm` removes the **container**, not your data. The `-v` volume is a host
directory and is untouched.

> **Use the exact same `-v` path as before.** A typo here creates a fresh empty
> config, and it will look like Protectarr lost all your settings. It has not;
> it is reading a different directory.

---

## What survives, and why

Everything in `/config` survives, because `/config` is on your host rather than
inside the container.

| File | What it holds | Survives |
|---|---|---|
| `config.yaml` | Every setting, including credentials | Yes |
| `events.jsonl` (+ `.1`, `.2`) | History | Yes |
| `intents.json` | Remediations still in flight | Yes |
| `probe.json` | Torrent settings the probe must restore | Yes |
| `observations.jsonl` (+ `.1`-`.3`) | Passive Sensor observations | Yes |
| `evidence.db` | Swarm observations | Yes |
| `stats.json` | Counters | Yes |
| `logs/` | Rotated logs | Yes |

**What does not survive:** anything held only in memory. In practice that means
in-progress scan state and the probe's short-term memory of which files it has
already looked at. Both rebuild themselves within a scan or two.

### The one that matters: in-flight remediations

`intents.json` is how Protectarr remembers a remediation it started but has not
verified. On startup it picks these up and tries to finish them.

**A remediation it cannot verify after a restart is recorded as Failed
Unverified rather than retried blindly.** That is the conservative choice: a
blind retry could remove something twice, or search for a replacement when the
blocklist entry never actually stuck.

So after an upgrade, **check the Dashboard's Triage Queue**. A new entry there
that appeared at the moment of the upgrade is a remediation that was caught
mid-flight. See [Remediation](Remediation) for how to finish it by hand.

**To avoid this**, upgrade when nothing is mid-remediation. The Triage Queue
being empty and no recent History entries showing **Pending** is a good moment.

---

## Migrations

Protectarr does not run a migration step on startup, and there is no migration
prompt to accept.

**Configuration:** new settings appear with their defaults. A setting you never
configured is simply absent from your file, and the default applies. Your
existing values are preserved.

**History:** the event format is versioned, and Protectarr reads every version
it has ever written. Older events remain readable after an upgrade and are not
rewritten.

**This means downgrading is usually possible** - an older version reading a
newer file will ignore fields it does not recognise. It is not something the
project tests, though, so treat it as a recovery option rather than a routine
one. Back up `/config` first if you are considering it.

---

## Verify the upgrade

### 1. The version actually changed

```bash
curl http://localhost:8090/ping
```

Check the version is what you expected. **This is the check people skip**, and
it catches the two common mistakes: a tag that did not move, and a container
that was never actually recreated.

### 2. It started cleanly

```bash
docker logs protectarr --since 5m
```

You want the startup lines and no tracebacks. Note the `dry_run=` value in the
startup line and confirm it is what you intended.

### 3. Your configuration is still there

Open the interface. Check the **Applications** page still lists qBittorrent and
your Arr applications, and that **Settings > Detection & Remediation** shows
your settings rather than defaults.

**If everything looks factory-fresh, stop and check your volume path.** You are
almost certainly pointed at a different directory. Do not reconfigure from
scratch - find the old directory first.

### 4. History survived

Open **History**. Your previous events should be there.

### 5. It is scanning again

Open **Active Downloads**. Within about 20 seconds it should show a current
snapshot.

### 6. Check the Triage Queue

As described above, for remediations caught mid-flight.

---

## If an upgrade goes wrong

**Roll back by pinning the previous version:**

```yaml
    image: ghcr.io/irnutsmurt/protectarr:0.8.2
```

```bash
docker compose up -d
```

Your `/config` is untouched by this, so the older version starts against the
same data.

> **Before rolling back, consider turning on Dry Run.** If you are unsure what
> state a partially-upgraded system is in, the safest configuration is one that
> cannot delete anything while you work it out.

Then please report it: [Reporting a Problem](Reporting-a-Problem).

---

## Backing up

`/config` is a plain directory. Copy it.

```bash
docker compose stop protectarr
tar czf protectarr-backup-$(date +%F).tar.gz ./config
docker compose start protectarr
```

Stopping first is not strictly required - the stores are append-only and
tolerate a copy taken while running - but it guarantees a consistent snapshot,
and Protectarr is down for only a second or two.

**Worth doing before:** a major version upgrade, editing `config.yaml` by hand,
or going Live for the first time.
