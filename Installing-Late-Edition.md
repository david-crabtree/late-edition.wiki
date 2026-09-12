# Installing Late Edition

**[Get the latest release](https://github.com/david-crabtree/late-edition/releases/latest)**

| Platform | File |
| --- | --- |
| **Windows** | `Late-Edition-<version>-Setup-x64.exe`, or the portable `.exe` if you would rather not install |
| **macOS, Apple Silicon** | `Late-Edition-<version>-arm64.dmg` |
| **macOS, Intel** | `Late-Edition-<version>-x64.dmg` |
| **Linux** | The `.AppImage`, or the `.deb` |

## Nothing is code-signed

Free code-signing programmes require an OSI-approved open source licence. Late Edition is
Apache 2.0 **with the Commons Clause**, which is source-available rather than open source,
so it does not qualify. Paid certificates cost more per year than this project costs to run.
So the builds are unsigned, and here is exactly what that looks like.

### Windows

A blue panel: *"Windows protected your PC"*. Click **More info**, then **Run anyway**.

On Windows 11 with **Smart App Control** enabled, the app may be blocked outright rather
than warned about, with no "run anyway" offered. Smart App Control cannot be re-enabled
without reinstalling Windows, so do not turn it off on our account. Build from source
instead.

### macOS

The first launch is refused: *"Apple cannot check it for malicious software."*

The builds are ad-hoc signed, which is what stops an Apple Silicon Mac calling the app
*damaged* outright, but they are not notarised. One line in Terminal clears it permanently:

```
xattr -cr "/Applications/Late Edition.app"
```

Without a terminal: **System Settings → Privacy & Security**, scroll down, and press
**Open Anyway**. That button appears for about an hour after you try to open the app.

**Control-clicking the app and choosing Open no longer works.** Apple removed that in
macOS Sequoia. Most instructions you will find online, including for other apps, still tell
you to do it.

### Linux

```
chmod +x Late-Edition-<version>-x86_64.AppImage
./Late-Edition-<version>-x86_64.AppImage
```

Or install the `.deb` with your package manager.

## Check what you downloaded

`SHA256SUMS.txt` is attached to every release. Since nothing is signed, that checksum is the
only way to tell a real download from a tampered one.

macOS and Linux:

```
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

Windows PowerShell:

```
Get-FileHash .\Late-Edition-0.1.0-Setup-x64.exe -Algorithm SHA256
```

Then compare that hash against the line in `SHA256SUMS.txt`.

## Updates

Late Edition asks GitHub what the latest release tag is, once a day. That is the only server
it contacts on its own behalf, and the request carries no account, no identifier and nothing
that says who asked.

- **Windows and Linux** download the update in the background, then ask before installing.
- **macOS is told and never updated.** An unsigned auto-install fails partway and leaves a
  broken app behind, so that platform gets a line and a link to the release page instead.

Nothing ever restarts itself. You can turn the whole thing off, including the check, with
`updates.enabled` in `le-config.json`. See [Privacy](Privacy).

## What has actually been opened by a person

| | |
| --- | --- |
| **Windows** | Yes, both the installer and the portable build |
| **macOS** | Yes, on an M1 |
| **Linux** | Built by the same pipeline, **not yet opened by anyone**. If you run one, please say so. |

## Then what

Nothing works until an agent is wired up. Go to
**[Setting up an agent](Setting-up-an-agent)**.
