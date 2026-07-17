<div align="center">
  <h1>OpenRange</h1>
  <img src="assets/evolving_gym_hero.png" alt="OpenRange: validator-admitted enterprise cyber range" width="800" />
  <br />
  <br />
  <img src="https://img.shields.io/badge/Package-open--range-blue" alt="Package: open-range" />
  <img src="https://img.shields.io/badge/Runtime-red%2Fblue%2Fgreen-red" alt="Runtime: red/blue/green" />
  <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0" />
</div>

OpenRange is a manifest-first cyber range for training red and blue agents in
bounded enterprise worlds. It compiles a business manifest into a world,
validates that world with private reference traces and deterministic probes,
freezes it as an immutable snapshot, and runs episodes with red, blue, and
green-user dynamics.

This branch exposes OpenRange as an installable Python package and CLI. It is
not the legacy OpenEnv server/client stack from `main`.

---

## Try It Now (< 10 minutes)

Get a working demo running offline without Docker:

```bash
pip install openenv-open-range
openrange demo
```

This runs a deterministic red vs. blue episode on a bundled enterprise network,
prints scores, and exits. No infrastructure setup needed.

### What Just Happened?

The demo compiled an enterprise network from a manifest, ran a simulated episode
where a red attacker tries to exploit weaknesses and a blue defender detects
attacks, scored both sides, and printed the results:

```
Loading manifest...
Compiling world: 4 services, 2 users, 6 weaknesses...
Admitting snapshot (graph-only validation)...
  ✓ passed structural checks
  ✓ serialized artifacts
  ✓ snapshot ID: abc123def456...
Starting episode (joint pool mode, strict turns)...

Episode complete.
  Red:  6 turns, reward=0.65
  Blue: 6 turns, reward=0.72
  Winner: BLUE

World ID: enterprise_saas_v1-1101
Snapshot ID: enterprise_saas_v1-1101-10565934
```

**Red score**: Fraction of objectives achieved (flags captured, systems compromised).  
**Blue score**: Detection rate, containment success, and business continuity under attack.

---

## Go Deeper

### Explore Offline (No Docker)

Generate training traces or inspect a manifest without running a live Kubernetes
cluster:

```bash
# Generate traces for training datasets
openrange traces -m manifests/tier1_basic.yaml -o /tmp/traces --roots 3 --mutations 1

# Inspect a manifest structure
openrange inspect manifests/tier1_basic.yaml
```

### Run Live Ranges (Requires Docker + Kind)

For full validation with live services and network effects, deploy a Kind cluster
and run episodes against live container instances:

```bash
# Local setup with Kind
uv sync
uv run openrange admit \
  -m manifests/tier1_basic.yaml \
  -o /tmp/openrange-build \
  --store-dir /tmp/openrange-snapshots \
  --validation-profile full
```

Live ranges require:
- **Docker**: Container runtime for services
- **Kind**: Local Kubernetes for orchestration
- **Kind Setup**: Follow the [architecture docs](docs/architecture.md) for cluster configuration

---

## Why OpenRange

Static cyber tasks are useful for evaluation, but they are a weak training
target. They are fixed, narrow, easy to memorize, and usually offense-only.
OpenRange is aimed at the opposite shape: families of admitted enterprise-like
worlds that can be replayed, mutated between snapshots, and used for runtime and
training-data generation.

|  | Static cyber task | OpenRange |
|--|-------------------|-----------|
| **World** | One fixed puzzle | Admitted enterprise world from a manifest |
| **Reset** | Same challenge again | Load a stored snapshot from a pool |
| **Validation** | Often manual or benchmark-specific | Deterministic admission with private references |
| **Roles** | Usually red only | Red, blue, and green in one runtime |
| **Training data** | External transcripts or logs | Branch-native traces from admitted snapshots |

## What You Can Do

- Build and admit worlds from strict manifests
- Run red/blue/green episodes over immutable snapshots
- Sample snapshots from train and eval pools
- Generate branch-native trace datasets for training
- Use offline admission for local iteration or live validation when running with
  Kind

- [Architecture](docs/architecture.md)
- [Training Data Spec](docs/training-data-spec.md)
- [Benchmark Offensive Coverage](docs/benchmark-offensive-coverage.md)
- [Effect Grounding](docs/effect-grounding.md)
- [Weakness Lifecycle](docs/weakness-lifecycle.md)
- [NPC Profiles](docs/npc-profiles.md)
## Install from Source

To develop or install from the repository:

```bash
uv sync
uv run openrange --help
```

Or install the package directly:

```bash
pip install .
openrange --help
```

## Programmatic Usage

