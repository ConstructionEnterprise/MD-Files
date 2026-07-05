# MD-Files
# CLAUDE.md — Construction Enterprises Project

## What this project is
A digital twin of the CE integrated manufacturing cell. The canonical twin is
`Chappell_Robotics/CE_Integrated_Cell_V3_0-6.py`. It combines four validated
subsystems (CR6 Rail System, Roller Transfer, Tilt Table, 2.0T Overhead Gantry)
under a master phase tracker, and is controllable via a file-based contract.

## Project structure
- `Chappell_Robotics/` — Python twin/simulation code (.py)
- `Factory_Documentation/` — authority documents (.docx/.pdf). **READ-ONLY.**
- `state/` — `state.json` (twin writes status) + `command_queue.json` (twin reads/obeys)

## Hard rules — do not violate
- **DO NOT MODIFY validated simulation logic:** `IntegratedCell`, `cell.step()`,
  and the state-machine classes (`OverheadGantry`, `RollerTable`, `TiltTable`,
  `CR6Robot`, `RailSubsystem`). Extensions WRAP the logic; they never alter it.
- **Factory_Documentation/ is READ-ONLY.** Never edit those files.
- **Validation gate must pass identically after ANY change — TWO checks,
  both required:**
  1. **Physics-equivalence check** (existing): Baseline `frame 1395`,
     gantry/roller/tilt/walls cycles all = 1. Run headless with
     `MPLBACKEND=Agg`: `python Chappell_Robotics\CE_Integrated_Cell_V3_0-6.py`.
     Identical frame count = behavioral equivalence proven.
  2. **Contract check** (`Chappell_Robotics/validate_contract.py`, added
     alongside the targeting layer): drives the twin's real `update()`
     function directly and asserts against real `command_queue.json`/
     `state.json`. **Required because of a real gap**: under
     `MPLBACKEND=Agg`, `plt.show()`/`FuncAnimation` never starts a GUI event
     loop, so `update()` — and therefore HOOK A (command dispatch) and
     HOOK B (state.json write) — never runs during a plain script
     execution. The physics check's `run_headless_validation()` uses its
     own separate local `cell` and a synchronous loop, so it never touches
     the command/state contract either. Passing check #1 alone proves
     nothing about pause/resume/target dispatch/`_last_error`. Run with
     `python Chappell_Robotics\validate_contract.py`.

  Any deviation on either check = regression, stop and report. Any change
  touching the command/state contract (targeting, Pass 2 ATC dispatch, etc.)
  must pass both before being considered validated.

## Working discipline
- **Look before touch:** design and report BEFORE writing code. Apply edits one
  at a time; do not batch or auto-accept on validated files.
- The operator (Joshua) is the domain-knowledge error-correction layer. Surface
  design choices for confirmation before building.
- Capture the validation baseline BEFORE edits; confirm it matches AFTER.

## The command/state contract
- `state.json`: twin writes every 10 frames, atomic (.tmp + os.replace).
- `command_queue.json`: twin reads at top of each frame, obeys, clears to null.
- Commands: pause, resume, reset, step, set_speed.
- **Targeting layer (DONE):** commands accept an optional
  `target` field. Absent or `"all"` = whole-cell (current default behavior,
  unchanged). Valid explicit targets are resolved dynamically at runtime
  against known attribute names on `cell` (e.g. `rail_A`, `A1`) via a
  `resolve_target(name, cell)` lookup — NOT a hardcoded static list — so Pass 2
  ATC objects register automatically once added, with no targeting-layer edit.
- **Line-stop semantics (LOCKED):** pausing ANY subsystem pauses the ENTIRE
  workflow. The pause mechanism itself stays `cell._paused = True`, unchanged,
  regardless of which target named the stop. The targeting layer only adds
  metadata around this — it does not fork pause behavior per-target.
