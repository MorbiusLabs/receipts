# Ledger shipped the Bitcoin app update that closed a Taproot flaw on Nov 12, and told users to move their funds on Dec 11

**Post:** [X, Dec 14](https://x.com/morbius_labs/status/2132429455142293927) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-12-14-ledger-29-days-taproot/) · **Checked:** 2026-12-14 · **Status:** sourced to Ledger's [Bitcoin app changelog](https://github.com/LedgerHQ/app-bitcoin-new/blob/develop/CHANGELOG.md), Ledger's posts on X, [Galaxy Research](https://x.com/glxyresearch/status/2131439309857169701) and [The Block](https://www.theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711). When Ledger first knew about the flaw is not public

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | Ledger released Bitcoin app v2.6.0 on Nov 12, and the changelog doesn't mention the Taproot flaw | **REAL** | Ledger's GitHub changelog lists "[2.6.0] - 12-11-2026" (day first, so Nov 12). The entry describes other changes and says nothing about Taproot signing or a fix for it |
| 2 | On Dec 11, Ledger told affected users to "move your funds today" | **REAL** | Ledger on X, Dec 11, 09:40 UTC: "If you use Bitcoin Taproot (bc1p) and have sent bitcoin from an address using a Ledger Bitcoin app older than 2.6.0, treat the whole account as potentially at risk and move your funds today." Quoted the same way by The Block |
| 3 | Hours later, Ledger named seven more apps, Kaspa among them | **REAL** | Ledger on X, Dec 11, 16:55 UTC, about seven hours after the first warning, listing further coin apps to update, including Kaspa |
| 4 | A user lost 1.60 BTC on Nov 24 in a sweep Galaxy Research ties to the flaw | **REAL (their analysis)** | Galaxy Research on X, Dec 11: its count includes "a 1.60 BTC sweep on Nov. 24 reported by its owner." The link to the flaw is Galaxy's on-chain analysis, not a court finding |
| 5 | Galaxy now counts 25 suspected sweeps totaling 5.67 BTC | **REAL (their numbers)** | Galaxy Research on X, Dec 11: 25 sweeps and 5.67 BTC. Earlier the same day it had counted 22 Taproot addresses and 1.1 BTC, per The Block. Galaxy put total exposure at about 1,211 BTC |
| 6 | Ledger told The Block the November update was "general security hardening" | **REAL** | The Block: a Ledger spokesperson said 2.6.0 "introduced general security hardening rather than changes made in response to any potential exploit," and "consequently also closed the avenue to exploitation in Bitcoin Taproot" |
| 7 | Ledger knew about the flaw on Nov 12 and hid it for 29 days | **NOT CLAIMED** | Our post gives the dates; it does not say Ledger knew. Ledger says the fix was a side effect of general hardening. Developer Robert Clarke says he sent proof of the drains to Ledger's security team in the days before Dec 11. When Ledger first learned of the flaw is not public |

## Context

Ledger says native SegWit (bc1q), nested SegWit, legacy addresses and Taproot accounts that only received bitcoin are not at risk, and that recovery phrases are not affected. Updating the app is not enough for an exposed account: Ledger tells users to move Taproot funds to a different account or a bc1q address, preferably a new seed.

Our Dec 13 post covered the Kaspa side of the same flaw: about 1.586 billion KAS moved from a large Kaspa wallet, and Cobo co-founder Shenyu said his AI agent did it.

## What would change this page

Ledger publishing when it learned of the Taproot issue, or a fuller incident report.

## Corrections

None so far. If you find an error, open an issue with the source.
