# Everyfile

Everyfile finds any file on your Mac by name, instantly, as you type. It is a native macOS app plus the `ef` command for Terminal, both searching the same index.

**Status:** release candidate. Free to use, closed source (see [LICENSE](LICENSE)). Requires macOS 14 or later, on Apple silicon or Intel.

**Privacy:** Everyfile builds its index on your Mac, never reads file contents, sends nothing anywhere and makes no network request. "Check for Updates…" only opens this repository's Releases page in your browser.

## Download and verify

1. Download `Everyfile-<version>.dmg` from [Releases](https://github.com/everyfile-finder/everyfile-releases/releases).
2. Check the download against the SHA-256 published with the release:

   ```bash
   shasum -a 256 ~/Downloads/Everyfile-1.0.0-rc.1.dmg
   ```

   The 64-character value must equal the one in the release notes and in the `.sha256` file beside the `.dmg`.

## Install

1. Open the `.dmg` and drag **Everyfile** onto **Applications**. (Without administrator rights, drag it into an `Applications` folder in your home folder instead; both work.)
2. Everyfile is signed, but not notarized by Apple, so macOS blocks the first launch. Open it once anyway:
   1. Open Everyfile. macOS says it was not opened. Click **Done**.
   2. Open **System Settings → Privacy & Security**. Near the bottom, next to the message that Everyfile was blocked, click **Open Anyway** and confirm with your password or Touch ID.
   3. In the dialog that follows, click **Open Anyway** again.

   You do this once per installed version. Do not turn Gatekeeper off; it is not needed.

## Full Disk Access

On first launch Everyfile asks for Full Disk Access, so it can see file names in every folder, including Mail, Messages and other protected places. Click **Open Privacy Settings…**, switch Everyfile on under **Privacy & Security → Full Disk Access**, and Everyfile continues by itself (or offers to relaunch). It reads names and metadata only, never file contents. You can also continue without access; protected folders are then left out of the results.

## Updates

Choose **Everyfile → Check for Updates…** to open the Releases page. To update, download the new `.dmg`, quit Everyfile and replace the app in Applications. Full Disk Access stays granted across updates; macOS may ask you to confirm **Open Anyway** once for the new version.

## `ef` in Terminal

`ef` ships inside the app. Link it into a folder on your `PATH` once; the link keeps working when you update the app:

```bash
sudo mkdir -p /usr/local/bin
sudo ln -sf /Applications/Everyfile.app/Contents/Helpers/ef /usr/local/bin/ef
```

Without administrator rights, use a folder in your home that is on your `PATH`:

```bash
mkdir -p ~/.local/bin && ln -sf /Applications/Everyfile.app/Contents/Helpers/ef ~/.local/bin/ef
```

Then `ef rapor` lists every file whose name matches, and `ef --help` shows the rest. Open Everyfile once first, so an index exists.

## Licence

Everyfile is freeware: free to use and to pass on unmodified, without warranty. All rights reserved. The full text is in [LICENSE](LICENSE).

## Problems

Report them in this repository's [Issues](https://github.com/everyfile-finder/everyfile-releases/issues). Please include your macOS version and Everyfile's version (**Everyfile → About Everyfile**).
