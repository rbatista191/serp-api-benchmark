# SERP API and LLM Scraping API Benchmark

A daily benchmark of SERP APIs and LLM scraping APIs: the success rate and response time of [cloro](https://cloro.dev/), Bright Data, Oxylabs, DataForSEO, SerpApi and SearchApi on the same prompts, over the last 30 days. It covers ChatGPT, Gemini, Google AI Mode, Bing AI Mode and Google Search. Bing AI Mode and SearchApi joined in November 2026, so their cells fill in once a pair has 1,000 attempts in the window. The tables refresh every day from [`data/benchmark.json`](data/benchmark.json).

<!-- BEGIN window -->
Window: 2026-11-08 to 2026-12-07 (30 days). Generated 2026-12-08.
<!-- END window -->

## Which API is the most reliable on each engine?

<!-- BEGIN leaders -->
- **ChatGPT:** highest success rate SearchApi (100.0%), fastest SearchApi (17.5 s).
- **Gemini:** highest success rate SearchApi (99.4%), fastest SearchApi (13.4 s).
- **Google AI Mode:** highest success rate cloro (99.8%), fastest SerpApi (6.5 s).
- **Bing AI Mode:** highest success rate cloro (98.7%), fastest SearchApi (22.9 s).
- **Google Search:** highest success rate SearchApi (100.0%), fastest SerpApi (2.5 s).
<!-- END leaders -->

## What success rate should you expect from an LLM scraping API?

Share of requests that returned a result, on the same full-sentence prompts for every API. A dash means the API was not measured on that engine.

<!-- BEGIN success -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 99.7% | 83.9% | 98.4% | 99.8% | – | 100.0% |
| Gemini | 99.0% | 92.7% | 99.2% | 94.9% | – | 99.4% |
| Google AI Mode | 99.8% | 79.6% | 98.3% | 98.9% | 99.3% | 99.4% |
| Bing AI Mode | 98.7% | – | – | – | – | 96.6% |
<!-- END success -->

## How do the APIs compare on latency?

Mean seconds from request to result, over the successful calls. "n/a" means the API succeeded on fewer than 7 days of the window, which is too few for a stable mean.

<!-- BEGIN latency -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 43.8 s | 103.2 s | 86.8 s | 24.5 s | – | 17.5 s |
| Gemini | 41.5 s | 96.6 s | 31.5 s | 27.2 s | – | 13.4 s |
| Google AI Mode | 14.0 s | 87.1 s | 27.8 s | 12.8 s | 6.5 s | 7.9 s |
| Bing AI Mode | 32.0 s | – | – | – | – | 22.9 s |
<!-- END latency -->

## What success rate should you expect from a Google scraping API?

Short keywords and a plain request, the same keywords for every API.

<!-- BEGIN search -->
| Google Search | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| Success rate | 99.9% | – | 92.0% | 99.9% | 99.9% | 100.0% |
| Mean latency | 5.2 s | – | 45.2 s | 8.4 s | 2.5 s | 3.8 s |
<!-- END search -->

## Which SERP API returns the most of the Google results page?

Share of full-sentence questions sent to Google Search on which each API returned the block. A failed request counts as not returned.

<!-- BEGIN features -->
| Block | cloro | SerpApi |
|---|---|---|
| Returned a result | 98.5% | 88.8% |
| Organic results | 98.5% | 88.8% |
| People Also Ask | 87.3% | 76.7% |
| AI Overview | 85.4% | 85.8% |
| AI Overview sources | 70.4% | 72.7% |
| AI Overview citation pills | 65.6% | 72.5% |
| Related searches | 61.1% | 53.7% |
| Local results | 8.8% | 9.3% |
| Shopping cards | 4.8% | 4.4% |
| Knowledge graph | 2.1% | 8.9% |

Share of 12,656 cloro and 12,652 SerpApi responses that contain each block.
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
