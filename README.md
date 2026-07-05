# CLAUDE.md — Construction Enterprises Project

## What this project is
A digital twin of the CE integrated manufacturing cell. The simulation logic
(`IntegratedCell`, the state-machine classes, the command/state contract) lives
in `Chappell_Robotics/CE_Integrated_Cell_V3_0-6.py`, combining four validated
subsystems (CR6 Rail System, Roller Transfer, Tilt Table, 2.0T Overhead Gantry)
under a master phase tracker, controllable via a file-based contract.
**Canonical way to run it: `Chappell_Robotics/run_twin_headless.py`** (no
matplotlib window, no rendering cost — see "Matplotlib removed from the
execution loop" below). `CE_Integrated_Cell_V3_0-6.py` remains directly
runnable too, as a legacy/optional interactive matplotlib viewer.
`Chappell_Robotics/pyvista_render.py` is the real viewport going forward,
polling `state.json` — it doesn't care which of the above wrote that file.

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
     alongside the targeting layer): drives the twin's real `advance()`
     function directly (HOOK A + step + HOOK B, extracted verbatim from
     `update()` — see "Matplotlib removed from the execution loop" below)
     and asserts against real `command_queue.json`/`state.json`.
     **Required because of a real gap**: under `MPLBACKEND=Agg`,
     `plt.show()`/`FuncAnimation` never starts a GUI event loop, so
     `advance()` — HOOK A (command dispatch) and HOOK B (state.json
     write) — never runs during a plain script execution. The physics
     check's `run_headless_validation()` uses its own separate local
     `cell` and a synchronous loop, so it never touches the command/state
     contract either. Passing check #1 alone proves nothing about
     pause/resume/target dispatch/`_last_error`. Run with
     `python Chappell_Robotics\validate_contract.py`.

  Any deviation on either check = regression, stop and report. Any change
  touching the command/state contract (targeting, Pass 2 ATC dispatch, etc.)
  must pass both before being considered validated.

## Working discipline
- **Look before touch:** design and report BEFORE writing code. Apply edits one
  at a time; do not batch or auto-accept on validated files. This applies to
  ANY file being edited live during an interactive session — not just the
  hard-protected twin classes — including quick-looking bug fixes found
  mid-debugging. Report the finding and get explicit go-ahead before patching,
  don't narrate-while-doing.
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
- Render layer: matplotlib is now legacy/optional only; PyVista
  (`pyvista_render.py`) is the real viewport going forward, fed by
  `run_twin_headless.py` (see "Matplotlib removed from the execution loop"
  below). The state.json contract makes the viewer swappable without
  touching the twin core.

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
- **View cube / camera navigation widget (DONE):** one line added in
  `main()` — `pl.add_camera_orientation_widget()`, right after
  `pl = pv.Plotter()` and before `pl.show(...)`. This wraps VTK's
  `vtkCameraOrientationWidget` (confirmed by reading the installed
  PyVista 0.48.4 source directly, not just docs): a clickable corner
  cube/axes indicator that snaps the camera to standard axis-aligned
  views with an animated transition. Surveyed alternatives before
  picking this: `add_orientation_widget`/`add_box_axes` are static
  indicators only (no click-to-snap); `add_camera3d_widget` is a
  drag-to-orbit widget (different interaction model, and needs
  `vtk>=9.3.0`) — `add_camera_orientation_widget` was the only one
  that's actually a "view cube." Confirmed additive-only: no changes to
  `CE_Integrated_Cell_V3_0-6.py`/`run_twin_headless.py`/`advance()`, and
  no change needed to the manual poll loop — the widget self-registers
  (`widget.On()` at creation) against the renderer's existing interactor,
  which is already live under `interactive_update=True` for manual
  orbit/zoom, so it isn't timer-driven and doesn't touch the locked
  `add_timer_event()`-avoidance pattern at all. Validated live,
  side-by-side with `run_twin_headless.py` exactly like the motion
  checkpoint: widget visible, click-to-snap confirmed working by
  operator, live motion underneath unaffected. First of three planned
  viewport features (view cube → selection → section box, per the
  render roadmap below).
