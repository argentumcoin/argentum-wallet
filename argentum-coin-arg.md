![Argentum coin ARG guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Coin (ARG): Proof-of-Work Chain Since 2013

The asset behind the wallet: launch, mining design and what ARG is not.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current desktop wallet for the ARG chain.

Argentum (ticker ARG) is a proof-of-work cryptocurrency launched in June 2013. It has no smart-contract layer and is not a token on another chain. Blocks target 45 seconds with difficulty retargeted across six slots, and six algorithms can find the next block.

<!-- ARTICLE-BODY-BEGIN -->

## Launch and proof-of-work design

Argentum launched in June 2013 with six mining algorithms and a codebase derived from Bitcoin and forked from Myriadcoin's multi-algorithm design. Blocks target 45 seconds with difficulty retargeted across six slots. The chain has produced blocks without a break since the June 2013 launch.

## What ARG is not

ARG is not a token on another chain: it lives on its own proof-of-work chain, so there is no contract address to check. There is no smart-contract layer.

The name is also used for the metal silver and for other products; the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-silver.md">Argentum Wallet vs silver explanation</a> separates them.

## Mining and block timing

Six algorithms (Scrypt, SHA-256d, Lyra2REv2, Myriad-Groestl, Argon2d and Yescrypt) share the same target; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md">Argentum network mining algorithms</a> explain how they compete.

## The wallet for the chain

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md">what Argentum Wallet is guide</a> covers the desktop client that validates the ARG chain locally.

There is no project block explorer; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md">Argentum Wallet block explorer alternatives</a> explain how to read height from your node.

The desktop wallet for the ARG chain is the current release; get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### What ticker identifies Argentum?

ARG. The ticker identifies the cryptocurrency, which is not the metal silver and not a token issued on another chain.

### How old is the Argentum chain?

The chain started in June 2013 and never stopped producing blocks, including the years when the desktop client published no releases.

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

- [what Argentum Wallet is](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md)
- [six Argentum mining algorithms](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md)
- [Argentum Wallet vs silver](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-silver.md)
- [Argentum Wallet block explorer alternatives](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
