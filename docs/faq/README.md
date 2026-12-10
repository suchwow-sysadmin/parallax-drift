# FAQ

How Parallax Drift works, and why it is built this way. Pick a topic above for the deep dives.

[Overview](/faq) · [Content Policy](/faq/content-policy) · [Payments](/faq/payments) · [Flagging & Quorum](/faq/flagging)

## What is Parallax Drift?

Parallax Drift is a decentralized, censorship-resistant media platform. We combine decentralized storage, AI-powered content verification, and crypto micropayments to create a platform that cannot be de-platformed.

## Why does this need to exist?

Centralized platforms can remove content, ban users, and change policies at will. Journalists, whistleblowers, and creators in hostile environments need infrastructure that no single entity can shut down. Parallax Drift is that infrastructure.

## Is this a blockchain project?

Partially. We use Ethereum L1 for payments and identity, but the platform itself is a hybrid: decentralized storage (IPFS, Arweave, Storj) for persistence, centralized compute (Livepeer, our API) for performance. We only use blockchain where it provides real censorship resistance, not for hype.

## How do I sign in?

Connect an Ethereum wallet (Rainbow, Zerion, or Phantom) and sign a short message to prove you control the address. No email, no password, no personal data.

New to crypto wallets? [Start here for a plain-language walk-through.](/onboarding/wallet)

## Is Parallax Drift open source?

The protocol specification will be open source. The platform implementation will be released under AGPL — anyone running a modified version must publish their source. This prevents covert clones while allowing transparency and auditing.

## What data do you collect?

Wallet addresses (public by design on Ethereum), uploaded content, and Quorum verification results. No emails, no names, no tracking cookies, no analytics. We cannot de-anonymize you because we never collect identifying data.

## Where is content stored?

Multi-layer: Livepeer CDN for fast delivery, Storj for hot backup (encrypted, distributed across 15,000+ nodes), and Arweave for permanent storage. Content is addressed by IPFS CIDs — even if our servers go down, the content remains accessible through any IPFS gateway.

## Can governments take down content?

That is the design challenge we are solving. Content stored on Arweave is permanent and immutable. IPFS CIDs are content-addressed — they cannot be altered. Our infrastructure is distributed across jurisdictions. No single seizure can remove content from the network.

## What is the Quorum of Five, briefly?

Five independent open-source AI models vote on every piece of content, classifying it as factual, fake, or art. No single model controls the verdict. No proprietary models are used.

Full details on the [Flagging & Quorum](/faq/flagging) page.

## What content is allowed and what is banned?

We are censorship-resistant on viewpoint and lawful speech. We are NOT permissive on content where we have no realistic way to verify consent, age, or the absence of severe harm.

The full policy — including the all-sexual-content ban and the cinema vs pornography distinction — lives on the [Content Policy](/faq/content-policy) page. Read it before uploading.

## How do payments and tipping work?

Direct ETH transfers from viewer to creator on Ethereum L1. No intermediary, no platform cut, no minimum threshold. See the [Payments](/faq/payments) page for the full mechanics.

Question not answered here?

Email us at [parallax.drift@protonmail.com](mailto:parallax.drift@protonmail.com)