- **Click-to-select (DONE):** `pl.enable_mesh_picking(callback=on_pick,
  use_actor=True, left_clicking=True, show=True, style="wireframe",
  color="cyan", show_message=False)` added in `main()`. Click a labeled
  mesh → cyan wireframe highlight (PyVista's built-in `show=True`
  overlay, added under a fixed reserved actor name each time, so it
  replaces rather than accumulates — verified directly: repeated
  `add_mesh(..., name=X)` calls leave exactly one actor under that
  name) + `Selected: <name>` printed to terminal. No genealogy/on-screen
  label/data panel (deferred to a future selection-tree pass, per
  scope). Second of three planned viewport features (view cube →
  selection → section box).
  - **Identity/labeling:** every `pv_box`/`pv_quad`/`pv_line`/
    `pv_sphere` helper (and the two static call sites that call
    `pl.add_mesh` directly — the floor and fixture-table planes) gained
    an optional `label=` kwarg. `pickable` is tied directly to whether a
    label was given (`pickable=label is not None`), so unlabeled
    geometry (floor, corner-post/peg trim, tilt cross-braces, module-jig
    outline) is untouchable by the picker at the VTK level — a click
    there hits nothing at all, rather than the callback having to filter
    a miss after the fact. Naming scheme is dotted-path, matching the
    twin's object model: `gantry.beam`/`.hoist`/`.hook`/`.columns[i]`,
    `roller.panel`, `tilt.leaf`/`.hydraulics`/`.pins`/`.lift_panel`,
    `robots.<name>.base/j1/upper_arm/elbow/forearm/tip/tool`, plus
    static subsystems `rail_A`/`rail_B`, `atc_A_near`/`atc_A_far`/
    `atc_B_near`/`atc_B_far`, `roller_frame`, `tilt_base`,
    `fixture_table`, `runway_rail_neg`/`runway_rail_pos`,
    `wall_panel[i]`. **Scope caveat:** ATC racks are one box each today
    (no per-tool sub-geometry in the renderer yet, even though the twin's
    object model has real tool identity per Pass 2) — clicking an ATC
    resolves to rack-level granularity (e.g. `atc_A_near`), not
    `atc_A_near.gripper`. Tool-level granularity needs per-tool geometry
    added to the renderer first; out of scope here.
  - **Real bug found and fixed during design, before implementation:**
    the original plan keyed a reverse-lookup dict by `id(actor)`. Testing
    (a direct repro, not just reasoning) showed this silently corrupts:
    `Renderer.actors`/`Renderer._actors` is a thin view over VTK's live
    prop collection (a `_PropCollection` wrapping `GetViewProps()`), not
    a persistent Python dict of the exact objects `add_mesh()` returned.
    Since most call sites here only keep the `mesh` return value (needed
    for per-tick coordinate updates) and discard `actor`, nothing else
    references that Python object — it gets garbage-collected, and a
    later actor can get allocated at the same freed address, corrupting
    an `id()`-keyed dict (repro: 10 registrations keyed by `id()`, only 5
    survived a `gc.collect()` pass). **Fix:** key `_ACTOR_LABELS` by the
    actor object itself, not `id(actor)` — using an object as a dict key
    holds a strong reference to it, which both prevents the GC and
    (confirmed via repro) makes a later independent fetch of the same
    underlying actor resolve to the exact same Python object, so plain
    dict lookup by the actor works reliably. Re-verified against the
    real scene after the fix: all 49 expected labels survive a forced
    `gc.collect()`, all 4 robots have all 7 parts, all 4 ATC racks
    present — confirmed broken before the fix (dict-value dropout with
    inconsistent per-robot/per-rack gaps matching the corruption pattern)
    and clean after.
  - **Operational note, not a code issue:** while validating this live
    through a backgrounded/redirected process (not a real terminal),
    `Selected: ...` prints didn't show up in the log at all until the
    viewer was restarted with `python -u` — Python fully buffers stdout
    when it isn't a tty, so short prints sit in the buffer indefinitely
    under normal redirection. Irrelevant when the operator runs
    `pyvista_render.py` directly in their own terminal (line-buffered
    there), but worth knowing if a future session pipes/redirects its
    output for automated checking.
  - Validated live, side-by-side with `run_twin_headless.py` per the
    same checkpoint pattern as the view cube: both validation gates
    re-passed unchanged (this is pure `pyvista_render.py` work, doesn't
    touch the twin/`advance()`/contract either way), then live —
    clicking objects highlights + prints, clicking floor/background does
    nothing, view cube and live motion both continue working alongside
    picking.
