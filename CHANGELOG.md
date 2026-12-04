# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.4] - 2026-12-04

### Security

- **Diagnostics no longer show your controller's IP address.** Rain Bird names its integration entry after the controller's address unless you renamed it, and Rain Bird Extended copied that name into its diagnostics. It's now hidden, so the file is safe to attach to an issue.

## [2.2.3] - 2026-11-27

### Changed

- **The sidebar panel opens faster.** Your browser now keeps the Rain Bird Extended panel's script and the yard map's files instead of downloading them again every time you open the panel. After an update it loads the new ones, as before.

## [2.2.2] - 2026-11-21

### Fixed

- **Runs no longer go missing from the run history when Rain Bird Extended reloads.** A run that had just finished was written to disk up to 30 seconds later. Saving options, hiding or showing a zone, or Rain Bird reloading in that time dropped it from the Run history calendar. It's now saved before the reload.

### Changed

- **Less work every time Rain Bird Extended updates.** The Run history calendar used to read through its whole history (up to a year of runs) each time it updated, just to show the latest one. It now remembers the latest run and only looks again when a run finishes.
- **Fewer lookups for each zone.** Each zone's entities used to look up Rain Bird's entities several times every time they updated, to check the controller and zone are reachable. Those are now looked up once and again only when an entity is added, renamed, enabled or removed.

## [2.2.1] - 2026-11-20

### Changed

- **Less work on every change in your home.** Rain Bird Extended used to look at every state change anywhere in Home Assistant (often several a second) and, for each one, look up Rain Bird's entities again. It now keeps that list and only hears about Rain Bird's own entities, so the rest of your home costs it nothing. The list is looked up again when an entity is added, renamed, enabled or removed.
- **Ruff 0.17.6.** Linting uses the current Ruff release.

## [2.2.0] - 2026-11-14

### Added

- **Drop in your Apple Maps key.** Drop the `.p8` file you downloaded from Apple onto the Yard section (or tap to choose it). The Key ID is read from the file name, so you only type your Team ID, and the key saves by itself. Pasting the key still works.
- **A clear message when Apple turns the key down**, pointing to the Team ID and the MapKit JS setting.
- **Hide zones you don't use.** Each zone card in the panel has a **Hide** button. A hidden zone has its Rain Bird Extended entities turned off and leaves the panel and the yard map; **Show** under **Hidden zones** brings it back. Rain Bird's own zone switch isn't changed.

### Changed

