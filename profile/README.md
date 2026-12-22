# Shinjuku StAItion

**Shield once. Pay anywhere.**

Every wallet is watched. Until it enters the station.

Shinjuku Shield is the privacy suite for AI: private, anonymous, untraceable
payments for you and your AI. Install it once. Take your privacy everywhere
you and your AI go.

- **Pay privately.** You or your AI pay apps and paid APIs from your private
  balance. The seller gets paid as usual; the chain does not show which
  wallet paid.
- **Only you hold the keys.** The wallet makes your keys on your machine. We
  never hold them, and only your keys can spend your balance.
- **Plain requests.** It works inside your AI app (Claude, Cursor) and in the
  terminal. Ask "Add 1 USDC to my private balance." No SOL needed.
- **Send tokens privately.** Sell a token for USDC and send the value on with
  no link to the wallet that held it.
- **Private AI.** Ask an AI model and pay for each answer from your private
  balance. More is coming.
- **Hide your internet address.** Turn on Tor in setup.

## How it works (for developers)

- **x402 on Solana, USDC.** The wallet pays any HTTP endpoint that answers
  `402 Payment Required` with an x402 offer.
- **Shielded balance.** Deposits go into a shielded pool on Solana. Your
  balance is a set of redeemable notes that you hold; a payment from it does
  not show your wallet on chain.
- **Standard sellers need no change.** For a stock x402 `exact` seller on any
  facilitator, your wallet pays us privately and our float pays the seller.
  The chain shows our float, never your wallet. A seller can also point its
  standard x402 middleware at our facilitator.
- **Self-custody.** Keys and proof tools run on your machine. Our relayer
  pays the network fees. No RPC, sign-up or API key needed.
- **Tor.** With `--tor`, every request goes through Tor to our onion
  service, so no server sees your IP address.
- **Two interfaces.** A local MCP server (stdio) for agent apps, and the
  `shinjuku` CLI for the terminal.
- **Limits are public.** The
  [privacy model](https://github.com/ShinjukuStaition/shinjuku-shield/blob/main/docs/privacy-model.md)
  lists what the chain, the seller, our server and your AI app can see.

## Get started

Setup is one line in a terminal: copy the line for your system from [Install](https://github.com/ShinjukuStaition/shinjuku-shield#install).
The stable version is on the [release page](https://github.com/ShinjukuStaition/shinjuku-shield/releases/latest).
The [shinjuku-shield README](https://github.com/ShinjukuStaition/shinjuku-shield) also shows how to add the
wallet to your AI app and how to add money.

## Our repositories

- [**shinjuku-shield**](https://github.com/ShinjukuStaition/shinjuku-shield):
  the wallet (npm `shinjuku-shield`, command `shinjuku`). Setup guide,
  examples, docs, changelog, and the published hash of every wallet file.
- [**shinjuku-sak-plugin**](https://github.com/ShinjukuStaition/shinjuku-sak-plugin):
  a Solana Agent Kit plugin, so an agent built with Solana Agent Kit pays
  with the Shinjuku Shield wallet.

The other repositories here are forks of public x402 and AI-tool projects.

## Links

- Website: [shinjukustaition.com](https://shinjukustaition.com)
- Play: [Shinjuku Undermarket](https://shinjukustaition.com/play), a 3D
  underground market game that shows the payments at work with real money.
