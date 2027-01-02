# SERP API and LLM Scraping API Benchmark

A daily benchmark of SERP APIs and LLM scraping APIs: the success rate and response time of [cloro](https://cloro.dev/), Bright Data, Oxylabs, DataForSEO, SerpApi and SearchApi on the same prompts, over the last 30 days. It covers ChatGPT, Gemini, Google AI Mode, Bing AI Mode and Google Search. Bing AI Mode and SearchApi joined in November 2026, so their cells fill in once a pair has 1,000 attempts in the window. The tables refresh every day from [`data/benchmark.json`](data/benchmark.json).

<!-- BEGIN window -->
Window: 2026-12-03 to 2027-01-01 (30 days). Generated 2027-01-02.
<!-- END window -->

## Which API is the most reliable on each engine?

<!-- BEGIN leaders -->
- **ChatGPT:** highest success rate SearchApi (100.0%), fastest SearchApi (18.3 s).
- **Gemini:** highest success rate cloro (99.4%), fastest SearchApi (15.1 s).
- **Google AI Mode:** highest success rate SearchApi (100.0%), fastest SerpApi (5.4 s).
- **Bing AI Mode:** highest success rate SearchApi (99.4%), fastest SearchApi (19.7 s).
- **Google Search:** highest success rate SerpApi (100.0%), fastest SerpApi (1.7 s).
<!-- END leaders -->

## What success rate should you expect from an LLM scraping API?

Share of requests that returned a result, on the same full-sentence prompts for every API. A dash means the API was not measured on that engine.

<!-- BEGIN success -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 99.3% | 83.9% | 99.0% | 95.4% | – | 100.0% |
| Gemini | 99.4% | 87.7% | 99.1% | 92.9% | – | 99.0% |
| Google AI Mode | 99.6% | 87.0% | 97.8% | 96.2% | 98.3% | 100.0% |
| Bing AI Mode | 98.9% | – | – | – | – | 99.4% |
<!-- END success -->

## How do the APIs compare on latency?

Mean seconds from request to result, over the successful calls. "n/a" means the API succeeded on fewer than 7 days of the window, which is too few for a stable mean.

<!-- BEGIN latency -->
| Engine | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| ChatGPT | 39.4 s | 132.0 s | 74.0 s | 24.0 s | – | 18.3 s |
| Gemini | 19.6 s | 128.1 s | 32.4 s | 25.8 s | – | 15.1 s |
| Google AI Mode | 12.5 s | 82.3 s | 23.5 s | 20.2 s | 5.4 s | 9.3 s |
| Bing AI Mode | 22.7 s | – | – | – | – | 19.7 s |
<!-- END latency -->

## What success rate should you expect from a Google scraping API?

Short keywords and a plain request, the same keywords for every API.

<!-- BEGIN search -->
| Google Search | cloro | Bright Data | Oxylabs | DataForSEO | SerpApi | SearchApi |
|---|---|---|---|---|---|---|
| Success rate | 99.4% | – | 98.3% | 98.3% | 100.0% | 100.0% |
| Mean latency | 5.2 s | – | 52.4 s | 10.4 s | 1.7 s | 4.2 s |
<!-- END search -->

## Which SERP API returns the most of the Google results page?

Share of full-sentence questions sent to Google Search on which each API returned the block. A failed request counts as not returned.

<!-- BEGIN features -->
| Block | cloro | SerpApi |
|---|---|---|
| Returned a result | 88.9% | 96.7% |
| Organic results | 88.7% | 96.7% |
| People Also Ask | 80.8% | 89.8% |
| AI Overview | 83.9% | 93.7% |
| AI Overview sources | 66.1% | 75.7% |
| AI Overview citation pills | 61.0% | 75.4% |
| Related searches | 61.8% | 74.7% |
| Local results | 7.8% | 11.1% |
| Shopping cards | 4.5% | 3.7% |
| Knowledge graph | 2.2% | 10.5% |

Share of 12,649 cloro and 12,651 SerpApi responses that contain each block.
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
