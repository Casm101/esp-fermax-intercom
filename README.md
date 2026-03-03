# ESP32 Fermax Intercom POC

POC project for an `esp-wroom-32` + Home Assistant integration.

## What this POC does

1. Press ESP32 onboard button (`GPIO0`) to simulate an intercom ring.
2. Home Assistant receives the ring event and sends a mobile actionable notification.
3. Tapping notification action `Open Door` triggers a Home Assistant script.
4. Home Assistant calls the ESPHome button entity.
5. ESP pulses output (`GPIO2` onboard LED) for 1 second, then turns it off.

## Repository layout

- `esphome/fermax_poc.yaml`: ESPHome firmware config.
- `home_assistant/packages/fermax_poc.yaml`: scripts + automations.
- `home_assistant/lovelace/intercom_dashboard.yaml`: Intercom dashboard view.
- `.gitignore`: local artifact and secrets exclusions.

## Prerequisites

- ESP-WROOM-32 development board.
- Home Assistant (with ESPHome integration).
- Home Assistant Companion app installed and registered on your phone.

## 1) Configure ESPHome secrets

Create `esphome/secrets.yaml`:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
fallback_ap_password: "CHANGE_ME_TO_A_STRONG_PASSWORD"
```

## 2) Flash the ESP32

Option A (ESPHome add-on in Home Assistant):

1. Open ESPHome add-on.
2. Create/import device config from `esphome/fermax_poc.yaml`.
3. Install firmware to the ESP32 over USB.
4. Once online, add/adopt the device in Home Assistant.

Option B (local ESPHome CLI):

```bash
esphome run esphome/fermax_poc.yaml
```

## 3) Enable Home Assistant package loading

In your Home Assistant `configuration.yaml`, ensure packages are enabled:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Then place/copy `home_assistant/packages/fermax_poc.yaml` into your HA config packages folder.

## 4) Set your mobile notify service

In `fermax_poc.yaml` package, replace:

- `notify.mobile_app_phone_device`

with your real notify service, for example:

- `notify.mobile_app_christians_iphone`

You can discover valid services in Developer Tools -> Services.

## 5) Add the Intercom Lovelace view

If your dashboard is YAML-managed, include `home_assistant/lovelace/intercom_dashboard.yaml` as a view.

The route is:

- `/lovelace/intercom`

This is used by the notification deep link.

## 6) Restart/reload Home Assistant

- Reload automations/scripts (or restart Home Assistant).
- Confirm entities appear:
  - `binary_sensor.fermax_poc_intercom_ring`
  - `switch.fermax_poc_door_output`
  - `button.fermax_poc_open_door_pulse`
  - `script.fermax_open_door`

## Test checklist

1. Ring simulation:
   - Press onboard button.
   - Expect ring sensor to go `on` and mobile notification received.
2. Dashboard door-open:
   - Open `/lovelace/intercom` and press `Open Door`.
   - Expect onboard LED on for ~1 second, then off.
3. Notification action:
   - Tap `Open Door` in mobile notification.
   - Expect same 1-second LED pulse.
4. Repeat trigger stability:
   - Press ring button rapidly 3-5 times.
   - Expect notifications arrive without stuck output.
5. Restart resilience:
   - Reboot ESP and Home Assistant.
   - Expect entities recover and output remains default OFF.

## Notes and assumptions

- Firmware stack: ESPHome.
- Output behavior: 1-second momentary pulse.
- Output pin: GPIO2 (onboard LED on many ESP32 dev boards).
- Ring simulation input: GPIO0 (onboard BOOT button on many ESP32 dev boards).

## Next hardware iteration (toward real Fermax integration)

1. Replace GPIO0 simulated ring input with an opto-isolated ring-detect interface from the Fermax line.
2. Replace GPIO2 LED output with a transistor/relay driver sized for the Fermax unlock signal.
3. Keep low-voltage domains isolated from intercom wiring where required.
4. Validate voltage/current levels before connecting to Fermax terminals.

## Safety

Do not connect ESP GPIO directly to unknown intercom lines. Use proper isolation and signal conditioning first.
