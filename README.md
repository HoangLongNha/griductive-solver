# Griductive Solver

[![CI](https://github.com/HoangLongNha/griductive-solver/actions/workflows/ci.yml/badge.svg)](https://github.com/HoangLongNha/griductive-solver/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-Browser%20UI-61DAFB?style=for-the-badge&logo=react&logoColor=black)](web/)
[![SAT Solver](https://img.shields.io/badge/Solver-DPLL%20%2B%20CNF%20Entailment-6E56CF?style=for-the-badge)](src/griductive/sat/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

Play logic puzzles in a React browser UI backed by a Python Game Engine, CNF encoder, custom DPLL SAT solver, and no-guess entailment agent. Manual verdicts reveal a card only after a formal proof; **Oracle Hint** suggests a forced verdict with minimal supporting clues; and **Auto-Deduce** solves until `SOLVED`, `STUCK`, or `INCONSISTENT` without guessing.

---

## Core Architecture

```text
  Puzzle JSON (puzzles/*.json)
             │
             ▼
  ┌──────────────────────────────┐     ┌──────────────────────────────┐
  │  Logic & CNF Encoder         │────▶│  DPLL SAT Solver             │
  │  (src/griductive/logic/)     │     │  (src/griductive/sat/)       │
  │  • Regions & cardinality     │     │  • Search + solver stats     │
  └──────────────────────────────┘     └──────────────┬───────────────┘
                                                      ▼
  ┌──────────────────────────────┐     ┌──────────────────────────────┐
  │  React Browser UI + HTTP API │◀────│  Entailment & Proof Agent    │
  │  (web/, src/griductive/web/) │     │  (src/griductive/agent/)     │
  │  • Proof ledger & controls   │     │  • Witness reuse & hints     │
  └──────────────────────────────┘     └──────────────────────────────┘
```

| Module | Directory | Responsibilities |
| :--- | :--- | :--- |
| **Logic & Encoding** | `src/griductive/logic/` | CNF encoder (`encoder.py`), cardinality constraints (`cardinality.py`), region modeling (`regions.py`), and puzzle semantics (`semantics.py`). |
| **DPLL SAT Solver** | `src/griductive/sat/` | Custom DPLL SAT solver (`dpll.py`) and search statistics tracking (`statistics.py`). |
| **No-Guess Entailment Agent** | `src/griductive/agent/` | Entailment checks with witness reuse (`entailment.py`), auto-deduction loop (`deduction.py`), hint generation with minimal supporting clues (`hint.py`), knowledge base (`knowledge_base.py`), and proof traces (`trace.py`). |
| **Validation** | `src/griductive/validation/` | Solution uniqueness validator (`uniqueness.py`). |
| **Game Engine & Web Adapter** | `src/griductive/game/`, `src/griductive/web/`, `web/` | Session lifecycle, clue formatting, HTTP API server, and interactive React browser UI. |
| **Benchmarks** | `benchmark/` | Automated benchmark runner (`benchmark/run.py`) and result verifier (`benchmark/verify.py`). |

---

## Run

From the repository root, with Python 3.11 or newer:

```powershell
python -m pip install -r requirements.txt
python main.py --open
```

Alternatively, install in editable mode with `python -m pip install -e '.[dev]'`.

The default address is `http://127.0.0.1:8000`. Use `--port 8765` to change it and `--timeout 10` to set the proof time budget per command. The current React page loads React and Babel from a CDN, so browser startup needs internet access.

### Browser UI Controls

- Choose a case and click **Open File**.
- Click a face-down card to submit a verdict, **Oracle Hint** for a suggested forced move, **Prove One Move** for one proof/reveal, or **Auto-Deduce** for the full deduction loop.
- **Reset Pins** restores the initial board; **Ledger** displays accepted proof steps.
- Cases marked `diagnostic` are valid puzzles intended to demonstrate `STUCK`. Intentionally inconsistent fixture files are rejected by the game loader and remain available to diagnostic tests/benchmarks.
- **Load** and **Reset Pins** remain responsive while proofs run; superseded work cannot overwrite the new board, and a proof timeout reports `TIMEOUT` while preserving the published board and ledger.

---

## Verify & Benchmark

```powershell
python -m pytest -q
python -m pytest tests/test_full_integration.py -q
python -m benchmark.run --include-negative --runs 2 --out-dir benchmark/results
python -m benchmark.verify benchmark/results
```

Production integration tests exercise real modules through the HTTP API, clue/region coverage, uniqueness, privacy, no-guess terminal states, timeouts, and in-flight Load/Restart. Fault injections used for interruptions and inconsistent public input are identified in the tests. The brute-force oracle in `tests/fixture_oracle.py` is test-only.

---

## Shared Interfaces & Docs

- [`docs/CONTRACTS.md`](docs/CONTRACTS.md): interfaces, privacy, and HTTP/session semantics.
- [`schemas/puzzle.schema.json`](schemas/puzzle.schema.json) and [`docs/PUZZLE_SCHEMA.md`](docs/PUZZLE_SCHEMA.md): puzzle structure and semantic constraints.
- [`docs/TEST_CASE_MATRIX.md`](docs/TEST_CASE_MATRIX.md): acceptance cases and integration test mapping.
- [`puzzles/`](puzzles/): playable 3×3 / 4×4 / 5×5 cases and diagnostic fixtures.
- [`main.py`](main.py), [`web/`](web/), [`src/griductive/web/`](src/griductive/web/): React entry point, UI, and HTTP adapter.

---

## License

Distributed under the [MIT License](LICENSE).
