# Blueprints

HA Utils deploys one script blueprint from `bundled/blueprints/` to `/config/blueprints/`. See [Deploy](deploy.md) for the copy rules.

Weather alerts are signal devices, not blueprints. See [Devices](devices/README.md).

## Control all by device type

Location: `bundled/blueprints/script/ha_utils/` (deployed to `/config/blueprints/script/ha_utils/`)

Script blueprint that turns on or off every entity of a chosen device type (domain), with optional floor limits and exceptions.

| Blueprint | Behavior |
|-----------|----------|
| HA Utils - Control all by device type | Turn on/off all entities of a domain, optionally limited to floors, skipping any listed exceptions |

Configurable inputs:

- **Device type** — domain to control (`light`, `fan`, `switch`, `media_player`, `cover`, `humidifier`, `siren`, `input_boolean`)
- **Action** — turn on or turn off
- **Floors** — optional multi-select; leave empty to include every floor. When set, only entities on those floors are controlled (unassigned entities are skipped)
- **Exceptions** — entities to leave alone; leave empty to control all matching entities of that type

Create a script from this blueprint (for example “All lights off”), then run it from the UI, Assist, a dashboard button, or another automation.

## How to use

1. Install HA Utils and confirm blueprints are deployed — see [Deploy](deploy.md).
2. Open **Settings → Automations & scenes → Blueprints**.
3. Create a script from the control-all blueprint.

## Upgrading

Bundled blueprints are refreshed by default when deploy runs (`overwrite_existing: true`). See [Deploy](deploy.md).

## Adding blueprints

Add files under `bundled/blueprints/<domain>/ha_utils/` and run deploy. See [Deploy](deploy.md).