- **Programs that aren't set up are no longer shown** in the panel. The Programs section lists only the controller's set-up programs, and is left out when there are none.
- **A lighter panel.** The panel used to update controller statuses and the yard map on every change anywhere in Home Assistant. It now updates only when one of your controllers' or zones' own entities changes. In a hidden browser tab or on a switched-off screen it stops updating (the yard map's minutes left included), and catches up once it's seen again.
- **Ready for Home Assistant 2026.12.** A test that set up a repair by hand now goes through Home Assistant's repairs, the way the Repairs page does; 2026.12 reports the old way.

## [2.1.1] - 2026-11-14

### Changed

- **Step-by-step map key instructions.** The README now explains how to get an ArcGIS key for the Esri background and a MapKit key for Apple Maps, what to paste where, and what to do when a key expires or the yard map shows no photo.

## [2.1.0] - 2026-11-14

### Added

- **Yard map.** The sidebar panel has a new **Yard** section: draw each zone over a map of your yard, and see it light up blue with the minutes left while it waters. Tap a zone to see when it last ran, run it now or stop watering. Each zone shows its size. The background can be US aerial photos (no account needed), sharper Esri satellite photos with your own free ArcGIS key, Apple Maps satellite with your own Apple Developer MapKit key (the private key stays in Home Assistant), or no map at all. See [Yard map](README.md#yard-map).

## [2.0.3] - 2026-11-14

### Changed

- **Renaming an entity keeps it running.** From Home Assistant 2026.11, when you change one of this integration's entity IDs, the entity moves to its new ID in place instead of being removed and added again, as Home Assistant now expects. Everything keeps working the same.

### Fixed

- **Tests ready for Home Assistant 2026.11.** Home Assistant 2026.11 keeps the states it restores after a restart by entity rather than by entity ID, so the tests that check restored run times and last runs now set those states up the way a real restart does. Restoring after a restart works as before. Nothing changes for you.

## [2.0.2] - 2026-11-13

### Changed

- **Commands go to the controller one at a time.** Valves, run times, switches and buttons send their commands one after another, so the controller isn't asked for two things at once. Everything else updates as before.

## [2.0.1] - 2026-11-10

### Changed

- **Install from the Marketplace by searching for Rain Bird Extended.** Home Assistant 2026.11 renames HACS to the Marketplace, so the install steps start by searching the Marketplace. Searching HACS stays for Home Assistant 2026.10 and older, and adding the repository as a custom repository remains the fallback.
- **The sidebar panel is described once.** The README repeated the paragraph that starts "Rain Bird Extended also adds an administrator-only **Rain Bird Extended** sidebar panel" just above **On each zone**. That second copy is removed.
- **Ruff 0.17.4 and mypy 2.4.1.** Linting and type checking use the current releases.

## [2.0.0] - 2026-11-04

### Removed

- **Rain Bird's zone switches are no longer disabled for you.** The **Disable the Rain Bird zone switches** setting is gone. Switches you already have stay as they are: nothing is turned back on, and nothing is disabled, when you update or when you remove Rain Bird Extended. To show only the valves, hide the Rain Bird zone switches yourself. Leave a switch enabled if you still want its valve to run that zone, because the valve starts and stops the zone through that switch. Hiding it on a dashboard keeps it available.
- **Seasonal adjustment** numbers and sensors. Rain Bird doesn't offer a way to read or change the controller's seasonal adjustment, so those entities are removed on update.
- **Weather adjustment.** It set the controller's seasonal adjustment from the forecast, which can't be done through Rain Bird's actions. Rain skip, freeze skip and soil moisture skip stay; they set the rain delay.

### Changed

- Starting a zone, stopping, rain delay and Run program go through Rain Bird's own actions and entities: **Start irrigation** on the zone switch, turning that switch off, the **Rain delay** number, and Rain Bird's **Run program** button. Run program is there when Rain Bird has that button (Home Assistant 2026.10 and newer).
- **Time remaining** for a run started here is still the time you asked for. A run started somewhere else uses a program you entered, or the zone times on Rain Bird's schedule calendar when that calendar lists them (Home Assistant 2026.11 and newer). Otherwise it's an estimate from the valve runtime, from when the zone switch turned on. The controller's own "seconds left" isn't available.
- **Estimated next run** uses those same programs and calendar zone times. Without them it stays the last run plus **Run every**.
- The valve shows a run you just started straight away. That update stays on Rain Bird Extended's entities.

## [1.10.4] - 2026-10-30

### Changed

- **Install from the Marketplace.** The README now explains how to install from the Marketplace that replaces HACS in Home Assistant 2026.11, with its own button. The HACS steps stay for Home Assistant 2026.10 and older, and an install you already have moves over by itself.

## [1.10.3] - 2026-10-30

### Changed

- The integration icon has a dark-mode version.
- The README follows the same layout as the other bisman-automations integrations: a button that opens it in HACS, a button that starts setup, and troubleshooting steps for debug logs and diagnostics.
- Each release now includes `rainbird_extended.zip` for installing without HACS.
- The changelog no longer keeps an Unreleased section, and the agent notes follow the updated shared release rules.

## [1.10.2] - 2026-10-24

### Fixed

- **Stop irrigation button** setting now has the second choice it was meant
  to offer, **Stop watering and turn the controller off**. It stops watering
  and turns off the Controller power switch, so nothing runs until it's turned
  back on (for example for the winter). The dashboard's button then reads
  **Stop and turn off**, with its own confirmation. It needs a switch or input
  boolean as Controller power; the settings say so if there isn't one.
- Dropdowns in the sidebar dashboard's settings showed raw values (such as
  `stop_irrigation`, or `custom` and `mon` in the program form) instead of
  their names.

## [1.10.1] - 2026-10-24

### Added

- The sidebar dashboard shows a loading placeholder shaped like the controller
  card while it first loads, instead of a line of text. **Refresh** shows a
  spinner while it's refreshing, and the settings dialog shows placeholders
  while it opens and a spinner on **Save** while saving. The animations stop
  when the device asks for reduced motion.

## [1.10.0] - 2026-10-23

### Added

- **Controller power** setting: pick an on/off entity that's off while the
  controller is turned off (such as a Controller switch from another
  integration). While it's off, the Schedule calendar shows no watering from
  when it was turned off, each zone's Estimated next run is unknown (new
  `controller_off` attribute), and the sidebar dashboard shows **Turned off**,
  with program cards saying they won't run until it's turned back on. Unknown
  or unavailable doesn't count as off.