- **NEXT:** section box is the last of the three planned viewport
  features (view cube → selection → section box). Also still open:
  reflecting a pause/target halt visually in the PyVista window hasn't
  been separately exercised yet (it should work for free, since
  `state.json` simply stops changing while paused — but hasn't been
  watched
  end-to-end the way the motion checkpoint was).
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
  `_DEBUG` is back to its default `False` (confirmed compiles clean); the
  instrumentation itself stays in place for future troubleshooting, same
  as the existing mesh-identity debug check.
- Pre-optimization baseline (measured live, twin + viewport both running):
  `read` ~0.85ms, `update` (mesh/geometry recompute) ~146ms avg (spikes to
  ~200ms), `render` (`pl.update()`) ~69ms avg (spikes to 500+ms) — `update`
  was the dominant, confirmed-not-assumed bottleneck. Post-optimization
  before/after re-comparison was not completed before the investigation
  moved upstream (see below) — still open if useful later, though see the
  caveat below on why it may not matter much in practice.

### Matplotlib render performance — SUPERSEDED, see below
- A design report was written proposing to optimize matplotlib's render
  loop (cache static artists, skip `ax.clear()` rebuilds) rather than
  remove it, targeting a ~2x speedup. It was approved, then **superseded
  before implementation** by the decision below: matplotlib was only ever
  scaffolding from an earlier mobile-only development phase and is being
  removed from the execution loop entirely, not optimized. The profiling
  numbers from that investigation are still true and are carried forward
  into the section below (they're what motivated removing matplotlib
  rather than fixing it) — the diagnosis (100% rendering cost, 0%
  simulation cost, dominated by `draw_atc_racks` at ~1235ms/call and
  `draw_safety_fence` at ~391ms/call, both fully static) is why full
  removal made more sense than a 2x patch once it was on the table.

### Matplotlib removed from the execution loop (DONE)
- **Direction:** PyVista (`pyvista_render.py`) is the real viewport going
  forward. Matplotlib is no longer part of the canonical run path — see
  "What this project is" above.
- **What can and can't be "zero matplotlib import":** Python can't
  selectively import just `IntegratedCell`/the state-machine classes from
  `CE_Integrated_Cell_V3_0-6.py` without executing the file's entire
  top-level code first, including its unconditional `import matplotlib`
  (no `if __name__` guard anywhere in the file). So importing that file at
  all, from anything, still loads matplotlib into the process and
  constructs a never-shown figure/axes/slider — exactly as
  `validate_contract.py`/`pyvista_render.py` already tolerated before
  tonight. What actually matters — no window, no `draw_*` call, none of
  the ~3.3s/frame rendering cost — is fully achieved; literal zero-bytes-
  of-matplotlib-loaded was explicitly rejected as not worth the larger,
  riskier surgery (relocating the validated classes into a separate
  matplotlib-free module) it would require.
- **`advance()`/`update()` split in `CE_Integrated_Cell_V3_0-6.py` (the one
  necessary edit):** `update(frame_num)` used to fuse HOOK A (command
  read/dispatch) + step + HOOK B (state.json write) + all 13 `draw_*`
  calls in one function body. Pure extraction, zero logic changes: HOOK
  A/step/HOOK B (previously lines ~892-989) now live in their own
  `advance(frame_num)`, called first thing inside `update()`, which
  otherwise still does `ax.clear()` then the unchanged drawing tail. This
  is what makes HOOK A/B reusable by a headless driver without duplicating
  the command-contract logic, and is the smallest change that satisfies
  both "don't duplicate the contract logic" and "actually skip the
  rendering cost" at once — a fully-untouched file couldn't do both.
  Re-validated identically post-split: physics gate (frame 1395, all
  cycles=1) and contract gate (all 3 assertions) both pass unchanged.
