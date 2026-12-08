---
title: "SMK-25 mini"
parent: Hardware
nav_order: 9.5
---

# SMK-25 mini

M-VAVE's SMK-25 mini is a small battery-powered 25-key BLE MIDI keyboard, and a natural partner for the FM-1:
FM1 Open V14 has connected to an SMK-25 as BLE host ([Bluetooth and WiFi](Bluetooth-and-WiFi.md)). Unlike the
[SMK-37](SMK-37.md), it does not share the FM-1's chip.

Photos by grystalith (u/SleepersTide), from their teardown post on r/MVaveFM1, 2026-12-08, released under
[CC0](https://creativecommons.org/publicdomain/zero/1.0/); borders trimmed and labels added here.

## Opening it

![Underside of the SMK-25 mini: the label, two recessed rectangles, screws around the edge and around the rectangles](img/smk25/smk25-underside.jpg)

*The underside. Only the screws around the edge hold the case; the eight around the two recessed rectangles hold the
keys to the base.* **[HW]**

![The case opened: the board and battery in the left end, a ribbon cable to the keybed](img/smk25/smk25-open.jpg)

*Opened. The board sits in the left end, with the battery under it and a flat ribbon cable to the keybed. The battery
is stuck to the board with adhesive foam that has to be cut carefully.* **[HW]**

## The board

The board is marked `SMK25 MINI MB V09`. **[HW]**

![Back of the board, labelled: J5 USB-C, U5, the NTC battery connector, J3 keybed FFC connector, U7 74HC595, U9 the JieLi SoC, X1 24 MHz crystal, PCB antenna](img/smk25/smk25-back-labelled.jpg)

*Back of the board. [Unlabelled photo](img/smk25/smk25-back.jpg).*

From the photo **[HW]**:

- **U9**, the JieLi chip, near the bottom edge, with a 24 MHz crystal (X1) beside it and a PCB trace antenna below.
  Unlike the FM-1's AC791N, which has a wire antenna, the radio feeds a copper pattern on the board.
- **U7**, a 74HC595 shift register (`74HC595D`), and diodes along both edges: probably the key scanning, through the
  ribbon cable on J3. **[?]**
- **U5**, an 8-pin chip next to a 0.1 Ω resistor (`R100`) by the USB-C port and the 3-wire battery connector marked
  NTC: probably the battery charger, as U12 is on the FM-1. Its marking can't be read in the photo. **[?]**
- A 3.5 mm jack and a slide switch on the side, and ten through-hole pads in two rows between them and J3.

![Front of the board: the encoder, a 3-digit LED display, nine button contacts each with an LED, and the board name](img/smk25/smk25-front.jpg)

*Front of the board: the encoder (E1), a 3-digit 7-segment display, and nine contacts for the rubber buttons, each
with an LED.* **[HW]**

## The chip

![Close-up of U9: a 32-pin JieLi chip marked BP26808-66C4, with the 24.000 MHz crystal beside it](img/smk25/smk25-mcu.jpg)

*U9, marked with JieLi's logo and `BP26808-66C4`: 32 pins with legs, eight per side, so a QFP-32.* **[HW]**

According to u/Nukkebeer in the same thread, it is an older AC69xx part of JieLi's BR25 generation: 32 pins against
the FM-1's 48, one core at 120 MHz (the FM-1 has two) and 4 Mbit of NOR flash. Custom firmware is possible in
principle, but nothing written for the FM-1 or the SMK-37 runs on it, and the AC79 toolchain doesn't apply. For
dumping its flash they suggest kagaimiq's [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool), as it handles
BR25 chips. No one is known to have dumped it yet. **[?]**

## Open questions

- Does the SMK-25 II use an AC79, like the SMK-37? Asked by u/Joatboy in the thread, not yet answered.
- Nobody has dumped the stock firmware yet.

SMK keyboards have their own subreddit, r/MvaveSmk.

## Sources

- r/MVaveFM1, "SMK-25 mini teardown" (u/SleepersTide, 2026-12-08), with replies by u/Nukkebeer and u/Joatboy.
- Photos: grystalith (u/SleepersTide), CC0, permission given in a Reddit chat on 2026-12-08.

---

Unofficial community wiki. Not affiliated with M-VAVE or JieLi. Text under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); code excerpts keep their own licences ([License](License.md)). Facts are tagged **[HW] [SDK] [RE] [CODE] [?]**: see [Home](Home.md). Found an error? See [Contributing](Contributing.md). [Home](Home.md)
