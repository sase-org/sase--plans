---
tier: tale
title: Plugin config schema composition and bob_sase schema
goal:
  Eliminate bob_sase validation errors across Config Center, Launch, AXE, and YAML LSP
  via plugin-contributed config schemas.
size: medium
decisions:
  schemaless_plugin_keys:
    ask:
      How should sase handle top-level keys from sase_config plugins without
      config.schema.json?
    choices:
      strict:
        Require plugins with top-level keys to ship config.schema.json; unknown keys
        stay rejected
      fallback:
        Synthesize an open fallback schema from plugin default_config.yml so edits are
        never blocked
    default: strict
    why: keeps typo detection tight and aligns with decisions:corpus-before-mechanism
    answer: strict
proposed_by: bbugyi200.athena.1o6
proposed_with: agy/gemini-4-neon-xhigh
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-18 06:27:28
status: wip
---

# Plugin Config Schema Composition and `bob_sase` Schema Support

## Problem Statement

Installing `sase-bob` (or configuring `bob_sase:` in `~/.config/sase/sase.yml` /
`sase_*.yml`) currently breaks config validation in two places:

1. **SASE Config Center, Launch, and AXE editors**: `src/sase/config/sase.schema.json`
   sets root `"additionalProperties": false` and has no awareness of top-level keys
   contributed by `sase_config` plugins. Whenever `plugin:bob_sase` or user/overlay
   layers supply `bob_sase:`, Rust `sase_core::config::validate_config` emits
   `error [additional_property] path=bob_sase: property \`bob_sase\` is not
   allowed`. Because `EditPlanResult.is_valid`is`False`, every TUI config write modal (including Launch model-alias edits, effort/runner-limit/threshold edits, Config Center edits, and AXE entry edits) disables write confirmation and only offers `esc:
   cancel`.
2. **YAML LSP (`yamlls`) via `sase-nvim`**: `sase-nvim/plugin/sase_yamlls.lua` resolves
   the config schema by running `sase path config-schema`, which currently prints the
   static bundled `src/sase/config/sase.schema.json`. As a result, `yamlls` flags
   `bob_sase` as an disallowed property in `sase.yml` and `sase_*.yml` and offers no
   completions, hover descriptions, or type checks for `bob_sase.*`.

Hardcoding `bob_sase` into `sase`'s public `src/sase/config/sase.schema.json` is the
wrong fix: `sase-bob` is a separate plugin repository (`bobs-org/sase-bob`), hardcoding
it would leak private-plugin keys into `sase`'s public generated config docs
(`tools/render_config`), drift whenever `sase-bob` adds keys, and leave every future
`sase_config` plugin with top-level keys broken in the same way.

## Governing Decisions

- `decisions:plugin-commands`: Prefer a generic host-owned plugin extension mechanism
  with deterministic discovery, collision rules, diagnostics, and disable switches over
  hardcoding one plugin into `sase`.
- `decisions:rust-core-required`: Python owns entry-point discovery, package resource
  loading, and composed-schema file materialization (`sase_config` host runtime glue);
  Rust `sase_core::config` remains the sole authority for field-model flattening
  (`config_field_model`) and config validation (`validate_config`), with no Python
  validator fallback and no `sase-core` wire changes needed because every Rust config
  binding already accepts the schema document as an input parameter.
- `decisions:corpus-before-mechanism`: Extend the existing `sase_config`
  package-resource entry-point group with an optional sibling `config.schema.json` file
  (mirroring how `sase_macros` probes optional `input_types.yml`) rather than
  introducing a new entry-point group or speculative schema-override DSL.
- `decisions:guarded-recipes` and `decisions:check-full-is-explicit`: Run guarded checks
  through `sase tool run check` in each modified repository; do not run
  `just check-full`.

## Architecture and Implementation Plan

This change spans two repositories — `sase` (primary checkout) and linked `sase-bob`
(opened via `sase repo open sase-bob -r "..."`). Neither `sase-core`, `sase-nvim`, nor
`chezmoi` requires changes. Because `sase-bob` has no `revision_pin`, the host commit
finalizer commits and pushes `sase` first and linked `sase-bob` second, so `sase-bob` CI
(which builds `sase@master`) sees the new `sase` contract immediately.

