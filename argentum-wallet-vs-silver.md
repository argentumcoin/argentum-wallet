![Argentum Wallet vs silver guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet vs Silver: Telling the Names Apart

The metal, the homeopathic preparation and the unrelated wallet company.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current desktop wallet for the ARG chain.

Argentum is the Latin word for silver, and the cryptocurrency is a separate asset with ticker ARG. Argentum Wallet is the desktop client for the ARG proof-of-work chain, launched in June 2013. It is not the silver metal, not a homeopathic preparation and not the wallet product sold by an unrelated company with the same name.

<!-- ARTICLE-BODY-BEGIN -->

## The metal silver

Most people searching Argentum want the metal: spot price, bullion, jewellery, investment. The cryptocurrency called Argentum is a different asset with ticker ARG, and the price of one has nothing to do with the other. This wallet does not track a metal price.

## The homeopathic preparation

Argentum is also sold as a homeopathic preparation under health and wellness listings. There is no connection of any kind between that product and this cryptocurrency, and nothing here is medical information.

## The unrelated wallet company

An unrelated company markets a wallet product under the same two-word name. Argentum Wallet here is the desktop client for the ARG chain: it validates that chain locally and holds keys in a local wallet file, which is a different product whatever the name.

To get this product's file, the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">official Argentum Wallet download check</a> covers name and checksum.

## How to tell them apart

Check which chain the product runs on. ARG identifies the cryptocurrency, a wallet for it syncs a chain that has run since 2013 and reports its own block height, and keys live in a local wallet file you back up yourself.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-coin-arg.md">Argentum coin ARG explainer</a> covers the asset's launch and proof-of-work design.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md">what Argentum Wallet is guide</a> covers the desktop client in one place.

Get the desktop wallet for the ARG chain from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page, which lists v4.14.6 for every desktop.

## FAQ

### Why is the name shared?

Argentum is Latin for silver, which is why the metal, a homeopathic preparation and an unrelated wallet company all use the word.

### Which ticker identifies the cryptocurrency?

ARG. ARG is the ticker of this proof-of-work chain and not a token issued on another chain.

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

- [Argentum coin ARG explainer](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-coin-arg.md)
- [what Argentum Wallet is](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md)
- [official Argentum Wallet download check](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
