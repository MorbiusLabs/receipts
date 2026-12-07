# The Ethereum Foundation told Tornado Cash users to withdraw: the curve it runs on, BN254, is now "insecure". Ethereum and ordinary wallets are not affected

**Post:** [X, Dec 6](https://x.com/morbius_labs/status/2129645642578293091) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-12-06-bn254-tornado-cash/) · **Checked:** 2026-12-06 · **Status:** sourced to the Ethereum Foundation's own security warning (Dec 6), The Block's report with onchain figures (Dec 6, 12:14 p.m. ET), Justin Drake's live interview on Dec 3, the Anthropic and OpenAI joint statement (Dec 5) and Binance ETH/USDT

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | The Ethereum Foundation told Tornado Cash users to withdraw their money | **REAL (their words)** | [Ethereum Foundation](https://blog.ethereum.org/2026/12/06/bn254-security-warning), Dec 6, by Justin Drake and Antonio Sanso: users are "recommended to calmly withdraw their funds in the coming weeks." Also: "Do not panic and do not rush: withdrawal is one transaction per deposit." |
| 2 | BN254, the curve Tornado Cash runs on, is no longer safe, even without a quantum computer | **REAL (their words)** | Same post: "BN254 should now be treated as insecure, including against classical, non-quantum attackers." BN254 is "a curve relied upon by Tornado Cash and other SNARK-based systems" |
| 3 | About $440 million sits in Tornado Cash: 306,483 ETH | **REAL (their reporting)** | [The Block](https://www.theblock.co/news/ecosystems/2026-12-06-ethereum-foundation-says-widely-used-cryptography-is-weak-urges-tornado-cash-users-to-withdraw-funds-450811), Dec 6: the four ETH pools held 306,483 ETH as of about noon ET, "roughly $444 million". At $1,441 (Binance ETH/USDT, Dec 6, 18:00 UTC) that is about $442 million |
| 4 | Tornado Cash's contracts cannot be fixed | **REAL (their words)** | Justin Drake on X, quoted by The Block: Tornado Cash can't switch because BN254 is "immutably hardcoded" into its contracts |
| 5 | Over 5,000 ETH was pulled out in under 3 hours | **REAL (their reporting)** | The Block, from onchain data: about 5,150 ETH left the two largest ETH pools between the 9:12 a.m. ET warning and noon. The same article says the 100 ETH pool alone lost 5,300 ETH between 10:11 a.m. and noon. The two figures do not match, so we wrote "over 5,000" |
| 6 | Railgun and Privacy Pools use the same curve | **REAL (their words)** | Ethereum Foundation: "Other privacy solutions, such as RAILGUN and Privacy Pools, also depend on BN254. Users should look to those applications for guidance." |
| 7 | Ethereum itself and ETH in ordinary wallets are not affected | **REAL (their words)** | Ethereum Foundation: "Ethereum L1 is not at risk. ETH and tokens held in ordinary wallets are not affected and need no action." |
| 8 | Nobody has said who broke BN254 | **REAL** | Neither the Ethereum Foundation post nor Drake's post says who found the weakness, per The Block and our reading of the post. Drake wrote that "Cryptanalytic discoveries by Anthropic and OpenAI are closely guarded secrets" |
| 9 | The same researcher told billion-dollar custodians to enter "bunker mode" | **REAL (their words)** | Justin Drake, live interview, Dec 3: "If the public key associated to these large addresses is exposed, then potentially a classical attacker, so a non-quantum attacker, might be able to recover the private key and steal the funds." And: "This is a call to arms to enter bunker mode for these very large custodians." |
| 10 | Anthropic's or OpenAI's AI broke BN254 | **NOT CLAIMED** | We did not say it, and no source shows it. On Dec 5 the two companies [said](https://www.anthropic.com/news/joint-statement-cryptography) that while testing unreleased models their researchers "separately found weaknesses in some of the cryptography that protects the internet", and that these "aren't an immediate threat to the public". They named no algorithm |
| 11 | Bitcoin or Ethereum wallet keys have been broken | **FALSE** | Nothing public shows it. The Ethereum Foundation says ordinary wallets are not affected. BN254 is a different curve from secp256k1, the one Bitcoin and Ethereum accounts use. Drake's Dec 3 warning says a classical attacker "might" recover keys whose public key is exposed; no such theft has been shown |

## What would change this page

A published attack on BN254, a forged proof or a drained Tornado Cash pool, a further Ethereum Foundation update, or a statement naming who found the weakness.

## Disclosure

The research and drafting were done with Claude, a model made by Anthropic. Anthropic is one of the two companies in row 10.

## Corrections

None so far. If you find an error, open an issue with the source.
