# Comparison table — agent-payment designs

Three live designs covering different points in the same problem space.
This is meant to be edited collaboratively as designs evolve — open a PR
to update a row.

| | **Quikt** (Sui) | **x402-refunds-poc** (EVM) | **AI Work Market** (Base) |
|---|---|---|---|
| Chain | Sui mainnet/testnet | EVM (Ethereum-compatible) | Base Sepolia (live testnet) |
| Atomicity | PTB-level: payment + N blob commitments in one tx; reverts together | Per-tx: settled then unwound via bond | Per-intent: USDC funded into escrow, released on proof |
| Atomicity model | Sui Move type-system (hot-potato `ResearchReceipt`, no abilities) | Bond contract enforces refund authorization | State machine: Funded → Released / Refunded / Disputed |
| Refund mechanism | Not applicable — failure aborts before settlement | Seller signs EIP-712 refund auth; buyer redeems against bond | Buyer calls release / requestRefund / dispute |
| Proof shape | Walrus blob hash (BLAKE2b-256) per source, recorded on-chain in phantom-typed dynamic-field registry | Off-chain proof + bond-collateralised promise | `proofURI` string stored on-chain at submit-proof time |
| Trust assumption | Seller must actually deliver bytes for the PTB to succeed; can't half-pay | Seller must honestly sign refund authorizations | Buyer must release or dispute within review window |
| Source attestation | None at protocol level — endpoints don't sign response bodies | None — same gap | None — same gap |
| What it prevents | Partial-fill: buyer cannot lose budget to a single broken counterparty | After-the-fact stuck funds when the call succeeds but the response is junk | Indefinite escrow lock: timeouts make payment refundable |
| Threat model fit | Multi-source agent fan-out where a single source can corrupt a bundle | Single-source x402 call where the result is unreviewable until after payment | Scoped-work hires where review is part of the protocol |
| Status | Testnet live, hackathon submission for Sui Overflow 2026 | Proof-of-concept, repo: PraneshASP/x402-refunds-poc | Live testnet, marketplace UX in development |

## What's missing from all three

Source attestation. None of these protocols can prove that the bytes the
agent received were the bytes the endpoint produced. x402 endpoints don't
sign response bodies; HTTPS terminates at the agent. Adding PEAC-Receipt
JWS or zkTLS via Reclaim is the next layer — orthogonal to the payment
protocol.

## Composition pattern

For a cross-chain agent that pays both Sui-side and EVM-side counterparties:

1. **Sui-side fan-out**: bundle all atomic-or-bust calls into one Quikt
   PTB. Either every Sui payment + blob commitment lands, or none of them
   do. Buyer's budget is preserved.
2. **EVM-side single calls**: use bonded escrow (x402-refunds-poc) for
   calls that have to settle before the result is reviewable, with the
   bond as the restitution layer.
3. **EVM-side scoped work**: use AI Work Market's funded escrow for
   work-orders where review-then-release is the right protocol shape.

These layers compose because they cover different *temporal* points in
the buyer-seller exchange: PTB-atomicity prevents pre-payment partial
fills, bonded escrow restores funds after a bad post-payment outcome,
scoped escrow gates the payment on an explicit review window. An agent
operator that does all three handles "fan-out atomicity," "after-the-fact
unwind," and "review-gated release" with a single stack.
