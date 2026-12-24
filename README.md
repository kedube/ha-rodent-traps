# Rodent Trap Card

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz)
[![Latest release](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fgithub.com%2Fkedube%2Fha-rodent-traps%2Freleases.atom&query=%2F%2F%2A%5Blocal-name%28%29%3D%27entry%27%5D%5B1%5D%2F%2A%5Blocal-name%28%29%3D%27title%27%5D&label=release&color=blue)](https://github.com/kedube/ha-rodent-traps/releases/latest)
[![CI](https://github.com/kedube/ha-rodent-traps/actions/workflows/ci.yml/badge.svg)](https://github.com/kedube/ha-rodent-traps/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/github/license/kedube/ha-rodent-traps)](LICENSE)

A Home Assistant dashboard card that shows the state of your smart rodent traps at a glance: catches, strikes, battery, bait, CO₂ shots left, connectivity, signal strength, when each trap was last seen and whether it needs re-arming. Each trap gets an animated illustration. There are five kinds: a snap trap, a Goodnature A24, a Goodnature Mouse Trap, a NEO Coolcam electric trap and a bait station. You can run a trap's buttons (clear kill alert, lure replaced, CO₂ canister replaced, ping) straight from the tile.

<p align="center">
  <img src="https://raw.githubusercontent.com/kedube/ha-rodent-traps/main/images/snap.gif" alt="A trap tile: a mouse sniffs the cheese, then the bar snaps shut and the tile turns red with a catch alert" width="420">
</p>

![The card in a dark theme with eight traps, most urgent first: a snap trap with a catch, a bait station that needs re-arming, an offline snap trap, a Goodnature A24 whose sensors disagree, and four armed traps: a snap trap, a Goodnature A24 in its stand, a Goodnature Mouse Trap and a NEO Coolcam electric trap](images/card-dark.png)

## Companion projects

Two related projects bring traps into Home Assistant for the card to show:

- **[Goodnature gateway](https://github.com/kedube/ha-goodnature-gateway)**: an ESP32 running ESPHome that monitors Goodnature A24 Smart Traps and Mouse Traps over Bluetooth. Each trap shows up as its own device. Pick it and the card fills in the rest. See [Goodnature A24 Smart Traps over Bluetooth](#goodnature-a24-smart-traps-over-bluetooth).
- **[Tuya Smart MouseTrap](https://github.com/kedube/tuya-smart-mousetrap)**: replaces the Tuya cloud firmware in the NEO Coolcam electric trap with OpenBeken, so the trap reports whether it's armed, its catches and its battery to Home Assistant over MQTT, with no cloud. Pick the trap's device (such as **Mouse_Trap_1**). If the tile shows a snap trap, set `style: neocam` on the trap.

## Features

- **Set up a trap by picking its device.** The card matches the device's entity names and device classes to fill in every reading, the device's low-battery, lure-due and low-CO₂ alerts, and the lure capacity. It also finds the clear-kill-alert, lure-replaced, CO₂-canister-replaced and ping buttons. The name and location come from the device and its area.
- **Readings per trap:** catch (kill) alert, strikes, last strike, battery, bait remaining, CO₂ shots remaining, armed / needs re-arm, online state, last seen and signal strength. Each trap uses only the entities it has.
- **Cross-checks the trap.** If a trap reports both *armed* and *re-arm required* and they disagree, the tile says **Check trap** instead of guessing.
- **Knows when a trap has gone quiet.** Set `stale_after` and `offline_after` and a sleepy battery trap is flagged when it hasn't checked in.
- **Buttons on the tile.** Hold a reading to run its action (hold Catch to clear the kill alert, Bait for lure replaced, CO₂ for a new canister, Link to ping), with a confirmation first. You can also add a row of buttons to any trap.
- **Animated illustration** per trap type and state:
  - **Armed:** a mouse sniffs around the trap and darts off twice, then sits still. It plays again when the trap is set again.
  - **Catch:** the trap goes off live, the way the real one does, and the tile turns red with a pulsing ring. It plays once, when the catch is reported, even when the device reports the catch, the count and the time as separate updates. It doesn't play again when you come back to the dashboard, or when an integration reloads and brings back a catch it already had.
    - **Snap trap:** the bar snaps shut on the mouse: "SNAP!"
    - **Goodnature A24:** the trap kicks as its CO₂ piston fires, a puff of gas escapes, and the mouse drops out at the open end of the stand: "POP!" The Smart Cap's signal turns red.
    - **Goodnature Mouse Trap:** the infrared beam across the entrance trips, the striker drops and goes back up, and the mouse is left inside with its tail showing: "WHAM!"
    - **NEO Coolcam:** sparks crackle around the entrance, the doorway flashes, a wisp of smoke rises, and the red light flashes and beeps until you clear the catch: "ZAP!"
    - **Bait station:** the bait window flashes: "ZAP!"
  - **Sprung:** a spinning re-arm badge appears.
  - **Offline:** the trap is greyed out.
  - **Bait:** the drawn bait (cheese, the A24's lure window, the Mouse Trap's lure donut, the NEO Coolcam's bait or the bait blocks) runs down with the bait level.
  - **CO₂:** the A24's CO₂ cartridge is outlined in red when it's out of CO₂.
- **Readable values.** Durations are rounded to whole units (178.9 days shows as **179 d**, or **26 wk** if you prefer). Long values shrink or wrap instead of being cut off, and each reading's tooltip shows the full value, its hold action and the entity ID.
- **Summary chips** in the header show catches, traps to re-arm, offline traps, traps that need attention and total strikes.
- **Visual editor** with a device picker. Every field shows what the device supplies if you leave it blank.
- **Fits most dashboards.** One or two traps stretch across a wide card, and narrow tiles (half a section, a grid card) switch to a compact layout that keeps each trap's name and values readable. It fits the sections and masonry views, and works with a keyboard and screen readers (see [Keyboard and screen readers](#keyboard-and-screen-readers)). For several traps, use one card with a `traps:` list rather than a stack of single-trap cards: the tiles share the width, and the header adds up their status.
- **Follows your theme.** Status colours come from your theme (light and dark), and the illustrations' colours can be themed too (see [Theme colours](#theme-colours)). [card-mod](https://github.com/thomasloven/lovelace-card-mod) styles override the card's own.
- **Easy on wall panels.** The idle animations stop after about 25 seconds; only a trap that needs attention keeps moving. It respects your device's reduced-motion setting and pauses animations when the card is off screen.

## Installation

### Marketplace or HACS (recommended)

Home Assistant 2026.11 replaced HACS with its built-in **Marketplace**. The card is in the HACS default store, so you can install it by name. The quickest way is this button, which opens it in the Marketplace (in HACS before 2026.11):

[![Open your Home Assistant instance and open this repository in the Marketplace or HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=kedube&repository=ha-rodent-traps&category=plugin)

Or find it yourself. On Home Assistant 2026.11 or later:

1. Go to **Settings → Marketplace** and search for **Rodent Trap Card**.
2. Open it and select **Install**, then **Install** again to confirm.
3. Reload your browser (on the mobile app, restart the app or clear the frontend cache). If a repair asks you to restart Home Assistant first, do that.

On older versions, with HACS:

1. Open **HACS**, search for **Rodent Trap Card**, open it and select **Download**.
2. Reload your browser (on the mobile app, restart the app or clear the frontend cache).

**Not listed?** If the search comes up empty, add the card as a custom repository, then install it as above:

- **Marketplace:** in **Settings → Marketplace**, select **Add from link** (top right). Under **GitHub link**, enter `https://github.com/kedube/ha-rodent-traps` and select **Add**. The first time, the Marketplace asks you to connect GitHub, which it needs for custom repositories. If it asks for a **Type**, choose **Dashboard**.
- **HACS:** open the **⋮** menu, choose **Custom repositories**, and add `https://github.com/kedube/ha-rodent-traps` with the type **Dashboard**.

Both offer each new release as an update. Installed it with HACS already? Updating Home Assistant to 2026.11 moves it to the Marketplace by itself: it stays installed and keeps getting updates. If you added it as a custom repository before the card was in the default store, you don't need to change anything.

Both register the dashboard resource for you. If you manage dashboards in YAML mode, add the resource yourself. The Marketplace's install dialog shows the one you need. With HACS, it's:

```yaml
lovelace:
  resources:
    - url: /hacsfiles/ha-rodent-traps/rodent-trap-card.js
      type: module
```

### Manual

1. Download [`rodent-trap-card.js`](https://github.com/kedube/ha-rodent-traps/releases/latest/download/rodent-trap-card.js) from the latest release and copy it to `<config>/www/rodent-trap-card.js`.
2. Go to **Settings → Dashboards → ⋮ → Resources** and add `/local/rodent-trap-card.js?v=1.1` as a **JavaScript module**, using the version you downloaded. If you don't see **Resources**, turn on **Advanced mode** in your user profile.
3. Reload your browser.

To update, replace the file and change the `?v=` number on the resource. Browsers cache files under `/local/`, and a new URL makes them fetch the new one.

## Quick start

Add a card to a dashboard, search for **Rodent Trap Card**, and pick a device for each trap in the visual editor. The new card is pre-filled with up to four devices that look like traps (or, failing that, groups of entities whose IDs mention a trap); remove any that aren't traps, since a device called "mouse" can be a computer mouse. In Home Assistant 2026.6 and later, the card is also suggested under **Community** when you pick one of a trap's entities in the card picker. In YAML, a trap can be as short as its device ID:

```yaml
type: custom:rodent-trap-card
title: Rodent Traps
sort: status
stale_after: 12h
offline_after: 2d
traps:
  - device: 3f1c2a9d8e7b4c6a5f0e1d2c3b4a5f6e   # Goodnature trap 1
  - device: 8a7b6c5d4e3f2a1b0c9d8e7f6a5b4c3d   # Goodnature trap 2
  - name: Garage                               # or list the entities yourself
    kill: binary_sensor.garage_trap_kill
    strikes: sensor.garage_trap_strikes
    battery: sensor.garage_trap_battery
    bait: input_number.garage_trap_bait
```

The visual editor fills in device IDs for you. To find one yourself, open the device in **Settings → Devices & services**; the ID is the last part of the page URL.

## Configuration

### Card options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | string | **required** | `custom:rodent-trap-card` |
| `traps` | list | **required** unless you use the single-trap form | The traps to show. See [Trap options](#trap-options). |
| `title` | string | none | Card heading. Leave it out for no title. |
| `style` | `snap` \| `goodnature` \| `goodnature_mouse` \| `neocam` \| `station` | `snap` | Illustration for traps that don't set their own and whose device isn't detected (see the trap's `style`). `auto` is the same as leaving it out. |
| `sort` | `config` \| `status` \| `name` | `config` | `status` puts the most urgent traps first: catches, re-arms, offline, check trap, warnings, status unknown, then OK. |
| `stale_after` | duration | none | Flag a trap as **Not seen recently** when its `last_seen` is older than this. |
| `offline_after` | duration | none | Treat a trap as **Offline** when its `last_seen` is older than this. |
| `battery_low` | number | `20` | Battery percentage at or below which a trap is flagged, when the device has no low-battery alert of its own. |
| `bait_low` | number | `25` | Bait percentage at or below which a trap is flagged, when the device has no low-bait alert of its own. |
| `co2_low` | number | `20` | CO₂ percentage at or below which a trap is flagged, when the device has no low-CO₂ alert of its own. 20% of a 24-shot canister is 4 shots. |
| `columns` | number | automatic | The most tiles to put side by side. Tiles stay at least 250 px wide, so a narrow card (a phone, say) shows fewer columns than this. By default, tiles flow into as many columns (about 290 px wide) as fit, and one or two traps stretch across a wide card. |
| `show_summary` | boolean | `true` | Show the summary chips in the header. |
| `show_scene` | boolean | `true` | Show the trap illustrations. Set to `false` for a compact card. |
| `animations` | boolean | `true` | Set to `false` to turn off all motion, including "SNAP!", the red "+1" and the strike count-up. The count and the banner still show a catch. Your device's reduced-motion setting does the same, whatever this is set to. On a low-power wall panel or an old tablet that is always on, `false` saves battery and heat: a trap with a catch or a warning otherwise keeps its alert animations running until you deal with it. |

**Durations** can be:

- a number of hours: `12`
- numbers with units: `90m`, `12h`, `2d`, `1w`, `1d 12h`, `1h30m` or `2 days and 3 hours`. Units can be short (`s`, `m` or `min`, `h`, `d`, `w`, `mo`) or written out (`minutes`, `days` and so on).
- a time: `36:00:00`, `1:30` or `1 day, 12:00:00`
- a mapping: `{ days: 1, hours: 12 }`

`false`, `0`, `none`, `off` or `never` turns a threshold off. On a trap, that overrides the card's threshold.

The card checks option values when it loads. A duration it can't read, a misspelt `style` or `sort`, an unknown hold key or an action it can't run shows a configuration error that names the option. Without the check, a typo would quietly turn off offline detection or run the wrong thing.

Cards with more than 25 traps show 25 at a time, with **Previous** and **Next** buttons. Sorting and summary chips apply to the current page. Each page reads the latest entity states when you open it; keeping the number of mounted tiles bounded helps large installations stay responsive.

**Layout.** Tiles narrower than about 260 px (half a section, a grid card, `columns` on a phone) switch to a compact layout: the status goes under the trap's name, and each reading's icon sits above its value. Below about 180 px the readings are in one column. In the sections view the card sizes itself to its content. If you give it a fixed number of rows instead, it stays inside them and scrolls, rather than spilling over the cards below.

### Trap options

| Option | Type | Description |
| --- | --- | --- |
| `device` | device ID | Fills in every reading, alert and hold action this page lists that you don't set yourself. See [Device auto-setup](#device-auto-setup). |
| `name` | string | Trap name. Defaults to the device name, then `Trap 1`, `Trap 2` and so on. |
| `location` | string | Shown under the name. Defaults to the area of the device (or of the first entity). A device without an area of its own, such as a trap that Home Assistant lists under its hub, uses its parent device's area. Set to `false` to hide it. |
| `style` | `snap` \| `goodnature` \| `goodnature_mouse` \| `neocam` \| `station` \| `auto` | Illustration: a snap trap, a Goodnature A24 (`goodnature`), a Goodnature Mouse Trap (`goodnature_mouse`), a NEO Coolcam electric trap (`neocam`) or a bait station. Without it, the card goes by the device. See [Which illustration a device gets](#which-illustration-a-device-gets). A trap's own style beats the detection, and the detection beats the card's `style`. |
| `kill` | entity | Catch or kill alert. |
| `armed` | entity | On means the trap is armed. |
| `rearm` | entity | On means the trap has been sprung and needs re-arming. Use `armed`, `rearm`, or both; with both, a disagreement shows **Check trap**. |
| `strikes` | entity | Number of strikes or catches, added up in the header. An `event` entity here is shown as the last strike instead. |
| `last_strike` | entity | When the trap last struck: an `event` entity, a timestamp sensor or an `input_datetime` helper. |
| `battery` | entity | Battery level (percent), a low-battery binary sensor, or a voltage with a `min` and `max` range (see [Advanced entity options](#advanced-entity-options)). |
| `bait` | entity | Bait remaining. See [How states are read](#how-states-are-read). |
| `co2` | entity | CO₂ shots left in a gas-powered trap's canister, such as a Goodnature A24. Read against a 24-shot canister unless you set `max`. A percentage works too. |
| `online` | entity | Connectivity, such as a connectivity binary sensor or a Z-Wave node status sensor. If you leave it out, the trap counts as offline when **all** its device entities are `unavailable`. Helpers (`counter`, `input_*`, `timer`, `schedule`) are ignored for this, because they never go unavailable. |
| `last_seen` | entity | Timestamp of the trap's last check-in, shown as its own **Last seen** reading. Works with `stale_after` / `offline_after`. |
| `signal` | entity | Signal strength: RSSI in dBm, a percentage or Zigbee LQI, shown as 0 to 4 bars. For display only: a weak signal isn't a warning. |
| `holds` | mapping | Actions that run when you hold a reading. See [Actions](#actions). |
| `actions` | list | Buttons shown on the tile. See [Actions](#actions). |
| `battery_low`, `bait_low`, `co2_low` | number | Override the card's thresholds for this trap. |
| `stale_after`, `offline_after` | duration | Override the card's thresholds for this trap. |

Any entity option can be set to `false` to hide something the device would otherwise supply, for example `strikes: false`.

#### Which illustration a device gets

With `device:` and no `style`, the card picks the illustration from the device's manufacturer and model, and from the name its integration gave it. A name you gave the device yourself doesn't count.

- **`goodnature`** (the A24): the manufacturer or model mentions Goodnature, and it isn't a Mouse Trap.
- **`goodnature_mouse`**: a Goodnature device whose model or name says Mouse Trap, such as the **Goodnature Mouse Trap 1** the [Goodnature gateway](https://github.com/kedube/ha-goodnature-gateway) adds. A device that says A24, or that has a CO₂ reading, is an A24.
- **`neocam`**: the model or name says NAS-MA01, or says NEO Coolcam and mouse or trap. A NEO Coolcam trap usually shows up under Tuya or Tasmota, so its name counts. NEO Coolcam door sensors don't count, so a snap trap with one stuck to it keeps the snap trap.
- **`station`**: the manufacturer or model mentions a station.

Any other trap uses the card's `style`. If a trap shows the wrong one, set its `style`.

**Single-trap form.** For a single trap, you can put the trap options directly on the card and skip `traps:`. The visual editor moves them under `traps:` the first time you change something there. Card options such as the thresholds stay on the card, and `style` is copied to the trap so it still beats device detection.

### Device auto-setup

With `device:`, the card looks through that device's entities and assigns each one to a role by its entity ID, name and device class. Short names such as `arm_state` and `rearm` must start a word, so `alarm_state` doesn't count as armed. Anything you set yourself wins.

| Role | Matches (by name) | Also |
| --- | --- | --- |
| `kill` | `kill_alert`, `kill_detected`, `kills_present`, `catch_detected`, `caught`, `captured` | |
| `strikes` | ends in `strikes`, `catches` or `kills` (optionally followed by `_count` or `_total`); `total_kills`, `kill_count`, `strike_count`, `catch_count` | not `last_strike`, and not a timestamp sensor |
| `last_strike` | `event` entities named `strike`, `kill` or `catch`; `last_strike` / `last_kill` timestamp sensors | |
| `armed` | `armed`, `trap_armed`, `is_armed`, `arm_state`, `armed_state` | |
| `rearm` | `re_arm_required`, `rearm`, `rearm_needed`, `needs_rearm` | |
| `battery` | `battery`, `battery_level`, `battery_percentage` | device class `battery`; voltage sensors are skipped |
| battery low alert | `battery_low`, `low_battery` | binary sensor with device class `battery` |
| `bait` | `lure_remaining`, `bait_remaining`, `lure_level`, `bait_level` | |
| bait low alert | `lure_due`, `bait_due`, `lure_low`, `replace_lure` | |
| bait capacity | `lure_life`, `bait_life`, `lure_capacity` | |
| `co2` | `co2_shots_remaining`, `co2_remaining`, `co2`, `shots_remaining`, `strikes_remaining`, `canister_remaining` | not a CO₂ concentration sensor (device class `carbon_dioxide`) |
| CO₂ low alert | `co2_low`, `canister_low`, `co2_empty`, `replace_co2` | |
| CO₂ capacity | `co2_capacity`, `canister_capacity`, `shots_per_canister` | |
| `online` | `online`, `connectivity`, `connected`, `node_status` | binary sensor with device class `connectivity` |
| `last_seen` | `last_seen`, `last_report`, `last_heard`, `last_contact` | |
| `signal` | `rssi`, `signal_strength`, `signal`, `wifi_signal`, `linkquality`, `lqi` | sensor with device class `signal_strength`; RSSI is picked before LQI |
| hold on Catch | buttons ending in `clear_kill_alert`, `clear_catch`, `clear_alert`, `kill_alert_clear`, `reset_kill` or `reset_catch` | not `reset_kill_count` |
| hold on Bait | buttons ending in `lure_replaced`, `bait_replaced`, `bait_refilled`, `replace_lure` or `refill` | |
| hold on CO₂ | buttons ending in `co2_canister_replaced`, `canister_replaced`, `co2_replaced` or `replace_canister` | not `co2_shot_used` |
| hold on Link | `ping` button | on **Last seen** instead when the trap has no `online` entity |

The low alerts and capacities are attached to the device's own battery, bait and CO₂ entities. The visual editor shows each match under its field ("From device: …"), so you can see what was picked and override it.

### Advanced entity options

Any entity option accepts an object instead of an entity ID. Use it when a device reports something the card doesn't understand by default:

```yaml
traps:
  - name: Pantry
    kill:
      entity: sensor.pantry_trap_status
      active_states: [caught, mouse inside]  # these states count as a catch
    rearm:
      entity: binary_sensor.pantry_trap_problem
      invert: true                           # flip on/off
    battery:
      entity: sensor.pantry_trap_battery
      low_entity: binary_sensor.pantry_trap_battery_low   # the device's own alert beats battery_low
    bait:
      entity: sensor.pantry_trap_lure_remaining
      max: number.pantry_trap_lure_life      # capacity from another entity
      low_entity: binary_sensor.pantry_trap_lure_due
      display_unit: weeks                    # 178.9 d shows as 26 wk
```

| Key | Applies to | Description |
| --- | --- | --- |
| `entity` | all | The entity ID (required in object form). |
| `attribute` | all | Read this attribute instead of the entity's state. |
| `invert` | `kill`, `armed`, `rearm`, `online`, binary `battery`/`bait` | Flip the on/off meaning. |
| `active_states` | `kill`, `armed`, `rearm`, `online` | List of states that mean "yes". Every other state then means "no"; only `unavailable` and `unknown` stay unknown. To list the states that mean "no" instead, list those and add `invert: true`. Matching ignores case and treats spaces and underscores the same. |
| `min`, `max` | `battery`, `bait`, `co2`, `signal` | Range that maps to 0–100%: a number or an entity ID (its state is used, so the range follows the device). Defaults to 0–100, or the helper's own min/max for `input_number` and `number` entities; a `min` or `max` you set wins over the helper's. A voltage (`V`, `mV` or device class `voltage`) shows as a plain value until you set its range, for example `min: 2.4` and `max: 3.2` for two AA cells. If `max` isn't above `min` (a capacity entity reporting 0, say), the value is shown as it is and never counts as low. For `co2`, `max` is the canister size (24 shots by default); for `signal`, it's the strongest reading, which gets all 4 bars. |
| `low_entity` | `battery`, `bait`, `co2` | A separate low alert (binary sensor, or states like `low`/`due`). When it reports, it decides whether the reading is low, instead of `battery_low`, `bait_low` or `co2_low`. |
| `unit` | `battery`, `bait`, `co2`, `signal` | Unit to display, overriding the entity's `unit_of_measurement`. |
| `display_unit` | `battery`, `bait` | For durations: show in `h`, `d`, `weeks` or `months`. |

The visual editor keeps these extra keys when you change the entity, so you can mix the editor with YAML.

### How states are read

| Reading | Counts as "yes" | Counts as "no" |
| --- | --- | --- |
| `kill` | `on`, any number above 0 (for example a *kills present* count), `triggered`, `caught`, `detected`, `occupied`, `captured`, `sprung`, `alert` | `off`, `0`, `clear`, `idle`, `armed`, `empty`, `ready` |
| `armed` | `on`, `armed`, `set`, `ready`, `active` | `off`, `disarmed`, `unarmed`, `sprung`, `triggered`, `tripped`, `fired` |
| `rearm` | `on`, number above 0, `needs_rearm`, `sprung`, `triggered`, `tripped`, `disarmed`, `reset` | `off`, `0`, `armed`, `ready`, `set`, `idle` |
| `online` | `on`, `online`, `connected`, `home`, `alive`, `awake`, `asleep`, or any number (such as signal strength) | `off`, `offline`, `disconnected`, `not_home`, `dead`, `lost`, `unreachable`, or the entity being `unavailable` |

- **Unrecognised states count as unknown, never as "yes".** An `online` entity reporting something the card doesn't know shows **—** rather than **Online**. (With `active_states`, a state that isn't listed counts as "no" instead.) A trap is only **Armed** when its `kill`, `armed` or `rearm` reading says so; while they are all unknown (for example just after Home Assistant restarts) it shows **Status unknown**.
- **Z-Wave `node_status` works without extra config.** `asleep` is shown as **Asleep**, `alive` and `awake` as **Online**, and `dead` as **Offline**. A trap that also has `last_seen` shows that time in its own **Last seen** reading beside it.
- **`strikes`** is any numeric state.
- **`last_strike`** and **`last_seen`** read a timestamp state: an `event` entity, a sensor with device class `timestamp`, an `input_datetime` helper, or a Unix timestamp in seconds, milliseconds, microseconds or nanoseconds. A date without a time counts from midnight. Other entities fall back to their own times: `last_strike` to when the state last changed, `last_seen` to when the entity last updated, which includes attribute-only updates.
- **`battery`** is a percentage. A binary sensor counts as a low battery when `on`. Words like `low`, `critical`, `ok` and `full` also work. A voltage is shown as it is (**3.1 V**) until you give it a range with `min` and `max`.
- **`bait`** is a percentage, or a value scaled by its range (a 0–5 helper at 3 shows **3/5**). The words `full`, `high`, `half`, `medium`, `low` and `empty` also work, so an `input_select` is a simple way to track bait by hand. A binary sensor means low bait when `on`.
- **`co2`** is a count of shots, read against a 24-shot canister (set `max` for another size), so 18 shots with unit `shots` shows **18 shots** and without a unit **18/24**. A percentage works too, and a binary sensor means low CO₂ when `on`.
- **`signal`** is shown as 0 to 4 bars, one for each fifth of its range: −100 to −50 dBm for RSSI (4 bars at −60 dBm or stronger, 3 down to −70, 2 down to −80, 1 below that), 0 to 255 for LQI, and 0 to 100 for a percentage. A negative number without a unit counts as dBm and a positive one as LQI. Set `min` and `max` for another range.
- **Durations** (units `d`, `h`, `min`, `s`, `wk`, `mo`) are rounded to whole units. Other numbers follow the entity's display precision from Home Assistant.
- **`unavailable` or `unknown`** show as **—**.

### Status and colours

Each trap gets one status. The highest one that applies wins:

| Status | Colour | When |
| --- | --- | --- |
| Catch detected | red, pulsing | `kill` is on |
| Needs re-arm | amber | `rearm` is on, or `armed` is off |
| Offline | grey | `online` is off, `last_seen` is older than `offline_after`, or (without `online`) every device entity is unavailable, helpers ignored |
| Check trap / Card error | amber | `armed` and `rearm` disagree (**Check trap**), or something about the trap couldn't be read (**Card error**, see [Troubleshooting](#troubleshooting)) |
| Low battery / Out of bait / Low bait / Out of CO₂ / Low CO₂ / Not seen recently / Entity not found | amber | a reading is low or the bait or CO₂ is at 0, `last_seen` is older than `stale_after`, or an entity ID doesn't exist. When several apply, the chip shows the first and a count of the rest, for example **Low battery +1**. |
| Status unknown / No data / Not set up | grey | the trap's `kill`, `armed` and `rearm` readings are all unknown or unrecognised (**Status unknown**, common just after a restart), none of its entities has a value yet (**No data**), or it has no entities (**Not set up**) |
| Armed / All good | green | none of the above. **Armed** needs a `kill`, `armed` or `rearm` reading; traps without one show **All good** |

Status colours come from your theme's `--error-color`, `--warning-color`, `--success-color` and `--disabled-text-color`. The illustrations have colours of their own; see [Theme colours](#theme-colours).

A reading's label also says when it needs attention: **Battery low**, **Bait low**, **Out of bait**, **CO₂ low**, **Out of CO₂** or **Last seen, late**. That way a low battery still shows in words when a more urgent status, such as a catch, has the chip. The label stays plain when the value already says it (a battery reading **Low**).

### Theme colours

The illustrations' colours are CSS variables that a [theme](https://www.home-assistant.io/integrations/frontend/#defining-themes) can set, for example to tone them down in a dark theme:

```yaml
# themes.yaml (or a file under themes/)
Midnight:
  rodent-trap-wood-color: "#8a6a4a"
  rodent-trap-cheese-color: "#d9b24a"
  rodent-trap-station-body-color: "#2f4a3d"
```

| Variable | Colours | Default |
| --- | --- | --- |
| `rodent-trap-wood-color`, `rodent-trap-wood-edge-color`, `rodent-trap-wood-grain-color` | the snap trap's board | `#d6a064`, `#a8703a`, `rgba(110, 62, 18, 0.28)` |
| `rodent-trap-wood-print-color`, `rodent-trap-wire-color` | the red mouse stamped on the snap trap's board, and its copper wire bar | `#c5362c`, `#a3623c` |
| `rodent-trap-metal-color`, `rodent-trap-metal-highlight-color` | the snap trap's spring and pedal, the CO₂ cartridge and its puff, the Mouse Trap's striker, the NEO Coolcam's plate and the bait station's lock | `#8c96a1`, `#c9d0d7` |
| `rodent-trap-cheese-color`, `rodent-trap-cheese-shade-color` | the cheese in the drawing and the bait icon, the NEO Coolcam's bait, and the stars and "SNAP!" burst of a catch | `#f7c948`, `#dea41f` |
| `rodent-trap-mouse-fur-color`, `rodent-trap-mouse-belly-color`, `rodent-trap-mouse-skin-color`, `rodent-trap-mouse-eye-color` | the mouse, including the one by the title (skin is its ears, nose, tail and feet) | `#a4abb4`, `#d3d8de`, `#f1a2b0`, `#26282b` |
| `rodent-trap-goodnature-body-color`, `rodent-trap-goodnature-stripe-color`, `rodent-trap-goodnature-lure-color`, `rodent-trap-goodnature-canister-color` | the A24 and its stand, Goodnature's orange (the A24's head, clip and knob, the Mouse Trap's button), the lure (in the A24's window and the Mouse Trap's donut), and the band on the CO₂ cartridge | `#25282a`, `#ee6b2f`, `#e39b3b`, `#d9463b` |
| `rodent-trap-goodnature-mouse-body-color`, `rodent-trap-goodnature-mouse-entrance-color` | the Goodnature Mouse Trap | `#eef0ec`, `#18211d` |
| `rodent-trap-neocam-body-color`, `rodent-trap-neocam-entrance-color`, `rodent-trap-neocam-spark-color` | the NEO Coolcam trap, and the sparks of a catch | `#2b2e33`, `#0e1012`, `#6fd3ff` |
| `rodent-trap-station-body-color`, `rodent-trap-station-lid-color`, `rodent-trap-station-entrance-color`, `rodent-trap-station-bait-color` | the bait station | `#3f6150`, `#4f7763`, `#16201b`, `#3aa6c8` |

The card title uses your theme's card header font and size (`ha-card-header-font-family`, `ha-card-header-font-size`), like Home Assistant's own cards. With [card-mod](https://github.com/thomasloven/lovelace-card-mod), you can set the same variables, or restyle anything else, on a single card; card-mod's styles override the card's own:

```yaml
type: custom:rodent-trap-card
card_mod:
  style: |
    :host { --rodent-trap-wood-color: #b98b5e; }
    .tile { border-radius: 8px; }
traps:
  - device: 3f1c2a9d8e7b4c6a5f0e1d2c3b4a5f6e
```

## Actions

There are two ways to run things from a tile: hold a reading, or add buttons. Both call Home Assistant directly, so you don't need a separate section of buttons for each trap.

### Hold a reading

Readings with a hold action have a small corner mark. Press and hold one (or right-click it, or focus it and press Shift+Enter). The tile asks for confirmation, then runs the action and shows the result.

- The question and the result appear below the readings and buttons, so nothing moves under your finger.
- Holding a key down doesn't answer the question. Press Enter again, or choose **Cancel**.
- **Escape** or **Cancel** closes the question, and keyboard focus goes back to the reading or button that asked. A question you don't answer closes after 10 seconds, but not while you're on it with the keyboard.
- While the action runs, its reading is dimmed and can't be held again, so a slow call isn't sent twice.
- In the Home Assistant app, the phone vibrates when the tile asks and when the action starts, as it does for Home Assistant's own cards.

With `device:`, the card sets these up from the device's buttons: **Catch** clears the kill alert, **Bait** marks the lure replaced, **CO₂** marks a new canister, and **Link** pings the trap (or **Last seen**, on a trap without an `online` entity). Add or change them with `holds:`:

```yaml
- device: 3f1c2a9d8e7b4c6a5f0e1d2c3b4a5f6e
  holds:
    kill: button.goodnature_trap_1_clear_kill_alert   # hold on Catch
    bait: script.log_lure_change                       # hold on Bait
    link: false                                        # no hold on Link
    strikes:                                           # hold on Strikes
      action: counter.reset
      target:
        entity_id: counter.pantry_trap_strikes
      name: Reset count
      confirm: Reset the strike count to zero?
```

Hold keys are the readings: `kill`, `trap` (armed / re-arm), `strikes`, `last_strike`, `battery`, `bait`, `co2`, `link` (online), `last_seen` and `signal`. `catch`, `armed`, `rearm` and `online` work as aliases, and any other key is a configuration error. A `link` hold on a trap without an `online` entity goes on **Last seen**, and a `last_seen` hold on a trap without `last_seen` goes on **Link**. Tapping a reading still opens its more-info dialog.

### Buttons on the tile

`actions:` adds a row of buttons under the readings. Buttons run straight away unless you set `confirm`. A button is greyed out while its action runs, and a double-click runs it once.

```yaml
- device: 3f1c2a9d8e7b4c6a5f0e1d2c3b4a5f6e
  actions:
    - button.goodnature_trap_1_ping                  # just an entity
    - entity: button.goodnature_trap_1_lure_replaced
      name: New lure
      icon: mdi:cheese
      confirm: true
```

### Action format

Anywhere an action goes (`holds`, `actions`), you can give:

| Form | What it runs |
| --- | --- |
| an entity ID | `button`/`input_button` → press, `script` → run, `scene` → activate, `automation` → trigger, `switch`/`input_boolean`/`light`/`fan` → toggle |
| `entity`, plus optional `name`, `icon`, `confirm` | as above, with a custom label. `action: toggle` does the same. |
| `action` set to a service (for example `counter.reset`), plus optional `target`, `data`, `name`, `icon`, `confirm` | any Home Assistant service call |
| `action: perform-action` with `perform_action`, or `action: call-service` with `service` (and `service_data`) | the same service call, written the way Home Assistant writes a card's `tap_action`, so you can paste one in |
| `none`, `false` or `action: none` | nothing. On a hold, this turns off the one the device would supply. |

The card's own form and Home Assistant's form of the same button:

```yaml
actions:
  - action: counter.reset
    target:
      entity_id: counter.pantry_trap_strikes
    confirm: Reset the strike count?
  - action: perform-action
    perform_action: counter.reset
    target:
      entity_id: counter.pantry_trap_strikes
    confirmation:
      text: Reset the strike count?
```

`confirm` is `true`, `false` or your own question. Home Assistant's `confirmation` works too, including `confirmation: { text: ... }`. Holds confirm by default, and buttons don't.

A service call without a `name` is labelled with what it does and to what, for example **Reset Pantry Trap Strikes**.

Other `tap_action` types, such as `more-info`, `navigate`, `url` and `assist`, can't run from a trap tile and show a configuration error. Tapping a reading already opens its more-info dialog.

## Keyboard and screen readers

- **Tab** moves through each trap's name, its banner, its readings and its buttons. On a name, a banner or a reading, **Enter** or **Space** opens the more-info dialog, as a tap does. **Shift+Enter** on a reading with a hold action runs the action, after the question.
- Keyboard focus stays where it is when a trap updates, when its tile moves in `sort: status`, and while a button's action runs.
- The card title is a heading, the traps are a list, and each trap's name is a heading, so a screen reader can jump from trap to trap. A trap's name is also a button that opens its details, and it reads out the trap's status.
- The illustrations are hidden from screen readers; the status chip says the same in words. Readings are read as their label and value ("Battery low: 8%"), without the entity ID. Readings with a hold action also name the action and the Shift+Enter shortcut.
- The card reads out when a trap changes to **Catch detected**, **Needs re-arm**, **Offline**, **Check trap** or **Card error**, for example "Garage: Catch detected", even with the summary chips turned off. Changes that arrive together are read out together. Warnings such as a low battery aren't read out. A trap coming back from offline with the catch it already had isn't news, but a trap that keeps flipping in and out of a status is read out each time.
- When an action you ran succeeds, the result is read out ("Clear kill alert: done"), as is a button that has nothing to run. When a call fails, Home Assistant's own error notification is read out instead.

## Examples

The automations below use the syntax of Home Assistant 2024.10 and later. On older versions, write `trigger:` and `platform: state` instead of `triggers:` and `trigger: state`, and `action:` with `service:` steps instead of `actions:`.

### Goodnature traps on Z-Wave

With the device picked, this is usually all you need. Here is the same trap with a couple of overrides:

```yaml
type: custom:rodent-trap-card
title: Attic
stale_after: 12h        # battery traps check in rarely; flag after 12 hours
offline_after: 2d
traps:
  - device: 3f1c2a9d8e7b4c6a5f0e1d2c3b4a5f6e
  - device: 8a7b6c5d4e3f2a1b0c9d8e7f6a5b4c3d
    name: Mousetrap 2 (eaves)
    bait:
      entity: sensor.goodnature_trap_2_lure_remaining
      max: number.goodnature_trap_2_lure_life
      display_unit: weeks
```

### Goodnature A24 Smart Traps over Bluetooth

The [Goodnature gateway](https://github.com/kedube/ha-goodnature-gateway), an ESP32 running ESPHome, adds each trap as its own device. Pick that device and the card fills in the strikes, battery, lure, CO₂ shots, online state, last seen and signal strength. A24s get the A24 drawing, and the gateway's Mouse Traps get the Mouse Trap drawing. It also sets up holds that clear the kill alert, mark the lure replaced and mark a new CO₂ canister. If you set the gateway's `co2_capacity` to something other than 24, give the card the same canister size:

```yaml
traps:
  - device: 5b2e9c1d7a3f4e6b8c0d1e2f3a4b5c6d
    co2:
      entity: sensor.goodnature_a24_smart_trap_1_co2_shots_remaining
      max: 30
```

### A classic snap trap with a contact sensor

Stick a Zigbee door/window sensor to a snap trap so that it opens when the bar swings. Track strikes with a counter helper and bait with an `input_select` that you update by hand:

```yaml
type: custom:rodent-trap-card
traps:
  - name: Pantry
    rearm: binary_sensor.pantry_trap_contact          # opens when the trap snaps
    battery: sensor.pantry_trap_contact_battery
    strikes: counter.pantry_trap_strikes
    bait: input_select.pantry_trap_bait               # Full / Half / Low / Empty
    holds:
      strikes: { action: counter.reset, target: { entity_id: counter.pantry_trap_strikes }, name: Reset count }
```

```yaml
# automations.yaml: count every snap
- alias: Pantry trap strike
  triggers:
    - trigger: state
      entity_id: binary_sensor.pantry_trap_contact
      to: "on"
  actions:
    - action: counter.increment
      target:
        entity_id: counter.pantry_trap_strikes
```

### Traps that report kill counts

Many connected traps expose a *kills present* count (catches waiting to be emptied) and a *total kills* count. Use the first for `kill` and the second for `strikes`:

```yaml
- name: Crawlspace
  style: station
  kill: sensor.crawlspace_trap_kills_present
  strikes: sensor.crawlspace_trap_total_kills
  battery: sensor.crawlspace_trap_battery_level
  signal: sensor.crawlspace_trap_wireless_signal    # shown as 0 to 4 bars
```

### Get a phone notification on a catch

The card only displays state and runs actions you ask for. Pair it with an automation to get alerts:

```yaml
- alias: Rodent trap catch
  triggers:
    - trigger: state
      entity_id:
        - binary_sensor.goodnature_trap_1_kill_alert
        - binary_sensor.goodnature_trap_2_kill_alert
      to: "on"
  actions:
    - action: notify.mobile_app_your_phone
      data:
        title: Trap caught something
        message: "{{ trigger.to_state.name }} needs emptying."
```

## Troubleshooting

- **"Custom element doesn't exist: rodent-trap-card".** The resource isn't loaded. Check the resource URL, then reload the browser. On the mobile app, open **Settings → Companion app**, then **Troubleshooting** (Android) or **Debugging** (iOS), and choose **Reset frontend cache**.
- **A device reading is wrong or missing.** Open the trap in the visual editor: each field shows which entity the device supplied. Pick a different entity to override it, or set the option to `false` in YAML to hide it.
- **A reading shows "—".** The entity is `unavailable` or `unknown`, or its state is something the card doesn't recognise. For Catch, Trap or Link, list the device's states with `active_states`. For Strikes, point it at a numeric entity, or at the attribute that holds the count with `attribute:`. If you set `attribute:`, check that the entity has that attribute. See [Advanced entity options](#advanced-entity-options).
- **"Range unavailable".** An entity configured as `min` or `max` is unknown, unavailable or nonnumeric. The card shows the raw reading without a percentage until the range recovers.
- **A battery, bait or CO₂ level looks wrong.** The value is being scaled to 0–100 with the wrong range. Set `min` and `max` (empty and full), for example for a voltage, a lure life in days or a CO₂ canister with more or fewer than 24 shots.
- **"Check trap".** The trap's armed and re-arm sensors contradict each other. Check the trap in person. If the device reports these sensors with the opposite meaning, add `invert: true` to one of them.
- **"Entity not found".** An entity ID is misspelled or the entity was removed. The tile lists the IDs it couldn't find, including those used for `max`, `min` and `low_entity`.
- **A hold action fails.** The tile says why, for example "connection lost", and Home Assistant shows its own error message. Entities other than buttons, scripts, scenes, automations and toggles need an explicit `action:`.
- **The card shows a configuration error.** The message names the option and what it accepts. The card reports durations, `style` and `sort` values, hold keys and actions that it can't use, rather than ignoring them, so a config that loaded with an older version may need a fix. Actions copied from another card's `tap_action` work as long as they call a service; see [Action format](#action-format).
- **A tile says "Card error".** Something about that trap's entities couldn't be read. The other traps keep updating, and the card tries that trap again with every update from Home Assistant. The browser console has the details, which help in a bug report.
- **The visual editor says it can't load.** Switch to the code editor. Everything is also configurable in YAML.

## Development

The card is a single dependency-free file, [`dist/rodent-trap-card.js`](dist/rodent-trap-card.js), with no build step. Keep it to ES2018 syntax (no `?.` or `??`) and plain ASCII (write other characters as `\u` escapes), because older wall tablets and kiosk browsers still run Home Assistant. CI checks both.

- **Try it without Home Assistant:** open [`demo/index.html`](demo/index.html) in a browser. It runs the real card against simulated entities, including two Goodnature A24s and a Goodnature Mouse Trap set up with `device:` alone, and a NEO Coolcam trap. Buttons trigger strikes, drain lure and batteries, and take traps offline; hold actions and the buttons on the tiles call a simulated Home Assistant. Mousetrap 1's **Strike (Z-Wave style)** sends the catch, the count, the event and last seen as four updates 300 ms apart, the way Z-Wave traps report them. Mousetrap 1's **CO₂ −8 shots** and **Weak signal** buttons run down its canister and its signal. The Kitchen trap's **Refill bait** button is written in Home Assistant's `perform-action` format. The toolbar changes the card's width, from a narrow tile (half a section) to full width, and sets `columns`, so you can see the compact layout and `columns` as a maximum.
- **Tests:** run `npm ci` once, then `npm test`. The tests drive the card, the visual editor and the demo in headless Google Chrome (set `CHROME_PATH` to use another Chrome or Chromium), check the syntax rules above, the README's links and the workflow, and replay the release job against scratch Git repositories. `npm test -- editor` runs only the suites with `editor` in their file name.
- **README images:** `npm run images` regenerates [`images/card-dark.png`](images/card-dark.png) and [`images/snap.gif`](images/snap.gif) from the demo. The GIF also needs `ffmpeg`, and the exact command is at the top of [`scripts/readme-images.mjs`](scripts/readme-images.mjs). The README loads the GIF from `main` by its full URL because HACS rewrites relative Markdown images but not HTML `<img>` tags.
- **CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs the HACS validation action, the syntax checks and the tests on every pull request and every push to `main`, and weekly.
- **Release:** automatic. When a push to `main` changes the card file or `hacs.json`, and the syntax checks and tests pass, CI publishes the next version: `1.0`, `1.1` … `1.9`, then `2.0`. Versions are `X.Y` with no `v` prefix. The release job sets `VERSION` in the card file, commits it as "Release X.Y", tags it and publishes a GitHub release with the card attached, and HACS offers it to users. Pushes that change only other files, such as the README, images, tests or workflows, don't publish anything. To release anyway, for example to ship a README fix to HACS, run the workflow on `main` by hand (**Actions → CI → Run workflow**). After a release, run `git pull --rebase` before your next push to pick up the version commit.
- **Release notes** are the commit messages (subject and body) since the last release that changed the card or `hacs.json`. Home Assistant shows them in its update dialog, so write those messages for users: "Show Offline when a Z-Wave node is dead", not "Fix bug". `Co-authored-by` and similar trailer lines are left out.

## License

[GPL-3.0-or-later](LICENSE)
