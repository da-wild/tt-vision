# Copilot instructions: tt-vision

## Project purpose

Analyze professional table tennis match videos to extract serve and placement statistics
(which serve, to which table zone, led to more points). Later milestone: forehand/backhand
stroke analysis. Python only.

## Data and environment constraints

- Source videos: professional matches, 50 fps, 2-3 fixed camera angles per match.
- Videos are very long. Never load a whole video into memory: stream frames, downscale or crop
  to a region of interest, and run heavy models only on candidate segments.
- Development machine is a laptop (Apple Silicon, 16 GB RAM). Design for slow, resumable batch
  processing, not real time.
- The on-screen scoreboard is unreliable. Treat it as one noisy signal, never as ground truth.
- Tables, venues and camera positions differ between matches. Calibration (table corners,
  pixel-to-table mapping) is per-video configuration, never a global constant.
- Real match footage is never committed to git. Tests use synthetic data.

## Architecture rules

- The pipeline is split into stages, each in its own module under `src/tt_vision/<stage>/`
  (video, calibration, ball, events, analytics).
- Each stage reads artifacts from disk and writes artifacts to disk. No hidden shared state.
  Stages must be idempotent and resumable: skip work whose output already exists and is valid.
- Artifacts live under `data/<video_id>/<stage>/` (gitignored). Use Parquet for tabular data and
  JSON for small metadata and configs.
- Every data structure that crosses a module boundary is a Pydantic model. No raw dicts.
- Every detection or estimate carries a confidence value. Low-confidence results are flagged
  for human review instead of being silently accepted.
- Keep pure logic (geometry, trajectory math, rule checks) separate from I/O so it is testable.
- `cli.py` (Typer) stays thin and only wires library functions together.

## Code style

- Python 3.14, full type hints. `uv run pyright` must pass.
- `uv run ruff check .` and `uv run ruff format .` must pass.
- Use `logging`, not `print`.
- Small functions with clear names. Comments explain why, not what.
- Do not add a dependency without asking first. When approved, add it with `uv add`
  (or `uv add --dev` for development tools).

## Testing

- Every change adds or updates tests (pytest, in `tests/`, mirroring the `src/` layout).
- Prefer synthetic fixtures, for example generated frames or videos, over real footage.
- Before declaring a task done, run:
  `uv run ruff check . && uv run ruff format --check . && uv run pyright && uv run pytest`
- Report the actual command output. Never claim tests pass without running them.

## Evaluation

- Stage accuracy is measured against a small hand-labeled set in `data/labels/`, spanning
  several venues. Keep at least one venue held out entirely and never tune on it.

## How to work

- Work in small steps: one concern per change.
- For non-trivial tasks, state a short plan before writing code.
- Write a failing test first where feasible.
- Do not refactor unrelated code. Do not change CI or project configuration without saying so.
- If requirements are ambiguous, ask instead of guessing.
- If something could not be verified, say so plainly.