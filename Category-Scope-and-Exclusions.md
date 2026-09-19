# Category Scope and Exclusions

This page is about drawing a boundary around what Protectarr is allowed to
touch. It is part of setup, not an advanced topic. Getting it wrong is the
main way a correctly functioning Protectarr deletes something you wanted to
keep.

Everything here lives under **Settings > Detection & Remediation**, in the
**Reaping Rules** card.

---

## First, what a category is

> **A qBittorrent category is a label attached to a torrent.** Arr applications
> assign one automatically when they send a download to qBittorrent, commonly
> `tv` for Sonarr and `movies` for Radarr, so that qBittorrent and other tools
> can tell which application a download belongs to.

You can see the categories in use down the left-hand side of qBittorrent's
interface, and Protectarr shows each download's category on the **Active
Downloads** page.

Many people share one qBittorrent between media automation and completely
unrelated downloads:

- software and installers
- games
- Linux ISO images
- anything else that legitimately contains executable files

That is the situation this page exists to handle. **A Windows installer in a
`software` category is a perfectly normal file. The same installer inside a
download that Sonarr requested is exactly what Protectarr is built to catch.**
Protectarr cannot tell the difference by looking at the file. It tells the
difference by knowing what the download was supposed to be.

---

## The main control: "Which torrents may be reaped?"

This dropdown is the boundary. It has four options, and they differ in how much
they let Protectarr reach.

> **"Reap" is Protectarr's word for remediating a download** - removing it and
> handing it back to the owning Arr. See [Remediation](Remediation).

### `arr_tracked` - only downloads an application is tracking

**This is the default, and it is the safe one. Most people should leave it
here.**

Protectarr will only ever act on a download that one of your configured Arr
applications currently has in its queue.

What this means in practice:

- A download **Sonarr requested** is in scope. Protectarr can act on it.
- A download **you added by hand** is out of scope. Protectarr will never touch
  it, no matter what it contains.
- Anything in a `software`, `games` or `isos` category is out of scope
  automatically, because no Arr is tracking it.

**You do not need to list your unrelated categories anywhere.** In this mode
they are excluded by the fact that no Arr claims them. This is why there is no
"excluded categories" list in Protectarr: the default mode is an exclusion
model already, and a much stronger one than a list of names you have to
remember to maintain.

**Risk:** low. The failure mode is that Protectarr misses something rather than
that it deletes something it should not have.

**Blind spot:** it misses **orphans**. If Sonarr grabs a release, decides it
failed, and drops it from its queue, nothing owns that download any more.
qBittorrent keeps downloading the payload and nothing reaps it. If that is a
problem for you, `either` below is the fix.

---

### `allowlist` - any download in a category or tag you listed

Protectarr acts on any download whose qBittorrent category, or one of whose
tags, appears in your allowlist. It does not care whether an Arr is tracking it.

> **Destructive behaviour warning.** In this mode, a download that is in an
> allowed category **and** that no Arr owns can be **deleted directly from
> qBittorrent** by Protectarr. There is no Arr involved to hand it back to, so
> there is no blocklisting and no replacement search - the download is simply
> removed. This is the only mode pair (with `either`) where that happens.
>
> **This includes downloads you added by hand into a category an Arr manages.**
> The Arr can see those, but it has no record of what they are for, so
> Protectarr does not count them as owned. In the default `arr_tracked` mode
> they are out of scope and nothing happens to them. In this mode, if their
> category is allowlisted, they can be removed.

**Use this only if** you deliberately want Protectarr policing categories that
your Arr applications do not manage, and you have thought about the consequence
above.

**What can go wrong:** if you allowlist a category that contains legitimate
software, Protectarr will see the installer, judge it exactly as it is designed
to judge an executable inside a media download, and remove it.

**Safety behaviour worth knowing.** Two rules stop this mode deleting
something it should not, and both are cases of the ambiguity safety rule from
the [home page](Home) doing its job:

- **If an Arr application's queue could not be read on a given scan**,
  Protectarr will not delete an apparently-unowned download. It cannot tell
  "nothing owns this" apart from "the owner is temporarily down", so it does
  nothing.
