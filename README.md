# LoRaDroneBridge [WORK IN PROGRESS]

Open-source LoRa serial bridges for a flight controller link. There are two PlatformIO firmware projects:

- **LoraAir** relays between its serial port and an RFM95 LoRa radio. It is meant to sit on the aircraft, connected to the flight controller.
- **LoraGround** relays between an RFM95 LoRa radio, its serial port and a TCP client on Wi-Fi (port 23), so a ground station can connect over the network.

## Status

Early work in progress: the code is the initial commit from May 2022 and has not changed since. There are no tests or build checks in the repository, and nothing here documents a test flight. In both projects the debug messages (`Serial.println`) go to the same serial port that carries the bridged data, so expect them to mix with the data stream until that is separated.

## Hardware

Both projects target an ESP8266 board (`board = huzzah` in `platformio.ini`) with an RFM95 LoRa module, using these pins:

| RFM95 signal | ESP8266 GPIO |
| --- | --- |
| CS | 2 |
| RST | 16 |
| INT (DIO0) | 15 |

The radio is set to 868.0 MHz at 23 dBm transmit power, and the serial port runs at 9600 baud. Both ends must use the same frequency; change `RF95_FREQ` in `src/main.cpp` to a band and power that are legal where you fly.

## Build and flash

Install [PlatformIO](https://platformio.org/), then in each project folder:

```sh
cd LoraAir        # or LoraGround
pio run                 # build
pio run -t upload       # flash the connected board
pio device monitor      # serial monitor at 9600 baud
```

The only library dependency is [RadioHead](https://registry.platformio.org/libraries/mikem/RadioHead) (`mikem/RadioHead@^1.120`), which PlatformIO installs on the first build.

Before flashing LoraGround, replace the placeholder `ssid` and `password` in `LoraGround/src/main.cpp` with your Wi-Fi network. Do not commit real credentials. After it joins the network it prints its IP address on the serial port; connect a TCP client to that address on port 23.

## How it works

Both projects use RadioHead's `RH_RF95` driver for the radio and its `RH_Serial` driver for the serial link, with both drivers in promiscuous mode. A message received on one side is sent on the other with its RadioHead headers (to, from, id, flags) copied across. LoraGround also forwards bytes from the TCP client to the serial port and copies serial messages to the client.

## Repository layout

| Path | Contains |
| --- | --- |
| `LoraAir/` | Air unit firmware: `platformio.ini`, `src/main.cpp` |
| `LoraGround/` | Ground unit firmware with the Wi-Fi TCP server: `platformio.ini`, `src/main.cpp` |
| `LICENSE` | MIT licence |

## License

MIT. See [LICENSE](LICENSE).
