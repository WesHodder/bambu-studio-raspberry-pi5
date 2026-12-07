# Bambu Studio on a Raspberry Pi 5 — Slice and Print to a Bambu Lab Printer over Your LAN

*A complete, tested setup: Bambu Studio running natively on a Raspberry Pi 5 (ARM),
slicing on the Pi, and sending/starting prints directly on a Bambu Lab printer over
the local network — no x86 PC in the loop.*

*Tested end-to-end on 7 December 2026 on the author's own machines. Every component
below was downloaded from its original source, unmodified. Nothing in this guide
redistributes anyone's software, and no credentials, access codes, or private
network details appear in it.*

**Tested on: Bambu Lab X2D.** The same procedure should work on any other
Bambu Lab printer whose firmware offers LAN Only mode with Developer Mode —
in practice, every current model on current firmware. Only the X2D is
verified by the author; see "Will this work on other Bambu printers?" below.

---

## Verified test configuration

| Component | Version / detail |
|---|---|
| Computer | Raspberry Pi 5 Model B Rev 1.0, 8 GB |
| OS | Raspberry Pi OS, Debian GNU/Linux 13 ("trixie"), aarch64 |
| Slicer | Bambu Studio **2.9.2 Public Release** (slicer 02.09.02.62), Flatpak `app/com.bambulab.BambuStudio/aarch64/stable` |
| Network plugin | **open-bamboo-networking v2.4.1** (`obn-linux-aarch64.tar.gz`, ABI 02.09.02) |
| Printer | Bambu Lab X2D, LAN Only mode + Developer Mode enabled |
| Test print | "PufferFish" project, sliced on the Pi (2 h 9 min, 50.20 g), sent and started from the Pi — **print started successfully** |

---

## What this gives you — and what it costs

**You get:** Bambu Studio fully working on the Pi — login, account, printer status,
slicing — and direct print starts from the Pi over your LAN.

**The cost, stated plainly:** direct starts require the printer to be in
**LAN Only mode with Developer Mode on** (Bambu Lab's own sanctioned path for
third-party control — see the official documentation linked in the credits).
While LAN Only is on, that printer is **disconnected from Bambu Cloud**: no
Bambu Handy, no remote sends from elsewhere. It is fully reversible — turn
LAN Only off and the printer rejoins the cloud. If you run two printers, you
can mix: one LAN-only for the Pi, one cloud-bound for remote work.

There is no configuration — documented or otherwise — in which a printer stays
cloud-bound *and* accepts direct print starts from third-party software. On a
cloud-bound printer, the start command is refused by the printer itself with
HMS error **0500-0500-0001-0007, "MQTT Command verification failed"**, because
the command is not signed with Bambu Lab's private slicer key. That key is
Bambu Lab's credential; it is not distributed by any project used here, and
this guide neither needs nor uses it.

---

## Why this guide exists

**There is no complete guide.** Every piece of this setup is documented
*somewhere* — a package page here, a plugin project's README there, a
manufacturer's wiki page, scattered forum threads — but nobody had written
the whole path down in one place. Getting here meant digging through all of
it and assembling the sequence by trial and error. This guide is that
assembly, written down: **one read, start to finish, with links to
everything it uses**, so the next person doesn't have to dig.

Getting it working meant solving two separate problems:

1. **The login loop on ARM.** Bambu Lab publishes Bambu Studio for Linux, and
   Flathub carries a genuine aarch64 build — but the package bundles a network
   plugin (`libbambu_networking.so`) that is an **x86-64 binary** (verified
   with `file`, both the installed copy and its bundled backup). On an ARM
   machine the plugin can never load, so Studio demands a plugin download on
   every login attempt, the download can never install, and login never
   completes. The fix is an open-source, ARM-native replacement plugin
   (Step 2).
2. **Print-start authorization.** Even with a working plugin, a cloud-bound
   printer refuses unsigned start commands (the HMS error above). Bambu Lab's
   documented answer is Developer Mode, available only under LAN Only mode
   (Step 4).


---

## Prerequisites

- A Raspberry Pi 5 (8 GB used here) running Raspberry Pi OS, on the same LAN
  as the printer.
