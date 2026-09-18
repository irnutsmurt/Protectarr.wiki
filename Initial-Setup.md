# Initial Setup

This page connects Protectarr to qBittorrent and to your Arr applications. It
assumes the container is running and you can reach its web interface - see
[Installation](Installation) if not.

Nothing on this page turns on enforcement. Protectarr stays in Dry Run
throughout, so it cannot delete anything while you work through it.

---

## The order to do this in

1. [Open the web interface](#1-open-the-web-interface)
2. [Connect qBittorrent](#2-connect-qbittorrent)
3. [Add your Arr applications](#3-add-your-arr-applications)
4. [Verify Protectarr can see your downloads](#4-verify-protectarr-can-see-your-downloads)
5. Continue to [Category Scope and Exclusions](Category-Scope-and-Exclusions)

Do not skip step 5. It is where you decide what Protectarr is allowed to touch,
and it is part of setup, not an advanced topic.

---

## 1. Open the web interface

Browse to `http://<your-server-address>:8090`, using the left-hand port number
from your Compose file if you changed it.

You land on the **Applications** page. This is where both connections are
configured. The navigation down the left side has:

| Item | What it is for |
|---|---|
| **Applications** | qBittorrent and your Arr connections. You are here. |
| **Dashboard** | The at-a-glance health and activity view. |
| **Active Downloads** | What Protectarr currently believes about each download. |
| **History** | Every detection and remediation it has recorded. |
| **Swarm Observations** | Peer addresses seen on downloads it acted on. |
| **Settings** | Detection & Remediation, Network Controls, Administration. |
| **System** | Version, live log, and manual controls. |

---

## 2. Connect qBittorrent

Under **Download Client**, fill in the following.

### Web UI URL

The address Protectarr uses to reach qBittorrent's API. This is the same
address and port you use to open qBittorrent's own web interface.

**This is the field people get wrong**, because the right answer depends on how
your containers are networked. All three of these can be correct, in different
setups:

| You would use | When |
|---|---|
| `http://192.168.1.100:8080` | qBittorrent runs on a machine at that address. **Start here.** This works in nearly every setup, including when both are in Docker on the same host. |
| `http://qbittorrent:8080` | qBittorrent is a container in the **same Docker Compose stack** as Protectarr, or on a shared Docker network. `qbittorrent` is the service or container name. |
| `http://localhost:8080` | **Almost never correct.** Inside a container, `localhost` means *the container itself*, not your server. Protectarr is not qBittorrent, so this fails. |

The last row is the single most common setup mistake. If you are unsure, use
your server's LAN IP address and port. It is not the most elegant option but it
is the one most likely to work.

> **Finding your qBittorrent port:** it is the port in the address bar when you
> open qBittorrent's interface. The default is `8080`.

### Public URL (optional)

Only used to build a clickable "open qBittorrent" link for you in Protectarr's
interface. If you reach qBittorrent through a reverse proxy at
`https://qbit.example.com`, put that here. It has no effect on how Protectarr
connects. Leave it blank if you do not have one.

### Credentials: API key, or username and password

Two options, depending on your qBittorrent version.

**qBittorrent 5.2.0 or newer - use an API key.** In qBittorrent, go to
**Tools > Options > Web UI**, and look for the API keys section. Generate a key
and copy it. It starts with `qbt_`. Paste it into Protectarr's **API key**
field. If an API key is set, it is used and the username and password are
ignored.

**Older qBittorrent - use username and password.** These are the same
credentials you use to log in to qBittorrent's web interface. The default
username is `admin`.

> **How Protectarr handles stored secrets:** once saved, credential fields
> render **blank**, not as a row of asterisks. Leaving a credential field blank
> when you save means "keep what is already stored". It does not mean "clear
> it". This is deliberate, so that a stored secret is never sent back to your
> browser. You will see `(unchanged)` as the placeholder text once something is
> stored.

### Save and test

Click **Save**, then click **Test**.

A successful test reports the connection is working and tells you the
qBittorrent version it reached. If it fails, the error message names the cause.
The usual ones:

| Message contains | Cause | Fix |
|---|---|---|
| `Connection refused` | Nothing is listening at that address and port | Wrong address or port. Re-read the table above. |
| `Name or service not known` | The hostname does not resolve | You used a container name but the containers are not on a shared Docker network. Use the LAN IP instead. |
| `403`, `Unauthorized`, `login failed` | Credentials rejected | Wrong username, password or API key. Note that qBittorrent can temporarily ban an IP after repeated failures. |
| `timed out` | Traffic is being dropped | Usually a firewall between the two machines. |

---

## 3. Add your Arr applications

Under **Applications**, click **Add** once for each Arr you run.

### Name

Any label you like, for example `Sonarr` or `Sonarr 4K`. It is how the
application appears throughout Protectarr's interface. Use distinct names if you
run more than one instance of the same type.

### Type

Choose `sonarr`, `radarr`, `lidarr`, `readarr` or `whisparr`. This is not
cosmetic. It tells Protectarr what counts as media for that application, which
changes detection results. Sonarr, Radarr and Whisparr expect video files;
Lidarr expects audio; Readarr expects books. Picking the wrong type here will
produce wrong answers later.

### URL

The address Protectarr uses to reach that Arr's API. The same three-way choice
as qBittorrent applies, and the same advice: **start with the LAN IP and port.**

Default ports, if you have not changed them:

| Application | Default port |
|---|---|
| Sonarr | 8989 |
| Radarr | 7878 |
| Lidarr | 8686 |
| Readarr | 8787 |
| Whisparr | 6969 |

So a typical entry is `http://192.168.1.100:8989`.

> **If your Arr is behind a reverse proxy with a base URL** such as
> `https://example.com/sonarr`, include that path in the URL field.

### Public URL (optional)

Same purpose as qBittorrent's: it only builds a clickable link for you. Leave it
blank unless you have a nicer external address.

### API Key

Every Arr application has one, and it is how Protectarr authenticates.

**To find it:** open the Arr application, go to **Settings > General**, and look
for the **API Key** field under Security. Copy the whole value. Most Arr
applications have a small button to reveal or copy it.

An API key is required. Protectarr cannot do anything useful with an Arr it
cannot authenticate to.

> **When editing an existing application later**, leaving the API Key field
> blank keeps the stored key. There is no way to clear a key without deleting
> the whole application entry, because an Arr without a key is broken anyway.

### Save and test

**Save**, then **Test**. A successful test confirms Protectarr reached the
application and authenticated.

| Message contains | Cause | Fix |
|---|---|---|
| `401` or `Unauthorized` | API key rejected | Wrong key, or the key belongs to a different application. Copy it again from Settings > General. |
| `404` | Reached a web server, but not the Arr API | Usually a missing or wrong base URL when behind a reverse proxy. |
| `Connection refused` | Nothing listening there | Wrong address or port. |

Repeat for each Arr you run. **Add every one of them.** This matters more than
it looks: Protectarr decides ownership by checking which Arr has a download in
its queue. An Arr it does not know about is an Arr whose downloads look
ownerless, and ownerless downloads are handled very conservatively. See
[Ownership and Ambiguity Safety](Ownership-and-Ambiguity-Safety).

---

## 4. Verify Protectarr can see your downloads

Configuration being accepted is not the same as Protectarr actually working.
This step checks the whole chain.

Make sure at least one download is active in qBittorrent - grab any episode or
movie through Sonarr or Radarr as you normally would - then open the **Active
Downloads** page.

You should see a row per active download, with these columns:

| Column | What it tells you |
|---|---|
| **Release** | The torrent name as qBittorrent reports it. |
| **Progress** | How far along the download is. |
| **Category** | The qBittorrent category it was filed under. |
| **Owner** | Which Arr application Protectarr believes owns it. |
| **Ownership** | How confident it is, and why. |
| **Protectarr** | Whether this download is in scope, and what would happen if something were found. |
| **Remediation** | The state of any remediation for this download. |

### What you are checking

**Every active download appears.** If the page is empty while qBittorrent is
clearly downloading, Protectarr is not reading qBittorrent properly. Go back to
step 2.

**The Owner column names the right application.** A download Sonarr started
should say Sonarr. If it says nothing, Protectarr could not match it to any
Arr's queue. That is worth investigating now rather than later - see
[Troubleshooting](Troubleshooting).

**The Category column shows what you expect.** This feeds the scope decisions
you are about to make on the next page.

### The page states its own age

Active Downloads is a snapshot of Protectarr's last completed scan, not a live
view of qBittorrent. It says how old that snapshot is. Three states are
possible, and they mean different things:

- **Current.** The last scan completed. What you see is accurate as of then.
- **Stale.** A scan has failed since the last good one, so you are looking at
  the last thing that was true. There will be an error shown explaining why.
- **No snapshot.** Protectarr has not completed a scan since it started. This is
  normal for the first 20 seconds or so. If it persists, check the System page
  log.

A scan runs about every 20 seconds, so waiting a moment and refreshing is
usually all that is needed.

---

## What you have now

Protectarr can see your downloads, knows which application owns each one, and
is recording what it finds. It is still in Dry Run and cannot delete anything.

**Do not turn Dry Run off yet.** Continue to [Category Scope and
Exclusions](Category-Scope-and-Exclusions), which decides what Protectarr is
allowed to act on. Getting that wrong is the main way a correctly functioning
Protectarr deletes something you wanted to keep.
