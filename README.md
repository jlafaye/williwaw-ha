# Williwaw Fan — Home Assistant Integration

A custom Home Assistant integration to control the **Williwaw** fan over Bluetooth Low Energy (BLE).

> **Disclaimer:** This project is an independent effort based on reverse-engineered BLE traffic. It is **not affiliated with, endorsed by, or supported by Williwaw** in any way.

---

## Requirements

- Home Assistant with a Bluetooth adapter in range of the fan
- The [pywilliwaw](https://github.com/jlafaye/pywilliwaw) library (installed automatically)

---

## Installation via HACS (recommended)

1. In Home Assistant, open **HACS → Integrations**.
2. Click the three-dot menu (⋮) in the top-right corner and choose **Custom repositories**.
3. Paste `https://github.com/jlafaye/williwaw-ha` and set the category to **Integration**, then click **Add**.
4. Search for *Williwaw*, click **Download**, and confirm.
5. Restart Home Assistant.

## Manual installation

1. Copy the `custom_components/williwaw/` folder into your Home Assistant `config/custom_components/` directory.
2. Restart Home Assistant — the `pywilliwaw` dependency is declared in `manifest.json` and will be installed automatically from PyPI.

---

## Adding the device

- **Auto-discovery:** If your fan is powered on and in Bluetooth range, Home Assistant will detect it automatically and show a discovery notification. Accept it to add the integration.
- **Manual setup:** Go to **Settings → Devices & Services → Add Integration**, search for *Williwaw*, and enter the Bluetooth MAC address of your fan (visible in the Williwaw app under device settings).

---

## Entities

| Entity | Platform | Description |
|--------|----------|-------------|
| Fan | `fan` | On/off, speed (1–15 as 1–100 %), oscillation toggle |
| Sleep Timer | `number` | Hardware sleep timer in minutes (0 = cancel, max 1440) |
| W Sensor XXYY Temperature | `sensor` | Temperature in °C for each paired sensor |
| W Sensor XXYY Battery | `sensor` | Battery level (%) for each paired sensor |

Temperature sensors appear automatically once the fan connects and reports them via BLE notifications.

The integration detects when the fan is unplugged or goes out of range, marks entities as unavailable, and reconnects automatically every 30 seconds once the fan is back.

---

## License

MIT
