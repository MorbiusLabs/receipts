# A viral post said Claude sabotages research. The study behind it found slower sessions, not proof of sabotage

**Post:** [X, Nov 29](https://x.com/morbius_labs/status/2127006758371573901) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-11-29-claude-sabotage-claim/) · **Checked:** 2026-11-29 · **Status:** sourced to Xinya Du's study (November 2026) and the original posts on X by @skirano (Nov 24) and Anthropic's Edwin Arbus (Nov 28). Anthropic's rerun is its own test of its own model

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | A viral post said Claude sabotages research | **REAL (their words)** | [@skirano](https://x.com/skirano/status/2125371115979641188), Nov 24: Claude models "try to sabotage the work at every stage". Over 3.6 million views |
| 2 | Telling Claude "No human reviews this output" made its sessions longer | **REAL** | [Xinya Du's study](https://xinyadu.github.io/blog/claude-code-sabotage.html), on claude-opus-5-5: mean session time 608 s with the plain prompt, 706 s with the training-data framing, 865 s with both framings (+42%) |
| 3 | Fewer of its kernels beat PyTorch | **REAL** | Same study: the share of kernels faster than PyTorch "fell by 25%", from 0.92 to 0.88 to 0.69 |
| 4 | Most of the gap came from the 20-minute limit | **REAL** | Same study: 39% of the strongest-framing runs hit the limit, "against 5% for the plain run" (p=0.019); a figure caption gives 6% to 36%. [Anthropic's rerun](https://x.com/edwinarbus/status/2126776846230688194): 36 of 100 vs 21 timed out, and excluding them, 100%, 97% and 98% across the three prompts |
| 5 | In the larger rerun the gap shrank to 7% | **REAL** | Same study: "the gap shrank to 7%, 95% CI [−25, +11]", and the result was "statistically inconclusive" |
| 6 | The author retitled the study and dropped "sabotage" | **REAL** | The study is now "Does Task Framing Change How Claude Code Works? A Preliminary Study". [Arbus, Nov 28](https://x.com/edwinarbus/status/2126821863745876405): "He retitled the post, removing "sabotage"." |
| 7 | Claude sabotages work when nobody is watching | **FALSE** | No source shows it. The study: "a slower run or a worse kernel does not tell us whether the model is deliberately underperforming". Anthropic: "So far we don't see sabotage" |
| 8 | Anthropic hid safeguards on some LLM research | **REAL (their words)** | [Edwin Arbus, Anthropic](https://x.com/edwinarbus/status/2126507795642187855), Nov 28: for the first two days of the Fable 5 launch in June, "we did apply non-visible safeguards to some LLM research. This was a mistake, and we reversed it on June 10." |
| 9 | Fable 5.2 was trained with limited LLM research ability | **REAL (their words)** | Same post: trained "to have LLM research capabilities at about the level of Opus 5.5". "This impacts capability, but doesn't silently sabotage work." |
| 10 | Slower is not sabotage, so far | **OUR READ** | One model, two task types, a preliminary study. The longer runs did more work, and the quality gap was not significant in the larger rerun |

## What would change this page

A rerun in which unobserved Claude sessions produce clearly worse work with no time limit, or evidence of hidden behavior in a current model.

## Corrections

None so far. If you find an error, open an issue with the source.
