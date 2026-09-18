# Running Without Docker

Protectarr is an ordinary Python program. Docker is the most common way to run
it, but it is not required, and nothing about it is Docker-specific.

This page covers installing and running it directly on a machine. If you are
using Docker, go to [Installation](Installation) instead. Everything else in
this wiki applies to both.

**Which should you choose?**

| Run it natively if | Use Docker if |
|---|---|
| qBittorrent and your Arr apps are already installed natively on this machine | Everything else is already in containers |
| You want the Content Probe and would rather not solve path mapping | You want upgrades to be one `pull` command |
| You are comfortable managing a service and a Python environment | You would rather not think about Python at all |

**The native install has one genuine advantage:** if Protectarr runs on the same
machine as qBittorrent, there is no container boundary, so the paths qBittorrent
reports are literally the paths Protectarr sees. The [Content
Probe](Content-Probing-and-Private-Trackers) then needs no path mapping at all,
and `http://localhost:8080` works for the qBittorrent address. Path mapping is
the fiddliest part of the Docker setup, and this sidesteps it entirely.

---

## Requirements

- **Python 3.9 or newer.** Verified working on 3.9 through 3.14.
- **Three dependencies:** Flask, requests and PyYAML. That list is deliberately
  short.
- Enough disk for the configuration and history, which is a few tens of
  megabytes at most.

Check your Python version:

```bash
python3 --version
```

If that reports 3.8 or older, install a newer Python before continuing. Most
current distributions ship 3.11 or later.

---

## Install

```bash
git clone https://github.com/irnutsmurt/protectarr.git
cd protectarr
git checkout v0.9.0
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
```

**What each step does:**

- **`git clone`** downloads the source.
- **`git checkout v0.9.0`** pins you to a specific released version. Skip it and
  you get whatever is on the development branch, which may not be a release.
  Upgrading later means checking out a newer tag.
- **`python3 -m venv venv`** creates a **virtual environment**: a private
  folder holding this program's dependencies, so installing them cannot disturb
  anything else on your system. Everything lands in `venv/` inside the project
  directory.
- **`./venv/bin/pip install -r requirements.txt`** installs the three
  dependencies into that environment.

> **Use `./venv/bin/python`, not plain `python`, to run it.** That is what picks
> up the environment you just created. Some guides tell you to "activate" the
> environment instead; calling the path directly does the same thing and works
> the same way inside a service file, where there is no shell to activate
> anything.

---

## Choose where state lives

This is the step that matters most, and it is the native equivalent of Docker's
`/config` volume.

> **The `PROTECTARR_CONFIG` environment variable sets the path to the
> configuration file. Every other file Protectarr writes goes in that same
> directory.**

By default it is `/config/config.yaml`, which suits a container and almost
certainly does not suit your machine. Set it explicitly.

A conventional choice on Linux:

```bash
sudo mkdir -p /var/lib/protectarr
sudo chown "$USER": /var/lib/protectarr
export PROTECTARR_CONFIG=/var/lib/protectarr/config.yaml
```

Everything Protectarr persists then lives in `/var/lib/protectarr/`:

| File | What it holds |
|---|---|
| `config.yaml` | Every setting, including credentials |
| `events.jsonl` (+ `.1`, `.2`) | History |
| `intents.json` | Remediations still in flight |
| `probe.json` | Torrent settings the Content Probe must restore |
| `observations.jsonl` (+ `.1` to `.3`) | Passive Sensor observations |
| `evidence.db` | Swarm observations |
| `stats.json` | Counters |
| `logs/` | Rotated log files |

**Protectarr creates the directory and all of these files itself.** You only
need the parent directory to exist and be writable.

> **Back this directory up**, not the source checkout. The source is replaceable
> with a `git clone`; this is the only copy of your configuration and history.

---

## First run

```bash
export PROTECTARR_CONFIG=/var/lib/protectarr/config.yaml
./venv/bin/python run.py
```

You should see:

```
Protectarr starting: config=/var/lib/protectarr/config.yaml dry_run=True log_level=info timezone=...
WebUI on http://0.0.0.0:8090
```

`dry_run=True` is what you want on a fresh install. Protectarr cannot delete
anything until you deliberately turn that off.

You will also see a connection error about `localhost:8080`. **That is expected**
on a first run: Protectarr has not been told where qBittorrent is yet. It goes
away once you complete [Initial Setup](Initial-Setup).

Verify it is serving:

```bash
curl http://localhost:8090/ping
```

Expected: `{"app":"Protectarr","status":"ok","version":"0.9.0"}`

Then open `http://<your-server-address>:8090` in a browser and continue with
[Initial Setup](Initial-Setup).

Press `Ctrl-C` to stop it for now.

### Running headless

If you do not want the web interface at all:

```bash
./venv/bin/python run.py --no-web
```

The detection worker runs and the interface is not started. You would then
configure Protectarr by editing `config.yaml` directly. **Most people should not
do this** - the interface is how you read History and the Triage Queue, which is
how you find out what Protectarr has been doing.

You can also set `web.enabled: false` in `config.yaml` for the same effect.

---

## Run it as a service

Running from a terminal stops when you close the terminal. On any current Linux
distribution, **systemd** is what keeps a program running in the background and
starts it at boot.

Create `/etc/systemd/system/protectarr.service`:

