# State of the world — what's installed in HA

Snapshot as of 2026-10-10 (bedroom spots updated 2026-12-05). Entity/device details in `docs/home-assistant.md`.

## Automations & scripts (in `automations/`, installed via REST)

- `koffie_auto_off.json` → `automation.koffie_automatisch_uit_na_60_minuten`: coffee off after
  60 min without use; power >900 W for 40 s restarts the 55-min warning timer
  (`timer.koffie_auto_uit`); warning notification has a "Nog een uur aan" button.
  (`koffie.yaml` is the superseded v1, kept for reference.)
- `koffie_avond_uit` → `automation.koffie_uit_om_22_00`: safety off at 22:00.
- `croissantmodus.json` / `oven_uit.json` → `script.croissantmodus` (hot air 200 °C, 70 min,
  fast preheat) / `script.oven_uit`.
- `warm_water_te_koud.json` → `automation.warm_water_waarschuwing_te_koud`: warns if the DHW
  tank is <33 °C for 1 h. (A `warm_water_schema` automation was tried and **removed** — the
  alpha home gateway always overrode HA's setpoint; the schedule lives in the alpha home app.)
- `slaapkamer_rodret.json` → `automation.slaapkamer_rodret_afstandsbediening`: IKEA RODRET
  remote (ieee `08:dd:eb:ff:fe:e3:95:ae`) bound to `light.slaapkamer` via `zha_event`
  (on/off = aan/uit, hold = ±25 % dim).
- `slaapkamer_schakelaar.json` → `automation.slaapkamer_wandschakelaar_robb_4_knoppen` (added
  2026-11-03): ROBB smarrt ROB_200-022-0 4-button Friends of Hue switch (paired to the **Hue
  bridge**, not ZHA; device "Slaapkamer schakelaar", `event.works_with_hue_switch_1_button_1..4`
  = TL/BL/TR/BR). Left = `light.slaapkamer` (wardrobe), right = the two IKEA KAJPLATS spots
  (`light.slaapkamer_spot_1`/`_2`; replaced the WiZ RGBW bulbs 2026-12-05, trigger ids
  `spots_up`/`spots_down`); top = on (spots at fixed 2470 K, same as downstairs) / hold brighter,
  bottom = off / hold dimmer (±15 % per repeat). Pre-change copy:
  `backups/slaapkamer_schakelaar-before-kajplats.json`.
- `automation.toggle_lichten_kantoor_2` (id 1770229695802): the office Hue switch now toggles
  **all four** office lights together (all-on if none on, else all-off), incl. the AwoX.
  Backup of the one-light original: `backups/toggle_lichten_kantoor-before.json`.

- `was_droger_klaar.json` → `automation.wasmachine_droger_klaar_melding` (added 2026-10-10):
  push when `sensor.wasmachine_job_state` / `sensor.droger_job_state` → `finish` (both `finish` since the
  2026-12-19 move to LocalThings; was `finished` for the dryer under SmartThings),
  sent only to people whose opt-in toggle is on: `input_boolean.{wasmachine,droger}_melding_{maarten,tessa}`.
  New person = add a toggle + an entry in the automation's `ontvangers` list.

Notifications target `notify.mobile_app_iphone_van_maarten` and
`notify.mobile_app_iphone_14_tessa`.

## Mobiel dashboard (`mobiel-dashboard`)

Views: Thuis, Kamers, Energie, **Warmtepomp**, **Wassen**, Automatiseringen, Huis.
- **Wassen** (added 2026-10-10): Wasmachine / Droger (status, phase, finish time while running,
  progress %) / notification opt-in toggles / progress history + daily kWh. Backup:
  `backups/mobiel-dashboard-before-wassen.json`. 2026-12-19: power (W) cards replaced by progress %
  and run/stop conditions changed to active/idle for LocalThings (backup
  `backups/mobiel-dashboard-before-localthings.json`).
- **Warmtepomp** (added 2026-10-09): Nu / Warm water / Kamers (heatapp room temps + targets, storing-warning, 48 h graph; added 2026-10-26) / Energie & kosten (hourly price line 14d,
  daily avg price bars 30d, daily heat bars, cost-indication card) / Tellers & onderhoud.
- **Kamers → Oven** section (temperature, status, progress, croissant button, "Oven uit").
- **Kamers → Slaapkamer** section (Spot 1/2 = KAJPLATS spots with brightness + colour-temp sliders, group tile `light.slaapkamer` + Kast 1/Kast 2). Backups `backups/mobiel-dashboard-before-slaapkamer-wiz.json`, `backups/mobiel-dashboard-before-kajplats.json` (2026-12-05, WiZ → KAJPLATS).
- Croissant buttons use an emoji SVG picture card (no `mdi:croissant`).
- **Thuis → Ventilatie** section (ComfoFan tile with speed selector, "Hoog 10 min" / "Hoog 30 min"
  boost tiles). Backup `backups/mobiel-dashboard-before-ventilatie.json`.

Pre-edit backups are in `backups/mobiel-dashboard-before-*.json`.

## Heat pump / hot water

- DHW schedule is in the **alpha home app**: 50 °C 11:00–22:00, 40 °C overnight (confirmed; HA
  reads it in `text...timer_dhw_schedule_week`). HA cannot reliably set it (gateway overrides).
- Weekly thermal disinfection enabled: **Sunday, 62 °C**
  (`select...thermal_desinfection_day = sunday`).

## Room heating sensors

- `heatapp_rooms` custom integration installed 2026-10-26 (see `docs/home-assistant.md`).
- Bedrooms (Master, Flo, Lauren) show status **problem**: their floor-heating switch module
  00050D43971980F is missing from the gateway (channels status 2). Room sensors themselves are
  fine (battery 100 %, reporting). Master & Lauren are also pinned min = max = 14 °C.

## Lighting / Zigbee fix (office AwoX)

- Problem: `light.awox_eglo_zm_tw` (AwoX EGLO, ZHA) had a dying link (LQI 8, RSSI −98) — no
  repeater near it; the in-room Hue bridge is a *separate* Zigbee network and can't help.
- Fix: added **two IKEA TRÅDFRI Driver 10W** (master-bedroom PAX) to ZHA as routers/repeaters.
  After power-cycling the AwoX it rose to LQI ~48 and passed a 6/6 command test.
- To re-pair IKEA remotes: ZHA permit-join (service `zha.permit`, `duration` ≤ 254 s, or the
  Settings UI) + a `zha_event` automation. **Do NOT use Touchlink** ("hold remote near lamp") —
  it can pull a driver off ZHA.

## Bedroom spots (IKEA KAJPLATS, added 2026-12-05)

- Two **KAJPLATS GU10 white-spectrum** spots replaced the WiZ RGBW bulbs (WiZ config entries
  removed from HA). They are Matter-over-Thread bulbs; HA has **no Thread border router**, so
  they run in the bulbs' **hidden Zigbee mode** on ZHA (unofficial per IKEA).
- Devices *Slaapkamer spot 1* (ieee `00:6c:e4:a4:ff:53:b0:04`) / *Slaapkamer spot 2*
  (`00:6c:e4:a4:ff:53:93:b0`), area Bedroom, `light.slaapkamer_spot_1` / `_2`, colour temp only
  (2202–6535 K, no RGB). ZHA shows manufacturer/model empty — normal for this mode.
- **Pairing:** open permit-join, then power-cycle **12×** (~1 s on / ~1 s off, end on) → bulb
  pulses cold white. 6× is only the Matter factory reset. **Both spots share one wall switch**, so
  cycling re-resets the one already paired: twist the paired spot out of its socket first, pair
  the other, then put it back (same IEEE → it keeps its name/entity IDs).
- Caveats: firmware updates only arrive over Matter/Thread (not Zigbee); a 6× reset puts a bulb
  back in Matter mode. ZHA's `available` flag is not proof a spot is really on the network —
  send it a command to check. Links after pairing: LQI ~52–60, RSSI −85…−87 (spot 1's first
  join was much weaker, LQI ~24, and it dropped off).

## Open follow-ups / offers

- **Zehnder ComfoFan S RF bridge** (ESP32 + nRF905, ESPHome 2026.10.2, locally ported component):
  **working since 2026-11-10.** Paired with the fan, in HA as device **Ventilatie**
  (`fan.ventilatie_ventilatie`, 25/50/75/100 % = speed 1–4; `sensor.ventilatie_wifi_signaal`;
  `button.ventilatie_herstart_ventilatie_bridge`). Speeds 1–3 verified from HA. Boost buttons
  `button.ventilatie_hoog_10_minuten` / `_30_minuten`. Board is on Wi-Fi at 192.168.2.45. Open:
  permanent placement (desk is at the edge of RF range; don't power it from the fan's circuit).
  Runbook: `esphome/README.md`.

- Re-measure the AwoX link after the antenna move settled (may improve if it routes via a driver).
- `Slaapkamer kast 2` driver has a weak link to the coordinator itself (LQI 8) — reposition or
  power-cycle if it acts flaky.
- Email draft to the installer to get the alpha home gateway admin password / disable SmartWW so
  HA could control DHW directly (and smart, price/solar-aware heating).
- Optional `script.lichtshow_beneden` (a reusable downstairs light show) — not yet saved.
- Camera: the Mi 360° 1080p (MJSXJ02CM) has no clean local stream; a native-RTSP camera
  (Reolink/Tapo) is the easy path. See chat history.
- Bedroom floor-heating switch module (00050D43971980F) missing from the heatapp gateway:
  check power/LEDs upstairs; re-include via gateway → Radio Components, or ask the installer.
