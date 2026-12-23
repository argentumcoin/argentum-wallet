![Argentum Wallet vs exchange accounts guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet vs Exchange Accounts: Custody Compared

Who holds the keys, what each route costs you and how to choose.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; the client is open source under the MIT license.

An exchange account holds your ARG under its keys, so your balance depends on its decisions. Argentum Wallet keeps the keys in wallet.dat on your computer and shows a balance from a chain it validated locally. The wallet also has an in-wallet exchange for BTC and USDT that stays under your keys.

<!-- ARTICLE-BODY-BEGIN -->

## Who holds the keys

| | Argentum Wallet | Exchange account |
| --- | --- | --- |
| Keys | wallet.dat on your computer | Held by the exchange |
| Balance source | chain validated locally | exchange records |
| Recovery | your backup only | account recovery by the exchange |
| Withdrawals | not applicable | depend on the exchange |

Coins on an exchange sit under that exchange's keys. If it pauses withdrawals, drops the listing or closes, your balance depends on its decisions.

## The in-wallet exchange

The wallet has an exchange for ARG against BTC and USDT; the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md">in-wallet ARG exchange guide</a> covers the steps.

An exchange carried out inside the wallet keeps the result in your own wallet file, so there is no deposit address to mistype and no withdrawal queue. The trade-off is the usual one: you are responsible for the backup.

## When an outside exchange is the right route

If you need a specific exchange, the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-deposit.md">sending ARG to an exchange guide</a> covers the network check and a test amount.

## The custody rule that comes with self-custody

No helper or site needs your secrets; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">Argentum Wallet safety rules</a> cover the refusals.

The wallet is free and open source under the MIT license; get the current desktop release from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the current Argentum Wallet build</a> page.

## FAQ

### Is an in-wallet ARG exchange better than an exchange account?

For holding the result yourself, the in-wallet exchange keeps the coins under your keys. For trading on a specific exchange, an exchange account remains the route, with its custody trade-off.

### Can I use both?

Yes. Exchange inside the wallet for a direct swap, and send ARG to an exchange only when you want to trade there.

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
- [sending ARG to an exchange](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-deposit.md)
- [Argentum Wallet safety rules](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md)
- [download the current Argentum Wallet build](https://github.com/argentumcoin/argentum-wallet/releases/latest)