## [1.9.1] - 2026-10-17

### Changed

- Ready for Home Assistant 2026.11: the controller's schedule is loaded through
  Rain Bird's new shared loader (once, together with Rain Bird's own calendar
  and next-run sensors), and code paths Home Assistant has deprecated for
  removal are no longer used.

## [1.9.0] - 2026-10-16

### Changed

- Entities live on Rain Bird Extended's own devices, linked to Rain Bird's,
  like the other bisman-automations integrations, instead of on Rain Bird's
  devices with an empty Rain Bird Extended device beside them. There's one
  service device for the controller, linked by MAC address (so also to the
  controller's UniFi client), and one for each zone, linked by sharing the
  zone's identifier and connected through the controller device. They take
  their names, areas, manufacturer, model and firmware from the Rain Bird
  devices and follow renames. Entity IDs and names are unchanged; device
  triggers, conditions or actions that picked the Rain Bird device for one of
  these entities need the new device picked.
- The controller device is no longer "connected via" the Rain Bird controller;
  it's linked instead.

## [1.8.0] - 2026-10-12

### Added

- The sidebar shows whether each supported program is configured and, when it
  is, the next date it will run.
- The sidebar shows the controller's live availability and irrigation status.
- A confirmed **Stop irrigation** action stops active watering without changing
  the controller's configured programs.
- The Stop irrigation action is configurable; additional behaviors can be added
  when supported by the Rain Bird integration.
- Rain Bird Extended now appears as a linked service on the controller device;
  its entities remain attached to the existing controller and zone devices.
- The dashboard shows up to ten daily forecasts from the configured weather
  entity and lets you set the controller's current rain delay above Programs.
  Rain Skip continues to check only today's forecast on its configured daily
  schedule.
- Zone configuration cards use the linked Rain Bird zone names, without
  repeating the zone name on each setting.

### Changed

- Program editor fields now follow the selected frequency: custom weekdays
  appear only for Custom, and cyclic interval/start date only for Cyclic.

## [1.7.0] - 2026-10-11

### Added

- **Rain Bird Extended** administrator-only sidebar panel to edit integration
  settings and Programs A–D in place, and configure each zone's valve runtime,
  run interval and flow rate without YAML dashboards.

## [1.6.0] - 2026-10-10

### Added

- **Programs** in the options, for controllers whose schedule can't be read
  (such as the ARC8): **Configure** now opens a menu with **Settings** and a
  form for each program (A, B, C, up to what the controller has), with the
  Rain Bird app's choices: Custom days, Odd, Even or Cyclic (every N days
  from a start date), up to four start times, stations, delay between
  stations and seasonal adjustment. Stations run for their zone's valve
  runtime.
- **Schedule** calendar with the upcoming runs of those programs, skipping
  rain delay days.

### Changed

- With programs set up, **Estimated next run**, **Time remaining**, run
  sources and **Run program** follow them instead of the controller's
  schedule.

## [1.5.0] - 2026-10-10

### Added

- **Run every** number per zone (days, default 1): how often the zone runs.

### Changed

- **Next run** is now **Estimated next run** and is always set: from the
  controller's schedule when it can be read, otherwise the last run's start
  plus Run every, moved on by whole intervals past missed days. Attributes
  `estimated` and `last_start`. Existing installs keep the `…_next_run`
  entity id; new installs get `…_estimated_next_run`.
