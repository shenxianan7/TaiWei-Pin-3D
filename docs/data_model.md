# TaiWei 3D FLOW Agent — SI2-AI Data Model

> Aligned with SI2-AI specification for EDA experiment management
> Updated: 2026-07-28

## 1. Entity-Relationship Diagram

```
Experiment 1──N Run 1──1 Metrics
    │                   │
    │                   ├── FinalMetrics (HB_VIA, DRC, WNS, WL, ECP)
    │                   └── IntermediateMetrics (12 stage metrics)
    │
    1──N ParameterConfig
    │
    1──1 GPState
    │
    1──1 SchedulerState
```

## 2. Entity Definitions

### 2.1 Experiment

Top-level optimization session.

| Field | Type | Description |
|-------|------|-------------|
| `experiment_id` | string(UUID) | Unique experiment identifier |
| `tech` | string | PDK/platform: `asap7_3D`, `sky130hd` |
| `case` | string | Design: `ibex`, `gcd`, `aes`, `jpeg` |
| `iterations` | integer | Total optimization iterations planned |
| `batch_size` | integer | Configurations per iteration |
| `keep_top` | integer | Winners kept per iteration |
| `candidate_mode` | enum | `llm`, `hybrid`, `bo` |
| `three_stage_llm` | boolean | Whether 3-stage LLM is enabled |
| `aug_level` | integer(0-3) | LLM diagnostic augmentation level |
| `timestamp_start` | datetime(ISO8601) | Experiment start time |
| `timestamp_end` | datetime(ISO8601) | Experiment end time |
| `status` | enum | `running`, `completed`, `failed`, `early_stop` |
| `total_workers` | integer | Parallel workers used |
| `total_runs` | integer | Total runs executed |
| `best_composite_ppa` | float | Best composite PPA achieved |

### 2.2 Run

Single OpenROAD flow execution.

| Field | Type | Description |
|-------|------|-------------|
| `run_id` | string(UUID) | Unique run identifier |
| `experiment_id` | string(UUID) | FK -> Experiment |
| `iteration` | integer | Which iteration (1-based) |
| `label` | string | Human-readable label |
| `flow_variant` | string | OpenROAD variant directory name |
| `params` | JSON | 16-parameter configuration |
| `metrics` | JSON | Final metrics |
| `intermediate_metrics` | JSON | 12 stage-level metrics |
| `intermediate_score` | float | Weighted intermediate PPA score |
| `quality_score` | float | Smart Filter V2 quality score |
| `eliminated` | boolean | Whether eliminated this iteration |
| `elapsed_sec` | float | Wall-clock execution time |
| `success` | boolean | Whether flow completed |
| `killed_mid_run` | boolean | Whether killed by doomed-check |
| `recovered` | boolean | Whether auto-recovery succeeded |
| `weights_used` | tuple(float,float,float) | (alpha, beta, gamma) |

### 2.3 Parameter Configuration

16 tunable parameters across 5 stages:

| # | Parameter | Type | Range | Default | Stage |
|---|-----------|------|-------|---------|-------|
| 1 | CORE_UTILIZATION | int | 20-65 | 40 | placement |
| 2 | PLACE_DENSITY_LB_ADDON | float | 0.02-0.30 | 0.10 | placement |
| 3 | OUTER_ITERATIONS | int | 1-5 | 3 | placement |
| 4 | CTS_CLUSTER_SIZE | int | 8-50 | 20 | cts |
| 5 | CTS_CLUSTER_DIAMETER | int | 40-150 | 80 | cts |
| 6 | GRT_LAYER_ADJUSTMENT | float | 0.1-0.9 | 0.5 | grt |
| 7 | TNS_END_PERCENT | int | 50-100 | 100 | grt |
| 8 | MIN_ROUTING_LAYER | int | 1-4 | 2 | grt |
| 9 | DETAILED_ROUTE_END_ITERATION | int | 8-40 | 20 | drt |
| 10 | OR_K | float | 0.3-2.5 | 1.0 | drt |
| 11 | util_safe | float | 0.3-0.85 | 0.60 | split-net |
| 12 | util_alpha | float | 8-20 | 12.0 | split-net |
| 13 | util_weight | float | 0.5-2.0 | 1.0 | split-net |
| 14 | hbt_weight | float | 1.0-4.0 | 2.5 | split-net |
| 15 | area_weight | float | 200-600 | 400.0 | split-net |
| 16 | high_util_forbid | float | 0.6-0.95 | 0.85 | split-net |