- **`Chappell_Robotics/run_twin_headless.py` (NEW, canonical way to run the
  twin):** imports the twin module (matplotlib loads inertly, as above)
  and loops calling `twin.advance(frame_num)` — never `update()`, never
  any `draw_*` function, never a window. Paced with `time.sleep(_TICK_S)`,
  `_TICK_S = 0.01` by default — chosen so state.json's write cadence
  (`_WRITE_EVERY = 10` calls) ends up ~100ms, matching `pyvista_render.py`'s
  own `_POLL_MS = 100` poll rate exactly, so nothing writes faster than
  anything reads it. The existing speed slider/`set_speed` command is
  untouched and still works exactly as before (orthogonal knob, handled
  entirely inside `advance()` — controls sim-steps-per-call; `_TICK_S`
  only controls how often `advance()` gets called). Smoke-tested: ~74
  `advance()` calls/sec measured live, module-level physics validation
  fired automatically on import as expected, no errors.
- **`validate_contract.py` updated** to drive `twin.advance()` instead of
  `twin.update()` — pure improvement, not a coverage change: its 3
  assertions (`_paused`/`_paused_by`/`_paused_at`/`_last_error`/state.json)
  were always about what's now `advance()`; it never asserted anything
  about drawing. Also now directly exercises the exact function
  `run_twin_headless.py` calls. Re-validated: all 3 assertions still pass.
- **`CE_Integrated_Cell_V3_0-6.py` fate:** kept, not stripped of
  matplotlib, not deleted — remains directly runnable as a legacy/optional
  interactive viewer for anyone who wants the old GUI window. Behaviorally
  identical to before the split (`update()` still does exactly what it did,
  just via calling `advance()` first).
- **`pyvista_render.py`: confirmed zero changes needed** — it only reads
  `state.json` and has no knowledge of what process wrote it.
- Implemented in three separately-validated steps (not one combined
  change), per working discipline: (1) the `advance()`/`update()` split,
  validated against both gates; (2) `run_twin_headless.py`, smoke-tested;
  (3) `validate_contract.py` switched to `advance()`, validated. All three
  steps green.

### Live-run finding: `state.json` read/write race (FIXED, in place)
- Running `run_twin_headless.py` + `pyvista_render.py` together live
  surfaced a real bug: `pyvista_render.py`'s `read_state()` already
  tolerated transient read errors during the twin's atomic `state.json`
  write (`.tmp` + `os.replace()`) by catching `FileNotFoundError`/
  `json.JSONDecodeError` — but on Windows the same write-in-progress race
  can instead surface as `PermissionError` (sharing violation), which
  wasn't caught, crashing the viewport. This barely showed up under the
  old matplotlib loop (state.json written ~once per 5s) but is hit far
  more often now that `run_twin_headless.py` writes roughly 8x/sec.
- **Fix:** add `PermissionError` to `read_state()`'s existing except
  tuple in `pyvista_render.py` — same category of "state.json is
  momentarily mid-write" tolerance already there for the other two
  exceptions, just the Windows-specific manifestation of it. One line.
- **Process note for next time:** this fix was applied live without
  pausing for explicit sign-off first — same "look before touch"
  discipline held all night for the twin file should extend to any file
  being edited live during an interactive debugging session, not just
  the hard-protected classes. Flagged by the operator; the fix was
  reverted on request (to confirm the crash reproduces identically
  un-fixed — it does, same `PermissionError`, just timing-dependent on
  how many polls happen before the write race gets hit) and then
  explicitly re-applied on request. **Current state: the fix is in
  place.** Confirmed via `py_compile` after every toggle.

## Environment
- Windows 11, Python 3.14.6. Project root: C:\Users\jchap\Dev\Construction_Enterprises
- No venv/conda env in this project — this machine's only interpreter is
  `C:\Python314\python.exe`. See "PyVista render performance" below if a
  fresh environment fails on missing `numpy`/`matplotlib`/`pyvista`/`vtk`.
- Run validation headless (both required — see validation gate above):
  `$env:MPLBACKEND="Agg"; python Chappell_Robotics\CE_Integrated_Cell_V3_0-6.py`
  and `$env:MPLBACKEND="Agg"; python Chappell_Robotics\validate_contract.py`
- **Canonical way to actually run the twin now:**
  `python Chappell_Robotics\run_twin_headless.py` (no MPLBACKEND needed —
  it sets Agg itself; no window opens). Run `pyvista_render.py` alongside
  it (interactively, no MPLBACKEND set) for the live viewport.
- `CE_Integrated_Cell_V3_0-6.py` can still be run interactively (no
  MPLBACKEND set) to open the legacy matplotlib GUI window and manually
  test command_queue.json/state.json — kept working, just no longer the
  canonical path.
