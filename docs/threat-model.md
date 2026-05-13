# Threat model

What can go wrong between an agent buyer and an agent seller, and which
of the live designs covers each case.

## The failure modes

1. **Endpoint never responds.** Payment is requested, the buyer's tx is
   prepared, but the endpoint never returns bytes. Trivial to handle —
   no payment is initiated, no settlement.

2. **Endpoint responds, payment fails to settle.** Buyer's wallet has
   insufficient funds, gas error, etc. The endpoint is told no; the
   payment is ungated. Handled at the HTTP layer.

3. **Endpoint responds, payment settles, response is correct.** The
   happy path. All three designs handle this.

4. **Endpoint responds, payment settles, response is junk.** The
   endpoint took the money but delivered nothing useful. Restitution
   problem. Covered by **bonded-escrow** (signed refund auth) and by
   **scoped escrow with review window**. Quikt's PTB-atomicity *does
   not cover this* — once the bytes arrive and the buyer commits the
   PTB, the payment has settled.

5. **One of N parallel endpoints fails.** Multi-source fan-out: buyer
   asks 3 sources for the same data and one over-bills or times out.
   The other two have already cashed their payment. Quikt's
   **PTB-atomicity** is the only one of the three that covers this; bond
   and scoped escrow are per-counterparty so they don't compose across N.

6. **Endpoint disappears between payment and proof.** Buyer paid, no
   proof submitted, ever. **Scoped escrow with timeout** is the only
   design that handles this — buyer triggers refund after `workTimeout`
   elapses. Bond requires seller to be alive to sign refund. PTB
   doesn't apply because there's no separate proof step.

7. **Endpoint lies about its response.** "I gave you bytes X" but the
   bytes the buyer's wallet committed are bytes Y. None of the three
   designs cover this directly. Walrus blob commitment in Quikt proves
   the *buyer* saw what it committed; it doesn't prove the *endpoint*
   produced those bytes. Source attestation (PEAC-Receipt JWS, zkTLS
   via Reclaim) is the additional layer everyone is missing.

## Failure-mode coverage table

|  | Quikt PTB | Bonded escrow | Scoped escrow |
|---|:-:|:-:|:-:|
| Endpoint never responds | trivial | trivial | trivial |
| Payment fails to settle | trivial | trivial | trivial |
| Happy path | YES | YES | YES |
| Junk response post-payment | no | YES (signed refund) | YES (review-window dispute) |
| One of N fails | YES (atomic abort) | no (per-counterparty) | no (per-intent) |
| Endpoint disappears | no | partial (seller alive to sign) | YES (refund after timeout) |
| Endpoint lies | no | no | no |

## The honest gap

Failure mode 7 is the one nobody has solved at the protocol layer. Every
agent-payment design today implicitly relies on the buyer-side agent
being honest about which bytes it committed to. That's fine when the
buyer is the agent operator's own software — they have no reason to
self-deceive — but breaks when the buyer is a third-party agent claiming
to relay a response on behalf of an upstream endpoint.

Source-attestation work that would close this:

- **PEAC-Receipt** — endpoint signs its response body with an EIP-712
  receipt; agent forwards the receipt to the on-chain commit.
- **Reclaim Protocol / zkTLS** — the agent proves cryptographically that
  the bytes it committed came from a TLS session terminating at the
  endpoint's domain. Heavier but doesn't require endpoint cooperation.

Both layer on top of the existing payment protocols. Neither is in any
of the three designs yet.
