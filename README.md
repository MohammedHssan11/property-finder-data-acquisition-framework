# Property Finder Data Acquisition Framework

<div align="center">
  <img src="diagrams/07-hero-diagram.png" alt="Hero Architecture Diagram" width="100%">
</div>

## Overview
This is a high-performance, browserless real estate data acquisition framework designed specifically to reverse-engineer and extract property listings directly from Next.js state payloads. By completely bypassing DOM rendering and headless browsers, this framework achieves extreme throughput, low compute overhead, and high resiliency against frontend visual changes.

## Repository Structure
```text
property_finder_github/
├── scraper/
│   ├── cli.py             # Main Command Line Interface
│   ├── multi_runner.py    # Concurrent region/category execution
│   ├── runner.py          # Core orchestration loop
│   ├── paginator.py       # Next.js pagination discovery
│   ├── parser.py          # DFS JSON parsing and validation
│   ├── details_parser.py  # Secondary layer for property details
│   ├── http_client.py     # Resilient requests wrapper
│   ├── url_builder.py     # Next.js API endpoint construction
│   ├── writer.py          # Streaming JSONL data exporter
│   ├── checkpoint.py      # State recovery management
│   └── config.py          # Category and URL configuration
├── examples/              # Usage guides
├── diagrams/              # Architecture diagrams
├── docs/                  # In-depth technical documentation
├── README.md
├── requirements.txt       # Auto-generated dependencies
└── .gitignore
```

## Code Architecture
The framework separates concerns into distinct layers:
1. **Network Layer (`http_client.py`, `url_builder.py`)**: Intercepts the raw API and handles exponential backoff/jitter.
2. **Orchestration Layer (`runner.py`, `paginator.py`, `checkpoint.py`)**: Manages the crawl lifecycle, pagination limits, and recovery state.
3. **Parsing & Intelligence Layer (`parser.py`, `details_parser.py`)**: Executes a recursive Depth-First Search (DFS) on the `__NEXT_DATA__` payload, bypassing standard DOM parsing. It also enforces mathematical logic to flag suspicious pricing data.
4. **Persistence Layer (`writer.py`)**: Streams output incrementally to `.jsonl` files to prevent Out-Of-Memory (OOM) failures on massive datasets.

## How To Run

### Installation
Ensure Python 3.9+ is installed.
```bash
git clone https://github.com/yourusername/property_finder_github.git
cd property_finder_github
pip install -r requirements.txt
```

### CLI Examples
Run the primary scraper CLI. Provide the target `country` and `category`.

```bash
# Scrape all properties in Egypt
python scraper/cli.py --country eg --category properties

# Scrape all projects in UAE
python scraper/cli.py --country uae --category projects

# Display help menu
python scraper/cli.py --help
```

### Dataset Generation (Concurrent)
Use the `multi_runner.py` to extract multiple pipelines sequentially or concurrently.
```bash
python scraper/multi_runner.py --targets "uae:properties, eg:properties"
```

### Recovery Mode
If the scraper stops due to a network outage or process kill, a `.checkpoint.json` file is stored locally.
Simply re-run the exact same command:
```bash
python scraper/cli.py --country eg --category properties
```
The framework will automatically detect the checkpoint, report `Resuming from page X...`, and continue seamlessly without data duplication.

## Output Format
Data is exported as streaming JSON Lines (`.jsonl`). Each line is a validated Python dictionary representing a single entity.
```json
{"id": 123456, "price": 1500000, "location": "Cairo", "suspicious_price": false, "url": "..."}
```

## License
MIT License.
