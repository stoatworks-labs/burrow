# Stoatworks Burrow

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. I've run the catalogue, the install
> and uninstall paths, the archive guards and the privileged helper's refusals against real
> release archives on macOS. **Nothing has been installed into a live host through the
> finished app yet.** The plugin folder work is checked against temporary directories, and
> the real `Extra Effects` folder is only ever *read*. The Windows privileged helper isn't
> written at all. Treat it as unfinished.

An optional desktop app that installs, updates and removes the
[Stoatworks](https://stoatworks-labs.com) plugins, tools and Companion modules.

The [project page](https://stoatworks-labs.com/software/burrow/) has the downloads, the [user guide](https://stoatworks-labs.com/software/burrow/guide/) and the video.

It started with the twenty-five video plugins, which are the awkward ones. Most ship in
two or three formats (FFGL for Resolume, OpenFX for Resolve, Vegas, Nuke and Natron, and an
After Effects build), and installing one by hand means finding the project page, working out
which of six archives you want, unzipping it, and dragging a bundle into a folder that lives
somewhere different for every format and every platform.

It now covers the rest of the fleet the same way, under seven tabs:

| | |
|---|---|
| **Video plugins** | The Resolume, Resolve and After Effects effects you load into a host. |
| **Video tools** | The applications you launch, and the Companion modules that drive them. |
| **Audio** | VST3 and Audio Unit plugins, and the audio tools that run on their own. |
| **Networking & Infrastructure** | The tools that move signals around a network and keep a rack running. |
| **PowerPoint** | Add-ins that work inside PowerPoint, on the open deck. |
| **Self-hosted** | The things you run rather than install: the services that ship as containers, and the browser tools. |
| **Device firmware** | Firmware for our ESP32 hardware (CANary, nanODE, Cuckoo), or an image of your own on any ESP32 board, written over its USB port; a BirdDog PLAY restored from its factory image, and the PLAY's update packages. See [below](#device-firmware). |

A browser tool has nothing to install, so its row offers **Open** (the copy on the
website), **Source**, and, where the project ships a `docker-compose.yml`, **Run your
own**, which shows it with Copy and Save buttons. Every one with a compose file also
has an Unraid Community Applications template, in
[stoatworks-unraid](https://github.com/stoatworks-labs/stoatworks-unraid).

Applications get copied out of their disk image, and every tool that has a
[Bitfocus Companion](https://bitfocus.io/companion) module offers it on the same
row. Companion's own developer modules folder is just another destination.

A PowerPoint add-in has no code to install at all: it runs from its own website inside
PowerPoint. What Burrow puts on the machine is the add-in's manifest, the small file that
tells PowerPoint where to find it, and it puts it exactly where the add-in's own installer
would (PowerPoint's add-in folder on a Mac, a per-user folder and a registry entry on
Windows). It recognises the add-in by the ID inside that file, so one you installed with
the add-in's own installer shows up as installed too. PowerPoint only notices when it
starts, so quit and reopen it afterwards. On a Mac the add-in then lives under
*Home ▸ Add-ins*, under *Developer Add-ins*.

Burrow is one searchable list instead of all that faff.

**Video:** [What it does, in 43 seconds](https://www.youtube.com/watch?v=NRaDQlkksXA)

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/plugins.png" width="380" alt="The video plugin list, grouped into update available, up to date and not installed, with per-format state on each row"><br><sub>Video</sub></td>
    <td align="center"><img src="docs/screenshots/audio.png" width="380" alt="The audio tab: Zero EQ installed as VST3 and Audio Unit, SimpleCue with an update and its Companion module nested underneath"><br><sub>Audio &mdash; with a Companion module on its tool&rsquo;s row</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/netinfra.png" width="380" alt="The networking and infrastructure tab, listing av-launcher, SRT Router and system-graft"><br><sub>Networking &amp; Infrastructure</sub></td>
    <td align="center"><img src="docs/screenshots/whatsnew.png" width="380" alt="Release notes for plugins with updates available"><br><sub>What&rsquo;s new</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/settings.png" width="380" alt="Settings: what to install by default, destination folders and what the app sends"><br><sub>Settings</sub></td>
    <td align="center"><img src="docs/screenshots/offline.png" width="380" alt="The list with a banner explaining it is showing the list that shipped with the app"><br><sub>Offline, saying so</sub></td>
  </tr>
</table>

*These are screenshots of the app itself, with the plugin names, versions and release notes
from the catalogue that ships inside it. What's shown as installed is staged with
[`scripts/screenshot.sh`](scripts/screenshot.sh), because several of these states are
awkward to produce on demand, and one of them is a cancelled password prompt.*

- **What's new:** release notes for updates you could take, and plugins you
  haven't seen.
- **Video plugins · Video tools · Audio · Networking & Infrastructure · PowerPoint:** everything in
  that part of the fleet, under *Update available*, *Version unknown*, *Up to date* and
  *Not installed*, with per-format state on each row, and how far along each project is
  (*Field proven*, *Field testing*, *Stable*, *Released*, *Beta*, *In development*) in
  the same words the website uses.
- **Settings:** what to install by default, which you can override per item, and
  where each one goes.

Each plugin's video is the picture at the left of its row. Click it and it plays in the
window, streamed from the project's own GitHub release rather than embedded from YouTube,
so there are no cookies or ads and no third party involved. The stills ship with the app,
so the list works offline and nothing's fetched until you press play.

**Previous versions…** on any row rolls a plugin back to an earlier release,
which is handy when something starts misbehaving in the middle of show week.

There are two refresh controls, because they do different jobs. **Rescan installed**
re-reads your plugin folders without touching the network, and **Check for updates**
fetches the plugin list. Both tell you what they actually changed.

Every plugin's browser demo is **built in**: press *Try demo* and it runs locally,
offline, from an address only this app knows.

## No account, and nothing phoned home

There's no sign-in, because there's nothing to sign in to.

Burrow fetches one file, the plugin list at `stoatworks-labs.com/catalog.json`, and
downloads plugin archives and project videos from GitHub. That's the whole of its network
use. It doesn't send an identifier, a list of what you've installed, or any usage data. The
demos are served with no permission to make network requests at all.

Project videos stream from GitHub too, and only when you press play. The stills are
bundled, so the list itself fetches nothing.

Checking whether there's a **newer Burrow** adds one request, to Burrow's own GitHub
release, and it happens when you press the button in Settings. There's a checkbox to have
it ask at startup too, and it's off until you turn it on.

The *Device firmware* tab adds two more, and only when you ask for them. Building a PLAY
package with Tailscale in it fetches Tailscale from Tailscale's own download server,
`pkgs.tailscale.com`, and checks it against the SHA-256 they publish beside it. Sending a
package to a PLAY talks to that PLAY, at the address you typed, with the BirdUI password you
typed. That's plain HTTP, because it's all BirdUI speaks, and the password isn't kept
anywhere afterwards. Firmware itself comes from GitHub like everything else, and only when
you choose it. Looking for a device is a button too. Burrow never goes looking on its own,
because opening an ESP32's serial port restarts it, and probing a PLAY claims it.

The *Send feedback* button at the bottom of the window is the only other thing that sends
anything. It only does it when you press it, and it only sends what you type into it.

## Claiming what you already installed

Burrow manages what it installed. An application or audio plugin you put there yourself is
invisible to it, because the catalogue doesn't declare payload names for those, so there's
nothing to look for.

**Settings → Software already on this machine** finds them by the bundle
identifier inside them, which the catalogue carries for every project. It doesn't go by
filename, so renaming a file gets it nowhere, and it only ever offers an identifier the
catalogue lists. Claiming one records it just as an install would, so from then on it
reports a version and takes updates. Releasing hands it back without touching the file.

The scan is the one place Burrow reads a folder it doesn't own, and all it ever produces is
a list to show you. Nothing's adopted until you pick it.

## Updating Burrow itself

**Settings → Burrow itself → Check for a new version.** If there is one, you get the release
notes before anything's downloaded, and *Install and restart* replaces this copy and
reopens it.

The download is checked against a signature made when the release was built, using a
public key compiled into the app. An update that doesn't match gets refused rather than
installed, which is why this is a button in the app and not a link to a file.

There are two situations it'll tell you about rather than fall over: a copy running from
inside the `.dmg` (that disk image is read-only, so drag Burrow to Applications first), and
a copy in a folder you don't have permission to write to. The check reports both before
anything is downloaded.

Nothing here happens on its own. Burrow doesn't check unless you press the button or turn
on the startup check, and it never downloads or installs anything without being told to.

## Installing things that need a password

Two formats out of seven do. FFGL plugins go into your own Documents folder, VST3s
and Audio Units into your own `~/Library/Audio/Plug-Ins`, Companion modules into a
folder you choose, and applications into `/Applications` if you can write there and
`~/Applications` if you can't. None of that needs anything special.

OpenFX and After Effects plugins go into system directories (`/Library/OFX/Plugins`
and Adobe's shared `MediaCore` folder), and there's nowhere a user can write that either host
will look in instead. So Burrow asks for an administrator password, **once per
batch**, and hands a small separate helper program a list of file moves to make.

That helper can't do anything else. It has no network client and no archive decoder
compiled into it, it'll only write inside a fixed list of plugin directories, and it'll
only delete a file it renamed itself moments earlier in the same operation. Everything
else (downloading, unpacking, checking) happens beforehand, without any elevated rights.

The unprivileged work always runs first, so if you change your mind at the password
prompt, the plugins that didn't need it are already installed.

## Device firmware

This tab said "coming soon" for a long time, for a good reason: writing firmware isn't the
same risk as copying a bundle into a folder. There's nothing to stage, nothing to roll back
to, and a write that stops halfway leaves you holding a device rather than a folder. So every
write tells you exactly what goes where before it starts, re-reads the device and checks
again just before the first byte, and can't be cancelled once it's going. Stopping halfway
through a partition is worse than finishing it.

It writes two kinds of device: ESP32 boards, in three steps (*Firmware*, *Board*, *Write*),
and a BirdDog PLAY, in a section of its own below them.

### ESP32 boards

It's the [Stoatworks Flasher](https://flasher.stoatworks-labs.com) without the browser: the
same firmware packages, the same checks and the same messages, ported to Rust and tested
against the page's own releases.

- **Our firmware.** Pick the [CANary](https://stoatworks-labs.com/hardware/canary/),
  [nanODE](https://stoatworks-labs.com/hardware/lighting/#nanode) or
  [Cuckoo](https://stoatworks-labs.com/hardware/video/#cuckoo), then a release and a
  variant. Burrow downloads the release from GitHub once, checks it against the SHA-256 the
  plugin list gives for it, and keeps it. Each tagged release also has **direct download
  links**: the release zip, and a whole-flash `.bin` per variant that esptool, or any
  flasher, writes at 0x0.
- **A file of your own.** A release zip, a whole-flash image, or the parts of an ESP-IDF
  build (bootloader, partition table, app). Each file is identified by its contents, not
  its name, and put where it belongs. Anything Burrow can't place, a filesystem image say,
  waits for an offset you type: `0x3E0000`, `1M`, or a partition's name.

Press **Look for boards**, then **Read it** beside the port. That restarts the board and
reads its chip, flash, partition table and what it boots. Burrow refuses to write the wrong
chip, a board with too little flash, or one with secure boot or flash encryption on. It
won't quietly overwrite another project's firmware either: you tick a box for that. By
default only the regions being written are erased, so a board keeps its settings. If a
write fails, the board isn't bricked, because an ESP32's boot ROM can't be overwritten: put
it in download mode and write it again.

### BirdDog PLAY

- **BirdDog PLAY packages.** The [PLAY Patcher](https://birddog-play-patcher.stoatworks-labs.com),
  without the browser: SSH, Tailscale, the NDI KVM endpoint, the USB media player, the UVC
  converter, the streaming gateway, the OMT receiver, HDMI formats and Stagetimer (where the
  kit carries them) and your own modules, packed into a `.fw` byte for byte as the web page
  packs it. Save it and upload it from BirdUI, or let Burrow send it.
- **BirdDog PLAY recovery.** The [PLAY Flasher](https://birddog-play-flasher.stoatworks-labs.com),
  without the browser: a PLAY in recovery mode (a paperclip in the headphone socket) is
  restored from **your own** copy of BirdDog's factory image, optionally with a package
  installed on its first boot, or has named partitions written into it. Burrow doesn't ship
  or download BirdDog's image or the loader inside it, and never will. On Windows the unit
  needs the WinUSB driver, which [Zadig](https://zadig.akeo.ie) puts on. Burrow tells you
  when it's missing, and doesn't install drivers itself.

Not affiliated with, endorsed by or supported by BirdDog. BirdDog is a trademark of its
owner.

## Status

**Beta, at v0.6.0.** New in v0.6.0: a *Firmware* tab that writes CANary and BirdDog PLAY firmware, or an image of your own to any ESP32 board. New in v0.5.0: a *PowerPoint* tab, for the add-ins that work
inside PowerPoint, starting with Font Manager for PowerPoint. Burrow puts an add-in's
manifest exactly where the add-in's own installer would, so either can see what the
other installed. It finds the add-in by the ID inside that file, so a copy the installer
put there shows as installed. It leaves PowerPoint's folder alone until you install an
add-in or press *Look in PowerPoint*, because macOS asks before one app reads another's
folder, and nobody needs that question at first launch. v0.4.2 stopped an OpenFX or
After Effects update through the password prompt leaving the previous version behind in the system plugin folder under a
`.burrow-old-` name. It tidies up after itself now, though it can't reach the copies earlier
versions left there without your password
(`sudo rm -rf /Library/OFX/Plugins/*.burrow-old-*` clears them). A failure at that step
also reads as a sentence instead of an AppleScript error. v0.4.1 fixed the *Self-hosted*
tab, which had been empty since it
arrived in v0.2.4: Burrow misread the tab's name in the catalogue, so all 32 entries filed
there showed on no tab at all, and eight installed applications (LivePremier Plus,
BlackMatrix, flock, SRT Router, ATEM Overseer, atem-scopes, Aquilon VPU Map and RFutils)
could only be updated from *What's new*. New in v0.4.0: a strip across the top of the window says what an
install, update or removal is doing, step by step and byte by byte, with a *Cancel* button
while it's still downloading. The slow work (reading every plugin folder, unpacking,
hashing an installed application) has moved off the window's own thread, so the window no
longer stops answering while it runs, which is what made a working install look like a
hang. v0.3.2 moved rustls, the TLS library behind every download and the updater, to
0.23.46 for a medium-severity advisory
([GHSA-2mjx-qc3c-rqvc](https://github.com/advisories/GHSA-2mjx-qc3c-rqvc)). New at v0.3.1:
a plugin whose version Burrow can't read (a bare
FFGL `.dll`, or an OpenFX bundle with no `Info.plist`, which is every hand-installed plugin
on Windows) goes under its own *Version unknown* heading instead of being counted as *Up to
date*, and gets a *Reinstall* button (per row and in bulk) to put the current release in
place. v0.3.0 brought the browser tools' compose files into the catalogue's fifth tab, the
*Update available*-first ordering, the helper checking a plan against the user who
authorised it, and one universal macOS build with the sidecar and updater inside it.

What I've verified, on macOS:

- The catalogue builds from the live fleet data and serves correctly: 65 entries
  across the three categories, including the two plugins that publish no `latest`
  alias and would otherwise go missing.
- A real disk image (simpleVIS 0.4.0) mounts, gives up its `.app`, validates,
  installs and uninstalls against a temporary directory, with the version read back
  out of the bundle's `Info.plist`.
- Real release archives extract, validate, de-quarantine, install and uninstall
  against temporary directories, including downpour's two bundles and cartridge's
  archive of documentation and a command-line helper alongside the plugin.
- Scanning reads this machine correctly: twelve installed plugins with versions from
  their `Info.plist`, and every foreign bundle in the same shared folder stays
  invisible, as it should.
- The privileged helper refuses every hostile plan I gave it: traversal, a path
  outside the whitelist, a forged deletion nonce, a wrong owner, a loose file mode.
- The progress strip, first through the UI's mock backend (a 34-plugin batch, every
  phase in order) and then against real downloads from GitHub, with the signed v0.4.0
  app and every folder it writes to pointed somewhere temporary. Amber's 22 MB FFGL
  build counted up under *Downloading*, then went through *Unpacking*, *Checking the
  copy* and *Checking what is installed…*, and the row's own line said the same at every
  step. A batch of six counted "1 of 6" to "6 of 6", parked each finished row at
  *Downloaded · waiting to be installed*, and changed tabs halfway through without the
  window ever taking more than 30 ms to answer. *Cancel* said *Stopping.* at once,
  installed only what had already downloaded and asked for no password, even with an
  OpenFX plugin downloaded and queued for one. An OpenFX install showed *Waiting for
  your password* for as long as the prompt was up, and cancelling the prompt reported
  nothing as failed. On a fast connection *Clearing quarantine* and *Copying into place*
  last a few milliseconds and mostly never reach the screen, and an FFGL uninstall is
  over before *Removing* can be drawn.
- The *Self-hosted* tab, in a release build run with a scratch home folder against the
  live catalogue: all 32 entries filed there are listed, the 24 browser tools under
  *Runs in a browser* and the eight applications with their install and *View compose*
  buttons. Every one of the catalogue's 173 entries lands on a tab the window shows.
- PowerPoint add-ins, through the release build's own install code, with the window
  left out because it couldn't be driven while I was working in another Space. In a
  scratch home: installing, reinstalling over the old sideload script's copy,
  uninstalling, and refusing politely when PowerPoint has never been opened. In my
  real PowerPoint folder: it found the copy Font Manager's own `.pkg` had installed,
  removed it and put it back byte for byte, and never touched the Exporter's
  manifest beside it. A launch with nothing installed doesn't touch PowerPoint's
  container, so macOS has no reason to ask about it. On the next launch PowerPoint
  listed Font Manager under *Home ▸ Add-ins ▸ Developer Add-ins*, and it opened from
  there with v0.2.0 in its footer.
- A real update of my own Mac, through v0.4.0 on 19 October. Rebate's FFGL and OpenFX
  builds went to v0.3.1, the OpenFX one through the password prompt into
  `/Library/OFX/Plugins`, where it still verifies and is stapled. LivePremier Plus,
  BlackMatrix and WebLinked were updated in `/Applications` and all three pass
  Gatekeeper afterwards. The openRCS Companion module was updated in its folder, and
  five new FFGL plugins went into Extra Effects. The Rebate binary that landed is
  byte-identical to the release's. The update also left the previous OpenFX Rebate
  behind under a `.burrow-old-` name, which is what v0.4.2 fixes.

- The *Device firmware* tab's code paths, without a board. Its checks are the Stoatworks
  Flasher's own, ported rule for rule with the page's tests, and run against the real
  CANary, nanODE and Cuckoo bootloaders, partition tables and apps. Every release the
  page bundles opens and passes them, and Burrow's whole-flash image of each of the five
  variants comes out **byte for byte** the same as the page's export script's, and as
  the `.bin` files on the GitHub releases (CANary v0.2.1, nanODE v0.4.2, Cuckoo v0.1.0),
  whose zips unpack to the same releases. The live plugin list's three firmware entries
  were opened the way the tab opens them: downloaded, checked against its SHA-256,
  unpacked, matched to their device and planned. The older first-schema CANary release,
  v0.2.0, still opens and plans cleanly. Every screen in the tab, and a failed write,
  has been driven through the mock backend.

- The PLAY half of the same tab, without a device. A whole PLAY restore runs into a disk
  that is only memory, with a real ext2 rootfs, and `e2fsck` passes the filesystem
  afterwards. The PLAY partition table, the injected filesystem and the package come out
  **byte for byte** the same as the web flasher's and patcher's own code on the same
  inputs, and the package builder runs against the patcher kit Burrow will really fetch.
  Every screen and failure in it has been driven through the mock backend.

What I **haven't**:

- **No firmware has been written to a device by Burrow yet, or read from one.** Not to a
  CANary, a nanODE or a Cuckoo, not to a PLAY in either mode, and no package has been sent
  to BirdUI or installed on first boot. Until it has, treat the Device firmware tab as
  untested on hardware, whatever the tests above say.

- Nobody has watched a plugin Burrow installed load in Resolume, Resolve or After
  Effects, or an audio plugin in a DAW. They land in the right folders; the host
  picking them up is the untested part.
- No Companion module Burrow placed has been loaded by a real Companion.
- macOS's prompt for Burrow reading PowerPoint's folder hasn't been seen, and no
  PowerPoint add-in has been tried on Windows.
- The quarantine clearing can't be proven from a local build. It needs a
  downloaded, Gatekeeper-quarantined copy of the app itself. The copy that did the
  real update wasn't quarantined, so that run doesn't settle it either.
- Windows has no privileged helper, so OpenFX and Adobe installs are refused there
  with an explanation. FFGL isn't affected.

<!-- downloads:start -->

## Download

**[v0.5.0](https://github.com/stoatworks-labs/burrow/releases/tag/v0.5.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`burrow-0.5.0-macos-universal.dmg`](https://github.com/stoatworks-labs/burrow/releases/download/v0.5.0/burrow-0.5.0-macos-universal.dmg) | 26 MB |
| Universal (Apple Silicon + Intel) · .pkg installer | [`burrow-0.5.0-macos-universal.pkg`](https://github.com/stoatworks-labs/burrow/releases/download/v0.5.0/burrow-0.5.0-macos-universal.pkg) | 26 MB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`Stoatworks.Burrow_0.5.0_x64-setup.exe`](https://github.com/stoatworks-labs/burrow/releases/download/v0.5.0/Stoatworks.Burrow_0.5.0_x64-setup.exe) | 12 MB |

</details>

Also in this release:

- [`burrow-0.5.0-macos-universal.app.tar.gz`](https://github.com/stoatworks-labs/burrow/releases/download/v0.5.0/burrow-0.5.0-macos-universal.app.tar.gz) — macOS app bundle (updater archive; the .dmg is the install), 26 MB

All builds, checksums and release notes: [github.com/stoatworks-labs/burrow/releases](https://github.com/stoatworks-labs/burrow/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Building it

```bash
npm install
./scripts/sync-assets.sh    # catalogue, demos, thumbnails, the helper binary
npm run tauri dev
```

`sync-assets.sh` gathers what ships inside the app from the plugin repos and the
website checkout. It needs both sitting alongside this one, and the website built at
least once (`npm run build` there) so `dist/catalog.json` exists.

Tests:

```bash
cargo test --workspace
```

`cargo test --workspace` doesn't reach the Tauri shell, which is a standalone
workspace of its own. Run `cd src-tauri && cargo test` for the settings, demo server
and updater tests. CI runs both.

The interesting tests are in `crates/burrow-plan` (what the privileged helper will
refuse) and `crates/burrow-core` (reconciling the ledger against a real plugin
folder). Neither depends on Tauri, so they run on every platform in CI, including the
Windows paths I can't exercise by hand on a Mac.

To point the reconciliation logic at your own machine without a GUI:

```bash
cargo run -p burrow-core --example scan -- path/to/catalog.json
```

It only reads. It writes nothing.

## Make your own

Take the plugin names away and this is a desktop installer for software published as
GitHub releases. One JSON file lists what exists, and the app works out what you
already have, downloads the right archive for your platform, and puts each payload
where its host looks for it.

If that's how you ship things, fork it. **[docs/MAKE-YOUR-OWN.md](docs/MAKE-YOUR-OWN.md)**
covers the catalogue format, the handful of places this fleet's own names are
compiled in, and what to delete if you don't need the privileged helper or the
bundled demos.

## Licence

MIT, see [LICENSE](LICENSE).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