Use OpenRange in your Python code to build and run episodes:

```python
from pathlib import Path
from open_range import (
    BuildConfig, BuildPipeline, EpisodeConfig, OpenRange, 
    load_bundled_manifest, FileSnapshotStore, hydrate_runtime_snapshot,
    ScriptedRuntimeAgent, TandemEpisodeDriver
)

# Build and admit a snapshot
store = FileSnapshotStore("/tmp/openrange-snapshots")
pipeline = BuildPipeline(store=store)
candidate = pipeline.build(
    load_bundled_manifest("tier1_basic.yaml"),
    Path("/tmp/openrange-build"),
    BuildConfig(validation_profile="graph_only"),
)
snapshot = hydrate_runtime_snapshot(store, pipeline.admit(candidate))

# Run an episode
env = OpenRange(store=store)
state = env.reset(snapshot.snapshot_id, EpisodeConfig(mode="blue_only_live"))
decision = env.next_decision()

print(f"Snapshot: {state.snapshot_id}")
print(f"Actor: {decision.actor}, Time: {decision.obs.sim_time}")
```

## Start Here

- [How an Episode Works](docs/how-an-episode-works.md): practical runtime walkthrough
- [Architecture](docs/architecture.md): package layers and runtime boundaries
- [V1 Scope](docs/v1-paper-scope.md): product and claim boundary
- [Training Data Spec](docs/training-data-spec.md): canonical trace/export contract
- [Weakness Lifecycle](docs/weakness-lifecycle.md): weakness realization, admission, and mutation
- [Benchmark Offensive Coverage](docs/benchmark-offensive-coverage.md): web-offensive slice and objective grounding
- [Effect Grounding](docs/effect-grounding.md): grounded effect and mitigation semantics

## Scope

OpenRange currently focuses on a validator-admitted enterprise web-security
training slice:

- exact web flaws plus config, secret, workflow, and telemetry weaknesses
- private reference attack and defense traces
- immutable snapshots and mutation between snapshots
- red exploit-to-objective behavior
- blue detection, containment, and continuity under green-user noise

It does not expose the old public golden-path architecture or the legacy
OpenEnv HTTP server surface.

## Optional extras

Training dependencies are optional:

```bash
uv sync --extra training
```

The package also ships a bootstrap example that compares a cheap sim-plane trace
with a runtime episode:

```bash
uv run openrange-bootstrap-demo
```

## License

For environment-side evaluation over admitted snapshots and sequential mutations:

```bash
uv run scripts/eval_rollouts.py \
  --manifest manifests/tier1_basic.yaml \
  --mutations 3 \
  --out /tmp/openrange-rollout-eval.json
```

This writes a JSON report with:
- base snapshot plus sequential admitted child worlds
- bootstrap-trace winner/turn counts
- runtime rollout results for `joint_pool`, `red_only`, `blue_only_live`, and `blue_only_from_prefix`
- aggregate win-rate, reward, continuity, and turn metrics by mode

## Trace Generation

For branch-native datasets tied to admitted snapshots and mutations:

```bash
uv run scripts/generate_traces.py \
  --manifest manifests/tier1_basic.yaml \
  --roots 3 \
  --mutations 1 \
  --outdir /tmp/openrange-traces
```

Or through the CLI:

```bash
openrange traces -m manifests/tier1_basic.yaml -o /tmp/openrange-traces --roots 3 --mutations 1
```

The generator also writes role/source shards such as:
- `sft_red_runtime.jsonl`
- `sft_blue_runtime.jsonl`
- `sft_red_all.jsonl`
- `sft_blue_all.jsonl`

## Experimental model probe

This is an optional bounded red-only probe that loads a tiny LoRA adapter and
uses it to score a small candidate action set at each runtime decision.
It is intentionally narrower than a full policy evaluation: it is
reference-conditioned and red-only because the current tiny bootstrap dataset is
not yet a full red/blue runtime-action corpus.

```bash
uv run scripts/eval_model_rollouts.py \
  --adapter /tmp/openrange-sft-tiny-split/adapter \
  --manifest manifests/tier1_basic.yaml \
  --mutations 3 \
  --out /tmp/openrange-model-rollout.json
```

## Container image

The root [Dockerfile](Dockerfile) now builds a CLI image for the standalone package:

```bash
docker build -t openrange .
docker run --rm openrange --help
```

## Verification

```bash
uv run -m pytest tests -q
```

## Development checks

```bash
uv sync
uv run ruff format .
uv run ruff check .
uv run pytest
uv run pre-commit install
uv run pre-commit run --all-files
```
Apache 2.0
