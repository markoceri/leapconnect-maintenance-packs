# LeapConnect Community Maintenance Packs

Community-maintained **maintenance packs** for Leapmotor vehicles, importable into
[LeapConnect](https://github.com/markoceri/leapconnect) from its **Maintenance → Interventions** tab.

A *pack* is a small JSON file describing a set of service intervals (brake fluid,
cabin filter, tire rotation, …). LeapConnect discovers this repository:
add its URL once and browse/import the packs it publishes.

## Using these packs in LeapConnect

1. Open **Maintenance → Interventions → Remote repositories**.
2. Click **Add repo** and paste this repository's URL:
   `https://github.com/markoceri/leapconnect-maintenance-packs`
3. Browse the packs and import the interventions you want into your plan.

You can also import a single pack without adding the whole repo via
**Import URL** with a raw file link, e.g.:
`https://raw.githubusercontent.com/markoceri/leapconnect-maintenance-packs/main/packs/c10-severe-use.json`

## Repository layout

```
leapconnect-maintenance.json   # manifest: lists the available packs
packs/
  c10-severe-use.json
  t03-city-use.json
  common-consumables.json
```

### Available packs

| Pack | Slug | Models | Description |
|---|---|---|---|
| **Leapmotor T03 — Factory schedule** | `official-t03` | T03 | Official schedule from the owner's manual. Base interval 20 000 km / 12 months. |
| **Leapmotor B10 — Factory schedule** | `official-b10` | B10 | Official schedule from the owner's manual. Base interval 20 000 km / 12 months. |
| **Leapmotor C10 — Factory schedule** | `official-c10` | C10 | Official schedule from the owner's manual. Base interval 20 000 km / 12 months. |
| **Leapmotor C10 REEV — Factory schedule** | `official-c10_reev` | C10_REEV | Official schedule from the owner's manual. Base interval 20 000 km / 12 months. |
| **Leapmotor B10 REEV — Factory schedule** | `official-b10_reev` | B10_REEV | B10 factory schedule plus range-extender engine items inferred from the C10 REEV (same 1.5L generator); engine intervals not yet confirmed against the B10 REEV manual. |
| **C10 — Severe use** | `c10-severe-use` | C10 | Shorter intervals for severe use (frequent short trips, dusty/mountain roads, towing, heavy loads). |
| **T03 — City use** | `t03-city-use` | T03 | Tighter intervals for predominantly city driving (stop-and-go traffic). |
| **Common consumables** | `common-consumables` | T03, B10, C10 | Model-agnostic consumables and checks not covered by the official schedules. |

### Manifest — `leapconnect-maintenance.json`

```json
{
  "name": "LeapConnect Community Maintenance Packs",
  "author": "markoceri",
  "description": "…",
  "packs": [
    { "slug": "c10-severe-use", "file": "packs/c10-severe-use.json",
      "name": "C10 — Severe use", "model_compat": ["C10"] }
  ]
}
```

If the manifest is missing, LeapConnect falls back to listing every `*.json`
file in the `packs/` directory.

### Pack — `packs/*.json`

```json
{
  "schema": "leapconnect.maintenance.pack/1",
  "name": "T03 — City use",
  "author": "markoceri",
  "version": 1,
  "description": "…",
  "model_compat": ["T03"],
  "items": [
    {
      "service_type": "brake_fluid_replace",
      "label": "Brake fluid — replacement (DOT4)",
      "category": "brakes",
      "interval_km": 40000,
      "interval_months": 24,
      "trigger_mode": "or",
      "priority": "important",
      "notes": "Optional free-text note."
    }
  ]
}
```

#### Item fields

| Field | Required | Notes |
|---|---|---|
| `service_type` | ✅ | Stable identifier. Reuse the standard ones (e.g. `brake_fluid_replace`, `cabin_filter_replace`, `tire_rotation`) so imports merge with the factory plan; use a fresh id for anything new. |
| `label` | ✅ | Human-readable name shown in the UI. |
| `category` | | e.g. `brakes`, `tires`, `hvac`, `drivetrain`, `body`, `electrical` (default `other`). |
| `interval_km` | | Distance interval in km (omit/`null` for time-only). |
| `interval_months` | | Time interval in months (omit/`null` for distance-only). |
| `trigger_mode` | | `or` (default), `and`, `km`, or `time`. |
| `priority` | | `routine` (default), `important`, or `urgent`. |
| `notes` | | Optional free text. |

`model_compat` is a list of model keys (`T03`, `B10`, `B10_REEV`, `C10`, `C10_REEV`). Matching is
loose on the base model — `C10` also matches `C10_REEV` (and `B10` matches `B10_REEV`). Omit it to apply to any vehicle.

## Contributing

1. Add or edit a file under `packs/`.
2. Register it in `leapconnect-maintenance.json`.
3. Open a pull request. Keep intervals conservative and cite the source (owner's
   manual, severe-use schedule, personal experience) in the pack `description`.

## License

[MIT](LICENSE) — packs are data; use and adapt freely.
