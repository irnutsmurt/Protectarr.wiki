# Installation

Protectarr runs two ways, and both are fully supported:

- **As a Docker container.** The most common choice, and what this page covers.
- **As a plain Python program**, with no Docker involved. See [Running Without
  Docker](Running-Without-Docker).

There is no feature difference between them. It is the same program, and every
other page in this wiki applies to both.

> **Consider the native install if qBittorrent already runs on the same machine
> without Docker.** With no container boundary, the paths qBittorrent reports
> are the paths Protectarr sees, so the optional [Content
> Probe](Content-Probing-and-Private-Trackers) needs no path mapping - which is
> otherwise the fiddliest part of setting Protectarr up.

This page covers getting the container running and verifying it started
correctly. It does **not** cover connecting it to qBittorrent or your Arr
applications - that is [Initial Setup](Initial-Setup), and you do it through the
web interface afterwards.

---

## Before you start

You need:

- A machine running **Docker**. If you already run qBittorrent, Sonarr or
  Radarr in Docker, you have this.
- qBittorrent running and reachable from that machine.
- At least one supported Arr application (Sonarr, Radarr, Lidarr, Readarr or
  Whisparr) running and reachable.

You do **not** need to stop or reconfigure any of those before installing
Protectarr. It only reads from them until you explicitly turn enforcement on.

---

## The image

```
ghcr.io/irnutsmurt/protectarr:0.9.0
```

The image is published to the GitHub Container Registry. Three tags are
available:

| Tag | What it means |
|---|---|
| `0.9.0` | This exact version. It will never change. |
| `0.9` | The newest `0.9.x` release. Moves when a patch release is published. |
| `latest` | The newest release of any version. Moves on every release. |

**Recommendation: pin to a specific version like `0.9.0`.** Protectarr can
delete downloads. Knowing exactly which version is running, and choosing when
that changes, is worth the small inconvenience of editing a tag when you
upgrade. `latest` means a `docker compose pull` can change Protectarr's
behaviour without you having read anything about it.

---

## Install with Docker Compose (recommended)

**Docker Compose** is a way of describing a container in a text file so you do
not have to remember a long command line. The file is normally called
`docker-compose.yml`.

Create a directory for Protectarr, and inside it create `docker-compose.yml`:

```yaml
services:
  protectarr:
    image: ghcr.io/irnutsmurt/protectarr:0.9.0
    container_name: protectarr
    restart: unless-stopped
    ports:
      - "8090:8090"
    volumes:
      - ./config:/config
    environment:
      - TZ=America/Los_Angeles
```

Then, from that same directory:

```bash
docker compose up -d
```

`up` creates and starts the container. `-d` means "detached", so it runs in the
background and gives you your terminal back instead of printing logs forever.

### What each part of that file means

**`image`** - which published version to run. See the table above.

**`container_name`** - the name you will use in commands like `docker logs
protectarr`. Without it, Docker invents a name from the directory.

**`restart: unless-stopped`** - Docker will start Protectarr again automatically
if it crashes, and will start it on boot. It will *not* restart it if you
deliberately stopped it with `docker compose stop`. This is what you want.

**`ports: - "8090:8090"`** - makes Protectarr's web interface reachable. The
format is `"<port on your machine>:<port inside the container>"`. The right-hand
number must stay `8090`, because that is the port Protectarr listens on inside
the container. The left-hand number is what you type in your browser.

If something else on your machine already uses port 8090, change only the
left-hand number:

```yaml
    ports:
      - "9090:8090"     # browse to http://<your-server>:9090
```

**`volumes: - ./config:/config`** - this one matters more than it looks.

**`environment: - TZ=...`** - your timezone, written as an IANA zone name such
as `America/Los_Angeles` or `Europe/London`. Every timestamp Protectarr writes
to its logs and History uses this. Without it, the container runs on UTC and
every time you read will be offset from your clock, which makes correlating a
Protectarr event with a Sonarr event unnecessarily painful. You can also set
this later in the web interface under **Settings > Administration**.

