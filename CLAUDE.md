A RotorHazard plugin for running CSI Drone Racing events: OBS overlays, a double-elimination bracket ranking method, CSV result export, an 8-pilot DE heat generator, and an "Orchestrator" panel that builds a complete event (free practice + qualifiers + DE finals + bump-up small finals) in one click. User-facing text, comments and error messages are mostly in Italian.

## Running / testing

There is no build, lint or test suite. The code imports RotorHazard server modules and runs only inside a RotorHazard server.

To try a change, copy `custom_plugins/csi_toolkit` into the RotorHazard data directory's `~/rh-data/plugins` folder and restart the server.

Rotorhazard is installed on the current machine and you can consult the source code in `~/RotorHazard/src/server` as reference for RHAPI usage.

Server can be run or restarted through `rhim`. It runs on `localhost:5000`.

Restarting the server is needed only if you change the Python scripts. It is not needed if you change the HTML, CSS or JS files.

Paths in `ddr_overlays/ddr_overlays.py` are relative to the RotorHazard data directory and hardcode `plugins/csi_toolkit/...` (countries.json, teams.txt, team logo uploads), so the plugin folder must keep the name `csi_toolkit`. Pilot avatars are written to `shared/avatars/`.

## Architecture

`__init__.py` is the plugin entry point. It initializes a set of modules, then registers the Orchestrator Flask blueprint.

The sub-modules were once separate plugins (their READMEs still describe standalone installation):
- `class_rank_brackets/` - the ranking system based on eliminaiton brackets. It picks the bracket format from the bracket type setting (MultiGP / FAI / CSI Drone Racing) plus the **number of heats in the class** (e.g. 6 → DDR 8-pilot DE, 14 → MultiGP 16 DE, 8 → FAI 16 SE). Fixed placings come from hardcoded (heat, position) tables in `build_leaderboard_generic`; ties are broken by qualifier-class results. The top 4 use Chase the Ace and Iron Man logic. If heats are added or removed by hand, the format is no longer detected.
- `generator_8_pilots_de/` - the generator for brackets with 8 pilots.
- `csi_export/` - the exporter of the event result in a CSV file. It reads the options `qualifier_class`, `final_class`, `small_final_class` and `csi_small_final`. Much of `csi_export_impl.py` is commented-out code inherited from an FPVScores plugin.
- `ddr_overlays/` - the OBS overlays, forked from Dutch Drone Racing. It registers the `country`/`team` pilot attributes and has its own blueprint. Stream pages live at `/ddr_overlays/stream/<page>/<bracket_type>/<class_id>`. The `bracket_type` path segment chooses `static/css/brackets_<bracket_type>.css` (`multigp16`, `ddr8de`, `fai16de`, `fai32de`). Overlay pages are Jinja templates that receive live data over RotorHazard's socket.io events (`pilot_data`, `class_data`, `heat_data`, `result_data`, …) and render it with the shared `static/js/ddr_overlays.js`. `csi_overlays.css` holds CSI styling layered over `ddr_overlays.css`.

### How the Orchestrator ties things together

- An "event" is not a DB entity. It is a set of race classes that share the class attribute `orchestrator_event_name`; each class's role is given by `orchestrator_class_type` (`free_practice`, `qualifier`, `final`, `small_final`, `small_final_hidden`). Every orchestrator endpoint finds classes by scanning these attributes.
- `create_event` makes the classes through `rhapi.heatgen.generate(...)` with built-in generators. It then calls `raceclass_alter` to set the format, ranking and attributes. The final class uses the Brackets ranking with `bracket_type: "CSI Drone Racing"`, CTA and Iron Man.
- When there are more pilots than final slots, the last two final seeds (`seed_rank` = finalType-1, finalType) are re-pointed to the small-final class results (`ProgramMethod.CLASS_RESULT`, ranks 1 and 2). `set_small_final_enabled` toggles this linkage and switches the class type between `small_final` and `small_final_hidden`.
- `export_results` writes the `csi_export` options from the event's classes and then triggers the CSV export, so the two modules are coupled through those option names.
- Constants at the top of `__init__.py` (`RaceFormat` IDs, `Ranking`/`Generator` names) are RotorHazard's own identifiers and must match the RH version in use.
