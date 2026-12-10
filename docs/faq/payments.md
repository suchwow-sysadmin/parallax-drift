# Payments & Tipping

How money moves on Parallax Drift — and why it moves through Ethereum L1, not us.

[Overview](/faq) · [Content Policy](/faq/content-policy) · [Payments](/faq/payments) · [Flagging & Quorum](/faq/flagging)

## What can I pay for and get paid for on Parallax Drift?

Two flows today, with a third coming:

- **Tips:** direct ETH from any viewer to any creator.
- **On-chain attestations:** optional, paid anchoring of a Quorum verdict to Ethereum L1 for third-party-verifiable proof.
- **Verification API (coming):** planned agent-tier micropayments and developer-tier API subscriptions for access to the Quorum verification service. Not yet available.

## Why Ethereum L1 instead of an L2?

Layer 2 networks (Arbitrum, Optimism, Base) are run by sequencers that can be pressured by governments or corporations. Ethereum L1 has no operator — it is the most censorship-resistant settlement layer available.

At current gas prices, L1 transactions cost fractions of a cent. The censorship-resistance benefit massively outweighs the negligible cost difference for the volumes a tipping site sees.

## How does tipping work, mechanically?

When you tip a creator, your wallet builds and signs a normal Ethereum transaction sending ETH directly to the creator's wallet address. We do not custody the funds. We do not take a cut. There is no intermediary contract for tips.

Once the transaction is mined, our service verifies it against the chain (correct sender, correct recipient, correct amount, correct chain) and records the tip in the creator's public stats. If the on-chain verification fails, the tip is not displayed — but your funds are safe because they went directly to the creator, not to us.

## Does Parallax Drift take a platform cut?

**Tips: no platform cut.** The transaction is wallet-to-wallet. The only cost is Ethereum network gas, which goes to validators, not to us.

**Verification API (coming):** the planned model is to charge for API calls (per-query micropayments and per-month subscriptions) to fund the Quorum infrastructure — no ad revenue, no data sales. It is not live yet.

## Are there transaction fees? What about gas?

Every Ethereum transaction pays gas to the validators who include it in a block. Gas is paid by the sender's wallet, not by the platform. At current Ethereum L1 gas prices a simple ETH transfer typically costs well under one US cent.

Gas is what makes the network public, neutral, and resistant to shutdown. It is not a fee we charge — we have no way to charge it ourselves. The network charges it directly.

## What payment methods are supported?

ETH on Ethereum mainnet for all on-chain flows (tips, attestations, micropayments).

The planned developer-tier API subscription will accept fiat via Stripe. That fiat surface is coming, not live yet — and it will be opt-in, only for customers who want predictable monthly billing.

We do not accept credit cards anywhere on the consumer-facing site. We do not custody your funds. When Stripe billing ships, the only personal data Stripe will see is what you choose to give Stripe directly.

## Can I pay anonymously?

Tips and on-chain interactions are pseudonymous: tied to a wallet address, not to a real-world identity. Whether your wallet is identifiable is up to how you funded it.

The planned API subscription via Stripe will be the one place where Stripe's KYC applies. If your threat model requires no fiat trail, the per-query micropayment tier (also coming) is fully on-chain, and tips today are already fully on-chain.

## How do creator earnings get reported for taxes?

We do not issue tax forms. We do not track creator earnings beyond what is necessary to display public stats. We do not have your real name, address, or tax ID — by design.

The Ethereum blockchain is a complete public record of every tip you have received. Standard crypto tax tools (Koinly, CoinTracker, etc.) can ingest your wallet address and produce the records your local tax authority requires.

Tax reporting is your responsibility, the same way it is for any freelancer paid in any currency.

## What happens if a transaction fails or is reorged out?

A failed transaction never debited your wallet (gas may have been spent). Try again.

A reorg-dropped transaction is rare on Ethereum L1 but possible at very shallow confirmation depth. We wait for sufficient confirmations before recording a tip on a creator's public stats. If a transaction is dropped after we've recorded it, the stat is retroactively corrected the next time the chain is reconciled.

## Where do I learn more about wallets, signing, and getting started?

New to all of this? [The wallet onboarding page](/onboarding/wallet) explains what a wallet is, how to install Rainbow, Zerion, or Phantom, what signing means, and what is and is not safe — in plain language.

Question not answered here?

Email us at [parallax.drift@protonmail.com](mailto:parallax.drift@protonmail.com)