- A Bambu Lab printer with LAN Only / Developer Mode support (X2D used here).
- Your Bambu Lab account credentials (for Studio login).
- The printer's **LAN access code**, shown on the printer's own screen in its
  LAN settings. Keep it private; it is a password for your printer.

---

## Step 1 — Install Flatpak and Bambu Studio

```bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.bambulab.BambuStudio
```

Launch it once to create its config directories:

```bash
flatpak run com.bambulab.BambuStudio
```

If you hit the plugin-download loop at login, that is expected at this
stage — Step 2 cures it.

## Step 2 — Replace the network plugin with open-bamboo-networking

1. Download the Linux aarch64 archive for the current stable release —
   `obn-linux-aarch64.tar.gz` — from the project's GitHub Releases
   (v2.4.1 used here; it lists Bambu Studio 02.09.02.xx as a supported ABI).
2. Extract it and run its bundled installer:

   ```bash
   tar xf obn-linux-aarch64.tar.gz
   cd obn-linux-aarch64
   chmod +x install.sh && ./install.sh
   ```

   You run one command — **the installer does everything else
   automatically.**

   *You do not need to install anything on the following list yourself —
   this is what the installer does and installs for you:*

   - Detects the Flatpak installation of Bambu Studio.
   - Matches the plugin ABI to your Studio version.
   - Installs `libbambu_networking.so` into the Flatpak plugin folder
     (`~/.var/app/com.bambulab.BambuStudio/config/BambuStudio/plugins/`).
   - Installs `libBambuSource.so` into the same folder.
   - Installs `liblive555.so` into the same folder.
   - Installs the plugin manifest (`ota/plugins/network_plugins.json`).
   - Patches `BambuStudio.conf` so Studio stops trying to replace the
     plugin (`installed_networking = "0"`, `update_network_plugin = false`).
   - Saves a backup of the original config (`BambuStudio.conf.obn-bak`).

   *Tip: snapshot or copy the stock plugin folder first if you want a
   one-step rollback.*
3. Verify the installed plugin is really ARM:

   ```bash
   file ~/.var/app/com.bambulab.BambuStudio/config/BambuStudio/plugins/libbambu_networking.so
   ```

   Expected output contains: `ELF 64-bit LSB shared object, ARM aarch64`.

## Step 3 — Plugin configuration (one line that matters)

The plugin's settings live in
`~/.var/app/com.bambulab.BambuStudio/config/BambuStudio/obn.conf`.

It ships LAN-first, with `block_cloud = 1` (cloud contact limited to login,
preset sync, and binding). Our verified configuration sets:

```
block_cloud = 0
```

We set this during testing so the printer — while it was still cloud-bound —
reported live status to the Pi. With the printer in LAN Only mode (Step 4),
sending is local either way; the setting is documented here so this guide
reproduces the exact tested configuration.

## Step 4 — Put the printer in LAN Only + Developer Mode

On the printer's screen:

1. **Settings → LAN Only** → turn **LAN Only** on.
   *(The printer leaves Bambu Cloud at this point.)*
2. Under the LAN Only settings, turn **Developer Mode** on.
3. Read Bambu Lab's Developer Mode notice and confirm it. In substance it
   says: third-party software can now control the printer, Bambu Lab cannot
   oversee those actions, and you accept responsibility for them.
4. Note the **access code** displayed in the LAN settings — Studio may ask
   for it when connecting to the printer locally.

## Step 5 — Log in, slice, print

1. Launch Bambu Studio on the Pi and **log in** — no plugin prompt, no loop.
   Your account's printers appear in the Device tab.
2. Select the printer (it is now a local/LAN device). Enter the access code
   from Step 4 if asked.
3. Open or import a model, slice it on the Pi.
4. **Print plate → Send** — the file transfers over your LAN and the print
   starts. Verified working 2026-12-07 (see test configuration above).

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Endless "download network plugin" prompt at login | Bundled plugin is x86-64; you are on ARM | Step 2 — check the `file` output says `ARM aarch64` |
| Send dialog stalls at "Connecting to server" | Plugin is blocking cloud contact while the printer is cloud-bound | Set `block_cloud = 0` (Step 3), restart Studio |
| HMS 0500-0500-0001-0007 "MQTT Command verification failed" | Printer is cloud-bound, or Developer Mode is off | Step 4 — LAN Only **and** Developer Mode both on |
| Printer not visible in Studio | Different network segment, or not in LAN Only mode | Same LAN as the Pi; re-check Step 4; enter the access code manually |

