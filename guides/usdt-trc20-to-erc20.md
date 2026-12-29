# How to swap USDT TRC20 to ERC20 from your own wallet

USDT TRC20 and USDT ERC20 are the same stablecoin on two networks: Tron and Ethereum. You can't send one straight to an address on the other network, so you need a swap. Here is how to do it from your own wallet, without an exchange account.

The example uses [GROM](https://grom.exchange/swap/usdt-trc20-to-erc20?utm_source=github&utm_campaign=trc20_guide), a non-custodial interface: it never holds your funds or keys.

## What you need

- A wallet with USDT on Tron, such as TronLink.
- Some TRX for the network fee. On December 29, 2026 the swap showed about 8.5 TRX, roughly $2.40.
- An Ethereum address to receive the USDT. It starts with 0x.
- You don't need ETH to receive. You will need it later to move that USDT.

## Step by step

1. Open the [USDT TRC20 to ERC20 swap](https://grom.exchange/swap/usdt-trc20-to-erc20?utm_source=github&utm_campaign=trc20_guide) and connect your Tron wallet.
2. Check the networks. You pay with USDT on Tron and receive USDT on Ethereum.
3. Enter the amount. GROM shows what you receive, the route and the network fee.
4. Compare the first and last characters of the receiving address.
5. Confirm the transfer in your wallet.
6. Wait for delivery. Swaps between networks usually take 1 to 5 minutes. You can follow the status in History.

## What it costs

Quotes from the site on December 29, 2026. The 0.2% GROM fee is already included in the amount received. The Tron network fee is paid separately in TRX.

| You send, USDT | You receive, USDT | Tron fee, TRX |
| --- | --- | --- |
| 10 | 9.71 | about 8.5 |
| 20 | 19.67 | about 8.5 |
| 100 | 99.31 | about 8.5 |
| 1,000 | 992.93 | about 8.5 |

The Tron fee barely changes with the amount, so swapping 10 USDT makes little sense: the fee alone is about a quarter of it. The minimum on this route was about 9 USDT. Rates and fees move, so go by the numbers on your screen before you confirm.

## Common mistakes

- **Sending USDT TRC20 directly to a 0x address.** These are different networks. Use a swap.
- **Running out of TRX.** The Tron fee is paid in TRX, not in USDT.
- **Skipping the address check.** With a new address, send a small amount first.
- **Sharing your seed phrase.** A swap never needs it. GROM and its support never ask for it.

## FAQ

**Do I need to sign up?** No. You connect a wallet, with no ID check.

**Can I swap back, from ERC20 to TRC20?** Yes, on the [reverse swap page](https://grom.exchange/swap/usdt-erc20-to-trc20?utm_source=github&utm_campaign=trc20_guide). The network fee there is paid in ETH.

**What if the swap fails?** The refund goes to your Tron address, minus fees. Check History and write to support.grom@gmail.com with the transaction hash.

**How is this different from an exchange?** With an exchange you deposit USDT first, then withdraw it on the other network. Here the funds stay in your wallet until you confirm the swap. If you already have an exchange account, compare its withdrawal fee: sometimes it is lower.

This guide is for information only and is not financial advice.