- **Pause reporting fields (state.json):**
  - `_paused_by`: the target string that issued the stop (`"all"` if
    whole-cell/unattributed). Answers "who asked."
  - `_paused_at`: derived from the master phase tracker's current phase/
    waypoint at the moment `_paused` flips true — NOT from the named
    subsystem. Answers "what was happening." These two fields may legitimately
    point at different things (e.g. `_paused_by: "rail_A"` while
    `_paused_at` reflects tilt's mid-cycle phase) — that's expected, not a
    conflict to reconcile.
- **Error surfacing (state.json):** invalid/rejected commands (e.g. unknown
  target) populate a single `_last_error` object — overwritten each time, not
  accumulated — so the twin stays the one channel every consumer (cockpit,
  viewport, F»F) reads. Shape:
```json
  "_last_error": {
    "command": "pause",
    "target": "rail_C",
    "reason": "unknown target",
    "frame": 812
  }
```
  History/audit logging, if ever needed, is a separate lower-priority feature
  — not part of this pass.
- **Resume — Option A (locked):** resume stays whole-cell only. No `target`
  field is read or validated on resume. A targeted resume on an unknown
  target is a no-op, since resume never inspects `target` at all.

## Object model (key domain facts)
- Subsystems = machinery (gantry, roller, tilt, rails, ATCs). Distinct from
  "Sub-Assembly," which is a genealogy tier. Do not conflate.
- Two rails: `cell.rail_A` (Y=-1.55, carries A1/A2), `cell.rail_B` (Y=+1.55,
  carries B1/B2). Rails are first-class `RailSubsystem` objects (Pass 1 done).
  Rail and robot are PEERS coupled by design — rail does NOT contain robots.
- CR6 = "Chappell Robotics 6-Axis"; with the rail as 7th DOF they're effectively
  7-axis. The four robots: cell.A1, A2, B1, B2.
- (Pass 2 done) ATC = first-class subsystem, four instances (near/far per
  rail), each owning FOUR tools as children: welder, gripper, screwdriver,
  suction. All four are ATC-owned inventory (containment relationship), no
  special case. The robot holds a reference to its currently-mounted tool
  (defaults to welder at startup) — that default is a robot-state detail,
  not an ATC-ownership exception. A tool swap returns the current tool to
  the rack and retrieves a different one from the rack, welder included.

## Current state & next steps
- DONE: Milestone #1 (controllable twin), Pass 1 (rail promoted to
  RailSubsystem), targeting layer (`target` field, dynamic `resolve_target`,
  `_paused_by`/`_paused_at`/`_last_error` reporting — see command/state
  contract above) and its dedicated contract validation gate
  (`Chappell_Robotics/validate_contract.py`, see validation gate above).
  Targeting layer verified both via automated tests (validate_contract.py)
  and live manual testing in an interactive window. Pass 2 (ATC + tools
  object model): `ATCSubsystem`/`Tool` classes added, four instances
  (`atc_A_near`, `atc_A_far`, `atc_B_near`, `atc_B_far`), each owning four
  tool children (welder, gripper, screwdriver, suction); each robot got a
  `mounted_tool` reference defaulting to its home ATC's welder. Legacy
  `tool_idx` cosmetic color-cycle left fully decoupled/untouched (5-value
  cycle, no real tool identity — deliberate, not a bug). No edits to
  `CR6Robot` or `IntegratedCell.step()`. Both validation gates re-passed
  identically (frame 1395, all cycles = 1; all 3 contract assertions).
  `resolve_target` picks up the new `atc_*` attributes automatically, no
  targeting-layer edit needed.
- NEXT: Pass 2 follow-on — tool-swap dispatch and per-tool command states
  (weld/suction/screwdriver/gripper on/off) are NOT yet built. The current
  object model only stands up ATC/tool identity and containment; nothing
  yet changes `mounted_tool` after startup or exposes swap as a command.
- Render layer: matplotlib now (legacy); migrating to PyVista later. The
  state.json contract makes the viewer swappable without touching the twin core.

### PyVista render migration
- **First slice DONE:** `Chappell_Robotics/pyvista_render.py`, standalone
  module, loads the twin headlessly (same pattern as `validate_contract.py`),
  renders one static snapshot of all four subsystems (rail, gantry, roller,
  tilt, plus jigs) using the same geometry constants as the matplotlib twin.
  No changes to `CE_Integrated_Cell_V3_0-6.py`. Confirmed visually correct
  by operator via a real interactive PyVista window (not just screenshots).
- **Locked direction:** PyVista is the real viewport, not a standalone
  preview. End goal: RoboDK/RobotStudio-class functionality. This is a
  critical distinction: PyVista must become a live, continuously-updating
  consumer of the real twin's `state.json` — the same architectural role
  matplotlib plays today — NOT a second, independent simulation running its
  own `cell.step()` loop. When a pause/target command halts the real twin
  via `command_queue.json`, the PyVista viewport must reflect that halt,
  because both windows read the same `state.json`.
