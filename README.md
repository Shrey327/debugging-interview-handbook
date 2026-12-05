# Debugging Interview Handbook

Practice investigating a reported failure in an existing program. Each exercise has a starter, a written contract, and executable tests. Start with the first exercise without signing in.

## A repeatable investigation

1. **Reproduce.** Write down the input, expected behavior, and observed behavior. Keep a normal case as a control.
2. **Map.** Find where the relevant input enters the program, where state changes, and where the result leaves.
3. **Hypothesize.** Predict one concrete observation that would confirm the suspected cause.
4. **Probe.** Use a test or trace that distinguishes your hypothesis from another plausible explanation.
5. **Fix.** Change the decision or state transition that violates the contract. Review each changed line.
6. **Guard.** Run the regression, the control case, and the rest of the test suite. Explain what you verified.

## First drills

| Failure | What to investigate | Browser exercise |
| --- | --- | --- |
| A cache recomputes a value | Distinguish a valid cached result from a missing key. Check both the value and number of lookups. | [Run the Python cache bug](https://bugger.in/challenges/the-cache-that-forgets?utm_source=github&utm_medium=referral&utm_campaign=debugging_handbook#code-workbench) |
| Signed timestamps appear out of order | Trace a negative and a positive timestamp from JSON input to chart points. Verify ascending numeric order. | [Run the JavaScript timestamp bug](https://bugger.in/challenges/the-ticks-that-forget-the-past?utm_source=github&utm_medium=referral&utm_campaign=debugging_handbook#code-workbench) |
| A retriever chooses an unrelated document | Score one aligned vector and one unrelated vector by hand, then compare the observed ranking. | [Run the Python retrieval bug](https://bugger.in/challenges/ai-retrieval-ranking?utm_source=github&utm_medium=referral&utm_campaign=debugging_handbook#code-workbench) |
| A cursor skips posts with equal timestamps | Split a set of tied items across two pages. Compare the combined sequence to the full sorted list. | [Open the pagination drill](https://bugger.in/challenges/meta-feed-pagination?utm_source=github&utm_medium=referral&utm_campaign=debugging_handbook) |
| A paged cache corrupts a branch | Fork a partly filled block and append different tokens to each branch. Verify both resulting histories and block lifetimes. | [Open the paged KV lab](https://bugger.in/challenges/llm-paged-kv-cache?utm_source=github&utm_medium=referral&utm_campaign=debugging_handbook) |

The first three drills run visible checks in the browser. Sign in when you want to submit for full grading and save your work. The remaining drills use the signed-in grading workflow.

## A 45-minute mock round

| Time | Evidence to produce |
| --- | --- |
| 0–5 minutes | A minimal failing input and the expected output |
| 5–15 minutes | A map of the program flow and a hypothesis |
| 15–35 minutes | An observed test or trace and a focused repair |
| 35–45 minutes | A regression check, a control check, and a two-minute explanation |

Review the result with a partner. Give one point each for a reproducible failure, a hypothesis backed by an observation, an accepted repair, and a regression check that fails on the starter and passes after the change. Discuss the scope of the patch and any tradeoffs separately.

[Open the live debugging interview guide](https://bugger.in/guides/debugging-interview?utm_source=github&utm_medium=referral&utm_campaign=debugging_handbook)

## License

The handbook text is available under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Attribution: Bugger and its contributors.

Discuss your investigation in [GitHub Discussions](https://github.com/Shrey327/debugging-interview-handbook/discussions). Include the failing input, the expected behavior, and the observation that changed your mind.
