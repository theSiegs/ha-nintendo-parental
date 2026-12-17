# Upstreaming status

This repository is a temporary override of Home Assistant core's
`nintendo_parental_controls` integration. Changes that suit core are offered
upstream as separate pull requests; each one is dropped here once it ships in
a core release. When nothing is left, this repository will be archived.

Status as of 2026-12-17.

## Core pull requests

| Change | Core PR | Status |
| --- | --- | --- |
| `add_bonus_time` selector matches its schema | [#192891](https://github.com/home-assistant/core/pull/192891) | Merged |
| "Last synced" sensor | [#192893](https://github.com/home-assistant/core/pull/192893) | Merged |
| Bump pynintendoparental to 2.7.1 | [#194805](https://github.com/home-assistant/core/pull/194805) | Merged |
| Handle a refused grant in `add_bonus_time` | [#195914](https://github.com/home-assistant/core/pull/195914) | Merged |
| Entities unavailable when a console fails to update | [#192892](https://github.com/home-assistant/core/pull/192892) | Open |
| Entities for consoles and players added after setup | [#195915](https://github.com/home-assistant/core/pull/195915) | Open |
| `cancel_bonus_time` action | [#197215](https://github.com/home-assistant/core/pull/197215) | Open |
| `add_bonus_time` for administrators only | [#197223](https://github.com/home-assistant/core/pull/197223) | Open |
| Reauthentication when the token is rejected at runtime | - | Not opened yet |
| `add_bonus_time`: 5 to 60 minutes, or -1 for unlimited | - | Not opened yet |
| `list_applications` / `set_app_allowed` (allow list) | - | Not opened yet |
| Monthly summary fetched once a day | - | Not opened yet |
| Inferred "playing" binary sensors | - | Not proposed; stays here only |

## Library pull requests

All merged in [pynintendoparental](https://github.com/pantherale0/pynintendoparental)
and released in 2.7.0: players from the daily summaries (#159), skipping the
monthly summary on update (#160) and `discover_devices()` (#161).

## Branches

- `ha/core-dev-next-playing` (default): what HACS installs. Core's
  integration from `dev` plus the changes above.
- Other branches hold work in progress that has not been merged here.

## Rebuilding

The integration and tests are imported from core `dev` in one commit, with
`homeassistant/components/nintendo_parental_controls` mapped to
`custom_components/nintendo_parental_controls` and the core tests to `tests`.
Each change is then applied as its own commit. After that, regenerate
`translations/en.json` with `script/gen_translations.py` and run `pytest`
(see the README).
