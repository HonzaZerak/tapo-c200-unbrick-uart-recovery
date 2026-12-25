# Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery (only IR LEDs light up)

Your **TP-Link Tapo C200 (hardware v1)** does nothing after power-on – no sound, no app connection,
**only the IR LEDs glow** – and a reset does not help? It is very likely not dead: the boot loader found a broken
firmware and started a **hidden recovery mode**. This guide shows how to **see** that (UART console) and how to
**reflash the official firmware** through the hidden Ethernet connector **J33 "ETH"** – no special programmer,
no chip desoldering. My own camera was fixed exactly this way and runs normally again.

> ☕ **Saved your camera? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

![What happens inside a bricked C200](docs/flow.png)

## Symptoms
* After power-on only the IR LEDs light up, no start-up sound
* The camera never shows up in the Tapo app, the reset button does nothing
* Often after an interrupted firmware update or a power cut during an update

## What you need
* **Tapo C200 hardware v1** (label on the bottom: "C200 … Ver 1.x"; Realtek **RTS3903** SoC, 8 MB SPI flash)
* **Raspberry Pi** (any model with a GPIO header) **or a 3.3 V USB-UART adapter** (CP2102, CH340, FT232 at 3.3 V)
* 3 thin wires (solder to the test pads, or hold them with pogo pins / test clips)
* An **old UTP patch cable** – cut one end, 2 pairs are used
* A **laptop/PC with an RJ45 port** (or a USB-Ethernet adapter)
* Small Torx/Phillips screwdriver to open the camera, a soldering iron is handy
* The **official TP-Link firmware for C200 v1** – see [Firmware](#firmware)

## Step 0 – open the camera
Unplug the camera, open the housing and take out the main board carefully – the pan/tilt motor cables are
short, do not tear the motor connectors. **Do not power it from anything except its own USB adapter.**

## Step 1 – UART console (see why it does not boot)
![UART wiring](docs/uart.png)

| Camera pad | Raspberry Pi | USB-UART adapter |
|---|---|---|
| **TP9** – TX | pin 10 – GPIO15 (RXD) | RXD |
| **TP10** – RX | pin 8 – GPIO14 (TXD) | TXD |
| **TP11** – GND | pin 6 – GND | GND |
| TP8 – VCC | **do not connect** | **do not connect** |

The pads are labelled right on the board – the silkscreen **TX / RX / GND / VCC** belongs to **TP9 / TP10 / TP11 / TP8**:

![UART pads TP9–TP11 with silkscreen labels](docs/uart-pads.jpg)
*(On my board the "Motor H" connector next to the labels got torn off – it is not needed for the repair.)*

![Where to solder – UART pads and J33](docs/board-wiring.png)
*Where to solder: thin wires to TP9, TP10, TP11 and to the 4 pins of J33; the camera stays powered through its
original cable in J32 "PWR".*

**Raspberry Pi set-up** (Raspberry Pi OS):
```bash
# enable the UART on GPIO14/15 and free it from the Linux console
sudo raspi-config        # Interface Options → Serial Port → login shell: No, serial hardware: Yes
# (Pi 5: add  dtparam=uart0=on  to /boot/firmware/config.txt)
sudo reboot
sudo apt install screen
screen /dev/ttyAMA0 57600       # Pi 5 / Pi 4: ttyAMA0, older Pi: /dev/serial0
```
> ⚠️ The console runs at **57600 baud**, not the usual 115200 – with 115200 you only see garbage.

Power the camera. A bricked camera prints something like:
```
U-Boot 2014 ...
verifying kernel and romfs partition... failed
Firmware check failed! Enter recovery mode
```
That is the good news – the camera now runs a small **DHCP + web server on 192.168.0.10**, but on an Ethernet port
it does not have on the outside. That's step 2.

**Optional – U-Boot prompt:** type `slp` (fast, repeatedly) while `Autobooting…` is shown → prompt `rlxboot#`.
This U-Boot has **no** `loady`/`loadb`, so a firmware cannot be sent over the serial line – the network
recovery below is the way. You do not need the prompt for the fix.

## Step 2 – hidden Ethernet on J33 + recovery web page
![Ethernet wiring](docs/ethernet.png)

1. Find **J33 "ETH"** on the main board – a small white **4-pin connector** (Ethernet TX+ TX− RX+ RX−), there is
   no RJ45 socket on the camera.
2. Solder 4 short wires to the J33 pins and join them to the **orange pair** and the **green pair** of a cut UTP
   patch cable (keep the RJ45 plug on the other end). Keep the wires short and the pairs twisted.

3. Plug the RJ45 **directly into the laptop** – **not** into your router/switch (the camera runs its own DHCP server).
4. Set the laptop network card to **manual IP 192.168.0.2**, mask **255.255.255.0**, no gateway. Turn Wi-Fi off.
   A **USB-Ethernet adapter** works fine (I used one, link 100 Mbit). Even if the laptop gets some address
   automatically, set the manual one – the recovery page is only reachable from 192.168.0.x.
5. Power the camera (it goes to recovery mode again) and open **http://192.168.0.10** in the browser.
6. Upload the firmware `.bin` file and wait. **Do not unplug anything** until the camera reboots.

   ![Recovery page uploading the firmware](docs/recovery-page.jpg)

   The page is in Chinese: 软件升级 = *software upgrade*, 正在升级… 18% = *upgrading… 18 %*,
   请勿拔掉电源 = *do not unplug the power*. (模块版本 1.1.0 = version of the recovery module.)
7. The camera starts normally (start-up sound) → reset it and add it again in the Tapo app.

> No link LED on the laptop? Swap the two pairs, or the two wires within a pair. Most laptops have auto-MDIX.

> My experience: the first upload failed with a short Chinese message (升级失败 = "upgrade failed");
> **the second attempt went through**. Just try again.

## Firmware
* Use the **full official firmware image for C200 v1**, e.g. `Tapo_C200v1_en_1.1.16_Build_211209`. I used 1.1.16,
  downloaded from TP-Link's own download server (`download.tplinkcloud.com`). The firmware is TP-Link
  software – it is **not** included in this repository. Only use files from tp-link.com / tplinkcloud.com.
* ⚠️ **Do NOT flash the newer "up_boot-signed" packages (e.g. 1.3.6) through the recovery page** – they also
  replace the boot loader and a failure there can brick the camera for good. Flash 1.1.16 first, then let the
  Tapo app update the camera normally.
* Official support page: [tp-link.com – Tapo C200 v1](https://www.tp-link.com/en/support/download/tapo-c200/v1/)

## Troubleshooting
* **Only garbage on the console** – wrong baud rate (use 57600) or TX/RX swapped.
* **Nothing on the console** – check GND; on the Pi the serial login console must be off and the UART enabled.
* **No page at 192.168.0.10** – no link: check the wires on J33 and the two pairs; laptop IP must be 192.168.0.x; try another browser
  or a private window.
* **Upload "failed"** – try again (it worked for me the second time); make sure it is the C200 **v1** image.
* **Hardware v2/v3 and newer** use different chips – this guide is only verified on **v1**.

## ⚠️ Safety & disclaimer
* Opening the camera voids the warranty. Work only with the camera unplugged while soldering.
* Use **3.3 V** logic only; never connect TP8 (VCC) to anything.
* **You do this at your own risk.** Not affiliated with TP-Link. "Tapo" and "TP-Link" are trademarks of their
  owner, used only to describe compatibility.

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
