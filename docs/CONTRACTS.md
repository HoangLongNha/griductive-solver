# CONTRACTS.md — Griductive Solver v1.0

**Status: finalized contract (aligned with release v1.0.0).**
Grounding: CSC14003 AI Project 2, pages 2–8. Technology and interfaces below document the team's ratified architecture and APIs for the final v1.0.0 submission.

## 0. Architecture / privacy boundary

`GUI -> Controller -> GameSession` and `Controller -> LogicAgent -> CNFEncoder -> DPLL`.
GameSession alone owns the full `Puzzle` and hidden truth/hidden clues. All logic paths receive immutable `PublicState` projections only. No direct `GameSession._puzzle` access outside `game/`.
The Engine's `submit_verdict` delegates logical provability to a `VerdictOracle` injected during construction, operating only on `snapshot()`; revealing a card occurs ONLY after accepted proof and hidden-solution integrity check. A rejected verdict leaves state unchanged.

## 1. Shared data model (`models.py`, VT1)

```python
from dataclasses import dataclass
from enum import Enum
from typing import Literal, Mapping, Protocol

CellId = str  # e.g. "A1"; row-major A1, B1, C1, A2, ...
Var = int     # 1-based positive variable ID; negative integer = negated literal
Clause = tuple[int, ...]

class Status(str, Enum):
    CRIMINAL = "CRIMINAL"
    INNOCENT = "INNOCENT"

class VerdictStatus(str, Enum):
    ACCEPTED = "ACCEPTED"
    NOT_PROVABLE = "NOT_PROVABLE"
    CONTRADICTED = "CONTRADICTED"
    INCONSISTENT = "INCONSISTENT"

class Inference(str, Enum):
    CRIMINAL = "CRIMINAL"
    INNOCENT = "INNOCENT"
    UNKNOWN = "UNKNOWN"
    INCONSISTENT = "INCONSISTENT"

@dataclass(frozen=True)
class Region:
    type: Literal["row", "column", "neighbors", "cells"]
    index: int | str | None = None
    cell: CellId | None = None
    cells: tuple[CellId, ...] = ()

@dataclass(frozen=True)
class Clue:
    id: str
    kind: Literal["FACT", "SAME", "DIFFERENT", "EXACTLY", "AT_LEAST", "AT_MOST", "PARITY", "COMPOUND"]
    data: Mapping  # recursively frozen and detached from caller data; no NLP

@dataclass(frozen=True)
class PublicCard:
    cell: CellId
    name: str
    profession: str
    revealed: bool
    known_status: Status | None
    clue: Clue | None

@dataclass(frozen=True)
class PublicState:
    puzzle_id: str
    size: int
    cards: tuple[PublicCard, ...]  # row-major

@dataclass(frozen=True)
class CNF:
    clauses: tuple[Clause, ...]
    primary_count: int
    variable_count: int  # includes all auxiliary variables
    # IDs 1..primary_count are primary; aux begin primary_count+1

@dataclass(frozen=True)
class SATStats:
    decisions: int
    propagations: int
    backtracks: int
    runtime_s: float

@dataclass(frozen=True)
class SATResult:
    is_sat: bool
    assignment: dict[int, bool] | None  # COMPLETE 1..variable_count if SAT
    stats: SATStats

@dataclass(frozen=True)
class SubmitResult:
    outcome: VerdictStatus
    state: PublicState
    newly_revealed: CellId | None
    message: str = ""
```

Conventions: `True = Criminal`; `False = Innocent`. Variables map deterministically by row-major board cell, NOT by display name. `CNF` includes auxiliary variables separate from the primary prefix; empty clause means UNSAT and empty conjunction means SAT. Public snapshot is a NEW immutable projection each time; fields `known_status`/`clue` are `None` for face-down cards.

`Clue.data` recursively copies and freezes nested mappings and sequences: mappings are read-only and lists become tuples. Mutating the source data after construction must not change a clue. Snapshot construction must detach all nested data from Engine state; a frozen dataclass alone is insufficient. Constructing a face-down `PublicCard` with non-null `known_status` or `clue` raises `ValueError`.

Mapping helpers in `models.py`:

```python
def cell_to_var(cell: CellId, size: int) -> Var: ...
def var_to_cell(var: Var, size: int) -> CellId: ...
```

For a board of size N, `var = (row - 1) * N + column`, with rows and columns numbered from 1. A 3x3 board maps A1=1, B1=2, C1=3, A2=4 through C3=9. Helpers support integer sizes 1..26 with single uppercase column letters. Invalid sizes, coordinates, and non-primary variable IDs raise `ValueError`; auxiliary IDs have no board cell.