---

## Why `/config` must be on persistent storage

A Docker container's own filesystem is temporary. When you recreate a container
- which is exactly what you do to upgrade - anything written inside it is
discarded. A **volume** is a directory on your real machine that is made visible
inside the container, so files written there survive.

> **`/config` stores Protectarr's persistent configuration and state. It must be
> mapped to storage on the host so that your settings and history are not lost
> when the container is recreated.**

In `./config:/config`, the left side is a folder on your machine (here, a
`config` folder next to the compose file) and the right side is where it appears
inside the container. The right side must always be `/config`.

### What lives in `/config`, and what you lose without it

| File | What it holds | Lost without a volume |
|---|---|---|
| `config.yaml` | Every setting you configured, including connection details and API keys | You reconfigure from scratch every upgrade |
| `events.jsonl` | The History page: every detection and every remediation | You lose the record of everything Protectarr has ever done |
| `intents.json` | In-flight remediations that have not finished yet | A remediation interrupted by the upgrade can never be completed or verified |
| `probe.json` | Original torrent settings the Content Probe has temporarily changed | A torrent left mid-probe keeps the altered priorities, with no record of what they were |
| `observations.jsonl` | Passive Sensor observations (see [Passive Sensors](Passive-Sensors)) | You lose the baseline evidence being collected |
| `evidence.db` | Swarm observations: peers seen on downloads Protectarr acted on | You lose recurrence history for those addresses |
| `stats.json` | Running counters shown in the interface | Counters reset to zero |
| `logs/` | Rotated log files | You lose logs you might have needed for a bug report |

The `intents.json` row is the one that can actually hurt you. If Protectarr is
part-way through a remediation when the container is recreated, and that state
is gone, it cannot finish or verify what it started. See
[Upgrading](Upgrading).

---

## Install with `docker run`

If you do not use Compose, the equivalent single command is:

```bash
docker run -d \
  --name protectarr \
  --restart unless-stopped \
  -p 8090:8090 \
  -v /srv/protectarr/config:/config \
  -e TZ=America/Los_Angeles \
  ghcr.io/irnutsmurt/protectarr:0.9.0
```

The flags map one-to-one onto the Compose keys explained above: `-d` detached,
`-p` port mapping, `-v` volume, `-e` environment variable.

Replace `/srv/protectarr/config` with a real directory on your machine. Use an
absolute path. A relative path in `docker run` behaves differently from one in
Compose and is a common source of confusion.

---

## Supplying secrets through the environment (optional)

Protectarr needs a qBittorrent credential. You can type it into the web
interface, which stores it in `config.yaml`, or you can pass it in from the
environment so it never gets written into that file.

| Variable | What it sets |
|---|---|
| `PROTECTARR_QBIT_API_KEY` | qBittorrent API key (qBittorrent 5.2.0 and newer) |
| `PROTECTARR_QBIT_PASSWORD` | qBittorrent password (older qBittorrent) |
| `PROTECTARR_QBIT_USERNAME` | qBittorrent username |
| `PROTECTARR_QBIT_URL` | qBittorrent address |
| `PROTECTARR_WEB_API_KEY` | Protectarr's own API key, for scripting against it |
| `PROTECTARR_DRY_RUN` | `true` or `false`. See the warning below. |
| `PROTECTARR_CONFIG` | Where the config file lives. Defaults to `/config/config.yaml`. Leave it alone. |

A variable set to an empty value is treated as "not provided", so the common
Compose pattern below is safe and will not blank out a credential you set
through the web interface:

```yaml
    environment:
      - TZ=America/Los_Angeles
      - PROTECTARR_QBIT_API_KEY=${QBIT_API_KEY:-}
```

with the real value in a `.env` file beside your compose file:

```
QBIT_API_KEY=your-qbittorrent-api-key-here
```

> **Never commit a `.env` file to a git repository, and never paste a real API
> key into a GitHub issue.** Every example in this wiki uses obvious
> placeholders for exactly that reason.

