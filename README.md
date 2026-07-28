# TaiWei-Pin-3D

End-to-end reproducible physical design flow for face-to-face 3D ICs, leveraging Pin3D methodology and OpenROAD for high-quality 3D IC implementation. Verified on ibex / asap7_3D / ord flow.

---

## Documentation

| Document | Audience | Content |
|----------|----------|---------|
| `README.md` | **Humans** | This file — overview, setup, usage |
| `CLAUDE.md` | **AI Agents** | Plugin interface, hooks, env vars, integration guide |
| `docs/project_report.md` | Humans | Technical report with architecture and bug fixes |
| `docs/data_model.md` | Developers | SI2-AI aligned data model |
| `docs/slides.pptx` | Humans | Architecture & workflow slides (3 pages) |

---

## Plugin Architecture (for Main Platform Integration)

TaiWei-Pin-3D is designed as a **plugin module** in the OpenROAD self-evolution platform:

```
Main Platform (Orchestrator)
  │
  ├─ Plugin: TaiWei-Pin-3D (this repo)
  │   ├─ Entry: run_experiments.py
  │   ├─ Pre-hook: env.sh (environment setup)
  │   ├─ Core: Makefile → Tcl scripts (20+ stages)
  │   └─ Post-hook: util/extract_eval_metrics.py → openroad_eval.json
  │
  ├─ Plugin: TaiWei-flow-Agent (agent module)
  │   └─ Calls run_experiments.py via subprocess
  │
  └─ Database Layer (ORM + Schema)
      └─ docs/data_model.md defines entity schema
```

**Plugin manifest:**
```json
{
  "name": "TaiWei-Pin-3D",
  "type": "flow_engine",
  "entry": "run_experiments.py",
  "hooks": { "pre_run": "env.sh", "post_run": "util/extract_eval_metrics.py" },
  "metrics_schema": "docs/data_model.md"
}
```

---

## Quick Start

```bash
source /etc/profile
module use /share/home/wangza/modulefiles
module load openroad/2026a
source env.sh
python3 run_experiments.py --flow ord --tech asap7_3D --case ibex --run-only
```

## Project Structure

```
TaiWei-Pin-3D/
  run_experiments.py      # Entry point / dispatcher
  env.sh                  # Environment setup (pre-run hook)
  Makefile                # Build targets
  designs/                # Design configs (ibex, gcd, aes, jpeg)
  platforms/              # PDK: asap7_3D (verified), nangate45_3D, asap7_nangate45_3D
  scripts_openroad/       # OpenROAD Tcl stage scripts (20+ stages)
  test/                   # CI infrastructure
  util/                   # Metrics extraction (post-run hook)
  docs/                   # Human + Agent documentation
  CLAUDE.md               # Agent-facing instructions
  README.md               # This file (human-facing)
```

## Verified Results (ibex / asap7_3D)

| Metric | Value |
|--------|-------|
| HB VIA Count | 643 |
| DRC Violations | 1308 |
| WNS | -542.57 ps |
| Wire Length | 86361.91 um |
| Cross-Tier Nets | 709 |

## Server Requirements

- ARM64 (Kunpeng-920)
- OpenROAD 2026a (module load openroad/2026a)
- gcc-toolset-12 libstdc++ (configured in env.sh)
- asap7_3D PDK (included)

## License

Contact authors. Fudan University, Zhiang Wang Group.
