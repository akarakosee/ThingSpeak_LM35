# ThingSpeak_LM35

ESP8266 (NodeMCU) firmware that samples an analog LM35 temperature sensor, publishes readings to a ThingSpeak channel, and reads the latest value back over Serial for verification.

## Architecture & Flow

```mermaid
flowchart LR
    LM35["LM35 Sensor (A0)"] --> ESP["ESP8266 / NodeMCU"]
    ESP -->|"HTTP write (Field 1)"| TS["ThingSpeak Cloud"]
    TS -->|"readFloatField (after 20 s)"| ESP
    ESP -->|"9600 baud"| Serial["Serial Monitor"]
```

## Hardware & Wiring

| Component | Pin | Notes |
| --- | --- | --- |
| ESP8266 (e.g., NodeMCU) | `A0` | Configured as `INPUT` in `setup()` |
| LM35 temperature sensor | `OUT` → `A0` | Analog output (`10 mV / °C`) |

## Conversion Formula

Inside `sicaklik()`, raw 10-bit ADC values are converted to Celsius:

```cpp
olculenDeger   = analogRead(sicaklikSensor);   // 0..1023
olculenDeger   = (olculenDeger / 1024) * 3300; // millivolts (3.3 V reference)
sicaklikDegeri = olculenDeger / 10.0;          // °C (LM35: 10 mV/°C)
```

> **Note on ESP8266 `A0`:** Some NodeMCU boards include an onboard voltage divider on `A0`. A comment in the sketch notes this scaling factor (~`3.2×` depending on board revision), though it is not applied in the formula above.

## Configuration Placeholders

Replace these placeholders in `ThingSpeak_LM35/ThingSpeak_LM35.ino` before flashing:

| Identifier | Placeholder | Description |
| --- | --- | --- |
| `WLAN_SSID` | `"YOUR_WIFI_SSID"` | Wi-Fi network name |
| `WLAN_PASSWORD` | `"YOUR_WIFI_PASSWORD"` | Wi-Fi password |
| `channelID` | `0` | Numeric ThingSpeak channel ID |
| `writeAPIKey` | `"YOUR_THINGSPEAK_WRITE_API_KEY"` | Channel Write API key |
| `readAPIKey` | `"YOUR_THINGSPEAK_READ_API_KEY"` | Channel Read API key (required for private channels) |

Never commit real Wi-Fi credentials or API keys to version control.

## Dependencies

- `ESP8266WiFi` (bundled with the ESP8266 Arduino core)
- `ThingSpeak` (`ThingSpeak.h`)

## Usage

1. Open `ThingSpeak_LM35/ThingSpeak_LM35.ino` in the Arduino IDE with the **ESP8266** board package installed.
2. Create a ThingSpeak channel with **Field 1** enabled.
3. Fill in the placeholders listed above.
4. Select your ESP8266 board and serial port, upload the sketch, and open **Serial Monitor** at `9600` baud.
5. Each cycle sends the reading to Field 1, waits `20000` ms (`delay(20000)` to respect ThingSpeak's free-tier update interval), and reads the stored float back via `ThingSpeak.readFloatField(...)`.

## Implementation Notes

- The sketch invokes `ThingSpeak.writeField(...)` and `ThingSpeak.setField(1, ...)` / `ThingSpeak.writeFields(...)` back-to-back in the same cycle without an intervening delay; ThingSpeak's free tier may rate-limit one of the two consecutive writes.
- Default `field_no` is `1`.
