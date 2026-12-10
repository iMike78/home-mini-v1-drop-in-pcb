# MiciMike ESPHome Firmware

This directory contains the ESPHome firmware configuration for MiciMike.

## Files

```text
esphome/
|-- micimike-factory.yml  # Factory / first-install firmware
|-- micimike-voice.yml    # Full voice assistant firmware
```

## Factory Firmware

`micimike-factory.yml` follows the Home Assistant Voice Preview Edition factory pattern. It is not a tiny bootstrap-only image; it includes the full MiciMike voice assistant configuration and adds the first-install provisioning layer on top.

The factory overlay provides:

- BLE Improv provisioning
- Serial Improv provisioning
- Home Assistant discovery
- Center-button authorization for BLE Improv
- BLE disable after Wi-Fi connection, after a short delay so Improv can report success
- HTTP update entity backed by the GitHub release manifest
- Optional beta firmware update source switch

There is no fallback Wi-Fi AP, `captive_portal:` or `web_server:` (EN 18031 / RED: no shared default password). Wi-Fi is set only via BLE Improv (center-button authorization) or Serial Improv over USB, in both the factory and the voice firmware, so Wi-Fi can be re-provisioned after takeover too. The factory firmware has a `provisioning:` window (15 min after boot, reopened by a power cycle) that limits when Improv and the API encryption key can be set on an unprovisioned device. Network OTA (`ota: platform: esphome`) is locked with a random, never-disclosed password at boot and is unlocked only after Home Assistant has set the API encryption key, so the ESPHome Builder takeover install works after adoption.

## BLE Improv Flow

1. Flash the factory firmware over USB.
2. Home Assistant discovers the device via BLE Improv.
3. Home Assistant asks for Wi-Fi credentials.
4. Home Assistant asks for center-button authorization.
5. The device connects to Wi-Fi and is added as an ESPHome device.

The center button is implemented through the MPR121 capacitive touch controller on channel 1.

## Home Assistant Takeover

Factory firmware advertises the full `micimike-voice.yml` configuration through `dashboard_import` and enables full configuration import. After Home Assistant takes control, the generated ESPHome configuration should be the complete voice firmware config, not a short package wrapper pointing back to `micimike-factory.yml`.

The imported configuration must not add a station Wi-Fi `ssid` or `password`. Wi-Fi credentials entered through BLE Improv are stored on the device and should be preserved across OTA updates. Adding `wifi_ssid` / `wifi_password` secrets to the adopted config will override the Improv-provisioned network on the next ESPHome build.

If a device was adopted before this behavior was fixed, delete or manually repair the old short wrapper config in ESPHome before updating it again.

## Flashing

From the repository root:

```bash
esphome run esphome/micimike-factory.yml
```

To flash a known serial port:

```bash
esphome run esphome/micimike-factory.yml --device COM8
```

## Release Manifest

GitHub releases should provide `manifest.json`, `manifest-beta.json`, and the firmware binary referenced by the manifest.

Example:

```json
{
  "name": "MiciMike Voice Assistant",
  "version": "v0.9.8.4",
  "builds": [
    {
      "chipFamily": "ESP32-S3",
      "improv": false,
      "ota": {
        "path": "micimike-factory.ota.bin",
        "md5": "<filled in by the release workflow>"
      },
      "parts": [
        {
          "path": "micimike-voice.bin",
          "offset": 0
        }
      ]
    }
  ]
}
```

Expected release assets:

```text
manifest.json
manifest-beta.json
micimike-factory.bin      (USB / factory flash)
micimike-factory.ota.bin  (installed by the HA update entity; md5 in the manifests)
micimike-voice.bin
```

## Notes

- The factory firmware mirrors the Home Assistant Voice PE provisioning behavior as closely as possible.
- The factory firmware already contains the full voice assistant configuration through `micimike-voice.yml`.
- Home Assistant takeover should import the full `micimike-voice.yml` config and preserve BLE Improv Wi-Fi credentials.
- The HTTP update entity can check the GitHub release manifest, but installing an update still depends on the ESPHome/Home Assistant update flow.
- Future firmware updates are not forced automatically; users can update through Home Assistant or ESPHome when a release is available.