### Part 1: Generic Plugin Config Schema Support in `sase`

#### 1.1 Create `src/sase/config/plugin_schema.py`

Create a focused module owning discovery, validation, composition, and on-disk
materialization of plugin config schema fragments. Keep every internal helper
`_`-prefixed so all public symbols have real non-test consumers (Symvision-clean).

- **Resource convention**:
  - `PLUGIN_CONFIG_SCHEMA_FILENAME = "config.schema.json"`
  - `discover_plugin_config_schemas()` iterates
    `discover_plugin_resources("sase_config")` (already sorted deterministically by
    entry-point name) unless `is_plugin_disabled("CONFIG")` is true.
  - For each module, probe
    `importlib.resources.files(module).joinpath("config.schema.json")`.
    - Absent file (`not ref.is_file()` or `FileNotFoundError`): normal and silent (most
      plugins only populate existing core keys such as `axe`, `service`, `llm_provider`,
      or `ace`).
    - Present file that fails to read or parse as JSON: record a
      `PluginConfigSchemaDiagnostic(code="plugin_config_schema_load_failed", ...)` and
      continue so one broken plugin never crashes SASE.
- **Data models**:
  - `PluginConfigSchemaDiagnostic(frozen=True)`: `plugin: str`, `code: str`,
    `message: str`, `path: str | None = None`.
  - `ComposedConfigSchema(frozen=True)`: `schema: dict[str, Any]`,
    `has_plugin_extensions: bool`,
    `diagnostics: tuple[PluginConfigSchemaDiagnostic, ...]`, `digest: str` (16-hex
    SHA-256 prefix over canonical JSON of `schema`).
- **Pure deterministic composition (`compose_config_schema`)**:
  - Inputs: `base_schema: dict[str, Any]`, `plugin_schemas: Sequence[tuple[str, Any]]`,
    `initial_diagnostics: Sequence[PluginConfigSchemaDiagnostic] = ()`.
  - Return `base_schema` (copied minimally or unmodified when no valid plugin properties
    are added, with `has_plugin_extensions=False`) when no plugin contributes valid
    properties.
  - Validate each plugin fragment independently before merging any of its properties:
    1. Must be a `dict`.
    2. Allowed root keywords:
       `{"$schema", "title", "description", "type", "properties", "definitions"}`. If
       `"type"` is present, it must equal `"object"`. Reject forbidden root keywords
       (e.g. `"required"`, `"additionalProperties"`, `"allOf"`, `"oneOf"`, `"anyOf"`,
       `"not"`) with `plugin_config_schema_invalid` so a plugin cannot weaken or alter
       core root validation.
    3. `"properties"` must be a non-empty `dict` of `{non_empty_str: dict}`.
    4. Optional `"definitions"` must be a `dict` of `{non_empty_str: dict}`.
    5. `$ref` hygiene and namespacing:
       - Walk every nested dict/list inside the fragment's `properties` and
         `definitions`.
       - Every `"$ref"` value must be a local pointer under `#/definitions/<name>` whose
         `<name>` exists in that fragment's own `"definitions"`. Reject external URLs,
         file refs, core `#/properties/...` pointers, or dangling definition refs with
         `plugin_config_schema_invalid_ref`.
       - Namespace each fragment definition as
         `plugin__<sanitized_plugin_name>__<def_name>` (disambiguating with a numeric
         suffix if two distinct module names sanitize identically) and rewrite matching
         `"$ref"` pointers inside that fragment so plugins can never collide on
         definition names with core or with each other.
    6. Validate the rewritten standalone fragment document
       (`{"$schema": "http://json-schema.org/draft-07/schema#", "type": "object", "properties": ..., "definitions": ...}`)
       with `jsonschema.Draft7Validator.check_schema(...)` (imported lazily only when at
       least one plugin fragment exists so cold startup pays zero cost). On
       `SchemaError`, record `plugin_config_schema_invalid` and skip the fragment.
  - Merge accepted top-level properties into a shallow-cloned root schema (copying
    `properties` and `definitions` dicts without mutating `base_schema`):
    - Reject any top-level key already present in `base_schema["properties"]`
      (`plugin_config_schema_core_collision`).
    - Reject any top-level key in `UNSUPPORTED_TOP_LEVEL_KEYS` or
      `DEPRECATED_TOP_LEVEL_KEYS` (`plugin_config_schema_reserved_collision`).
    - Reject any top-level key already claimed by an earlier plugin
      (`plugin_config_schema_collision`, deterministic first-wins).
    - Add remaining properties (and their namespaced definitions, if any) to the
      composed schema and set `has_plugin_extensions = True`.

