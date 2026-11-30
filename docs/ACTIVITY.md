# Arc activity adapter

Supply a public GET URL returning JSON, with no secret embedded in the URL. Do not expose private account or customer records. A maintainer will review and allowlist it before an explorer adapter is enabled.

Required fields:

- `network`: exactly `eip155:5042`.
- `asset`: the Arc USDC ERC-20 address.
- `asOf`: UTC timestamp of the underlying data, not just response generation.
- `coverageStart`: oldest timestamp fully covered.
- `completeThrough`: newest timestamp fully covered.
- `volumeAtomic`: integer string in six-decimal USDC units, from successful settled payments only.
- `paymentCount`: settled payment records, deduplicated by your stable payment ID.
- `onchainTransactionCount`: distinct successful transaction hashes, kept separate from paymentCount.
- `uniqueBuyers`: distinct payer addresses over the requested window, or null if unavailable. Do not sum daily unique buyer counts.
- `daily`: UTC-date buckets with the same metric definitions.
- `transactions`: public receipt hashes, block/time, payer, payee, payment ID and atomic amount; include status and provenance.

Support `24h`, `15d`, `30d` and `all` where the history is complete. State exact start/end boundaries. If only complete calendar-day buckets exist, label a derived 15-day total as calendar days, not a rolling 360-hour window.

Use null for missing data; never substitute zero. Exclude testnet, pending/failed payments, gas, internal treasury transfers and unrelated wallet activity. For batch settlement, provide payment IDs and transaction mappings so one batch is not counted once per payment as distinct blockchain transactions. Supply contract addresses, recipient attribution rules and receipt evidence.

All-time means complete from the stated coverageStart, not merely the records in a paginated response. Include a cursor or pagination metadata, and state any truncation. Preserve atomic values so daily sums reconcile with aggregates. Publish OHLC volume candles only when the underlying finer-grained volume observations exist; do not invent high/low values or use token prices as payment volume.

A facilitator's volume can overlap its merchants' volume. Network totals require payment-level deduplication and known coverage. Do not add facilitator and project figures blindly.

Example (illustrative, not actual project activity):

```json
{
  "network": "eip155:5042",
  "asset": "0x3600000000000000000000000000000000000000",
  "asOf": "2026-11-30T00:00:00Z",
  "coverageStart": "2026-11-01T00:00:00Z",
  "completeThrough": "2026-11-30T00:00:00Z",
  "window": {"start": "2026-11-29T00:00:00Z", "end": "2026-11-30T00:00:00Z"},
  "volumeAtomic": "10000",
  "paymentCount": 1,
  "onchainTransactionCount": 1,
  "uniqueBuyers": 1,
  "daily": [],
  "transactions": [],
  "truncated": false
}
```

A sample alone is not evidence of production activity. Public source and successful receipt verification are still required.
