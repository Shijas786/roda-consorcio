# Submission write-up: Roda

**One line:** Rotating savings circles (consórcio) in USDG on Arbitrum, where locked deposits and onchain
reputation replace the trusted organizer.

## Problem

Hundreds of millions of people save through rotating circles: consórcio in Brazil, chit funds in India, tandas
in Mexico. A group pays in every round and one member takes the pot. They are popular because they give
people without bank credit a way to get a lump sum. They fail in two ways: the organizer holding the money
disappears, or a member who already took the pot stops paying. Formal versions fix this with an administrator
who charges a fee and decides who is allowed in.

## What Roda does

- The contract holds the money. There is no organizer and no admin key over funds.
- Every member locks a security deposit. A missed payment is taken from it automatically, so the pot is whole
  every round.
- A member who needs the pot early bids a discount. The discount is paid to the members who wait, which gives
  patient savers a yield and urgent borrowers a price.
- Every finished circle writes each member's record to a public reputation ledger. Circles can require a
  minimum score, so a good record unlocks bigger circles with smaller deposits.

## Why USDG

A circle runs for months, so it needs money that holds its value and that members can cash out. USDG is the
default currency of every circle in the app, and the Paxos USDG contract is allowlisted in the factory at
deployment.

## Why Arbitrum

A member makes one small payment per round. That only makes sense where a transaction costs a fraction of a
cent and confirms in about a second.

## What is built

- Three contracts (factory, circle, reputation), deployed and source-verified on Arbitrum Sepolia.
- 26 Foundry tests including fuzzing and an invariant suite that checks the contract always holds exactly what
  it owes.
- A web app with no backend: create a circle, join, pay, bid, settle, repay, withdraw, and see every member's
  standing and score.
- A finished circle and open circles on testnet, so judges can see every state without waiting.

## Judging criteria

| Criterion | Where to look |
| --- | --- |
| Smart contract quality | `contracts/src/RodaCircle.sol`, the test suite, "Design notes" in the README |
| Product-market fit | An existing habit with a known failure mode; the product removes the failure and the fee |
| Innovation | Pot auction with the discount shared among savers; portable reputation gating |
| Real problem solving | Organizer theft and post-payout default are both handled in the contract |
| USDG | Default currency; allowlisted at deployment |

## Links

- Repository: https://github.com/Shijas786/roda-consorcio
- Live app: https://shijas786.github.io/roda-consorcio/
- Demo video (backup cut): https://shijas786.github.io/roda-consorcio/roda-demo.mp4
- Factory: https://sepolia.arbiscan.io/address/0x2Dbcc0d7815dF11020C188943760b4d92AE2ac05

## What is live, what is not

| Live on Arbitrum Sepolia now | Not built yet |
| --- | --- |
| Factory, circle and reputation contracts, source-verified | Mainnet deployment |
| Create, join, pay, bid, settle, repay, withdraw in the web app | Passkey sign-in and sponsored gas (a wallet and test ETH are still needed) |
| USDG allowlisted, one USDG circle open | Real USDG volume: the demo circles run on the tUSD faucet token |
| Live event feed and counters read straight from the chain | Audit |

## Verified rules and eligibility

- Event period: February 8-28, 2027; submission deadline February 28, 2027, 11:59 PM BRT. HackQuest shows the
  submission window as February 8, 2027 03:01 through March 1, 2027 02:59 (the same instant in UTC).
- Open to individuals and teams worldwide, so solo entry is allowed and entrants from India qualify, except for
  sanctioned jurisdictions or people for whom participation would be unlawful. Participants must be at least 18.
- Submissions may be new work or existing work adjusted during the Buildathon, but the adjustment must be more
  than trivial. They must be functional, demonstrable, documented, and deployed on Arbitrum Sepolia, Arbitrum One,
  or a custom Orbit chain.
- Judging: smart-contract quality, product-market fit, innovation and creativity, and real problem solving.
  Extra consideration is given to Paxos USDG integration.

## Registration and submission checklist

- HackQuest account: `shijaspangode1@gmail.com`; email verified and registration completed on November 29, 2026.
- Public repository: ready.
- Live demo: ready at https://shijas786.github.io/roda-consorcio/.
- Backup demo video: ready at https://shijas786.github.io/roda-consorcio/roda-demo.mp4. Re-record the final cut
  after the event-window improvements so the video matches the submitted product.
- Write-up: this file plus the README.

## Exact steps left

1. During February 8-28, 2027, make a non-trivial event-window improvement (the first candidate is passkey /
   link-based joining with sponsored gas, then the projector-style round-night view).
2. Re-record the demo video from the live public URL and replace `web/public/roda-demo.mp4` or upload the final
   video wherever HackQuest accepts it.
3. Open the HackQuest project submission form, submit Roda before February 28, 2027, 11:59 PM BRT, and tell Albert
   before the final submit click.

## Next (during the event window)

Past Open House winners were DeFi primitives that used Arbitrum's newest technology, and ETHGlobal finalists
show the product working live with the crypto hidden behind a habit people already have. The event-window work:

- **Join from a link, no wallet.** A circle invite opens with a passkey, gas is sponsored, and the first payment
  is the first thing the member sees. This is what makes a chit fund group move over from WhatsApp.
- **Round night.** A full-screen projector view of one circle: the wheel turns as payments land, bids appear
  live, and settlement plays the payout sound and lights the winner's seat. This is the demo's centrepiece.
- Reputation scoring in Stylus (Rust): weighs volume, lateness and recency, which is too expensive to do per
  join in the EVM.
- Robinhood Chain testnet deployment with its USDG (one prize per track is reserved for it).
- Under-collateralized seats for high-score members: deposit shrinks as score grows.
