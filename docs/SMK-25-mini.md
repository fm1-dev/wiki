---
title: "SMK-25 mini"
parent: Hardware
nav_order: 9.5
---

# SMK-25 mini

M-VAVE's SMK-25 mini is a small battery-powered 25-key BLE MIDI keyboard, and a natural partner for the FM-1:
FM1 Open V14 has connected to an SMK-25 as BLE host ([Bluetooth and WiFi](Bluetooth-and-WiFi.md)). Unlike the
[SMK-37](SMK-37.md), it does not share the FM-1's chip.

## The chip

u/SleepersTide opened one and found a JieLi chip marked `BP26808-66C4` (r/MVaveFM1, 2026-12-08). **[HW]**

According to u/Nukkebeer in the same thread, it is an older AC69xx part of JieLi's BR25 generation: 32 pins against
the FM-1's 48, one core at 120 MHz (the FM-1 has two) and 4 Mbit of NOR flash. Custom firmware is possible in
principle, but nothing written for the FM-1 or the SMK-37 runs on it, and the AC79 toolchain doesn't apply. For
dumping its flash they suggest kagaimiq's [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool), as it handles
BR25 chips. No one is known to have dumped it yet. **[?]**

## Opening it

From the same post: only the screws around the edge hold the case; the eight around the recessed rectangles hold the
keys to the base. The battery is stuck to the board with adhesive foam that has to be cut carefully. **[HW]**

## Open questions

- Does the SMK-25 II use an AC79, like the SMK-37? Asked by u/Joatboy in the thread, not yet answered.
- Nobody has dumped the stock firmware yet.

SMK keyboards have their own subreddit, r/MvaveSmk.

## Sources

- r/MVaveFM1, "SMK-25 mini teardown" (u/SleepersTide, 2026-12-08), with replies by u/Nukkebeer and u/Joatboy.

---

Unofficial community wiki. Not affiliated with M-VAVE or JieLi. Text under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); code excerpts keep their own licences ([License](License.md)). Facts are tagged **[HW] [SDK] [RE] [CODE] [?]**: see [Home](Home.md). Found an error? See [Contributing](Contributing.md). [Home](Home.md)