*Runtime schema note (`v1.0.0`):* While `models.py` keeps the baseline frozen `Region` and `Clue` dataclasses above, `logic/regions.py`, `logic/extensions.py`, `game/loader.py`, and `schemas/puzzle.schema.json` additionally support extended spatial region types (`above`, `below`, `left_of`, `right_of`, `corners`, `edges`, `boundary`, `between`, `common_neighbors`, `intersection`), the third extension kind `CONNECTED`, and optional target `status` (`CRIMINAL` / `INNOCENT`) on counting/parity/connected clues.

## 2. Game Engine API (VT1)

```python
class VerdictOracle(Protocol):
    def classify_one(self, state: PublicState, cell: CellId) -> Inference: ...

class GameSession:
    def __init__(self, puzzle: "Puzzle", oracle: VerdictOracle): ...
    def snapshot(self) -> PublicState: ...
    def submit_verdict(self, cell: CellId, status: Status) -> SubmitResult: ...
    def restart(self) -> PublicState: ...
    def fork(self, oracle: VerdictOracle) -> "GameSession": ...

def load_puzzle(path: str) -> "Puzzle": ...
```

`load_puzzle`: check JSON Schema + runtime semantic validation from `PUZZLE_SCHEMA.md`. Invalid clue/region -> `PuzzleValidationError`. `GameSession.submit_verdict` snapshots KB, calls oracle, rejects UNKNOWN as NOT_PROVABLE; opposite entailed -> CONTRADICTED; INCONSISTENT -> INCONSISTENT; accepted -> reveal card/status/clue. All outcomes populate descriptive feedback in `SubmitResult.message`. `GameSession.fork` clones the mutable revealed set while keeping the immutable private `Puzzle` shared internally so concurrent web operations cannot leak or race. If a proved claim differs from the hidden solution, raise `PuzzleIntegrityError` without revealing. Never consult hidden truth to decide whether a claim is **provable**. Revealed statuses/clues are always true regardless of the owner's status.

## 3. Logic & CNF encoder (VT2)

```python
def resolve_region(region: Region, size: int) -> tuple[CellId, ...]: ...
def evaluate_clue(clue: Clue, full_assignment: dict[CellId, bool], size: int) -> bool: ...
def encode_kb(public: PublicState) -> CNF: ...
def encode_full_clues(puzzle: "Puzzle") -> CNF: ...  # validation/uniqueness only; NEVER called from agent
```

`encode_kb` reads revealed clues and known statuses ONLY, adds `[v]` or `[-v]` clauses for each known verdict, and allocates auxiliary variables deterministically. Supports 6 core clue types, 3 extensions (`PARITY`, `COMPOUND`, `CONNECTED`), optional target `status`, and all core/spatial region types. `evaluate_clue` must NOT call `encode_kb`, DPLL or solver. Semantic equivalence: for each primary assignment A, A satisfies clue iff there EXISTS an extension of auxiliary values satisfying encoding.

Canonical direct CNF without auxiliary variables is used up to `DIRECT_CLAUSE_LIMIT = 256` clauses (`comb(n, k+1) <= 256` for counting; `2^(n-1) <= 256` for `PARITY`; `2^n <= 256` for `CONNECTED`):
- AT_MOST k: for every (k+1)-subset of region add disjunction of negated literals;
- AT_LEAST k: for every (n-k+1)-subset add disjunction of positive literals;
- EXACTLY k = both;
- COMPOUND: `(p1 AND ... AND pm) -> q` encodes as a single clause `(-p1 OR ... OR -pm OR q)` (0 auxiliary variables).
When a region exceeds `DIRECT_CLAUSE_LIMIT = 256` clauses, the encoder falls back to deterministic `AuxPool` encodings: Sinz (2005) sequential counter for cardinality, Tseitin XOR chain for `PARITY`, and bounded reachability encoding for `CONNECTED`. Boundary cases k=0, k=n, empty clause and tautologies are handled explicitly. Count clauses, primary and auxiliary variables.

## 4. DPLL SAT solver (VT3)

```python
def solve(
    cnf: CNF,
    assumptions: tuple[int, ...] | Sequence[int] = (),
    *,
    timeout_s: float | None = None,
) -> SATResult: ...
```

No external SAT solving library for main algorithm. Must perform unit propagation to fixpoint, conflict detection, deterministic variable selection (e.g. smallest unassigned ID), recursive branching, backtracking. Return complete model when SAT, UNSAT otherwise. Count decisions, propagations and backtracks with documented definitions, measure wall clock with `perf_counter()`. Temporary assumptions must not mutate input CNF. If an assumption contradicts another or an existing unit clause => UNSAT.

