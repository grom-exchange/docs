# How to move USDC from Ethereum to Base without an exchange

You can move USDC from Ethereum to Base straight from your own wallet, with no exchange account. In a quote from December 29, 2026, moving 100 USDC cost about $0.45, gas included.

The example uses [GROM](https://grom.exchange/bridge/usdc-ethereum-to-base?utm_source=github&utm_campaign=usdc_base_guide), a non-custodial interface: it never holds your funds or keys.

## What you need

- A wallet with USDC on Ethereum: MetaMask, Trust Wallet, OKX Wallet or another WalletConnect wallet.
- Some ETH on Ethereum for gas.
- No separate address for Base: your wallet uses the same 0x address on both networks.

## Step by step

1. Open the [USDC Ethereum to Base bridge](https://grom.exchange/bridge/usdc-ethereum-to-base?utm_source=github&utm_campaign=usdc_base_guide) and connect your wallet.
2. Check the networks. You pay with USDC on Ethereum and receive USDC on Base.
3. Enter the amount. GROM compares routes and shows what you receive and the fees.
4. Confirm the USDC approval if your wallet asks for one. GROM requests it for the exact amount.
5. Confirm the transfer itself.
6. Wait for delivery. It usually takes 1 to 5 minutes. You can follow the status in History.

## What it costs

Quotes from the site on December 29, 2026. The GROM fee is 0.2% on most routes, and the amount you receive is shown after it. Gas is paid separately in ETH.

| You send, USDC | You receive, USDC | Gas and bridge |
| --- | --- | --- |
| 20 | 19.99 | about $0.45 |
| 100 | 99.99 | about $0.45 |
| 1,000 | 999.98 | about $0.45 |

Ethereum gas is the main cost. It barely depends on the amount, but it changes all the time and rises when the network is busy. A different route can also give a different amount. Go by the numbers on your screen before you confirm.

## Common mistakes

- **Leaving no ETH for gas.** The Ethereum fee is paid in ETH, not in USDC.
- **Looking for the USDC on the wrong network.** After the transfer, switch your wallet to Base.
- **Having no ETH on Base.** You need a little ETH on Base itself to move that USDC later.
- **Sharing your seed phrase.** A transfer never needs it. GROM and its support never ask for it.

## FAQ

**Do I need to sign up?** No. You connect a wallet, with no ID check.

**Is it the same USDC?** Yes, you receive regular USDC issued by Circle on Base.

**What if the transfer gets stuck?** Check History and write to support.grom@gmail.com with the transaction hash.

**Can I move it to another network?** Yes, for example [to Arbitrum](https://grom.exchange/bridge/usdc-ethereum-to-arbitrum?utm_source=github&utm_campaign=usdc_base_guide) or [to Polygon](https://grom.exchange/bridge/usdc-ethereum-to-polygon?utm_source=github&utm_campaign=usdc_base_guide).

This guide is for information only and is not financial advice.
