# Arc x402 Registry

Arc mainnet projects, agents, paid APIs and facilitators for Arc x402 Explorer by X402blockchains.

[Apply to list a project](https://github.com/X402blockchains/arc-x402-registry/issues/new?template=project.yml) · [List an API](https://github.com/X402blockchains/arc-x402-registry/issues/new?template=api.yml) · [List a facilitator](https://github.com/X402blockchains/arc-x402-registry/issues/new?template=facilitator.yml)

## Start here

1. Choose an application above and fill the short form. A public GitHub account is required.
2. Include your website, documentation, Arc mainnet payment endpoint and a public receipt where available. Do not send keys, seed phrases or private customer data.
3. A maintainer checks identity, mainnet support, endpoint behavior and evidence. Respond in the issue if anything is missing. An application is not approval or automatic website publication.

## Arc mainnet only

Network: `eip155:5042` (chain ID 5042). Payment asset: USDC `0x3600000000000000000000000000000000000000`, with six decimals for ERC-20 payment amounts. Native gas accounting is separate. Arc is Circle's blockchain; ARC20 is not used here as the name of its x402 network.

Projects supporting other networks may apply, but only their Arc mainnet evidence and figures are used. Testnet activity is excluded. A mainnet payment challenge does not by itself prove a completed payment.

## APIs and activity

For a paid API, publish a valid x402 payment requirement and clear request/response documentation. Applicants keep their own hosting and payment settlement. X402blockchains discovers and reviews the listing; it does not custody customer funds or run arbitrary submitted endpoints automatically.

To display payment records, USDC volume and unique buyers, provide a public, read-only Arc-specific statistics API or a verifiable export. Follow [the activity data format](docs/ACTIVITY.md). Missing figures remain unavailable, not zero. Settled calls, authorizations and batch transaction hashes must be counted separately.

## Review and publication

Maintainers check submissions individually. Approved catalog records must link to their original issue and approval evidence. Data adapters are allowlisted after review; user-submitted URLs are not fetched automatically. A provider's claims are labeled as reported until verified. Publication happens after the separate website integration is reviewed; the current Arc page is a local preview.

## Links

- [X402blockchains](https://x402blockchains.com)
- [Arc network documentation](https://docs.arc.io/arc/references/connect-to-arc)
- [x402 protocol](https://www.x402.org)
- [Activity format](docs/ACTIVITY.md)