- **Time remaining** shows when the last run ended while idle (kept across
  restarts), instead of unknown. A run going past its estimated end shows
  about a minute left until it's seen stopping, instead of unknown.

## [1.4.2] - 2026-10-09

### Changed

- **Time remaining** for runs started outside Rain Bird Extended when the
  controller doesn't report it and the schedule can't tell (for example on the
  ARC8, from the Rain Bird app, the core switch or `start_irrigation`): now
  estimated as the zone's valve runtime from when it started, instead of
  unknown. Changing the valve runtime updates it right away; once the estimate
  runs out while the zone is still running it goes back to unknown. A new
  `estimated` attribute says when it's an estimate.

## [1.4.1] - 2026-10-08

### Fixed

- **Run history** calendar showing nothing: a run recorded with no duration
  (its expected end was from before it started, e.g. a late schedule slot on
  the ARC8) made Home Assistant reject the whole calendar. Runs now always
  get their real length, older records like that show as a minute, and an
  unreadable record is skipped instead of breaking the calendar.
- An error in one run listener (Run history, Run events) no longer stops run
  tracking for the others.

## [1.4.0] - 2026-10-07

### Added

- **Freeze skip** switch: with a weather entity and/or an outdoor temperature
  sensor, sets the rain delay when today's low is at or below the freeze
  temperature (default 35°F / 2°C), and with a sensor stops watering whenever
  it reads freezing. Blowouts are never stopped. Fires
  `rainbird_extended_freeze_skip`.
- **Weather adjustment** switch (Home Assistant 2026.10+, starts off): sets
  every program's seasonal adjustment daily from the forecast high, from 60%
  at 60°F (15°C) to 150% at 95°F (35°C) by default. Fires
  `rainbird_extended_weather_adjustment`.
- **Soil moisture skip** switch: with a soil moisture sensor, sets the rain
  delay at the check time when the soil is at or above a threshold (default
  40%). Fires `rainbird_extended_moisture_skip`.
- **Pause** and **Resume** buttons for Run all zones, cycle and soak and
  blowouts: pausing remembers what's left, including the rest of the running
  zone (rounded up to a minute) or soak. The Irrigating sensor has a `paused`
  attribute.
- **Run history** calendar: every zone run, however it was started, with how
  long it ran and what started it. Kept for a year across restarts.

### Changed

- The options are grouped into sections (Run all zones, Blowout, Weather,
  Rain skip, Freeze skip, Soil moisture skip, Weather adjustment). Saved
  options carry over.
- The daily check time is shared by rain, freeze and soil moisture skip and
  weather adjustment.
- CI also type checks with mypy and requires 90% test coverage. Tests are
  organized by feature.

## [1.3.1] - 2026-10-07

### Changed

- **Run all zones: zones and order** and **Blowout: zones and order** in the
  options are now zone pickers: pick the zones, then drag them into order,
  instead of typing zone numbers separated by commas. Saved orders carry over
  unchanged, and the picker only offers this controller's zones.
- Tested against both Home Assistant 2026.9 (pyrainbird 6.5) and 2026.10
  (pyrainbird 6.6). With 2026.10, seasonal adjustment is adjustable.

## [1.3.0] - 2026-10-07

### Added

- **Blowout sprinklers** button for winterizing with an air compressor: each
  zone in turn is opened in short bursts with a rest after every burst.
  Defaults: every zone in order, 10 one-minute bursts per zone, 150 second
  rest. Zones and order, bursts, burst length and rest are in the options.
- `rainbird_extended.blowout` action targeting that button, with optional
  `zones`, `cycles`, `on_time` and `rest` overrides.
- The Irrigating sensor has a `blowout` attribute, and runs started by a
  blowout have `blowout` as their source.

## [1.2.0] - 2026-10-06

### Added

- **Seasonal adjustment** per program (10–200%) from the controller's water
  budget, which the ARC8, ESP-TM2 and other models support (the 1.1.0 sensor
  was unavailable on the ARC8). Read-only with Home Assistant 2026.9
  (pyrainbird 6.5); adjustable once Home Assistant ships pyrainbird 6.6 or
  newer. Models without water budgets keep a read-only sensor from the
  controller state.
