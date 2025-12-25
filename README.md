# ClimaTrack: ESP32 DHT11 Sensor with Blynk IoT

**ClimaTrack** monitors Temperature and Humidity using a DHT11 sensor and an ESP32 microcontroller. The data is sent to the Blynk IoT platform in real-time. Additionally, an LED lights up if the temperature exceeds 25°C.

## Hardware Required
- ESP32 Development Board
- DHT11 Temperature & Humidity Sensor
- LED
- Resistors (if needed for LED/DHT)
- Jumper Wires

## Wiring
| Component | Pin  | ESP32 Pin |
|-----------|------|-----------|
| DHT11 Data| Signal | GPIO 14 |
| LED       | Anode  | GPIO 12 |
| DHT11 VCC | VCC    | 3.3V / 5V |
| DHT11 GND | GND    | GND       |
| LED       | Cathode| GND       |

### Schematic
```mermaid
graph TD
    ESP32[ESP32 Board]
    DHT11[DHT11 Sensor]
    LED[LED]

    ESP32 -- GPIO 14 --> DHT11(Data Pin)
    ESP32 -- 3.3V / 5V --> DHT11(VCC)
    ESP32 -- GND --> DHT11(GND)

    ESP32 -- GPIO 12 --> LED(Anode +)
    ESP32 -- GND --> LED(Cathode -)
```

## Software Dependencies
- [Blynk Library](https://github.com/blynkkk/blynk-library)
- [DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library)
- [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor)

## Setup
1.  Open `ClimaTrack.ino` in Arduino IDE.
2.  **Configuration**: Look for the lines at the top of the file:
    ```cpp
    #define BLYNK_TEMPLATE_ID "TMPLxxxxxx"            // <--- REPLACE
    #define BLYNK_TEMPLATE_NAME "dht11"               // <--- REPLACE
    #define BLYNK_AUTH_TOKEN "Your_Auth_Token_Here"   // <--- REPLACE
    
    char ssid[] = "Your_WiFi_SSID";       // <--- REPLACE
    char pass[] = "Your_WiFi_Password";   // <--- REPLACE
    ```
    Fill in your actual WiFi credentials and Blynk Template ID/Name/Auth Token.

3.  Select your Board (e.g., "DOIT ESP32 DEVKIT V1").
4.  Upload to your board.

## Blynk Dashboard Setup
- **Datastream V1**: Temperature (Double)
- **Datastream V2**: Humidity (Double)

## Gallery
### Dashboard
![Blynk Dashboard Screenshot](dashboard.jpg)

