![Argentum Wallet official download guide](assets/argentum-wallet-guide-article-banner.png)

# Where to Download Argentum Wallet Safely

Confirm the official release file and its SHA-256 before you run it.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, published on 17 December 2026.

Download Argentum Wallet only from the official release page of the argentumcoin account on GitHub. Each release lists the file names and SHA-256 checksums for the Windows EXE, macOS DMG and Linux ZIP. Compare the checksum of your file with the published value before you run it.

<!-- ARTICLE-BODY-BEGIN -->

## The one official source

The release page is the only place to get the desktop packages. Get the files from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download page for the current Argentum Wallet release</a>, which lists v4.14.6 for Windows, macOS and Linux.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md">Argentum Wallet release history</a> shows which version is current and when each dated release shipped.

## Match the file name to the release

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md">download guide for each desktop</a> lists the three file names and sizes.

| Desktop | File |
| --- | --- |
| Windows | argentum-wallet-v4.14.6-win-setup.exe |
| macOS | argentum-wallet-v4.14.6-macos.dmg |
| Linux | argentum-wallet-v4.14.6-linux.zip |

## Check the SHA-256 checksum

Each release lists a SHA-256 value for every file. After the download finishes, compute the SHA-256 of your file and compare it character by character with the published value. A match confirms the file is the published package; a mismatch means download it again from the release page.

## After the check

Once the checksum matches, follow the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">verified Argentum Wallet install steps</a> for your desktop.

No download or helper needs your recovery phrase, private key, wallet.dat or passphrase; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">Argentum Wallet safety rules</a> list the refusals.

## FAQ

### How do I check the Argentum Wallet download is the right file?

Confirm the file name matches the release list for your desktop, then compare its SHA-256 with the value on the release page. Both checks belong to the same release.

### What if the checksum does not match?

Download the file again from the release page and repeat the check. Do not run a file whose checksum differs from the published value.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [download Argentum Wallet for each desktop](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md)
- [install Argentum Wallet on each desktop](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md)
- [Argentum Wallet safety rules](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md)
- [Argentum Wallet release history](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
