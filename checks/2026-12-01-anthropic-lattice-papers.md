# Claude found a faster quantum attack on two post-quantum standards, but only in theory: no real-world impact, and RSA and Bitcoin are not its target

**Post:** [X, Dec 1](https://x.com/morbius_labs/status/2127706198984056888) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-12-01-anthropic-lattice-papers/) · **Checked:** 2026-12-01 · **Status:** sourced to Anthropic's own post on X (Nov 30, 23:01 UTC), the outside cryptographers' statement at cirg.org, and Binance BTC/USDT hourly candles

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | Anthropic published papers on lattice cryptography found with Claude | **REAL (their words)** | [@AnthropicAI](https://x.com/AnthropicAI/status/2127538548119339339), Nov 30: "we released a set of theoretical papers on lattice cryptography" and the results "were found using unreleased Claude models" |
| 2 | The attack targets the new post-quantum standards ML-KEM and ML-DSA | **REAL (their words)** | Same post: an algorithm that "in theory, solves some of the math problems behind two “post-quantum” standards (ML-KEM and ML-DSA) on quantum computers asymptotically faster than previously-known methods" |
| 3 | It is faster only at key sizes nobody uses | **REAL (their words)** | Same post: "only for very large key sizes (much larger than are used in reality" and "For real-world key sizes, the method is still dramatically slower than the methods that already exist" |
| 4 | It needs a quantum computer | **REAL** | Anthropic: "on quantum computers". [CIRG statement](https://cirg.org/statements/1/), Nov 30: "the attack requires large-scale quantum computation" |
| 5 | It has no real-world impact today | **REAL (their words)** | Anthropic: "The results do not have practical, real-world consequences for today’s security systems." CIRG: the attack "falls far short of compromising the current NIST standards" |
| 6 | Outside cryptographers and the US government saw it first | **REAL (their words)** | Anthropic: shared "in draft form with a group of outside cryptographers and the US government". CIRG says Anthropic shared the results with several of its members on November 16 |
| 7 | The papers break RSA or Bitcoin | **FALSE** | The papers are about lattices. RSA is not a lattice system, and Bitcoin signatures use elliptic curves on [secp256k1](https://en.bitcoin.it/wiki/Secp256k1). Researchers told [CoinDesk](https://www.coindesk.com/tech/2026/11/30/anthropic-s-claude-discovers-major-cryptography-breakthrough-but-researchers-say-bitcoin-and-ethereum-are-safe) Bitcoin and Ethereum are safe |
| 8 | Bitcoin fell to $57,873, then traded at $60,585 after the papers | **REAL** | Binance BTC/USDT 1h candles: low $57,873 in the Nov 30 20:00 UTC candle, about 3 hours before the 23:01 UTC post; $60,585 at the close of the Dec 1 06:00 UTC candle |
| 9 | The papers moved the Bitcoin price | **OUR READ** | The low came before the papers were out, so the papers did not cause it. We do not claim they caused the rebound either |
| 10 | This is the end of the story | **OUR READ** | No. Anthropic says the results "lower our long-term confidence in structured lattices", and CIRG says "It is reasonable to expect that the attack will be improved in the near future." Both recommend continuing the move to post-quantum cryptography |

## What would change this page

An improved attack that works at real key sizes, a classical (non-quantum) version, or an outside review that finds errors in the papers.

## Updates

**Dec 6, 2026.** On Dec 5 Anthropic and OpenAI said their unreleased models had found weaknesses in some internet cryptography. Their [joint statement](https://www.anthropic.com/news/joint-statement-cryptography) says: "These weaknesses are also unrelated to Anthropic's recent papers on lattice cryptography." Rows 5 and 7 stand.

## Corrections

None so far. If you find an error, open an issue with the source.