Unfinished queries raise typed exceptions: `SolverTimeout` for a time limit and `SolverCancelled` for explicit cancellation. Neither means UNSAT or logical UNKNOWN. No incomplete query may justify accepting a verdict or revealing a card. `SATResult` represents completed SAT/UNSAT queries only.

## 5. Deductive Agent (VT4)

```python
class PublicGamePort(Protocol):
    def snapshot(self) -> PublicState: ...
    def submit_verdict(self, cell: CellId, status: Status) -> SubmitResult: ...

def classify(public: PublicState, encoder, solver) -> dict[CellId, Inference]: ...
def next_forced_verdict(public: PublicState, encoder, solver) -> tuple[CellId, Status] | None: ...
def auto_solve(
    game: PublicGamePort,
    encoder,
    solver,
    *,
    on_step=None,
    oracle_query_log: list["SATQuery"] | None = None,
) -> "DeductionTrace": ...
def get_hint(
    public: PublicState,
    encoder,
    solver,
    *,
    query_log: list["SATQuery"] | None = None,
) -> "HintResult": ...
def check_unique_complete(puzzle: "Puzzle", encoder, solver) -> bool: ...  # validation scope only
```

First test `KB` itself for SAT (`BASE_KB`). If `KB` UNSAT => `INCONSISTENT` (for every unresolved cell); otherwise `base_res.is_sat` is True with a complete model `M = base_res.assignment`. Mathematically, entailment checks both `KB + (-Ci)` and `KB + (+Ci)`:
- UNSAT with `-Ci` => CRIMINAL,
- UNSAT with `+Ci` => INNOCENT,
- both SAT => UNKNOWN.
In the optimized implementation (**Model Witness Reuse**), since `M` already proves one polarity is SAT, each unresolved `Ci` (variable `v`) only issues **one** refutation query for the opposite polarity of `M[v]` (falling back to testing `(-v)` first with UNSAT short-circuiting if a mock solver returns `assignment=None`). This preserves exact mathematical equivalence while roughly halving SAT calls.

Never reveal UNKNOWN. In `auto_solve`, if >1 cell is forced, strictly choose first row-major (`select_forced_verdict`). After accepted reveal, rebuild KB and repeat. Stop with SOLVED (all revealed), STUCK (no entailed step) or INCONSISTENT. `DeductionTrace` step records: index, active clue IDs, CNF counts, actual SAT assumptions/results (including Engine `VERDICT_RECHECK` calls when `oracle_query_log` is provided), verdict, newly revealed clue ID, and aggregated stats. The full-clue uniqueness check is separate from the public Agent, via an injected validation-only interface; block the first primary assignment with `(-v if true else v)` for each primary variable and test for a second model. Auxiliary variables do NOT appear in the blocking clause.

`classify` returns a result for every unresolved character. `DeductionTrace` entries do not require an UNSAT core. By contrast, `get_hint` runs a deletion-based Minimal Supporting Clues (MUS) search over revealed clues for forced cells, prefers the simplest forced cell (fewest supporting clues, breaking ties row-major), and populates both `supporting_clue_cells` / non-spoiler `clue_hint_message` (Stage 1) and `cell` / `status` / `message` (Stage 2).

Full-clue uniqueness belongs in `validation/uniqueness.py`, separate from the public Agent. Unique full-clue solutions and a no-guess path from initial public knowledge are separate checks; uniqueness alone does not establish playability.

## 6. GUI & application controller (VT5 + VT1)

```text
React Web UI (web/app.jsx)
  -> HTTP JSON API (src/griductive/web/server.py)
  -> SessionHost revision lock/fork (src/griductive/web/session.py)
  -> WebController payload adapter (src/griductive/web/controller.py)
  -> Controller timeout/proof orchestrator (src/griductive/game/controller.py)
  -> GameSession (src/griductive/game/session.py)
```

VT5 owns the React view. The browser receives JSON derived from `PublicState` and never reads puzzle files or hidden truths. The server-side Controller owns Load, Restart, Hint, single-step proof, Auto Solve and manual verdict dispatch. React calls the HTTP API asynchronously and renders public outcomes. Proof controls are disabled during work; Load and Restart remain available to supersede it. Hint returns a currently entailed cell (preferring minimal supporting clues), `clue_hint_message`, `supporting_clue_cells`, `relevant_clue_cell`, and `highlighted_cells`, referencing only revealed clues.

The web server owns a revision for its local session. Proof commands fork the Engine's mutable reveal state and run outside the session lock; the immutable private Puzzle stays inside the Engine. Results commit only if their starting revision is still current. Load/Restart invalidate pending results, including when a load fails; a failed load preserves the published board. Competing mutations cannot both commit from the same revision. React also guards every response, error and busy-state update with a request generation so delayed responses cannot overwrite a newer reset or load.