- **Live-motion checkpoint DONE:** `pyvista_render.py` now polls
  `state.json` on a loop and updates existing mesh actors in place (never
  clears/rebuilds the scene). `sync_from_state()` overwrites the inert
  twin `cell`'s subsystem attributes (`gantry.bridge_x`, `roller.panel_x`,
  `tilt.angle_deg`, each robot's `.x`/`.state`/`.tool_idx`) directly from
  the JSON snapshot — never via `.step()`/`.update()` — purely so the
  render code can reuse the twin's real geometry methods/properties
  (`leaf_corners()`, `cyl_tip()`, `pin_pos()`, `panel_visible`, `working`,
  `changing_tool`) as coordinate calculators instead of hand-porting that
  trig. A handful of inline (non-method) draw-time conditionals — the
  robot arm pose branching and the tilt lift-panel visibility check — are
  necessarily duplicated locally with "keep in sync" comments, since they
  only exist as inline logic in the matplotlib draw functions, not as
  reusable class methods. Confirmed live by operator: twin window and
  PyVista window run side by side, motion in PyVista visibly tracks the
  twin's actual (slow, chunky) pace — correct, since `state.json` is only
  written every 10 sim frames and PyVista is intentionally just mirroring
  that, not smoothing/interpolating on its own.
- **Locked pattern — do NOT use `Plotter.add_timer_event()` in this
  project:** it registers without error but its underlying
  `CreateRepeatingTimer` call never actually fires on this platform,
  because it's issued before `pl.show()` initializes the interactor/
  window — confirmed via instrumented testing (zero callback invocations
  over 20+ seconds of wall-clock time against a 100ms repeat interval).
  Use non-blocking `pl.show(interactive_update=True)` followed by a manual
  `while True:` loop calling `read_state()` → `update_scene()` →
  `pl.update()` → `time.sleep(...)` instead — this is what
  `pyvista_render.py`'s `main()` does now. Apply this same pattern to any
  future PyVista animation work in this project; don't rediscover this.
- `pyvista_render.py` has a module-level `_DEBUG` flag (default `False`)
  gating `[DEBUG]` prints for tick count/timestamp, state values read,
  and a mesh-identity check (`actor.mapper.dataset is <mesh>`, confirming
  the mutated mesh is really the one backing the on-screen actor) — flip
  it to `True` for future troubleshooting rather than re-adding prints
  from scratch.
- **NEXT:** camera controls, section box, and click-interaction are still
  unbuilt (explicitly out of scope for the live-motion checkpoint). Also
  still open: reflecting a pause/target halt visually in the PyVista
  window hasn't been separately exercised yet (it should work for free,
  since `state.json` simply stops changing while paused — but hasn't been
  watched end-to-end the way the motion checkpoint was).
- Design reference for later polish pass: RoboDK-style viewport quality
  (dark gradient background, real per-face lighting, muted realistic
  materials, grid floor with reference dots, left-side object outliner) —
  captured in memory already, applies once camera controls/interaction
  are built.

### PyVista render performance (DONE)
- Environment note: this machine's only Python interpreter
  (`C:\Python314\python.exe`) had no `numpy`/`matplotlib`/`pyvista`/`vtk`
  installed at all — both the twin and `pyvista_render.py` failed on
  import until `pip install numpy matplotlib pyvista` was run for that
  interpreter. No venv/conda env exists in this project; if a fresh
  environment ever fails the same way, this is why.
- `set_box`/`set_sphere`/`set_line` in `pyvista_render.py` were rebuilding
  a full throwaway `pv.Box()`/`pv.Sphere()`/`pv.Line()` every tick purely
  to steal `.points` off it. Fixed: `set_box`/`set_sphere` now cache the
  local (origin-centered) point cloud on the mesh object on first use
  (keyed on `(hw, hd, hh)`/`radius`, safe because every call site in this
  file only ever moves the center, never resizes) and translate it each
  tick instead of reconstructing; `set_line` builds the 2-point array
  directly instead of calling `pv.Line()` (safe because `resolution=1`
  always yields exactly `[p0, p1]`). `set_quad` was already cheap
  (`np.array(corners)`, no throwaway mesh) and is unchanged. Correctness
  verified by direct point-array comparison against the old method
  (float32-precision match, ~1e-7 max diff). Per-tick counts before this
  fix: 12 `pv.Box()`, 8 `pv.Sphere()`, 20 `pv.Line()` reconstructions.