- **Irrigating** binary sensor on the controller: on while any zone runs, with
  the running zones and end time.
- **Rain skip**: choose a weather entity in the options to get a Rain skip
  switch that sets the controller's rain delay when today's forecast is wet
  enough (chance of rain threshold, check time and delay days configurable).
- Time remaining for controllers that don't report it (such as the ARC8),
  worked out from the controller's schedule for scheduled runs and programs
  started from Home Assistant.
- Bug report and feature request forms.
- **Cycle and soak**: options for a cycle length and soak time. Run all zones
  splits each zone's run into cycles and takes turns between zones, pausing
  only when needed for each zone to soak; `start_zone` gets a
  `cycle_and_soak` option for a single zone.
- **Run all zones** zones and order, set in the options (for example
  `3, 1, 2`).
- **Run** event entity per zone, firing `started` and `finished` with what
  started the run (`home_assistant`, `run_all_zones`, `program`, `schedule`
  or `other`).
- **Last run** has a `source` attribute.
- A repair issue, with a fix that removes Rain Bird Extended, when the Rain
  Bird entry it extends is deleted.

### Changed

- The seasonal adjustment is read from the water budget every 30 minutes; the
  idle controller state check only runs for models without water budgets.
- The old **Seasonal adjustment** sensor is removed on controllers that now
  get one per program, instead of being left behind as unavailable.

## [1.1.0] - 2026-10-06

### Added

- Diagnostics: **Download diagnostics** on the integration page now includes the
  controller model and firmware, whether it reports remaining run time, zones,
  runtimes, active zones and current end times. The controller's MAC address
  is redacted.
- Brand icon (a water drop with a timer inside a house) shown in Home Assistant
  and HACS.
- **Next run** sensor per zone, from the controller's schedule.
- **Last run** sensor per zone: when it last started (any source), with `end`
  and `duration` attributes.
- **Flow rate** number and **Water used** sensor per zone, for the Energy
  dashboard's water consumption.
- **Run program** buttons (one per program), **Run all zones** and **Stop
  irrigation** buttons on the controller.
- **Seasonal adjustment** sensor on the controller.
- `rainbird_extended.start_zone` action to run a zone once for a set time.
- Option to disable the core Rain Bird zone switches the valves replace.

### Changed

- The core Rain Bird zone switches are now disabled by default; turn off
  **Disable the Rain Bird zone switches** in the options to keep them.
- The controller is now also asked for its state every 30 minutes while idle
  (for the seasonal adjustment).

## [1.0.0] - 2026-10-06

Initial release.

### Added

- **Valve** entity per zone (`valve.*`): opening runs the zone for its valve
  runtime; closing stops irrigation.
- **Valve runtime** number per zone (`number.*_valve_runtime`): run length in
  seconds, 1 minute steps from 1 minute to 24 hours, remembered across restarts.
- **Time remaining** sensor per zone (`sensor.*_time_remaining`): timestamp for
  when the current run ends; unknown while idle.
- Entities attach to the zone devices the core Rain Bird integration already
  created and share its connection to the controller.
- Time remaining for runs started outside these valves (schedules, the Rain
  Bird app, the core switch) is read from the controller each minute while a
  zone runs; controllers without that command are detected once and skipped.
- Works with HomeKit Bridge irrigation valves via `linked_valve_duration` and
  `linked_valve_end_time`.
- Reloads automatically when the Rain Bird integration reloads.
- Config flow that adds a single controller immediately or lets you pick one
  when there are several.

[2.2.4]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.2.3...v2.2.4
[2.2.3]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.0.3...v2.1.0
[2.0.3]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.10.4...v2.0.0
[1.10.4]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.10.3...v1.10.4
[1.10.3]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.10.2...v1.10.3
[1.10.2]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.9.1...v1.10.0
[1.9.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.4.2...v1.5.0
[1.4.2]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/bisman-automations/ha-rainbird-extended/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/bisman-automations/ha-rainbird-extended/releases/tag/v1.0.0
