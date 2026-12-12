# CLAUDE.md

## What this is

LOFT (Silver*, Chitnis*, Tenenbaum, Kaelbling, Lozano-Perez, "Learning Symbolic Operators for Task and
Motion Planning", IROS 2021, arXiv 2103.00589). From a small set of demonstrations plus random transitions in
a TAMP environment, LOFT learns lifted symbolic operators (preconditions + effects for each action predicate)
with a bottom-up ILP search (BUILP) over NDRs (noisy deictic rules, from the external `ndr` package), and then
plans with them: heuristic search over the learned operators (pyperplan hAdd/hFF heuristics) interleaved with
sampling of continuous action parameters and backtracking against the environment simulator. No neural
networks; "training" is the symbolic operator-learning step and takes milliseconds to seconds on a CPU.

## Layout

- `main.py` - entry point: loads `data/<env>.p` (or collects it with `--collect_data 1`), learns operators
  with `LOFT`, runs the test problems and prints `In total, solved N / M`.
- `args.py` (`--env cover|blocks|painting`, `--collect_data 0|1`, `--start_seed`, `--num_seeds`),
  `settings.py` (all other hyperparameters: number of demos/negatives, BUILP weights, timeouts).
- `approaches/` - `base_approach.py` (training/planning loop with sampling and backtracking),
  `loft.py` (operator learning), `oracle.py` (hand-written operators baseline).
- `envs/` - `cover.py` (1D cover), `blocks.py` (PyBullet Fetch blocks stacking), `painting.py` (pick, wash,
  dry, paint, place objects into a shelf/box), `pybullet_utils.py`, `assets/` (URDFs and countertop pickles).
- `utils.py` - literal/operator manipulation, pyperplan heuristic wrappers, BiRRT motion planner.
- `data_collection.py` - generates demos (with the oracle) and random transitions.
- `data/{cover,blocks,painting}.p` - bundled training data (20 demos + 100/100/2500 random transitions).
- `run.sh` - upstream runner (one env, one seed).

## Build / run (upstream)

```bash
pip install -r requirements.txt           # numpy, pddlgym==0.0.4, pyperplan@main, pybullet
# put https://github.com/tomsilver/ndr on PYTHONPATH as package `ndr`
./run.sh                                  # ENV=cover by default; expect "In total, solved 30 / 30"
python main.py --env painting --start_seed 1 --num_seeds 1 --collect_data 0
```

## Docker (replication)

- `Dockerfile` (`python:3.8-slim-bookworm`, CPU only): pins the 2021-era stack (numpy 1.19.5, scipy 1.6.3,
  matplotlib 3.3.4, pybullet 3.2.5, gym 0.18.0, pillow 7.2.0, pddlgym 0.0.4), pyperplan at commit `ec559e8`
  (Jan 2021, upstream uses `@main`) and NDR at `77311ce` (Dec 2020) on `PYTHONPATH=/opt/ndr_parent`.
  `setuptools 57.5.0` / `wheel 0.37.1` are installed first because newer `wheel` rejects gym 0.18's metadata.
  Runs as non-root user `loft` in `/loft`.
- `docker/run_demo.sh` (default `CMD`): runs `main.py` for each env in `DEMO_ENVS` (default
  `cover blocks painting`) and `DEMO_SEEDS` seeds from `DEMO_START_SEED`, writes logs to `DEMO_LOG_DIR`
  (default a fresh `mktemp -d`), prints one summary line per run and `[demo] RESULT: PASS` if all test
  problems were solved.

```bash
docker build -t osrr/ronuchit__loft_iros_2021:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void osrr/ronuchit__loft_iros_2021:demo          # ~20 s
docker run --rm -e DEMO_SEEDS=5 osrr/ronuchit__loft_iros_2021:demo                          # ~80 s
```

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ronuchit__loft_iros_2021:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ronuchit__loft_iros_2021:demo osrr/ronuchit__loft_iros_2021:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
