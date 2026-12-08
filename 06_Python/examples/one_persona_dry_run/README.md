# One-Persona Offline Output Example

This is a Tier 1 software example generated with the collector's `dry_run` mode. All answers are constructed locally. It made no Lumen requests, used no API key, and spent no coins. The persona and business setting are fictional. The candidate model ID in the frozen configuration is only a configuration field; raw records identify the response source as `offline-demonstration`.

The folder contains six condition records, six raw interview files, and 15 accepted offline call attempts. One persona cannot support the project's uncertainty analysis. Use this folder to inspect the file layout and resolve paths. The Project Audit Starter intentionally rejects it as main model data; do not rename files or remove its labels to bypass that check.

| File or Folder | Purpose |
| --- | --- |
| `dry_run_interviews.json` | Six coded interview records with relative `raw_file` paths |
| `raw/` | Messages, constructed replies, settings, and retry history for each interview |
| `attempts/` | One saved record for each offline call attempt |
| `frozen_plan.json` | Configuration, six-condition schedule, and collector hash |
| `preflight.json`, `usage_after.json` | Explicit offline metadata and zero cost |
| `summary.json` | Counts, completion status, and hashes of saved records |
| `partial_interviews.json` | Collector progress snapshot, complete here |

From a terminal opened in `06_Python`, run:

```bash
python -c "from lumen_collector import check_export; print(check_export('examples/one_persona_dry_run'))"
```

To see how paths resolve, run this in a Python cell from `06_Python`:

```python
import json
from pathlib import Path
folder = Path('examples/one_persona_dry_run')
records = json.loads((folder / 'dry_run_interviews.json').read_text())
assert len(records) == 6
for row in records:
    raw_path = folder / row['raw_file']
    assert raw_path.is_file(), raw_path
    raw = json.loads(raw_path.read_text())
    assert raw['data_origin'] == 'dry_run'
    print(row['condition'], raw_path)
```

In a notebook launched from `06_Python/notebooks`, use `Path('../examples/one_persona_dry_run')` instead. Relative raw paths always start from the directory containing the interview JSON. Keep that directory intact.

A completed live main run uses `interviews.json`; a pilot uses `pilot_interviews.json`. Both retain their own labels and records. Follow the Lumen guide, complete the separate Week 4 pilot, and use only the approved main run for Tier 2 analysis. Preserve this example unchanged so its saved hashes remain useful for a path check.