```ini
[Unit]
Description=Protectarr
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=protectarr
Group=protectarr
WorkingDirectory=/opt/protectarr
Environment=PROTECTARR_CONFIG=/var/lib/protectarr/config.yaml
Environment=TZ=America/Los_Angeles
ExecStart=/opt/protectarr/venv/bin/python /opt/protectarr/run.py
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Adapt before using:** `WorkingDirectory` and `ExecStart` must point at wherever
you actually cloned the repository, and `TZ` should be your timezone. The
example assumes `/opt/protectarr`.

**About the `User=` line.** Running as a dedicated unprivileged user is good
practice, but it is optional and adds a step. To do it:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin protectarr
sudo chown -R protectarr: /var/lib/protectarr /opt/protectarr
```

If you would rather not, replace `protectarr` with your own username in both
`User=` and `Group=`, and make sure that user owns the state directory. Do
**not** run it as root.

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now protectarr
```

**Verify:**

```bash
systemctl status protectarr        # should say "active (running)"
curl http://localhost:8090/ping    # should report version 0.9.0
```

### Reading the logs

The systemd equivalent of `docker logs`:

```bash
sudo journalctl -u protectarr -n 50        # last 50 lines
sudo journalctl -u protectarr -f           # follow live
sudo journalctl -u protectarr --since "1 hour ago"
```

Protectarr also writes its own rotated log files to `<state directory>/logs/`,
which is what you attach to a bug report. **Credentials are redacted from both.**

### Starting and stopping

```bash
sudo systemctl restart protectarr
sudo systemctl stop protectarr
sudo systemctl start protectarr
```

---

## Upgrading a native install

The [Upgrading](Upgrading) page applies in full - **especially the part about
reading the release notes for a signal changing from Passive to Active**, which
changes what Protectarr is capable of deleting.

The mechanics differ:

```bash
cd /opt/protectarr
sudo systemctl stop protectarr

git fetch --tags
git checkout v0.9.1                                  # the new version
./venv/bin/pip install -r requirements.txt           # in case deps changed

sudo systemctl start protectarr
```

**Verify the version actually changed**, which is the check people skip:

```bash
curl http://localhost:8090/ping
```

**Your state is untouched** by any of this, because it lives in
`PROTECTARR_CONFIG`'s directory, not in the source checkout.

**To roll back**, check out the previous tag and restart:

```bash
git checkout v0.9.0
sudo systemctl restart protectarr
```

> **Check the Dashboard's Triage Queue after upgrading.** A remediation
> interrupted mid-flight becomes **Failed Unverified** rather than being retried
> blindly. See [Remediation](Remediation).

### If `git checkout` refuses

If you edited files in the checkout, git will not overwrite them. Either stash
your changes (`git stash`) or discard them (`git checkout -- .`). **Do not keep
configuration in the source directory** - that is what the state directory is
for, and it avoids this entirely.

---

## Differences from the Docker instructions

Everywhere else in this wiki shows Docker commands. The native equivalents:

| Wiki shows | Native equivalent |
|---|---|
| `docker logs protectarr` | `sudo journalctl -u protectarr` |
| `docker restart protectarr` | `sudo systemctl restart protectarr` |
| `docker compose pull && up -d` | `git checkout <tag>` then restart |
| `docker exec protectarr cat /config/x` | `cat /var/lib/protectarr/x` |
| `/config/...` in any path | your state directory |
| `-e TZ=...` | `Environment=TZ=...` in the service file, or the Timezone setting |
| Port mapping `-p 8090:8090` | `web.port` in `config.yaml` |

**Changing the port** natively is a setting rather than a mapping. In
`config.yaml`:

```yaml
web:
  host: 0.0.0.0
  port: 9090
```

`host: 0.0.0.0` means "listen on every network interface", which is what makes
it reachable from other machines. Set it to `127.0.0.1` to restrict it to the
local machine only.

---

## Supplying secrets through the environment

The same variables work as in Docker. In a systemd unit:

```ini
Environment=PROTECTARR_QBIT_API_KEY=your-qbittorrent-api-key
```

Better, keep them out of the unit file, which is world-readable:

```ini
EnvironmentFile=/etc/protectarr.env
```

```bash
sudo touch /etc/protectarr.env
sudo chmod 600 /etc/protectarr.env
```

with contents:

```
PROTECTARR_QBIT_API_KEY=your-qbittorrent-api-key
TZ=America/Los_Angeles
```

`chmod 600` means only the file's owner can read it. See the [full variable
table](Installation#supplying-secrets-through-the-environment-optional),
including the warning on `PROTECTARR_DRY_RUN`.

---

## Permissions, if you use the Content Probe

The [Content Probe](Content-Probing-and-Private-Trackers) reads the files
qBittorrent is writing. Natively there is no mount to arrange, but there is
still a permissions question: **the user Protectarr runs as must be able to read
qBittorrent's download directory.**

qBittorrent often runs as its own service user. If the two differ:

```bash
# Check what Protectarr can see, as the user it runs as
sudo -u protectarr ls -l /path/to/downloads
```

If that fails, put both users in a shared group and make the directory
group-readable, or run Protectarr as a user that already has access. Read-only
access is all it needs.

**No path mapping is required** when both run on the same machine, because the
path qBittorrent reports is the path Protectarr sees. You can confirm this with
**"Test against current downloads"** on the Content Probe settings card, which
prints both paths side by side.

---

## Where to go next

Continue with [Initial Setup](Initial-Setup). From there, the rest of the wiki
applies unchanged - only the commands in the table above differ.
