# Endocrinology Medical Research Papers 2025 v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Medical Research Publications v2 Directory** (3,500,004 total rows across global peer reviewed biomedical research lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Endocrinology Medical Research Papers 2025 v2"
```

## Sample Schema

Columns: `title`, `pmid`, `year`, `journal`, `pub_type`, `specialty`, `doi`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-med-research-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
