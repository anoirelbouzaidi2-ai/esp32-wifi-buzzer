# Wi-Fi Buzzer Control – ESP32

An ESP32 creates a small web server on the local network. From a phone or a PC, a page with buttons makes it possible to switch two buzzers on or off.

Team project carried out in an academic context.

## Hardware

- ESP32-WROOM
- 1 active buzzer (pin 2) and 1 passive buzzer (pin 21)
- External battery for power supply
- Phone or PC on the same Wi-Fi network

## How it works

1. The ESP32 connects to Wi-Fi with the `WiFi.h` library and displays its IP address on the serial monitor.
2. It serves an HTML page with one button per buzzer.
3. Each button sends a GET request (`/2/on`, `/2/off`, `/21/on`, `/21/off`). The code analyses the request and controls the corresponding pin.
4. The state of each buzzer is displayed on the page and on the serial monitor.

## Usage

1. Open `esp32_wifi_buzzer.ino` in the Arduino IDE (ESP32 board installed).
2. Replace `NOM_DU_RESEAU_WIFI` and `MOT_DE_PASSE_WIFI` with your network credentials.
3. Upload, open the serial monitor at 115200 baud, then note the displayed IP address.
4. Enter this address in the browser.