> **`PROTECTARR_DRY_RUN=false` turns off the safety net.** It is equivalent to
> switching Protectarr to Live, which allows it to delete downloads. Do not set
> it until you have read [Testing and Dry Run](Testing-and-Dry-Run). Setting it
> from the environment also means the web interface's Dry Run checkbox will not
> reflect reality, which is confusing later.

---

## Permissions

The Protectarr container runs as **root** inside the container. It does not
support `PUID` and `PGID` environment variables, which some other containers in
the media automation ecosystem use.

In practice this means:

- **The `/config` volume normally just works.** Protectarr can write to it
  regardless of who owns the host directory.
- **Files Protectarr creates in `/config` will be owned by root on your host.**
  If you want to read them as your normal user, you may need `sudo` to open
  them, and `sudo` to delete the config directory.

There is one case where permissions do matter, and it is optional: if you later
enable the **Content Probe**, Protectarr needs to *read* the directory where
qBittorrent writes downloads. That is covered in [Content Probing and Private
Trackers](Content-Probing-and-Private-Trackers) and in [Initial
Setup](Initial-Setup), because it also needs the paths to line up. Leave it
alone for now.

---

## Verify it started

Three checks, in increasing order of confidence.

### 1. The container is running

```bash
docker ps --filter name=protectarr
```

You want to see `Up` in the STATUS column. If you see `Restarting`, something is
wrong - go to step 2.

### 2. The logs look clean

```bash
docker logs protectarr
```

A healthy first start looks roughly like this:

```
[protectarr] Protectarr starting: config=/config/config.yaml dry_run=True log_level=info timezone=America/Los_Angeles
[protectarr] WebUI on http://0.0.0.0:8090
 * Serving Flask app 'protectarr.web'
```

`dry_run=True` is what you want on a fresh install.

You will almost certainly also see something like:

```
ERROR protectarr.core: Scan error: Connection error: ... localhost:8080 ... Connection refused
```

**That is expected and not a fault.** Protectarr has not been told where
qBittorrent is yet, so it is trying the default address and failing. It goes
away as soon as you complete [Initial Setup](Initial-Setup).

### 3. It answers on the network

```bash
curl http://localhost:8090/ping
```

Expected response:

```json
{"app":"Protectarr","status":"ok","version":"0.9.0"}
```

This confirms the web interface is up *and* tells you which version is actually
running, which is the single most useful fact when reporting a problem. If you
changed the left-hand port number earlier, use that number here.

If `curl` is not installed, just open `http://<your-server-address>:8090/ping`
in a browser.

### 4. Open the interface

Browse to:

```
http://<your-server-address>:8090
```

You should land on the **Applications** page, which is where [Initial
Setup](Initial-Setup) begins.

> **Protectarr has no login by default.** Anyone who can reach that address can
> change its settings, including turning off Dry Run. On a home network behind a
> router that is usually acceptable, but if you intend to expose Protectarr to
> the internet or share the network, set up authentication first. See the
> Administration section of [Settings and
> Configuration](Settings-and-Configuration).

---

## Restart behaviour

`restart: unless-stopped` means Docker restarts Protectarr automatically after a
crash and after a host reboot.

Protectarr is designed to be restarted safely. On startup it re-reads its
configuration and picks up any remediation that was in flight when it stopped,
using `intents.json`. A remediation it cannot verify after a restart is recorded
as **Failed Unverified** rather than being retried blindly, which is the
conservative choice: see [Remediation](Remediation).

To restart it yourself:

```bash
docker compose restart protectarr      # Compose
docker restart protectarr              # docker run
```

---

## Next step

Protectarr is installed but knows nothing about your setup. Continue to
[Initial Setup](Initial-Setup).

---

## Not using Docker?

Everything above has a native equivalent, including running it as a systemd
service, choosing where state lives, and upgrading. See [Running Without
Docker](Running-Without-Docker).