> [!decision] schemaless_plugin_keys = strict Do not synthesize schemas for
> `sase_config` plugins that omit `config.schema.json`. Plugins introducing custom
> top-level keys declare them in `config.schema.json` (as `sase-bob` does in Part 2).

> [!decision] schemaless_plugin_keys = fallback For any enabled `sase_config` plugin
> that has no `config.schema.json` file at all (distinct from a broken/rejected
> `config.schema.json`, which still emits a diagnostic and does not fall back), inspect
> top-level keys of its `default_config.yml`. For each key not in core `properties`,
> `DEPRECATED_TOP_LEVEL_KEYS`, `UNSUPPORTED_TOP_LEVEL_KEYS`, or already claimed by
> another plugin, synthesize an open fallback property schema
> (`{"type": "object", "description": ...}` when the default value is a mapping, else
> `{"description": ...}`) so schema-less plugins do not block Config Center writes.

- **Materialized schema file for LSP / external tools (`materialize_config_schema`)**:
  - Signature:
    `materialize_config_schema(composed: ComposedConfigSchema, base_path: Path) -> Path`.
  - When `not composed.has_plugin_extensions`: return `base_path` immediately without
    touching disk.
  - Otherwise:
    - Target directory: `Path(ensure_sase_directory("plugins")) / "config_schema"`
      (under `sase_home()`, so pytest isolation via `sase_home()` applies automatically
      and never touches the real `~/.sase`).
    - Target file: `target_dir / f"sase.schema.{composed.digest}.json"`.
    - If `target_file.is_file()`: return it directly (no rewrite).
    - Otherwise write canonical UTF-8 JSON
      (`json.dumps(composed.schema, indent=2, sort_keys=True) + "\n"`) to a sibling temp
      file and atomically replace via `os.replace`.
    - Best-effort prune older `sase.schema.*.json` files in `target_dir`, keeping the
      newly written file plus the 3 most recent prior files (sorted by mtime descending)
      so concurrent editor `yamlls` sessions keep reading their open file while cache
      disk usage stays bounded.
    - If directory creation or file write fails with `OSError`, log at debug level and
      fall back to `base_path` rather than crashing `sase path config-schema`.

#### 1.2 Wire Composition and Caching in `src/sase/config/inventory.py` and `src/sase/config/_cache.py`

- Keep `config_schema_path()` and `_config_schema_path()` returning the bundled
  `src/sase/config/sase.schema.json` path (preserving
  `tests/test_config_schema.py::test_config_schema_resolves_inside_sase_package`).
- Cache the core schema separately from the composed schema, and memoize
  `load_composed_config_schema() -> ComposedConfigSchema` keyed on
  `(config_cache_generation, is_plugin_disabled("CONFIG"), tuple(sys.path))` (or reset
  cleanly via `reset_config_schema_cache()`).
  - Consecutive calls with unchanged state return the exact same `ComposedConfigSchema`
    and `.schema` object (preserving `assert load_config_schema() is schema` in
    `tests/test_config_inventory.py`).
  - When `SASE_DISABLE_PLUGIN_CONFIG=1` (default in unit tests via
    `tests/_conftest_runtime.py::_isolate_plugin_config`), `load_config_schema()`
    returns the pure core schema with zero plugin side effects.
  - Add `reset_config_schema_cache()` in `src/sase/config/inventory.py` and invoke it
    lazily from `clear_config_cache()` in `src/sase/config/_cache.py` (via
    `sys.modules.get("sase.config.inventory")` to avoid any circular import) so `r` in
    Config Center and `_reset_derived_config_caches()` in tests always drop stale schema
    caches.