- **If Protectarr's ownership record still names an Arr as the owner**, it will
  not delete the download either, even when no queue named it on that scan.
  This covers downloads you have paused, downloads whose Arr was briefly
  unreachable, and downloads whose owning Arr you have removed from the
  Applications page. They show as **Blocked** rather than being removed. See
  [Ownership and Ambiguity Safety](Ownership-and-Ambiguity-Safety#owned).

- **If the download has only just appeared**, Protectarr will not remove it
  until it has asked every configured Arr about it. An Arr publishes a release
  it grabbed to its own queue roughly five seconds after handing it to
  qBittorrent, so a scan landing in that gap sees a download nobody appears to
  claim. Protectarr now asks each application to re-read its download client,
  waits for them all to finish, and checks their queues and grab histories for
  that exact torrent before it does anything. If any application is
  unreachable, or any check fails, the download is left alone.

> **This makes removals slightly slower and considerably safer.** A download in
> an allowlisted category that genuinely no application knows about is still
> removed, on the same scan; it just happens after the check rather than
> before it.

---

### `both` - tracked AND in the allowlist

Both conditions must hold. This is **narrower** than either condition on its
own, so it is the most conservative option of the four.

**Use this if** you want Protectarr limited to specific categories even among
your Arr-managed downloads. For example, you run Sonarr and Radarr but only want
Protectarr policing the movies category.

---

### `either` - tracked OR in the allowlist

The union of the two. Protectarr acts on Arr-tracked downloads *and* on
downloads in your allowlisted categories.

**Use this if** you specifically want to catch orphans - downloads an Arr
started and then gave up on, which `arr_tracked` misses.

> **Destructive behaviour warning.** Same as `allowlist`: an allowlisted
> download that no Arr owns can be deleted directly from qBittorrent, with no
> blocklisting and no replacement search.

---

## Allowed categories and allowed tags

These two lists only do anything in the `allowlist`, `both` and `either` modes.
**In the default `arr_tracked` mode they are ignored entirely.**

Protectarr reads the list of categories and tags that actually exist in your
qBittorrent and presents them as checkboxes, so you cannot mistype one. A
category you previously selected that qBittorrent no longer reports is still
shown, marked as such, so saving the form cannot silently drop a choice you made
earlier.

A download matches the allowlist if **its category is selected, or any of its
tags is selected.**

**Example.** A user runs Sonarr and Radarr, and also downloads software by hand.
They want Protectarr to catch orphans in the media categories but never to look
at software:

- Mode: `either`
- Allowed categories: `tv`, `movies`
- Allowed tags: none
- `software`, `games` and `isos` are simply not selected, so they are outside
  the allowlist. Because no Arr tracks them either, they are outside scope
  entirely.

**Blank entries are dropped deliberately.** A stray empty line would otherwise
match every download that has no category at all, which is exactly the
hand-added downloads this is meant to protect.

---

## The warning, stated directly

> **A legitimate executable placed inside a monitored media category may look
> suspicious to Protectarr. Correct category scope is part of the safety
> model.**

And concretely:

> **If Protectarr is allowed to monitor a category used for legitimate
> software, a `.exe` installer in that category will be interpreted exactly as
> Protectarr is designed to interpret executables inside media downloads: as
> suspicious.**

Protectarr is not making a mistake when it does that. It is doing what you
configured it to do, in a place you should not have pointed it.

---

## If you genuinely need software in a monitored category

Sometimes the boundary above is not enough. The clearest case is a download that
an Arr *does* track but that legitimately contains an executable.

Protectarr has a mechanism for this called a **profile**. A profile decides *how
severely* a finding is judged, separately from *what* Protectarr is allowed to
touch:

- The **`media` profile** (the default) treats an executable as critical and
  blocks it.
- The **`software` profile** treats an executable as expected and allows it,
  while still treating a lure note file as suspicious.

> **Important limitation in this release: profiles are not exposed in the web
> interface.** There is no dropdown for them anywhere in Settings. The only way
> to use one is to hand-edit `config.yaml` in your state directory and restart
> Protectarr.

To map a qBittorrent category to the software profile, add this to
`config.yaml`:

```yaml
safety:
  category_profiles:
    software: software
    games: software
```

The key on the left is the qBittorrent category name. The value on the right is
the profile name.

> **A second limitation to be aware of.** You can also set a profile on an
> individual Arr application by adding a `profile:` key to its entry in
> `config.yaml`. If you do, **be aware that editing and saving that application
> in the web interface will silently discard the profile setting**, because the
> Applications form rebuilds the entry from its own fields. If you use a
> per-application profile, edit that application only in `config.yaml`, and
> re-check the file after any change you make in the interface.

For most people the right answer is not profiles at all. It is to keep
unrelated content in categories no Arr manages and leave the mode at
`arr_tracked`.

---

## How to check your scope is right

Before you go anywhere near turning off Dry Run:

1. Open **Active Downloads**.
2. Look at the **Protectarr** column for every row.
3. Anything you did not intend Protectarr to police should show that it is **not
   covered** by your safety mode.
4. Anything you did intend it to police should show as **permitted**, meaning
   "if something is found here, Protectarr is allowed to act on it".

**"Permitted" is not a verdict on the download.** It does not mean Protectarr
intends to delete it. Most of a healthy library sits at permitted forever and is
never touched. It means only that this download is inside the boundary you drew.

---

## Next step

Scope is set. Now you need to watch Protectarr work without letting it act:
[Testing and Dry Run](Testing-and-Dry-Run).
