![Argentum Wallet exchange deposit guide](assets/argentum-wallet-guide-article-banner.png)

# Sending ARG to an Exchange from Argentum Wallet

Check the network, test a small amount and read a pending deposit.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release for sending ARG.

Send ARG to an outside exchange by copying the deposit address from the exchange's own site, checking the first and last characters, choosing the Argentum (ARG) network and sending a small test amount first. A deposit can show pending while the exchange waits for confirmations.

<!-- ARTICLE-BODY-BEGIN -->

## Copy the deposit address from the exchange

1. Copy the ARG deposit address from the exchange's own site, never from a chat message.
2. Check the first and last characters after pasting.
3. Choose the Argentum (ARG) network for the deposit.
4. Send a small test amount before the full one.

Check that your wallet is at the chain tip before you send; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains the height.

## Choose the ARG network

Choose the Argentum (ARG) network for an ARG deposit. A different network can lose the coins, and ARG is not a token on another chain.

## Sync the wallet before you send

A wallet behind the network cannot show the coins it holds; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains the wait before a deposit.

## Why the deposit shows pending

The exchange decides how many confirmations it waits for before the balance appears, so a deposit can show as pending for a while even after the network accepted it. Argentum targets a 45-second block, and a stall can stretch that wait to hours.

## The in-wallet alternative

To avoid a deposit address entirely, the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md">in-wallet ARG exchange guide</a> covers swapping ARG inside the wallet.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-exchange.md">Argentum Wallet vs exchange accounts comparison</a> explains the custody difference between the two routes.

Use the current release for the send; get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the current Argentum Wallet build</a> page.

## FAQ

### What network do I choose for an ARG exchange deposit?

Choose Argentum (ARG). A different network can lose the coins, and a listing with a different ticker or none is a different asset.

### How long can an exchange deposit stay pending?

The exchange sets the number of confirmations it waits for. A slower block gap stretches the wait, so a pending status for a while is normal.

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

- [in-wallet ARG exchange guide](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md)
- [Argentum Wallet vs exchange accounts](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-exchange.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
- [Argentum Wallet block height guide](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md)
- [download the current Argentum Wallet build](https://github.com/argentumcoin/argentum-wallet/releases/latest)