- Update `load_config_schema() -> dict[str, Any]` to return
  `load_composed_config_schema().schema`. Because `config_field_model()`,
  `build_config_inventory()`, `plan_config_edit()`, `plan_alias_edit()`,
  `plan_axe_entry_edit()`, and `sase.axe._config_types` all consume
  `load_config_schema()`, every config browsing, validation, and editing surface
  automatically gains plugin config schemas.
- Add `effective_config_schema_path() -> Path` returning
  `materialize_config_schema(load_composed_config_schema(), config_schema_path())`.
- In `build_config_inventory(schema=None, local_paths=())`: when `schema is None`,
  convert `composed.diagnostics` into warning `ConfigDiagnostic` entries
  (`severity="warning"`, `code=diag.code`, `message=diag.message`, `path=diag.path`,
  `layer=f"plugin:{diag.plugin}"`) and append them to the returned
  `ConfigInventory.diagnostics` so broken plugin schemas surface in Config Center
  without blocking unrelated edits. When an explicit fixture `schema` is passed, do not
  attach ambient plugin diagnostics.

#### 1.3 Wire `sase path config-schema` in `src/sase/main/_dispatch_remaining.py`

- Update the `args.name == "config-schema"` branch to resolve
  `effective_config_schema_path()` instead of `config_schema_path()`.
- When no plugin ships `config.schema.json`, stdout is unchanged (the bundled
  `src/sase/config/sase.schema.json`). When `sase-bob` (or another plugin) ships
  `config.schema.json`, stdout prints the materialized composed Draft-07 JSON Schema
  file path, which `sase-nvim/plugin/sase_yamlls.lua` feeds directly to `yamlls`.

#### 1.4 Surface Broken Plugin Schemas in `src/sase/doctor/checks_config_layers.py`

- In `check_config_layers()`, inspect `load_composed_config_schema().diagnostics` and
  append each diagnostic (formatted as
  `plugin:<plugin> (config.schema.json): <message>`) to `problems` so
  `sase doctor -C config.layers` surfaces malformed, unreadable, or colliding plugin
  schemas with `WARN` status and includes them in `data`.

#### 1.5 Update SASE Documentation

Following `sase/memory/docs_writing.md`:

- `docs/contribute/plugin-api.md` ("Config Plugins"): document that a `sase_config`
  package may optionally ship `config.schema.json` alongside `default_config.yml` to
  declare Draft-07 JSON Schema definitions for its own top-level config keys; document
  allowed root keywords, collision rules (core/reserved keys rejected; plugin-vs-plugin
  first-wins), local `#/definitions` namespacing, `SASE_DISABLE_PLUGIN_CONFIG`, and
  automatic integration with Config Center validation and `sase path config-schema`.
- `docs/reference/integrations/plugins.md` (Plugin Groups table): update the
  `sase_config` row purpose to mention optional `config.schema.json` alongside
  `default_config.yml`.
- Do NOT edit `src/sase/config/sase.schema.json`, `src/sase/default_config.yml`, or
  `tools/render_config` (generated public config docs stay plugin-free).

#### 1.6 Tests in `sase`

Add `tests/test_plugin_config_schema.py` covering:

- Core schema unchanged when `SASE_DISABLE_PLUGIN_CONFIG=1` or when a `sase_config`
  plugin omits `config.schema.json`.
- Valid plugin `config.schema.json` composes into `load_config_schema()`, appears in
  Rust `config_field_model()` with nested scalar/array/map/object kinds and defaults,
  passes Rust `build_config_inventory()` with zero validation errors when configured in
  plugin/user/overlay layers, and unblocks `plan_config_edit()` / `plan_alias_edit()`
  for unrelated core settings (such as `llm_provider.model_aliases.builtin.medium`) as
  well as editing the plugin's own keys.
- Rust `validate_config` (through `build_config_inventory` and `plan_config_edit`) still
  rejects unknown sub-keys, wrong types, and out-of-range values inside the plugin
  block.
- Collision and hygiene checks:
  - Plugin shadowing a core key (`axe`, `telegram`) is rejected with
    `plugin_config_schema_core_collision`.
  - Plugin shadowing a deprecated/unsupported key (`machine_name`, `workflows`) is
    rejected with `plugin_config_schema_reserved_collision`.
  - Two plugins declaring the same top-level key: sorted first wins, second records
    `plugin_config_schema_collision`.
  - Local `#/definitions/...` refs are namespaced cleanly across two plugins with the
    same definition name; external or dangling `$ref`s and forbidden root keywords
    (`additionalProperties`, `required`) are rejected cleanly with diagnostics.
  - Malformed JSON or invalid Draft-07 schema records a diagnostic without breaking core
    validation or other plugins.