**6 Constraint Rules:** R1 (util+padding), R2 (util+split mismatch), R3 (hbt+area imbalance), R4 (CTS geometry), R5 (TNS+density), R6 (GRT+DRT coherence).

### 2.4 Metrics

**Final (5):** `route__hb_via__count__phys`, `route__drc_errors`, `timing__setup__ws`, `wire_length`, `ecp`

**Composite PPA:** `HB_VIA/600 + DRC/100 + |WNS|/50*0.8 + WL/100000*0.1 + ECP/900*0.3`

**Intermediate (12):** `place_wns`, `place_hpwl`, `place_area`, `lgup_wns`, `lgup_hpwl`, `lgbot_wns`, `cts_wns`, `ctspost_wns`, `grt_wl`, `grt_vias`, `drt_time`, `drt_peak`

**Design-specific:** ibex 3D flow stops at GRT (no DRT). Metrics sourced from stage reports rather than `openroad_eval.json`.

### 2.5 GP State

| Field | Type | Description |
|-------|------|-------------|
| `trained` | boolean | Whether GP is trained |
| `n_train_samples` | integer | Training set size |
| `log_likelihood` | float | GP marginal log-likelihood |
| `top_features` | array[(name,relevance)] | Top ARD features |
| `hyperparams` | JSON | Lengthscales, kernel variance, noise |
| `reduced_features` | array[string] | P7 reduced mode features |
| `stable_features` | array[string] | P9 monotonically growing mask |
| `composite_config` | JSON | Composite weight config |

### 2.6 Scheduler State

| Field | Type | Description |
|-------|------|-------------|
| `mode` | enum | `schedule`, `bandit`, `hybrid`, `continuous` |
| `alpha_base`, `beta_base`, `gamma_base` | float | Base quality weights |
| `bandit_weights` | array[float] | Exp3 arm importance weights |
| `bandit_pulls` | array[integer] | Pull counts per arm |
| `best_arm_index` | integer | Index of current best arm |

## 3. Persistence Formats

### JSON Checkpoint (`exp_{tech}_{case}.json`)
```json
{"history": [Run, ...], "iteration": 3, "winners": [...], "tech": "asap7_3D", "case": "ibex"}
```

### XY History CSV (`logs/xy_history_{case}_{tech}.csv`)
16 param columns + composite_score + hb_via + drc + wns + wl + label

### Evolved Prompts (`prompts_storage/evolved_prompts.json`)
```json
{"instructions": {"inspection": "...", "model": "...", "selection": "..."}, "feedback_history": [...]}
```

## 4. SI2-AI Alignment

| SI2-AI Requirement | Implementation |
|--------------------|----------------|
| JSON Schema metrics | `route__<stage>__<metric>` naming convention |
| Experiment traceability | UUID-based IDs + checkpoint per iteration |
| Reproducibility | Full param snapshot per run |
| Cross-experiment compare | XY CSV + `post_process.py --compare` |
| ORM-ready entities | Entity definitions map to SQLAlchemy/Django |
| State persistence | GPState + SchedulerState serializable |
| Plugin architecture | `src/` modular; `CANDIDATE_MODE` swaps optimizer |

## 5. Improvements (Planned)

1. Database backend (SQLite/PostgreSQL) replacing JSON/CSV
2. Schema versioning with migration scripts
3. Web dashboard for convergence visualization
4. Experiment registry with search/filter
5. Streaming metrics during flow execution
