# SERP API and LLM Scraping API Benchmark

A daily benchmark of SERP APIs and LLM scraping APIs: the success rate and response time of [cloro](https://cloro.dev/), Bright Data, Oxylabs, DataForSEO, SerpApi and SearchApi on the same prompts, over the last 30 days. It covers ChatGPT, Gemini, Google AI Mode, Bing AI Mode and Google Search. Bing AI Mode and SearchApi joined in November 2026, so their cells fill in once a pair has 1,000 attempts in the window. The tables refresh every day from [`data/benchmark.json`](data/benchmark.json).

<!-- BEGIN window -->
Window: 2026-11-16 to 2026-12-15 (30 days). Generated 2026-12-16.
<!-- END window -->

## Which API is the most reliable on each engine?

<!-- BEGIN leaders -->
- **ChatGPT:** highest success rate SearchApi (100.0%), fastest SearchApi (19.0 s).
- **Gemini:** highest success rate SearchApi (99.2%), fastest SearchApi (14.9 s).
- **Google AI Mode:** highest success rate SearchApi (100.0%), fastest SerpApi (6.1 s).
- **Bing AI Mode:** highest success rate cloro (99.0%), fastest SearchApi (23.3 s).
- **Google Search:** highest success rate SearchApi (100.0%), fastest SerpApi (2.2 s).
<!-- END leaders -->

## What success rate should you expect from an LLM scraping API?

Share of requests that returned a result, on the same full-sentence prompts for every API. A dash means the API was not measured on that engine.

<!-- BEGIN success -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 99.9% | 82.7% | 98.0% | 98.4% | – | 100.0% |
| Gemini | 99.1% | 87.6% | 98.6% | 94.3% | – | 99.2% |
| Google AI Mode | 99.9% | 76.7% | 97.6% | 98.5% | 99.0% | 100.0% |
| Bing AI Mode | 99.0% | – | – | – | – | 98.1% |
<!-- END success -->

## How do the APIs compare on latency?

Mean seconds from request to result, over the successful calls. "n/a" means the API succeeded on fewer than 7 days of the window, which is too few for a stable mean.

<!-- BEGIN latency -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 40.1 s | 110.3 s | 79.6 s | 24.2 s | – | 19.0 s |
| Gemini | 37.6 s | 117.5 s | 31.1 s | 27.6 s | – | 14.9 s |
| Google AI Mode | 13.2 s | 91.1 s | 26.9 s | 14.5 s | 6.1 s | 8.4 s |
| Bing AI Mode | 28.7 s | – | – | – | – | 23.3 s |
<!-- END latency -->

## What success rate should you expect from a Google scraping API?

Short keywords and a plain request, the same keywords for every API.

<!-- BEGIN search -->
| Google Search | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| Success rate | 99.9% | – | 96.0% | 99.8% | 99.9% | 100.0% |
| Mean latency | 5.1 s | – | 50.2 s | 10.3 s | 2.2 s | 4.2 s |
<!-- END search -->

## Which SERP API returns the most of the Google results page?

Share of full-sentence questions sent to Google Search on which each API returned the block. A failed request counts as not returned.

<!-- BEGIN features -->
| Block | cloro | SerpApi |
|---|---|---|
| Returned a result | 97.8% | 90.0% |
| Organic results | 97.7% | 90.0% |
| People Also Ask | 88.2% | 80.4% |
| AI Overview | 87.6% | 87.1% |
| AI Overview sources | 71.1% | 72.2% |
| AI Overview citation pills | 66.0% | 72.1% |
| Related searches | 61.6% | 61.1% |
| Local results | 8.7% | 9.6% |
| Shopping cards | 4.8% | 3.8% |
| Knowledge graph | 2.1% | 9.0% |

Share of 12,682 cloro and 12,678 SerpApi responses that contain each block.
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
