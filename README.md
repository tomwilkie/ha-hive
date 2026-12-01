# ha-hive

![CI](https://github.com/tomwilkie/ha-hive/actions/workflows/ci.yml/badge.svg) ![Release](https://img.shields.io/github/v/release/tomwilkie/ha-hive) ![License](https://img.shields.io/github/license/tomwilkie/ha-hive)

> [!WARNING]
> **This repository is archived and no longer maintained.** I have moved to
> [Zigbee2MQTT](https://www.zigbee2mqtt.io/) for talking to Hive from Home Assistant, and recommend
> that others do too: it controls the Hive hardware locally over Zigbee, with no dependency on the
> Hive cloud. For instructions, see the Zigbee2MQTT device pages for the Hive receivers
> ([SLR1](https://www.zigbee2mqtt.io/devices/SLR1.html) for heating only,
> [SLR2](https://www.zigbee2mqtt.io/devices/SLR2.html) for heating and hot water) and thermostat
> ([SLT3](https://www.zigbee2mqtt.io/devices/SLT3.html)). Later hardware revisions (SLR1b, SLR2c,
> SLT3B, SLT6 and so on) have their own pages at the same address under their model number.

A custom Home Assistant integration for [Hive](https://www.hivehome.com/) heating and hot water,
forked from the built-in `hive` integration in
[home-assistant/core](https://github.com/home-assistant/core/tree/dev/homeassistant/components/hive).

The goal is a simpler, more robust integration: bounded timeouts, retries that Home Assistant can
see, and errors that propagate instead of being swallowed. The Hive API client is
[hiveheating](https://github.com/tomwilkie/hiveheating), a hard fork of
[Pyhass/Pyhive](https://github.com/Pyhass/Pyhive) published on PyPI.

## Provenance

The history of `custom_components/hive/` and `tests/` was extracted from home-assistant/core with
`git filter-repo`, starting at the 2026.10.2 release with the `pyhive-integration` 1.0.10 bump
(home-assistant/core#187610) cherry-picked on top. Later changes in core `dev` depend on APIs not
yet in a Home Assistant release, so they will be ported one at a time.

## Install

The integration uses the `hive` domain, so it replaces the built-in integration and keeps the
existing config entry, devices and entity IDs.

1. In HACS, add `https://github.com/tomwilkie/ha-hive` as a custom repository of type
   **Integration**, then install **Hive**.
2. Restart Home Assistant. The log shows `We found a custom integration hive which has not been
   tested by Home Assistant`, which confirms that the override loaded.

Only the climate and water heater platforms are provided, plus binary sensors for heating and hot
water boost and a battery level sensor for each thermostat, which take over the built-in
integration's entities of the same name. The light, switch and other sensor and binary sensor
entities the built-in integration created become unavailable and can be deleted from their device
pages.

Since 0.1.5 the entities are named by Home Assistant from the device registry: the friendly name
is the device's name followed by the entity's own, such as `Hallway Battery level`, and renaming
the device renames them all. If you had set a name override on an entity to work around the old
names, clear it after upgrading (entity settings, **Name**): an override still replaces the whole
composed name.

To go back to the built-in integration, remove it in HACS and restart.

Requires Home Assistant 2026.11 or later.

## Development

```sh
uv sync                             # Home Assistant, the library and the dev tools
uv run pytest                       # the full suite, with coverage
uv run pre-commit run --all-files   # ruff (Home Assistant core's rules), codespell, zizmor, yamllint
scripts/check_requirements          # install the manifest requirement under core's package pins
```

CI runs the same checks, plus [hassfest](https://developers.home-assistant.io/blog/2020/04/16/hassfest/)
and the [HACS action](https://github.com/hacs/action). `scripts/check_requirements` reproduces how
Home Assistant installs the library: with uv, under the `package_constraints.txt` of the release
named in `hacs.json`.

`custom_components/hive/translations/en.json` is generated from `strings.json` by resolving its
`[%key:...%]` references against core's common strings. Regenerate it when `strings.json` changes;
a test checks that the two files have the same keys.

## License

Apache 2.0, as for Home Assistant. See [LICENSE.md](LICENSE.md).
