![Argentum Wallet exchange guide](assets/argentum-wallet-guide-article-banner.png)

# How to Exchange ARG Inside Argentum Wallet for BTC or USDT

Swap ARG for Bitcoin or Tether with the result under your own keys.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release with the in-wallet exchange.

Argentum Wallet has an in-wallet exchange for ARG against Bitcoin (BTC) and Tether (USDT). Open the exchange view, pick the pair, enter the ARG amount, read the amounts shown and confirm. The result settles into your own wallet file, with no exchange account and no deposit address.

<!-- ARTICLE-BODY-BEGIN -->

## Which pairs the wallet supports

The exchange view lists Bitcoin (BTC) and Tether (USDT) as the coins you can trade against ARG. No other pair is offered inside the wallet.

## Sync before you exchange

A wallet behind the network cannot show the balance you want to exchange; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains the wait.

## Exchange ARG step by step

1. Open the exchange view in the wallet.
2. Choose the pair you want to trade: ARG to BTC or ARG to USDT.
3. Enter the amount of ARG to exchange.
4. Read the pair, the amount you send and the amount you should receive.
5. Confirm the exchange and wait for the new balance to appear.

## How long the exchange takes

The result arrives in your wallet balance after the exchange is confirmed. A wallet still syncing shows the new balance only after it validates the block that contains it.

## When the exchange does not arrive

First check that your wallet has finished syncing, because a wallet behind the network cannot show coins received in newer blocks. Then confirm the pair and the amount you submitted. If both are right, the transaction may be waiting for the next block, which can take longer than the 45-second target during a stall.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-exchange.md">Argentum Wallet vs exchange accounts comparison</a> explains why the result stays under your keys.

To send ARG to an outside exchange instead, the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-deposit.md">sending ARG to an exchange guide</a> covers the deposit steps.

No site needs your passphrase or wallet file for an exchange; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">Argentum Wallet safety rules</a> cover the secrets to refuse.

The in-wallet exchange ships in the current release; get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the current Argentum Wallet build</a> page.

## FAQ

### Can I exchange ARG for a coin other than BTC or USDT?

The in-wallet exchange lists Bitcoin (BTC) and Tether (USDT) against ARG. For another asset, you would move through an outside exchange.

### Is the exchange available before the wallet syncs?

The exchange view opens, but a node behind the network cannot show the balance you want to exchange. Let the first sync reach the tip first.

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

- [Argentum Wallet vs exchange accounts](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-vs-exchange.md)
- [sending ARG to an exchange](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-deposit.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
- [Argentum Wallet safety rules](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md)
- [download the current Argentum Wallet build](https://github.com/argentumcoin/argentum-wallet/releases/latest)
