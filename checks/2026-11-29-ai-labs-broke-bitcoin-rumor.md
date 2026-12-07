# "A frontier lab has broken ECDSA": the AI-breaks-Bitcoin rumor has no source, no paper and no broken key

**Post:** [X, Nov 29](https://x.com/morbius_labs/status/2127103747897643235) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-11-29-ai-labs-broke-bitcoin-rumor/) · **Checked:** 2026-11-29 · **Status:** sourced to the original posts on X, the timeline traced by Galaxy's Alex Thorn (Nov 29), Scott Aaronson's blog (Nov 27) and Adam Back on X (Nov 29). View counts for the Nov 21, 22 and 24 posts are as reported by Thorn

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | A post on X said a frontier lab had broken the cryptography behind Bitcoin | **REAL (their words)** | [@stillibr](https://x.com/stillibr/status/2121836946330689940), Nov 15: "hearing rumors that crypto has been dumping because a frontier lab has broken ecdsa cryptography". 23.7K views, no source given |
| 2 | Bigger posts spread it to millions | **REAL (their reporting)** | [Alex Thorn, Galaxy](https://x.com/intangiblecoins/status/2126856274004353453), Nov 29: a secondhand "a friend says" post on Nov 21 (2.6M views), "the end to privacy" on Nov 22 (1.1M), and "P vs NP has been solved internally too and P = NP" on Nov 24 (2.9M) |
| 3 | An AI lab has broken ECDSA, the signatures that protect Bitcoin wallets | **FALSE** | No source shows it. Thorn: "no paper, preprint, or lab announcement", no named source, "no factored RSA challenge number, no broken key" |
| 4 | P = NP has been solved | **FALSE** | No source given. [Adam Back](https://x.com/adam3us/status/2126996964596167105), Nov 29: "almost certainly P!=NP" |
| 5 | AI labs will soon publish a breakthrough in cryptanalysis | **WATCH** | [Scott Aaronson](https://scottaaronson.blog/?p=10387), Nov 27: he has "specific information that the labs will soon release a major breakthrough in theoretical cryptanalysis" |
| 6 | That breakthrough puts systems in use at risk | **FALSE** | Same post: it "will not lead to imminent danger for any currently deployed cryptosystems" |
| 7 | Bitcoin's cryptography is not affected | **REAL (their words)** | Adam Back: "neither outcome is likely to impact SHA-256, nor Elliptic Curve", and "the cryptography sky is not falling!" |
| 8 | Chamath Palihapitiya's "Will Bitcoin inevitably go to zero?" was flagged by readers | **REAL** | [His X article](https://x.com/chamath/status/2126399791844495564), Nov 27, 1.4M views, carries a Community Note: the cited results "have no impact on its use of SHA-256 and secp256k1 ECDSA per cryptographers and analysts" |
| 9 | Nothing public shows Bitcoin keys are at risk | **OUR READ** | Every link in the chain is "a friend", "what I'm hearing" or an unnamed source, and the one named expert rejects the scariest version |

## What would change this page

A paper or lab announcement describing a practical attack on ECDSA or RSA, a factored RSA challenge number, or a demonstrated forged Bitcoin signature.

## Updates

**Dec 6, 2026.** Row 5 moved closer to an event. On Dec 5 Anthropic and OpenAI [said](https://www.anthropic.com/news/joint-statement-cryptography) that while testing unreleased models their researchers "separately found weaknesses in some of the cryptography that protects the internet", that these "aren't an immediate threat to the public", and that they are not publishing methods. They named no algorithm. On Dec 6 the [Ethereum Foundation](https://blog.ethereum.org/2026/12/06/bn254-security-warning) said BN254, a curve used by Tornado Cash, "should now be treated as insecure" and that ordinary wallets are not affected. Neither is a break of secp256k1, the curve Bitcoin uses, so rows 3 and 9 stand. Our check: [BN254 and Tornado Cash](https://morbiuslabs.org/p/2026-12-06-bn254-tornado-cash/).

## Corrections

None so far. If you find an error, open an issue with the source.
