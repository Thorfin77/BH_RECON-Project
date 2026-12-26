# BH_RECON Project

> Offensive web reconnaissance CLI for bug bounty hunters and security researchers.

BH_RECON automates three common reconnaissance tasks:

- **Link extraction** — crawl a target website and collect unique internal links.
- **Subdomain enumeration** — discover subdomains using DNS resolution and HTTP analysis.
- **Hidden directory discovery** — brute-force paths and directories with wordlists.

The tool is built around Python threads and time-limited scans so each module can run efficiently and stop cleanly when its time budget is reached.

---

## Features

### Link Extraction
- Headless browser crawling with Playwright
- Extracts all `<a>` links from the target page
- Filters links by the target domain
- Filters out common social media domains
- Removes duplicates
- Saves results to `links.txt`

### Subdomain Enumeration
- DNS-based discovery using `dnspython`
- Wildcard DNS detection
- Wildcard HTTP response hashing (SHA-256)
- Content length, status code, header, and body comparison
- Confidence scoring for each result
- Multi-threaded scanning with a configurable time limit
- Default wordlist: `wordlists/subdomains-top1million-5000.txt`

### Hidden Directory Discovery
- Wordlist-based path brute forcing
- Main-page and wildcard/soft-404 response detection
- SHA-256 body hashing and header/content-length comparison
- Redirect-safe wildcard probing
- Multi-threaded scanning with a configurable time limit
- Default wordlist: `wordlists/common.txt`

---

## Tech Stack

- Python 3.9+ (tested with Python 3.14)
- Playwright (headless Chromium)
- Requests
- dnspython
- colorama
- `ThreadPoolExecutor` for parallel execution

---

## Project Structure

```text
BH_RECON-Project/
├── main_app.py                     # CLI entry point
├── bh_recon/
│   ├── __init__.py
│   ├── links_extraction.py         # Link crawling module
│   ├── subdomains.py               # Subdomain enumeration module
│   └── hidden_directories.py       # Hidden directory scanner module
├── wordlists/
│   ├── common.txt                  # Default directory wordlist
│   └── subdomains-top1million-5000.txt
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Installation

```bash
git clone https://github.com/Thorfin77/BH_RECON-Project.git
cd BH_RECON-Project
```

Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

Install dependencies and the Playwright browser:

```bash
pip install -r requirements.txt
playwright install chromium
```

---

## Usage

Show the CLI help:

```bash
python main_app.py --help
```

### Subdomain Enumeration

```bash
python main_app.py sub -u https://example.com
```

With custom options:

```bash
python main_app.py sub -u https://example.com -th 40 -t 90 -f wordlists/subdomains-top1million-5000.txt
```

| Option | Description | Default |
| --- | --- | --- |
| `-u`, `--url` | Target URL (required) | — |
| `-th`, `--threads` | Number of worker threads | `25` |
| `-t`, `--time` | Maximum scan time in seconds | `80` |
| `-f`, `--file` | Wordlist path | `wordlists/subdomains-top1million-5000.txt` |

### Hidden Directory Discovery

```bash
python main_app.py dirs -u https://example.com
```

With custom options:

```bash
python main_app.py dirs -u https://example.com -th 50 -t 120 -f wordlists/common.txt
```

| Option | Description | Default |
| --- | --- | --- |
| `-u`, `--url` | Target URL (required) | — |
| `-th`, `--threads` | Number of worker threads | `40` |
| `-t`, `--time` | Maximum scan time in seconds | `120` |
| `-f`, `--file` | Wordlist path | `wordlists/common.txt` |

### Link Extraction

```bash
python main_app.py links -u https://example.com -d example.com -t 120
```

| Option | Description | Default |
| --- | --- | --- |
| `-u`, `--url` | Starting URL (required) | — |
| `-d`, `--domain` | Domain used to filter internal links (required) | — |
| `-t`, `--time` | Maximum crawl time in seconds | `120` |

Extracted links are written to `links.txt` in the current working directory.

---

## Python API

The modules can also be imported directly:

```python
from bh_recon.subdomains import subdomain_enumeration
from bh_recon.hidden_directories import hidden_dirs
from bh_recon.links_extraction import all_links

# Subdomain enumeration
subdomain_enumeration("https://example.com", threads=25, max_time=80)

# Hidden directory scan
hidden_dirs("https://example.com", threads=40, max_time=120)

# Link extraction
all_links("https://example.com", "example.com", 120)
```

The `file_path` argument is optional for both `subdomain_enumeration` and `hidden_dirs`; when omitted, the bundled default wordlists are used.

---

## How It Works

### Link Extraction
A headless Chromium page is opened with Playwright and all anchor links are collected from each visited page. Links outside the target domain and social media links are ignored. New internal links are appended to the crawl queue and unique results are saved to `links.txt`.

### Subdomain Enumeration
Each candidate from the wordlist is resolved through DNS. When a wildcard DNS record exists, the resolved IP addresses are compared against the wildcard addresses and the wildcard HTTP response body is hashed. Valid results are scored using DNS and HTTP signals, including status code, content length, and response headers.

### Hidden Directory Discovery
The target root page and a random non-existent path are fetched first to establish baseline content hashes. Every wordlist entry is then requested and compared against those baselines. Responses matching the main page or the wildcard response are ignored, which reduces false positives from custom 404 pages and soft-404 behavior.

---

## Roadmap

- [x] CLI interface
- [x] Default bundled wordlists
- [ ] JSON output support
- [ ] Proxy support
- [ ] Rate limiting control
- [ ] Additional error handling and logging

---

## Disclaimer

This tool is intended for **educational and ethical purposes only**.

- Do **not** use it against systems without explicit permission.
- The author is **not** responsible for any misuse or damage caused by this tool.

---

## Author

- GitHub: [Thorfin77](https://github.com/Thorfin77)
- Project: [BH_RECON-Project](https://github.com/Thorfin77/BH_RECON-Project)