- Timing instrumentation added to `pyvista_render.py`'s tick loop, gated
  by the existing `_DEBUG` flag: per-tick `read`/`update`/`render` phase
  timing plus a running average printed every `_TIMING_WINDOW` (20) ticks.
  **`_DEBUG` is currently left `True` in the file** (a revert to `False`
  was interrupted mid-session) — flip it back to `False` once the
  before/after comparison for this specific change is finished; the
  instrumentation itself is meant to stay in place for future
  troubleshooting, same as the existing mesh-identity debug check.
- Pre-optimization baseline (measured live, twin + viewport both running):
  `read` ~0.85ms, `update` (mesh/geometry recompute) ~146ms avg (spikes to
  ~200ms), `render` (`pl.update()`) ~69ms avg (spikes to 500+ms) — `update`
  was the dominant, confirmed-not-assumed bottleneck. Post-optimization
  before/after re-comparison was not completed before the investigation
  moved upstream (see below) — still open if useful later, though see the
  caveat below on why it may not matter much in practice.

### Matplotlib render performance (design report — PROPOSED, NOT YET IMPLEMENTED)
- **Key finding: PyVista's own per-tick cost was never the real
  bottleneck.** PyVista is locked to being a pure `state.json` mirror (see
  "Locked direction" above) — it cannot run its own `cell.step()` loop, so
  its visible motion rate is capped by how fast the twin itself produces
  new `state.json` snapshots, regardless of how cheap PyVista's own
  render loop is.
- Measured the twin's real animation frame rate standalone (no PyVista
  involved): polled `state.json`'s `frame` field every 2s for ~50s while
  the twin ran alone — advanced by exactly 10 (one `_WRITE_EVERY` block)
  in 48.6s, i.e. **~4.9 seconds per animation frame (~0.2 fps)**. Far
  slower than the "slow, chunky pace" the live-motion checkpoint
  description implies — this is a real bottleneck, not by-design chunkiness.
- **Confirmed via an external, non-invasive profiling harness (no edits
  to the twin file) that this cost is 100% rendering, 0% simulation:**
  `cell.step()` alone measured ~0.00ms/call over 300 calls (unmeasurable);
  `update()`'s artist rebuild (`ax.clear()` + all `draw_*` calls) measured
  ~1939ms/call; `fig.canvas.draw()` rasterization measured ~1337ms/call.
  Simulation logic (`IntegratedCell`, `cell.step()`, state-machine classes)
  is fully out of scope for any fix — confirmed, not assumed.