The encoder and solver receive only PublicState and CNF. Invalid or already-revealed submissions leave the board unchanged. The verdict and single-step endpoints return public results and proof queries. A step on a completed board retains its trace and returns NOT_PROVABLE with message `Puzzle already solved`, `proof=null` and `state.solved=true`; no VerdictStatus is added.

Proof commands share one time budget across classification and Engine verification queries (10 seconds by default, configurable with `main.py --timeout`). An unfinished query raises SolverTimeout and never means UNSAT. HTTP 504 with `code=TIMEOUT` preserves the published state and ledger, even if private work had revealed cards before timing out. Superseded work returns HTTP 409 with `code=STALE_RESULT`; unexpected errors return HTTP 500 without internal exception details. Old work may finish computing within its time budget but cannot publish into the current session.

The local endpoints are `GET /api/puzzles`, `GET /api/game/state`, `GET /api/game/hint`, and `POST /api/game/load`, `/api/game/verdict`, `/api/game/step`, `/api/game/auto-solve`, `/api/game/restart`. `/api/game/step` proves and reveals at most one card. `/api/game/auto-solve` runs the separate full deduction loop.

## 7. Testing, trace and metrics

All tests under `tests/` do not mutate `src` files of another role. Use fake ports with exact signatures before implementations are merged. Standard benchmarks collect `primary_count`, `aux_count`, `clause_count`, `sat_calls`, `decisions`, `propagations`, `backtracks`, `deduction_steps`, `runtime_s`, result/status on same fixed puzzle set. Report failures and timeouts. DPLL per-call metrics must be accumulated by agent benchmark; avoid mixing SAT-call runtime with total app runtime without labels.

Each SAT call carries a purpose: BASE_KB, CLASSIFY, VERDICT_RECHECK, HINT, UNIQUENESS or VALIDATION. Gameplay totals include actual Engine rechecks; validation and uniqueness totals are reported separately. Counters equal the sum of per-call logs. Record CNF counts per step, SAT runtime separately from end-to-end runtime, and cache hits separately from SAT calls. Any cache is keyed by session ID/revision.

## 8. Contract changes and Definition of Done

Only VT1 edits shared models and `CONTRACTS.md`; impacted roles approve contract changes. PR title `feat(module): short description (task-id)`. For task to be Xong: acceptance tests green, independent reviewer approves, PR merged into main, docs/report updated and downstream owners notified. Each role owns its files; shared source changes require owner review.

## 9. Finalized design decisions (v1.0.0)

- **Extensions & regions:** Retained `PARITY` and `COMPOUND`, added `CONNECTED` (total 3 extensions), optional target `status` on counting/parity/connected clues, and spatial region types (`above`, `below`, `left_of`, `right_of`, `corners`, `edges`, `boundary`, `between`, `common_neighbors`, `intersection`).
- **Diagnostic vs playable puzzles:** `load_puzzle` rejects inconsistent puzzles with `PuzzleValidationError`; valid unique puzzles lacking a no-guess path from initial clues (`ambiguous_3x3`, `stuck_4x4`) are marked under category `diagnostic` to demonstrate `STUCK`, while all playable `[345]x[345]` puzzles pass both full-clue uniqueness and `auto_solve` -> `SOLVED`.
- **Timeouts & cancellation semantics:** Default proof budget is `10s` per command (`main.py --timeout`). Exceeding the deadline raises `SolverTimeout` -> HTTP `504 TIMEOUT` while preserving the published board and ledger. Load/Restart bump `SessionHost` revision and cause any superseded in-flight worker to fail with `StaleOperation` -> HTTP `409 STALE_RESULT`.
- **CNF encoding thresholds:** Direct combinatorial/truth-table encoding without auxiliary variables is preserved up to `DIRECT_CLAUSE_LIMIT = 256` clauses; larger regions automatically switch to `AuxPool`-based Sinz sequential counters, Tseitin XOR chains, or reachability encodings.
- **Finalized audit & hint contracts:** Immutable schemas implemented in `griductive.agent` (`SATQuery`, `CNFMetrics`, `AggregatedSATStats`, `DeductionStep`, `DeductionTrace`, `HintResult`, `HintOutcome`) and `griductive.game.controller` (`VerdictTrace`). `WebController.get_hint` exposes both `clue_hint_message` / `supporting_clue_cells` (Stage 1) and `cell` / `suggested_verdict` / `message` (Stage 2).
- **Invalid/already-revealed submissions:** `GameSession.submit_verdict` raises `ValueError` (mapped to HTTP `400 Bad Request`) and leaves session state unchanged. During queued/in-flight proof commands, UI proof buttons disable and server-side revision checks discard stale work.
