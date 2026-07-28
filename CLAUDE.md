# CLAUDE.md — Agent-Facing Instructions

## Project Identity

TaiWei-Pin-3D: 3D IC physical design flow engine based on OpenROAD.
Provides `ord` flow: synthesis → floorplan → partition → placement → CTS → routing → final report.

## Plugin Manifest

```json
{
  "name": "TaiWei-Pin-3D",
  "type": "flow_engine",
  "entry": "run_experiments.py",
  "flows": ["ord"],
  "supported_tech": ["asap7_3D"],
  "supported_cases": ["ibex", "gcd", "aes", "jpeg"],
  "hooks": {
    "pre_run": "env.sh",
    "post_run": "util/extract_eval_metrics.py"
  },
  "metrics_schema": "docs/data_model.md"
}
```

## How to Run

```bash
source /etc/profile
module use /share/home/wangza/modulefiles
module load openroad/2026a
source env.sh
python3 run_experiments.py --flow ord --tech asap7_3D --case ibex --run-only
```

## Agent Integration (Python subprocess)

```python
import subprocess, os
env = os.environ.copy()
env["FLOW_VARIANT"] = "agent_<run_id>"
env["DETAILED_ROUTE_END_ITERATION"] = "8"
proc = subprocess.Popen(
    ["python3", "-u", "run_experiments.py", "--flow", "ord",
     "--tech", "asap7_3D", "--case", "ibex", "--run-only"],
    cwd="/path/to/TaiWei-Pin-3D", env=env,
    stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True
)
```

## Environment Variables (Hook Interface)

| Variable | Default | Stage |
|----------|---------|-------|
| `FLOW_VARIANT` | (auto) | Output isolation |
| `DETAILED_ROUTE_END_ITERATION` | 20 | DRT (ibex: use 8) |
| `CORE_UTILIZATION` | 40 | Placement |
| `PIN3D_UTIL_SAFE` | 0.60 | Split-net |
| `PIN3D_HBT_WEIGHT` | 2.5 | Split-net |
| `PIN3D_UTIL_ALPHA` | 12.0 | Split-net |
| `PIN3D_UTIL_WEIGHT` | 1.0 | Split-net |
| `PIN3D_AREA_WEIGHT` | 400.0 | Split-net |
| `PIN3D_HIGH_UTIL_FORBID` | 0.85 | Split-net |

## Output (Post-Run Hook)

After flow completes, metrics are available at:
- `reports/<tech>/<case>/<variant>/openroad_eval.json`
- `logs/<tech>/<case>/<variant>/final_summary.txt`

Parse with `util/extract_eval_metrics.py` for structured JSON output.

## Directory Structure

```
TaiWei-Pin-3D/
  run_experiments.py      ← Entry point
  env.sh                  ← Environment (pre-run hook)
  Makefile                ← Build system
  designs/                ← Per-design configs
  platforms/              ← PDK libraries (asap7_3D verified)
  scripts_openroad/       ← OpenROAD Tcl stage scripts (20+ stages)
  test/                   ← CI test shards
  util/                   ← Metrics extraction (post-run hook)
  docs/                   ← Human docs + data model + slides
  README.md               ← Human-facing documentation
  CLAUDE.md               ← This file (agent-facing)
```

## Server Requirements

- ARM64 (Kunpeng-920)
- OpenROAD 2026a (module load openroad/2026a)
- gcc-toolset-12 libstdc++ (set in env.sh)
- Only asap7_3D verified; other techs require Cadence tools