- Per-`draw_*`-function profiling found the rebuild cost is wildly
  concentrated in two fully-static functions: `draw_atc_racks` at
  **1234.80ms/call** (360 `quad()` calls for 4 racks × 3 levels × 5 tools
  × 6-sided cone — pure decoration, no dynamic args, redrawn from scratch
  every frame for no reason since tool-swap dispatch isn't even built yet)
  and `draw_safety_fence` at **390.64ms/call** (also fully static). Those
  two alone account for ~84% of the ~1939ms rebuild cost. Other static
  functions (`draw_floor`, `draw_material_stacks`, `draw_table_jig_fixed`,
  `draw_cr6_rails`, `draw_runway_rails`) push the static share over 90%.
  Genuinely dynamic functions (`draw_gantry` ~111ms, `draw_robot`×4 ~149ms
  total, `draw_roller_table`/`draw_tilt_table` mixed static+dynamic at
  ~252ms/~61ms) are comparatively cheap. `draw_tilt_table`'s base/trunnion
  portion is confirmed fully static (takes no `tilt` state at all) —
  mirrors the split PyVista's own `draw_tilt_static`/`render_tilt` already
  uses, a reusable precedent.
- **Proposed fix (render/draw layer only — does NOT touch `IntegratedCell`,
  `cell.step()`, or any state-machine class, same "extensions wrap, never
  alter" boundary as everywhere else, just applied to matplotlib instead
  of PyVista):** stop calling `ax.clear()` every frame. Build the
  fully-static artists once, before `FuncAnimation` starts. Keep calling
  the dynamic `draw_*` functions every frame exactly as today (zero
  changes to their internal drawing logic, so zero risk of visual
  drift), but wrap each call from the outside with a generic
  before/after `len(ax.collections)/len(ax.lines)/len(ax.texts)` snapshot
  so only the artists a given call actually added get removed before the
  next frame — no changes needed to `quad()`/`box()` or any individual
  `draw_*` function. `draw_module_jig` becomes semi-static (only
  re-invoked when `cell.placed_walls` actually changes). Title/axis
  cosmetics (currently set twice, redundantly, every frame) move to the
  one-time static setup; HUD text/phase badge mutate in place via
  `Text.set_text()` instead of being recreated. **HOOK A (command read)
  and HOOK B (state.json write) stay exactly where they are and run
  unconditionally every call** — the "skip if unchanged" logic only ever
  applies to `draw_module_jig`, never to the command/state contract.
- **Honest expectation, not oversold:** this fix targets only the
  ~1939ms rebuild phase, not the ~1337ms rasterization phase — rasterizing
  the same visual content costs roughly the same whether the artists are
  freshly built or reused. Projected result: rebuild cost ~1939ms → maybe
  ~150-300ms, total per-frame cost ~3276ms → maybe ~1500-1650ms — roughly
  a **2x speedup**, not 10x. A materially bigger win would need matplotlib
  blitting (cache the rasterized background, composite only changed
  pixels), a separate, larger change not yet scoped.
- **Validation plan for when this is implemented:** re-run the physics
  gate (frame 1395, cycles=1) and `validate_contract.py` as always — but
  note honestly that the physics gate's `run_headless_validation()` uses
  its own separate synchronous `cell`/loop and never calls `update()`/
  `draw_*` at all, so it proves simulation behavior is untouched but does
  NOT by itself exercise the rendering path being changed. The contract
  gate matters more directly here since HOOK A/B live inside the same
  `update()` whose control flow is being restructured. **New, in addition
  to both existing gates:** a rendering-equivalence check — render a
  handful of representative frames (different phase/tilt-angle/
  gantry-carrying/robot-state combinations) with the current code and the
  modified code, save each via `fig.savefig()` under Agg, and pixel-diff
  them to confirm visually identical output (same idea as the point-array
  comparison used to verify the PyVista fix above, adapted to rasterized
  images) — neither existing gate would otherwise catch a visual
  regression in the draw layer. Plus a before/after timing re-measurement
  using the same external-harness pattern (no permanent instrumentation
  needed in the twin file itself, unlike PyVista's `_DEBUG` flag).
- **Status: APPROVED, implementation deferred to next session.** Operator
  explicitly confirmed: scope (render/draw layer only, zero changes to
  `IntegratedCell`/`cell.step()`/state-machine classes) is correct; the
  artist-wrapping approach (snapshot `len(ax.collections)/lines/texts)`
  before/after, remove only what a given call added) is the right way to
  avoid touching individual `draw_*` internals; HOOK A/HOOK B must stay
  unconditional every call (hard constraint, restated before code gets
  written); the new rendering-equivalence pixel-diff check is REQUIRED in
  addition to both existing gates, not optional; the ~2x (not 10x)
  speedup expectation is understood and accepted. Deliberately not
  implemented this session — this is a big enough change to the twin's
  own render loop to deserve a fresh session with full attention, not a
  late-session tail end. Validation baseline captured immediately before
  closeout, both gates green: physics-equivalence (frame 1395, all
  cycles=1, wall placed) and `validate_contract.py` (all 3 assertions:
  targeted pause, whole-cell resume, unknown-target error). **Next
  session starts here: implement the fix as designed above, then re-run
  both gates + the new rendering-equivalence check + timing
  re-measurement, and confirm against this baseline.**

## Environment
- Windows 11, Python 3.14.6. Project root: C:\Users\jchap\Dev\Construction_Enterprises
- Run validation headless (both required — see validation gate above):
  `$env:MPLBACKEND="Agg"; python Chappell_Robotics\CE_Integrated_Cell_V3_0-6.py`
  and `$env:MPLBACKEND="Agg"; python Chappell_Robotics\validate_contract.py`
- Run interactively (no MPLBACKEND set) to open a live GUI window and
  manually test command_queue.json/state.json via the command/state contract.
