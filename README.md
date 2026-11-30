# ESP32-S3 Alarm Clock

I wanted to make my little sister an alarm clock that she wouldn’t mind having on her nightstand. The project includes a custom ESP32-S3 PCB and enclosure, an ILI9341 screen, three buttons for the alarm menu, and a browser tool for changing the display preset over USB.

![Front render of the enclosure](images/Case%20Front.png)

## What the firmware does

The clock renders its own display, lets you set the alarm hour, minute and days with the Menu/Up/Down buttons, and saves the alarm and display preset in LittleFS. At the scheduled time the current code sets a visual indication and logs the trigger. The PCB design includes a buzzer stage, but the checked-in alarm code does not drive it.

The clock keeps time in software. It initializes from the firmware build time and can accept a time-setting packet over USB serial. There is no implemented radio or NTP synchronization in the current firmware. The web UI sends display presets; it does not currently send time-setting packets or flash firmware.

## Build and customize

Install PlatformIO, plug in with a USB data cable and run:

```bash
cd firmware
pio run
pio run -t upload
pio device monitor
```

The [PlatformIO configuration](firmware/platformio.ini) uses the Arduino framework and ESP32-S3 DevKitC-1 target. Close the serial monitor before opening the same device in your browser. To preview and send a preset, run this separately from the repository root:

```bash
cd web
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000) in desktop Chrome or Edge with Web Serial. Choose the layout, theme and clock style, connect the device, then apply the preset. The browser sends a packet at 115200 baud; the firmware checks its CRC and saves valid presets. Watch the device log when checking that a change took effect. [Wire format](protocol/format.md)

## Board and enclosure

The board design uses an ESP32-S3-WROOM-1, ILI9341 SPI TFT and an IP5306 charging/boost stage for a single Li-ion cell. USB-C carries power and data, with USBLC6-2SC6 ESD protection. The TLV75533 supplies 3.3 V logic. A 2N3904 and 1N4148 make up the buzzer driver on the schematic.

| Connection | Pins |
| --- | --- |
| ILI9341 | SCK 12, MOSI 11, MISO 13, CS 10, DC 9, RST 14 |
| Buttons | Menu 1, Up 2, Down 5; Boot 0, Reset EN |
| USB data | D− 19, D+ 20 |
| Buzzer circuit | GPIO 4 on the hardware design |

- [KiCad source](PCB/) · [Gerber archive](hardware/gerbers.zip) · [Parts list](BOM/bom.csv)
- [Case CAD and print files](cad/) · [Side](images/Case%20side.png) · [Back](images/Case%20Back.png)
- [PCB render](images/PCB%20renderd.png) · [Routing](images/PCB%20routed.png) · [Schematic](images/pcb%20schematic.jpg)
- [Build journal](ESP32%20alarm%20clock%20journal.md)

The repo contains two PCB layout copies with differing files. Check the board revision against the Gerbers and schematic before ordering anything; the renders are design documentation, not a production or battery-runtime validation.

I used AI assistance for parts of the browser app and serial communication. [MIT license](LICENSE)
