![Argentum Wallet desktop client](assets/argentum-wallet-desktop-client-app-banner.png)

# Argentum Wallet desktop client for the ARG chain

Official desktop wallet for Argentum (ARG) with local chain validation and self-custody keys.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) | `d9102148316e881b74f51bffc10fc3a6be7825185a17a62660403f7123acdf3a` |
| [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) | `e35d25a1eec5e599436e41afa9bff2479179ce994f6ddb28e3b937606770a67a` |
| [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) | `844c307a507f38ce7495ca4d00ac888294a07997d86a7ce6de19088e0c03a60f` |
<!-- SHA256-END -->


> Download the current v4.14.6 package for Windows, macOS or Linux, then check its SHA-256 checksum before you install.

## What the Argentum Wallet desktop client solves

Argentum Wallet is the official desktop client for Argentum (ARG), a proof-of-work cryptocurrency that launched in June 2013 and has produced blocks continuously since then. The client downloads the chain to your computer and checks every block against the consensus rules before it shows a balance, so the number you see comes from your own copy of the ledger instead of a server run by someone else.

Keys live in wallet.dat inside the data folder on your computer. The wallet holds, sends and receives ARG, encrypts the wallet file with a passphrase, and keeps the result of every operation in a file you control. The same window carries an exchange view for ARG against Bitcoin (BTC) and Tether (USDT), and the software is open source under the MIT license. Packages exist for Windows, macOS and Linux, the chain targets a 45-second block across six mining algorithms, and there is no mobile app and no light client.

## Main tasks and guides by need

### Learn the wallet and the coin.

Start with the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md">guide to what Argentum Wallet is</a>, which explains local validation, self-custody and the three desktop packages in plain terms. The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-coin-arg.md">history of the Argentum coin</a> covers the chain since 2013, the six proof-of-work algorithms and the 45-second block target. If the name sounds familiar from another field, the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-silver.md">comparison of Argentum Wallet and silver</a> separates the cryptocurrency from the metal and from unrelated products that share the name.

### Download, install and update

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">official Argentum Wallet download page guide</a> shows how to confirm that a file comes from this release, and the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md">download guide for Windows, macOS and Linux</a> explains which package matches each desktop. After installation, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md">setup checklist</a> lists the checks to finish before you fund an address. When a new version ships, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md">update guide</a> shows how to upgrade and keep the existing wallet data.

### Sync and network health

A first launch validates the whole chain, and the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time guide</a> explains the hours required and how progress is shown. If the client stops moving, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md">not syncing fix</a> walks through peer count, block height and client version in order. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">argentum.conf guide</a> covers where the settings file lives and how addnode lines add peers.

### Backups, restore and safety

Self-custody starts with a copy of wallet.dat, and the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">backup guide</a> shows how to take one safely. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md">restore guide</a> puts that copy back into service on the same machine or a new one. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md">passphrase guide</a> explains wallet encryption, and the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">safety rules</a> list the secrets no helper ever needs.

### Exchange, selling and deposits

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md">guide to exchanging ARG in the wallet</a> explains the built-in exchange view for BTC and USDT. The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-deposit.md">guide to sending ARG to an exchange</a> covers deposits to an outside account, and the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-exchange.md">comparison of the wallet and an exchange account</a> sets out the custody difference.

### Review the product first

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-review.md">Argentum Wallet review</a> gives features, limits and fit in one place.

## Common problems and quick fixes

The first fix for almost any sync or send problem is the current v4.14.6 release from the download block above.

| Symptom | Fix |
| --- | --- |
| The client shows zero peers | Install the current v4.14.6 release first, then add peers with addnode lines in argentum.conf. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md">zero peers fix</a> has the full order. |
| Peers are connected but block height does not move | Check the client version and the chain tip with the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers but no blocks steps</a>. |
| Sync stops for a long stretch | Read the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">stuck sync guide</a> to tell a network pause from a local fault. |
| An old client will not send ARG | Move to the current release; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">old client explanation</a> says why builds from before version 4 stop transacting. |
| A restored wallet shows a zero balance | Let the node reach the chain tip and confirm the file name; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-zero-balance-restore.md">zero balance after restore checklist</a> covers the rest. |

## Questions people ask

### Is there an Argentum Wallet mobile app?

No. Argentum Wallet is a desktop client for Windows, macOS and Linux, and there is no Android or iOS app and no light client. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-mobile-app.md">mobile app answer</a> explains which desktop package covers each device.

### Can a seed phrase restore an old Argentum wallet?

Wallets created before the 2016 BIP32 change use an older seed format that later builds cannot restore from a phrase. wallet.dat is the backup that works, as the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md">seed phrase explanation</a> sets out.

### Where does Argentum Wallet keep keys?

In wallet.dat inside the data folder: %appdata%\Argentum on Windows and ~/.argentum/ on Linux, with the configured directory on macOS. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">data folder guide</a> lists the paths.

### Does the wallet need a hosted block explorer?

No. The status bar reports the validated block height and the peer count from your own node, as the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md">block explorer explainer</a> describes.

## How to install Argentum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe">argentum-wallet-v4.14.6-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d9102148316e881b74f51bffc10fc3a6be7825185a17a62660403f7123acdf3a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg">argentum-wallet-v4.14.6-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `e35d25a1eec5e599436e41afa9bff2479179ce994f6ddb28e3b937606770a67a`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip && unzip -o app.zip && chmod +x Argentum-Qt && ./Argentum-Qt
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip">argentum-wallet-v4.14.6-linux.zip</a>.
2. Extract the archive.
3. Run `Argentum-Qt`.

Check the download: run the command below and compare the result with `844c307a507f38ce7495ca4d00ac888294a07997d86a7ce6de19088e0c03a60f`.

```bash
sha256sum app.zip
```


## About and license

Argentum Wallet is the official desktop client for the Argentum (ARG) proof-of-work network, published by the argentumcoin account on GitHub. Download packages for the current release from the release page, keep wallet.dat backed up, and verify each download with its SHA-256 checksum. The project is released under the MIT license; read the LICENSE file in this repository for the full terms.
