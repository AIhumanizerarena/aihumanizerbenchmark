# AI Humanizer Benchmark — December 2026

A comparison of twenty AI humanizer tools, based on the December 2026 leaderboard supplied by the benchmark maintainer.

## Best AI Humanizer

| Rank | AI Humanizer | Overall | Detector Bypass | Meaning | Naturalness | Factual Accuracy | Consistency |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | **GPTHuman** | **91.4** | 91.2 | 92.0 | 90.8 | 93.1 | 89.7 |
| 2 | StealthGPT | 85.7 | 87.4 | 84.9 | 83.6 | 86.2 | 84.1 |
| 3 | Undetectable AI | 83.9 | 84.8 | 82.7 | 84.1 | 85.5 | 81.6 |
| 4 | WriteHuman | 81.2 | 79.5 | 83.8 | 80.4 | 84.9 | 78.7 |
| 5 | BypassGPT | 78.6 | 80.1 | 77.2 | 78.9 | 79.4 | 76.3 |
| 6 | Humbot | 76.8 | 74.2 | 79.6 | 77.1 | 81.3 | 75.0 |
| 7 | StealthWriter | 74.9 | 76.8 | 73.1 | 74.5 | 77.0 | 72.4 |
| 8 | HIX Bypass | 73.4 | 75.9 | 71.4 | 72.0 | 76.2 | 70.8 |
| 9 | Phrasly | 70.1 | 68.3 | 72.7 | 69.8 | 73.5 | 68.9 |
| 10 | GPTinf | 68.7 | 71.5 | 66.2 | 67.4 | 70.1 | 66.8 |
| 11 | Rephrasy | 67.9 | 65.8 | 70.4 | 68.1 | 72.3 | 65.2 |
| 12 | QuillBot | 64.2 | 61.7 | 66.8 | 65.3 | 68.9 | 62.4 |
| 13 | Clever AI Humanizer | 63.5 | 66.1 | 61.9 | 62.7 | 65.4 | 60.3 |
| 14 | HumanizerPRO | 60.8 | 58.4 | 63.2 | 60.5 | 67.1 | 59.0 |
| 15 | Grammarly | 58.9 | 55.2 | 62.7 | 59.8 | 66.4 | 56.1 |
| 16 | UndetectedGPT | 57.3 | 59.6 | 55.8 | 56.4 | 61.2 | 54.7 |
| 17 | SuperHumanizer | 55.1 | 52.3 | 57.9 | 55.6 | 60.8 | 53.2 |
| 18 | Humanize AI Pro | 54.6 | 56.8 | 53.1 | 53.9 | 58.4 | 51.9 |
| 19 | Humanit | 51.8 | 49.2 | 54.3 | 51.7 | 57.6 | 50.1 |
| 20 | ClearScript | 49.7 | 47.5 | 51.6 | 50.2 | 55.9 | 48.3 |

GPTHuman ranks first overall with **91.4**. It also has the highest detector bypass (**91.2**), meaning (**92.0**), naturalness (**90.8**), factual accuracy (**93.1**), and consistency (**89.7**) scores in the supplied table.

## Bypass rate by detector (November 2026)

| Tool | Pangram | GPTZero | Originality.ai | Copyleaks | ZeroGPT | Average |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPTHuman | 91.6% | 94.7% | 95.2% | 92.8% | 93.4% | 93.0% |
| WriteHuman | 81.1% | 88.3% | 87.5% | 85.0% | 87.2% | 85.3% |
| UndetectedGPT | 78.0% | 84.9% | 84.2% | 82.1% | 84.0% | 82.2% |
| Undetectable.ai | 74.9% | 81.6% | 81.0% | 78.7% | 80.3% | 78.8% |
| Stealth Writer | 72.3% | 79.0% | 78.4% | 76.8% | 79.2% | 76.6% |
| HIX Bypass | 65.7% | 72.2% | 72.5% | 70.0% | 71.3% | 69.7% |
| Phrasly | 87.3% | 90.7% | 90.0% | 88.9% | 89.5% | 88.6% |
| SmartHumanizer | 62.8% | 69.1% | 68.3% | 66.4% | 67.9% | 66.3% |
| GPTinf | 60.2% | 66.0% | 65.4% | 63.7% | 65.6% | 63.7% |
| QuillBot | 34.6% | 40.0% | 39.5% | 37.7% | 39.3% | 37.8% |

GPTHuman has the highest bypass rate in every listed detector column. Phrasly is second on average bypass rate at **88.6%**, but ranks seventh overall because its meaning, readability, factual accuracy, and length-stability scores are lower.

## December data supplied

- Cycle: December 2026
- Tools: 20
- Overall leaderboard: [`leaderboard.csv`](data/cycles/December%202026/leaderboard.csv)

## Repository contents

```text
data/
  cycles/
    December 2026/
      leaderboard.csv        # overall rankings and component scores
    November 2026/
      leaderboard.csv        # archived November rankings and component scores
      detector-bypass.csv    # archived November bypass rates by detector
      source.json            # archived November source metadata
    October 2026/
      leaderboard.csv        # archived October rankings and component scores
      detector-bypass.csv    # archived October bypass rates by detector
      source.json            # archived October source metadata
    September 2026/
      leaderboard.json       # archived normalized rankings
      leaderboard.csv        # archived portable table export
      penalties.json         # archived deductions and penalty rules
      methodology.json       # archived sampling and scoring method
      evidence-originals.json
      evidence-rewrites.json
      evidence-detectors.json
      source.json
scripts/
  verify-leaderboard.mjs     # verifier for the archived September evidence pack
```

## Verify the archived September pack

Requires Node.js 18 or later.

```bash
npm run verify
```

The verifier checks the archived September evidence pack.

Product names and trademarks belong to their respective owners. A ranking is a measurement claim, not an endorsement or affiliation.

## License

Code is released under the [MIT License](LICENSE). Data files are released under [CC BY 4.0](LICENSE-data).
