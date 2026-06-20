# System Architecture

The Property Finder Data Acquisition Framework is an enterprise-grade extraction pipeline modeled around high-throughput and low-overhead principles.

<div align="center">
  <img src="diagrams/04-component-architecture.png" alt="Component Map" width="100%">
</div>

## Browserless Architecture
Traditional scraping relies on loading complete HTML, CSS, and JS environments using tools like Playwright. This architecture operates at the network protocol layer (HTTP), intercepting raw API state directly. Memory consumption is reduced by 90%, and speed is increased exponentially.

## HTTP Acquisition Layer
A wrapper around `requests.Session()` handles all network I/O. It maintains HTTP keep-alive connections and implements robust resilience.

## DFS Discovery Engine
Modern frontend schema is highly mutable. Instead of relying on hardcoded JSON paths (`data['props']['pageProps']['listings']`), the framework uses a recursive Depth-First Search (DFS) algorithm to locate target arrays, effectively decoupling the scraper from minor UI/frontend schema changes.

## Validation Layer
Data quality is handled at the edge. By identifying mismatches in real estate logic (e.g., a massive property size with a suspiciously low price indicating a down-payment trap), the validation layer flags and classifies records *before* they enter the warehouse.

## Storage Layer (JSONL)
To prevent OOM (Out of Memory) errors on large datasets (65K+ records), the Storage Layer streams data to JSONL files on disk iteratively.

## Checkpoint Layer
Granular `.checkpoint.json` files are written concurrently. If the scraper is terminated by a kernel panic or hard rate limit, it resumes instantly from the exact pagination index it failed on.
