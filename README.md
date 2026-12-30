# Nintendo Switch parental controls (patched)

A HACS custom integration that replaces Home Assistant's built-in
[Nintendo Switch parental controls](https://www.home-assistant.io/integrations/nintendo_parental_controls/)
integration with a patched copy of it: fixes and features that are not in a
Home Assistant release yet, plus inferred "playing" sensors.

## Status

Personal stopgap for the author's own Home Assistant, not intended for general
use. If you install it anyway, remove it once a Home Assistant release includes
these fixes.

The code is core's integration from Home Assistant `dev` (2026-11-15), under
the same domain, with changes on top. Changes that suit core are offered
upstream; once one ships in a core release it is dropped here. The aim is for
this repository to become unnecessary. [UPSTREAM.md](UPSTREAM.md) has the
maintainer notes on how it is built.

## How it relates to the built-in integration

Because the domain is the same (`nintendo_parental_controls`):

- Home Assistant loads this copy instead of the built-in one and logs a
  warning that a custom integration overrides a core one. That is expected.
- Your existing config entry, devices, entity IDs and unique IDs are kept.
  Nothing needs to be set up again.
- **Uninstalling goes back to the built-in integration.** Remove it in HACS
  (or delete `custom_components/nintendo_parental_controls`) and restart. The
  playing sensors then become unavailable and can be deleted, and automations
  that use the actions or ranges core lacks (below) stop working.

## Requirements

- Home Assistant 2026.11 or later (`compat.py` covers what core `dev` uses
  from 2026.12).
- A Nintendo Account with Nintendo Switch Parental Controls set up.
- Libraries, installed by Home Assistant: `pynintendoparental==2.7.2`,
  `pynintendoauth==1.0.3`.

## Installation and updates

1. In HACS, add `https://github.com/theSiegs/ha-nintendo-parental` as a
   custom repository (category *Integration*).
2. Install **Nintendo Switch parental controls (patched)** and restart Home
   Assistant.
3. If the integration is not set up yet, add it from
   **Settings > Devices & services**; setup is the same as for the built-in
   integration.

There are no releases or tags, so HACS offers the latest commit on the
default branch (`ha/core-dev-next-playing`) as the update.

## Changes from core

Everything core's integration does still works. On top of that:

| Change | In core? |
| --- | --- |
| Setup works with Nintendo's v3 device data: firmware version and serial number are read only if present (v3 no longer sends the firmware version) | Merged into core `dev`, not in a release yet |
| Entities go unavailable when their console fails to update | Merged into core `dev`, not in a release yet |
| `cancel_bonus_time` action | Merged into core `dev`, not in a release yet |
| `add_bonus_time` for administrators only | Merged into core `dev`, not in a release yet |
| Consoles and players that appear after setup get entities without a reload | Pull request open |
| Reauthentication when Nintendo rejects the login at runtime | Merged into core `dev`, not in a release yet |
| `add_bonus_time`: 5 to 60 minutes, or -1 for unlimited | Merged into core `dev`, not in a release yet |
| `list_applications` and `set_app_allowed` actions (allow list) | Not proposed yet |
| Monthly summary fetched once a day instead of on every poll | Not proposed yet |
| Inferred "playing" binary sensors per console and per player | No, this repository only |

Already in a Home Assistant release, so no longer a difference: the "Last
synced" diagnostic sensor, the `add_bonus_time` selector range fix, a clear
error when Nintendo refuses a bonus-time grant, and pynintendoparental 2.7.2
(Nintendo's v3 device API, in 2026.12.3).

### Nintendo's v3 device API

Nintendo moved its device endpoints to v3 in December 2026.
pynintendoparental 2.7.2 uses them. The v3 device data no longer contains the
console's firmware version, so the device page shows no firmware version; the
serial number is still shown. Core 2026.12.3 has the new library but still
fails to set up, because it expects the firmware version; this copy reads both
fields only if present.

### Playing sensors

| Entity | Unique ID |
| --- | --- |
| `binary_sensor.<switch>_playing` | `{device_id}_playing` |
| `binary_sensor.<switch>_<player>_playing` | `{device_id}_{player_id}_playing` |

**These are inferred.** Nintendo publishes no "now playing" signal. A sensor
turns on when the day's play time (for the console, or that player) grows
between two polls, and stays on for a hold-over period after the last
increase, because the console uploads its play time only every few minutes.
The hold-over defaults to 10 minutes; change it under **Settings > Devices &
services > Nintendo Switch parental controls > Configure**. The first poll
after a restart only records a baseline, the reset at midnight does not count
as play, and a console that failed to update is not compared.

Both have a `last_increase` attribute: when the play time was last seen
growing (UTC), or `null` if not since Home Assistant started.

### Unavailable on stale data

The library only logs errors while updating a single console, so core keeps
showing that console's old values. Here a console whose last update failed
has its entities marked unavailable until an update succeeds again.

### Reauthentication

When Nintendo rejects the token while polling, the integration logs in again
with the stored session token. If that is refused too, Home Assistant asks you
to sign in to Nintendo again. If the new login works it just retries, because
Nintendo sometimes rejects valid tokens (HTTP 401 `invalid_token`).

### Last synced

`sensor.<switch>_last_synced` (unique ID `{device_id}_last_sync`): when the
console last applied its parental control settings, as Nintendo reports it.
After changing a limit, bedtime or bonus time, an automation can wait for it
to pass the time of the change. It is read on each poll and only moves when
the console is online and syncs.

### New consoles and players

A console paired later, a new player, or players Nintendo only starts
returning later get their entities on the next poll, without reloading the
integration ([core issue #182387](https://github.com/home-assistant/core/issues/182387)).
A console without a monthly summary yet also gets its per-player entities,
because the library reads players from the daily summaries.

### Actions

The actions that change settings, including `add_bonus_time`, are for
administrators only. Automations and scripts, which run without a user, can
still call them.

**`add_bonus_time`** accepts 5 to 60 minutes, or -1 for unlimited playing
time for the rest of the day, matching Nintendo's app (core: 5 to 30).
Nintendo refuses more than 60 minutes in one request. When a bedtime alarm is
set for today, the minutes move bedtime later instead of growing the daily
limit.

```yaml
action: nintendo_parental_controls.add_bonus_time
data:
  device_id: 1234567890abcdef1234567890abcdef
  bonus_time: 60
```

**`cancel_bonus_time`** takes back extra playing time. It is always sent to
Nintendo, so time just granted in Nintendo's app is cancelled too.

```yaml
action: nintendo_parental_controls.cancel_bonus_time
data:
  device_id: 1234567890abcdef1234567890abcdef
```

**Allow list.** The allow list (*Restricted Software* in Nintendo's app) lets
a game run even though the console's age rating restriction would block it.
It applies to the whole console and does not change time limits or bedtime.

- `list_applications` returns the console's applications with their Nintendo
  application ID and whether each is allowed.
- `set_app_allowed` adds an application to, or removes it from, the allow
  list, by application ID. It refreshes the console from Nintendo first and
  writes only if the state differs, so a change made in Nintendo's app since
  the last poll is not undone. If the refresh fails, nothing is written.

```yaml
action: nintendo_parental_controls.list_applications
data:
  device_id: 1234567890abcdef1234567890abcdef
response_variable: apps
# apps:
#   applications:
#     - application_id: 0100ABCDEF012000
#       name: Some Game
#       allowed: false
#       image: https://...

action: nintendo_parental_controls.set_app_allowed
data:
  device_id: 1234567890abcdef1234567890abcdef
  application_id: 0100ABCDEF012000
  allowed: true
response_variable: result   # optional; returns application_id, name, allowed, changed
```

As with any setting, the console applies a change when it next syncs with
Nintendo.

## Known limitations

- The playing sensors are a guess from play time and lag by a few minutes.
- A console with no monthly summary yet (Nintendo has none until it has about
  a month of data) still asks for it on each poll.

## Development

The tests are core's own tests for the integration, with imports pointing at
`custom_components.nintendo_parental_controls`, plus `tests/test_package.py`
for this repository. They run with
[`pytest-homeassistant`](https://github.com/home-assistant/core/tree/dev/packages/pytest-homeassistant),
pinned to Home Assistant 2026.11.0 (Python 3.14):

```shell
python3.14 -m venv .venv
. .venv/bin/activate
pip install -r requirements_test.txt
pytest
```

`translations/en.json` is generated from `strings.json`:

```shell
python script/gen_translations.py path/to/core/homeassistant/strings.json
```

## Licence and credits

Apache-2.0, like Home Assistant core. See [LICENSE](LICENSE) and
[NOTICE](NOTICE).

The integration is a modified copy of Home Assistant core's
`nintendo_parental_controls`, by the Home Assistant authors (code owner
pantherale0). It uses
[pynintendoparental](https://github.com/pantherale0/pynintendoparental) and
pynintendoauth. Not affiliated with or endorsed by Nintendo.