- Cache and LSP path tests:
  - `effective_config_schema_path()` returns the bundled core `sase.schema.json` when no
    plugin schemas are active (without creating cache files).
  - When plugin schemas are active, `effective_config_schema_path()` writes a valid
    Draft-07 JSON Schema under
    `$SASE_HOME/plugins/config_schema/sase.schema.<digest>.json`, reuses the cached file
    when unchanged, updates the digest file when plugin schema content changes, prunes
    older files beyond the retention cap, and falls back to the bundled path on
    `OSError`.
  - `sase path config-schema` CLI dispatch prints `effective_config_schema_path()`.
  - `clear_config_cache()` drops the cached composed schema.
- Doctor integration test (in `tests/test_plugin_config_schema.py` or
  `tests/doctor/test_checks_config_layers.py`): `check_config_layers()` stays `OK` for
  valid plugin schemas and reports `WARN` with actionable details for malformed or
  colliding plugin `config.schema.json`.

---

### Part 2: `bob_sase` Config Schema in Linked `sase-bob`

Open the linked `sase-bob` checkout with:
`sase repo open sase-bob -r "Add bob_sase config.schema.json and contract tests"` and
make all `sase-bob` edits strictly inside the printed path.

#### 2.1 Add `src/bob_sase/config.schema.json`

Create a strict Draft-07 JSON Schema fragment declaring
`"properties": { "bob_sase": ... }` matching `src/bob_sase/config.py` and
`src/bob_sase/default_config.yml` 1:1 (every closed object uses
`"additionalProperties": false`, every non-blank string uses `"minLength": 1` and
`"pattern": "\\S"`):

- `bob_sase` (`object`, `additionalProperties: false`):
  - `bob_bin`: `string`, `minLength: 1`, `pattern: "\\S"`, `default: "bob"`
  - `public_ok`: `array` of non-blank strings, `default: []`
  - `routes`: `object`, `propertyNames: {minLength: 1, pattern: "\\S"}`,
    `additionalProperties: {type: "string", minLength: 1, pattern: "\\S"}`,
    `default: {}`
  - `dispatch_ok`: `array` of non-blank strings, `default: []`
  - `private_sources`: `array` of non-blank strings, `default: []`
  - `dispatch` (`object`, `additionalProperties: false`):
    - `enabled`: `boolean`, `default: false`
    - `daily_cap`: `integer`, `minimum: 0`, `default: 12`
    - `tick_launch_cap`: `integer`, `minimum: 0`, `default: 5`
    - `unreviewed_hold`: `integer`, `minimum: 1`, `default: 8`
    - `batch_gate_over`: `integer`, `minimum: 0`, `default: 5`
    - `settle_seconds`: `integer`, `minimum: 0`, `default: 60`
    - `held_revoke_hours`: `integer`, `minimum: 1`, `default: 24`
    - `max_failed_launches`: `integer`, `minimum: 1`, `default: 2`
  - `enforcement` (`object`, `additionalProperties: false`):
    - `enabled`: `boolean`, `default: false`
  - `modes` (`object`, `additionalProperties: false`):
    - `plan`: `boolean`, `default: false`
    - `research`: `boolean`, `default: false`
  - `research` (`object`, `additionalProperties: false`):
    - `linker`: `boolean`, `default: false`

Include concise, accurate `"description"` strings on every section and leaf matching
`src/bob_sase/default_config.yml` and `docs/dispatch.md`. Confirm hatchling packaging
(`packages = ["src/bob_sase"]` in `pyproject.toml`) includes `config.schema.json` in
both editable installs and built wheels.

#### 2.2 Update `sase-bob` Documentation and Tests

- `README.md` (Configuration section): add one sentence noting that
  `src/bob_sase/config.schema.json` ships alongside `default_config.yml` for SASE config
  validation, Config Center browsing, and YAML LSP completion.
