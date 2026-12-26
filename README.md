# helma

A local cockpit for coding agents, for Macs with Apple Silicon (macOS 12 or later).

## Install

1. Download the newest `helma-<version>-arm64.dmg` from [Releases](https://github.com/helma-ade/helma-electron-releases/releases).
2. Open it and drag **helma** to **Applications**.
3. helma is not signed with an Apple certificate yet, so macOS blocks the first launch. Run this once in Terminal:

   ```bash
   xattr -cr /Applications/helma.app
   ```

4. Open helma. To use Claude, go to **Config > Engines > Claude** and press **Install Claude** if it is not on your Mac.

helma updates itself. To check now, use **helma > Check for Updates…**.
