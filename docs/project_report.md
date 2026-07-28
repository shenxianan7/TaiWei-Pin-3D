# TaiWei 3D FLOW Agent — Project Report

## 1. Overview

LLM + GP co-optimization framework for 3D IC physical design. The agent tunes 16 flow
parameters to minimize composite PPA using a GWTW (Good-Win-Those-Win) parallel
competition loop with GP surrogate models and adaptive smart filtering.

**Thesis:** Multi-Fidelity Diagnostic Augmentation for LLM-Guided EDA Parameter Optimization.
AUG_LEVEL 0->3 ablation framework proves intermediate-stage diagnostics improve LLM proposals.

## 2. Architecture

```
LLM Agent (3-stage: inspect->model->select)
    → Candidate Generation (LLM direction + LHS/GP/EI numerical search)
    → GWTW Parallel Execution (auto-scaled workers, doomed-run early kill)
    → Smart Filter V2 (quality = alpha*PoI + beta*diversity + gamma*uncertainty)
    → GP Surrogate (GPy ARD + BayesianRidge bridge, composite PPA target)
    → Feedback (Exp3 Bandit, Weight Learner, Supervisor)
```

## 3. Key Components

### 3.1 LLM Agent (`agent_3d.py`)
- 3-stage LLM with OpenAI function calling tools (inspect->model->select)
- AUG_LEVEL 0-3 diagnostic augmentation (core thesis contribution)
- Top-K historical anchoring + per-design knowledge base
- ReAct GP config refinement loop
- RAG error diagnosis injection
- Surrogate proxy analysis (Spearman correlation)
- Statistical diagnostics (PCA, feature importance, nonlinearity, clustering)
- Parameter constraint validation (6 rules + bounds enforcement)

### 3.2 Candidate Generation
- `CANDIDATE_MODE=llm`: LLM directly outputs parameter values
- `CANDIDATE_MODE=hybrid`: LLM direction + LHS(200 points) + GP prediction + EI scoring
- `CANDIDATE_MODE=bo`: Pure BO baseline for ablation
- 4 acquisition functions: EI, UCB, PI, AugmentedEI

### 3.3 Smart Filter V2 (`smart_filter_v2.py`)
- Quality formula: `quality_i = alpha_i * GP_PoI + beta_i * diversity + gamma_i * uncertainty`
- Per-candidate weight shifting (P2): high-uncertainty candidates get boosted gamma
- Exp3 Bandit (P4): 15-arm weight learning from per-flow feedback
- State-driven weights (P6): GP log-likelihood determines exploration/exploitation balance
- PPA Safeguard: rescues best-HB_VIA config from diversity-dominated elimination

### 3.4 GP Engine (`gp_predictor.py`)
- GPy RBF kernel with Automatic Relevance Determination
- 16 flow params + 12 intermediate metrics + 1 score = 29-dim feature space
- Multi-objective composite target (P0): HB_VIA + DRC + WNS + WL + ECP
- Incremental warm-start training (P3)
- Bayesian Ridge bridge for early iterations (P10): trains on 3+ samples
- Reduced feature mode (P7): auto-select features when < 10 samples
- Deduplication (P8): merge replayed configs
- Stable feature mask (P9): monotonically growing, never shrinks

### 3.5 Diversity & Constraints
- 16-param RBF kernel diversity (GP-space option)
- ARD lengthscale sharing from GP to diversity kernel (P5)
- 6 parameter constraint rules + bounds enforcement
- LHS seed generation for Iter 1 (replaces hardcoded configs)

### 3.6 Execution Engine
- Resource-aware auto-scaling: `max_workers = min(TOTAL_CPUS/4, TOTAL_RAM_GB/8)`
- Doomed-run monitoring: 3 checkpoints + GP-based should_kill
- Metrics extraction: stage-report fallback for ibex (no DRT stage)
- Auto-recovery on failure
- Convergence detection + early stop

## 4. Data Model (SI2-AI Aligned)

See `docs/data_model.md` for full entity definitions:
- **Experiment**: top-level session with config, status, timestamps
- **Run**: single flow execution with params, metrics, quality scores
- **Metrics**: 5 final + 12 intermediate + composite PPA
- **GPState**: serializable for checkpoint/resume
- **SchedulerState**: Exp3 bandit weights and history

Persistence: JSON checkpoint per iteration, XY CSV for cross-experiment GP reuse,
evolved prompts JSON for TextGrad.

## 5. Configuration

All parameters controllable via environment variables:

| Variable | Purpose |
|----------|---------|
| `CANDIDATE_MODE` | `llm` / `hybrid` / `bo` |
| `THREE_STAGE_LLM` | Enable 3-stage LLM |
| `AUG_LEVEL` | 0-3 diagnostic detail |
| `TOTAL_CPUS` / `TOTAL_RAM_GB` | Resource auto-scaling |
| `MAX_WORKERS` | Manual worker override |
| `SUPERVISOR_ENABLED` | Dual-LLM review |
| `ACQUISITION_REFINE` | GP+EI refinement |
| `OPENAI_API_KEY` / `OPENAI_BASE_URL` | LLM API |

## 6. File Structure

```
agent_3d.py              # LLM agent (active)
experiment_3d.py         # GWTW orchestrator (active)
runner_3d.py             # Flow execution (active)
smart_filter_v2.py       # Smart Filter V2
gp_predictor.py          # GP engine
diversity.py             # 16-param kernel diversity
weight_scheduler.py      # Exp3 bandit scheduler
weight_learner.py        # Metric weight learning
src/                     # Reorganized copies
  agent/supervisor.py    # Dual-LLM + TextGrad
  core/constraints.py    # Parameter validation
  core/acquisition.py    # EI/UCB/PI + LHS refinement
  utils/inspect_3d.py    # Statistical diagnostics
config/opt_config.json   # Per-design configuration
scripts/                 # Utilities
legacy/                  # Archived old versions
docs/                    # Documentation
```

## 7. Status

| Component | Status |
|-----------|--------|
| GWTW optimization loop | Done |
| 3-stage LLM with tools | Done |
| Hybrid candidate generation | Done |
| Smart Filter V2 (P0-P12) | Done |
| GP engine (P0-P10) | Done |
| Resource-aware parallelism | Done |
| Constraints validation | Done |
| RAG error diagnosis | Module ready, needs server deployment |
| Supervisor + TextGrad | Module ready, not yet integrated |
| Multi-fidelity GP (AR1) | Code exists, not integrated |
| Web dashboard | Planned |
| Database backend | Planned |
