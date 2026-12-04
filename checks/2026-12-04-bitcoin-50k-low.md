# Bitcoin hit $50,100, its lowest since August 2024. Our "since Tuesday" was wrong: the 16.8% fall was from Wednesday's peak

**Post:** [X, Dec 4](https://x.com/morbius_labs/status/2128771076310155604) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-12-04-bitcoin-50k-low/) · **Checked:** 2026-12-04 · **Status:** sourced to Binance BTC/USDT candles and our check of the Dec 3 joint statement · **Corrected:** 2026-12-04 (claim 3)

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | Bitcoin hit $50,100 | **REAL** | Binance BTC/USDT: low of $50,100.00 in the 5-minute candle opening 08:30 UTC on Dec 4. The 24-hour low was still $50,100 at 08:38 UTC, just before we posted, and at 12:48 UTC |
| 2 | The lowest price since August 2024 | **REAL** | Binance BTC/USDT daily candles: the last lower print was $49,000 on Aug 5, 2024. No daily low between Aug 6, 2024 and Dec 3, 2026 reached $50,100 |
| 3 | Bitcoin is down 16.8% since Tuesday | **REAL (corrected)** | The fall from $60,199.28, the high of the Dec 2 16:00 UTC hourly candle, to $50,100 is 16.8%. That high was on Wednesday, not Tuesday. Measured from Tuesday's close ($59,696.32, Dec 1 daily candle), the fall is 16.1%. From Tuesday's high ($61,500.00), it is 18.5%. See Corrections |
| 4 | The selloff began within an hour of the joint statement | **REAL** | The statement went up at 03:18 UTC on Dec 3 ([our check](https://morbiuslabs.org/p/2026-12-03-post-quantum-joint-statement/)). Binance 1h candles: 03:00 closed up at $59,379.71; 04:00 was the first down hour, closing at $58,704.01. The slide reached $55,866 by 07:00 UTC and $50,100 the next day |
| 5 | Google, Microsoft, Amazon, OpenAI, Anthropic and the NSA warned that today's encryption needs replacing, fast | **REAL (their words, paraphrased)** | The joint statement backs US guidance to "accelerate the migration as soon as possible" to post-quantum standards, and the NSA advisory says organisations "must prioritize the transition". Quotes and links in [our Dec 3 check](https://morbiuslabs.org/p/2026-12-03-post-quantum-joint-statement/), claims 1 and 3 |
| 6 | The warning caused the fall | **OUR READ** | Not shown. The fall started after the statement and kept going through two Elon Musk posts and the next day. Timing is not proof of cause |
| 7 | AI has broken the encryption that protects Bitcoin | **FALSE** | Nothing public shows a break. A joint NSA, ONCD and CISA statement did not assess an "immediate and widespread threat", and the companies have not said what was found |

## Reproduce claims 1 to 4

Public Binance endpoints, no key needed:

```
https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=5m&startTime=1796373000000&limit=12
https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1d&startTime=1722470400000&limit=1000
https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=1h&startTime=1796083200000&limit=100
```

## Disclosure

The image on the X post is the "This is fine" meme, art by KC Green, with our caption. It is a joke, not a photo or a chart. The research and drafting were done with Claude, a model made by Anthropic, one of the companies named in the post.

## What would change this page

A new low below $50,100, or details of what the companies were briefed on.

## Corrections

**2026-12-04, 14:50 Kyiv.** Our post said Bitcoin was "down 16.8% since Tuesday". We measured from the highest price in the previous 48 hours, $60,199.28, which came on Wednesday, Dec 2, at 16:00 UTC, not on Tuesday. Measured from Tuesday's close, the fall is 16.1%; from Tuesday's high, 18.5%. The post on X cannot be edited, so the correction lives here. The rest of the check is unchanged.

If you find another error, open an issue with the source.
