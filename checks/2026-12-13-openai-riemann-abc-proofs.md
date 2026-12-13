# OpenAI says an unreleased AI model proved the Riemann hypothesis and the abc conjecture. No mathematician has confirmed either yet

**Post:** [X, Dec 13](https://x.com/morbius_labs/status/2132026916102189567) and [morbiuslabs.org](https://morbiuslabs.org/p/2026-12-13-openai-riemann-abc-proofs/) · **Checked:** 2026-12-13 · **Status:** sourced to OpenAI's [openai/math repository](https://github.com/openai/math): its [README](https://github.com/openai/math/blob/main/README.md), [release history](https://github.com/openai/math/blob/main/history.md) and [Lean notes for the Riemann result](https://github.com/openai/math/blob/main/lean/docs/384.md). The December batch was merged at 17:28 UTC on Dec 12. These are claims, not peer-reviewed results

| # | Claim | Verdict | Source |
|---|---|---|---|
| 1 | OpenAI says its AI just proved the Riemann hypothesis and the abc conjecture, in one drop | **REAL (their claim)** | Release history, Dec 12: "The case of the rational numbers gives the Riemann hypothesis." The manuscript map says family 383 "proves the abc conjecture over every number field." Both came in the same batch. No outside mathematician has confirmed either proof |
| 2 | On Dec 12, OpenAI posted 12 new papers written by an unreleased internal model | **REAL** | Release history: "We have added a total of twelve new manuscripts." README: the manuscripts were "produced by an unnamed internal OpenAI model." The papers are dated Dec 11; the repository update went up on Dec 12 |
| 3 | The Riemann hypothesis, open since 1859, with a $1 million prize on it | **REAL** | Riemann stated it in 1859. It is one of the Clay Mathematics Institute's Millennium Prize Problems, each carrying $1 million. A prize is paid only after publication and years of acceptance, so no money is in play yet |
| 4 | The abc conjecture, disputed since 2012 | **REAL** | Shinichi Mochizuki claimed a proof in 2012; most number theorists have not accepted it, after Peter Scholze and Jakob Stix said in 2018 that it has a gap. OpenAI's paper gives an explicit, computable bound, which would be stronger than the statement Mochizuki claimed |
| 5 | Schanuel's conjecture: e and π are algebraically independent | **REAL (their claim)** | Manuscript map, family 382: "Proves Schanuel's conjecture over ℂ... In particular, e and π are algebraically independent." Our post shortens this: algebraic independence of e and π is a consequence OpenAI states, not the whole conjecture |
| 6 | OpenAI says each result took about 3 hours of ChatGPT Pro compute on average, and that a computer proof checker, Lean, verifies the Riemann result | **REAL (their words)** | README: "On average, each result used three hours of ChatGPT Pro thinking compute with that model." Lean notes: "Lean also proves the classical Riemann hypothesis." A Lean check confirms the statements as OpenAI wrote them in Lean; whether those match the human-readable papers is what reviewers will check |
| 7 | It came three weeks after an Anthropic mathematician claimed a Riemann proof made with Claude | **REAL** | [The Washington Post](https://www.washingtonpost.com/technology/2026/11/20/using-anthropic-ai-mathematician-claims-have-solved-riemann-hypothesis/) reported Levent Alpöge's claim on Nov 20. OpenAI's own release history notes that on Dec 7 Alpöge announced Claude-assisted results on the same problems |
| 8 | OpenAI's own repo calls the papers "raw research data, rather than polished academic papers." | **REAL** | README, word for word: "these manuscripts are best understood as a form of raw research data, rather than polished academic papers." |

## Context

The same repository holds 748 manuscripts in 379 families. OpenAI says about 42% of its top-line results have Lean formalizations, and warns that "some of the unformalized results could have issues." In October it withdrew three manuscripts after a sign error broke one of them and two papers built on it. The image in our post is a screenshot of OpenAI's release history with our yellow highlights.

## What would change this page

Independent mathematicians confirming or finding gaps in the Riemann or abc manuscripts, or OpenAI withdrawing or revising them.

## Corrections

None so far. If you find an error, open an issue with the source.