- `tests/test_config.py`: add unit tests asserting that:
  - `importlib.resources.files("bob_sase").joinpath("config.schema.json")` exists and is
    a valid Draft-07 JSON Schema (`Draft7Validator.check_schema`).
  - Schema property key sets match `KNOWN_KEYS`, `DISPATCH_KEYS`, `ENFORCEMENT_KEYS`,
    `MODES_KEYS`, and `RESEARCH_KEYS` exactly (preventing future drift between
    `config.py`, `default_config.yml`, and `config.schema.json`).
  - `default_config.yml`'s `bob_sase` block and realistic multi-layer overrides
    (`public_ok`, `routes`, `dispatch_ok`, `private_sources`, `dispatch`, `enforcement`,
    `modes`, `research`) validate cleanly.
  - Unknown keys (`bob_sase.typo`, `bob_sase.dispatch.enabeld`), blank strings, and
    out-of-range integers (`unreviewed_hold: 0`, `daily_cap: -1`,
    `held_revoke_hours: 0`, `max_failed_launches: 0`) are rejected.
- `tests/test_entry_points.py`: add `@pytest.mark.contract` tests (using an isolated
  `HOME` / `SASE_HOME` subprocess, matching
  `test_installed_sase_merges_the_plugin_defaults`) proving that with `sase-bob`
  installed in `sase`:
  - `sase.config.inventory.load_config_schema()` contains `properties["bob_sase"]`.
  - `build_config_inventory()` and `plan_config_edit()` editing a core key (e.g.
    `llm_provider.model_aliases.builtin.medium`) succeed with zero `bob_sase` validation
    errors when `sase.yml` and an overlay configure `bob_sase:`.
  - `sase path config-schema` prints a readable Draft-07 schema file that validates
    `bob_sase:` configs cleanly and rejects unknown keys under `bob_sase:`.

## Out of Scope

- Do not add `bob_sase` to `sase`'s bundled `src/sase/config/sase.schema.json` or
  `tools/render_config`.
- Do not relax `required: ["description"]` on `axe.routines` / `axeChop` in
  `src/sase/config/sase.schema.json` (explicitly pinned by
  `tests/test_config_schema_automation.py::test_config_schema_requires_nonblank_axe_descriptions`;
  merged validation already inherits `bob_dispatch`'s `description` from
  `plugin:bob_sase/default_config.yml`).
- Do not modify `sase-core`, `sase-nvim`, `chezmoi`, or `sase-telegram`.

## Verification Plan

1. **In `sase` (primary checkout)**:
   - Run targeted pytest on `tests/test_plugin_config_schema.py`,
     `tests/test_config_inventory.py`, `tests/test_config_schema.py`,
     `tests/test_config_schema_validity.py`, `tests/test_plugin_config_isolation.py`,
     and `tests/doctor/test_checks_config_layers.py` (or the config-layers doctor test
     file).
   - Run `just fix` and then `sase tool run check` (`decisions:guarded-recipes`,
     `decisions:check-full-is-explicit`) and verify ruff, mypy, symvision, docs checks,
     and tests all pass.
2. **In linked `sase-bob` checkout**:
   - Ensure `sase-bob/.venv` exists (`just install-venv`), then install the modified
     local `sase` checkout editable without rebuilding `sase-core-rs`
     (`uv pip install --python .venv/bin/python --no-deps -e <primary_sase_root>`).
   - Run `sase tool run check` in the `sase-bob` checkout (runs `ruff`,
     `ruff format --check`, `mypy`, and full `pytest --cov` including the new
     `@pytest.mark.contract` tests against the new `sase` code, keeping coverage >=
     90%).
   - End-to-end smoke check in an isolated `HOME` / `SASE_HOME`: write a realistic
     `sase.yml` + overlay with `bob_sase:` (`public_ok`, `routes`, `dispatch_ok`,
     `dispatch.enabled`, `enforcement.enabled`), verify `build_config_inventory()` has
     zero `bob_sase` errors, `plan_alias_edit("medium", ...)` reports
     `is_valid == True`, and `sase path config-schema` outputs a Draft-07 schema file
     that validates the config cleanly.
3. **Final declaration**:
   - Declare `commit` decisions for both the primary `sase` repository and the linked
     `sase-bob` repository via `/sase_final`.
