# SERP API and LLM Scraping API Benchmark

A daily benchmark of SERP APIs and LLM scraping APIs: the success rate and response time of [cloro](https://cloro.dev/), Bright Data, Oxylabs, DataForSEO, SerpApi and SearchApi on the same prompts, over the last 30 days. It covers ChatGPT, Gemini, Google AI Mode, Bing AI Mode and Google Search. Bing AI Mode and SearchApi joined in November 2026, so their cells fill in once a pair has 1,000 attempts in the window. The tables refresh every day from [`data/benchmark.json`](data/benchmark.json).

<!-- BEGIN window -->
Window: 2026-11-14 to 2026-12-13 (30 days). Generated 2026-12-14.
<!-- END window -->

## Which API is the most reliable on each engine?

<!-- BEGIN leaders -->
- **ChatGPT:** highest success rate SearchApi (100.0%), fastest SearchApi (19.0 s).
- **Gemini:** highest success rate SearchApi (99.2%), fastest SearchApi (15.0 s).
- **Google AI Mode:** highest success rate SearchApi (100.0%), fastest SerpApi (6.2 s).
- **Bing AI Mode:** highest success rate cloro (98.8%), fastest SearchApi (23.6 s).
- **Google Search:** highest success rate SearchApi (100.0%), fastest SerpApi (2.3 s).
<!-- END leaders -->

## What success rate should you expect from an LLM scraping API?

Share of requests that returned a result, on the same full-sentence prompts for every API. A dash means the API was not measured on that engine.

<!-- BEGIN success -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 99.9% | 83.9% | 97.9% | 99.6% | – | 100.0% |
| Gemini | 99.1% | 90.1% | 98.6% | 94.4% | – | 99.2% |
| Google AI Mode | 99.9% | 77.8% | 97.6% | 98.6% | 99.1% | 100.0% |
| Bing AI Mode | 98.8% | – | – | – | – | 97.9% |
<!-- END success -->

## How do the APIs compare on latency?

Mean seconds from request to result, over the successful calls. "n/a" means the API succeeded on fewer than 7 days of the window, which is too few for a stable mean.

<!-- BEGIN latency -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 41.2 s | 107.1 s | 80.5 s | 24.0 s | – | 19.0 s |
| Gemini | 39.3 s | 111.2 s | 31.0 s | 27.4 s | – | 15.0 s |
| Google AI Mode | 13.5 s | 89.5 s | 26.9 s | 14.2 s | 6.2 s | 8.3 s |
| Bing AI Mode | 29.4 s | – | – | – | – | 23.6 s |
<!-- END latency -->

## What success rate should you expect from a Google scraping API?

Short keywords and a plain request, the same keywords for every API.

<!-- BEGIN search -->
| Google Search | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| Success rate | 99.9% | – | 95.6% | 99.9% | 99.9% | 100.0% |
| Mean latency | 5.4 s | – | 49.8 s | 10.1 s | 2.3 s | 4.3 s |
<!-- END search -->

## Which SERP API returns the most of the Google results page?

Share of full-sentence questions sent to Google Search on which each API returned the block. A failed request counts as not returned.

<!-- BEGIN features -->
| Block | cloro | SerpApi |
|---|---|---|
| Returned a result | 98.6% | 89.6% |
| Organic results | 98.5% | 89.6% |
| People Also Ask | 88.8% | 79.2% |
| AI Overview | 87.7% | 86.7% |
| AI Overview sources | 71.5% | 72.2% |
| AI Overview citation pills | 66.3% | 72.1% |
| Related searches | 61.9% | 56.8% |
| Local results | 8.8% | 9.5% |
| Shopping cards | 4.8% | 4.1% |
| Knowledge graph | 2.1% | 8.9% |

Share of 12,663 cloro and 12,659 SerpApi responses that contain each block.
<!-- END features -->

## How the benchmark works

1. **The same prompts go to every API.** About 420 full-sentence prompts a day go to each AI engine, and 100 short keywords a day go to Google Search. Each API gets the same prompt or keyword.
2. **A result counts only if it comes back.** A failed request counts as not returned.
3. **Latency is a stopwatch on one request.** It runs from the request to the parsed result. Oxylabs returns an AI answer through a job that is polled every 3 seconds, so its AI-engine latency includes up to one poll interval.
4. **The window is the last 30 days.** A pair with fewer than 1,000 attempts in the window, or 50 on Google Search, is left out.
5. **Some pairs are not measured.** A dash in a table means the pair is not in the benchmark. Pairs whose failures come from a plan's rate limit, and not from the API, are left out, because they measure the account.

## FAQ

### Which LLM scraping API is the most reliable for ChatGPT?

See the ChatGPT row in the success-rate table. It is the share of the same ChatGPT prompts that each API returned over the last 30 days.

### Is Oxylabs or Bright Data more reliable for scraping AI answers?

Compare their columns engine by engine. Both get the same prompts, so the difference is the API, not the prompt mix.

### How often is the data updated?

Every day. `data/benchmark.json` is replaced once a day, and a GitHub Action rewrites the tables in this README from it.

### Can I use the data?

Yes. The data and the script are MIT licensed. [`scripts/render.py`](scripts/render.py) builds every table in this README from the JSON file, so you can check each number.

## Data format

`data/benchmark.json` holds:

- `days`: the dates in the window, oldest first.
- `pairs`: one row per API and engine, with `attempts`, `successRatePct` and `latencyS`, cloro's figures on the same prompts (`cloroAttempts`, `cloroSuccessRatePct`, `cloroLatencyS`), and a `daily` series.
- `serpFeatures`: the share of Google Search responses that contain each block, for cloro and SerpApi.