## Honest limitations

- **No cloud while LAN Only is on** — per printer, reversible at any time.
- **Your own Studio presets** (custom process/filament profiles, custom
  start/end G-code) live in your account and on your other machines; account
  sync covers some of it, but treat preset migration as a separate, manual
  step. The verified test sliced with a downloaded project's embedded
  settings.
- **Firmware and Studio updates** may change any of this. The plugin installer
  matches ABI versions; after a major Studio update, re-run the current
  plugin release's installer.

---

## Will this work on other Bambu printers?

**Verified:** Bambu Lab X2D only. That is the printer this setup was built
and proven on.

**Should work:** any other Bambu Lab printer that offers **LAN Only mode
with a Developer Mode toggle** in its LAN settings. That covers the current
line-up on current firmware — the H2 series, P2S, X2D, and the X, P, and A
series on the firmware versions that introduced Developer Mode (Bambu Lab
rolled the authorization system and Developer Mode out across its range
during 2025). Nothing on the computer side is model-specific: the plugin
speaks the same protocol to every model, and the printer-side requirement
is only those two settings.

**The honest asterisk:** "should" is not "did." Only the X2D has been
through this exact procedure. Small per-model quirks exist — the plugin's
own configuration file, for example, carries optional workarounds for the
file browser and storage reporting on a few A-series and P-series models —
so on another model a step may need a small adjustment. The self-test is
simple: if your printer's LAN settings show a Developer Mode toggle, this
guide applies to it. If they don't, update the printer's firmware first.
Reports from other models are welcome wherever this guide is posted.

---

## Credits — this setup stands on other people's work

Every component below was obtained from its official source and used
unmodified. If this guide helps you, the credit — and any support — belongs
to them.

- **Bambu Lab** — Bambu Studio (open source, AGPL-3.0, descended from
  PrusaSlicer/Slic3r), the printer firmware, the LAN Only and Developer Mode
  features, and the official third-party integration documentation this
  setup relies on.
  - Bambu Studio 2.9.2 release: https://github.com/bambulab/BambuStudio/releases/tag/v02.09.02.62
  - Official download page: https://bambulab.com/en-us/download/studio
  - Third-party integration & Developer Mode (official wiki): https://wiki.bambulab.com/en/software/third-party-integration
- **@hadess and the Flathub community** — the Flathub build of Bambu Studio,
  including the aarch64 package that makes Step 1 possible. (Bambu Lab's own
  release notes credit @hadess for maintaining it.) The one defect found in
  that package — the x86-64 plugin bundled in the aarch64 build — is reported
  here in the open, in the hope it can be fixed upstream.
  - Bambu Studio on Flathub: https://flathub.org/en/apps/com.bambulab.BambuStudio
- **Alexey "ClusterM"** — [open-bamboo-networking](https://github.com/clusterm/open-bamboo-networking/blob/HEAD/README.md),
  the open-source drop-in replacement for Bambu Studio's proprietary network
  plugin: same ABI, same filename, same install location, built for Linux
  aarch64 among other platforms. Per the project's README it was built
  entirely through the author's own enthusiasm and investment — if it helps
  you, consider supporting the project as its README suggests.
  - Releases: via the project's GitHub page above (v2.4.1 used here).
- **The projects open-bamboo-networking builds on**, per its own
  documentation and acknowledgements: **OpenBambuAPI**, **bambulab_api**,
  and **ha-bambulab** — the community reverse-engineering and protocol work
  that made an open plugin possible.
- **The Flatpak project and Flathub** — the packaging and distribution
  technology used in Step 1.

*Documentation-only guide: it describes configuration of the author's own
computer and printer. It does not modify printer firmware, does not extract
or use any vendor signing keys, and does not circumvent the printer's
authorization system — Developer Mode is the manufacturer's own setting,
enabled on the printer's own screen.*

---

*A note on sources: these are the cited sources I used. I do not confirm
that any of them is the original source of the information — this is simply
where I got them. I am not taking credit for any of these people's work.
The one credit I do take is for getting them all together in one place.*
