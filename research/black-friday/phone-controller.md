# Phone controller

Data: [`lists/black-friday-2026.yaml`](../../lists/black-friday-2026.yaml) → item `phone-controller`
Checked: 2026-11-29

## Need

One controller for travel that works with:
- OnePlus 15 (USB-C, ~161 mm): mostly PC games via GameNative, plus native Android games and console emulators.
- ASUS ROG Flow Z13 (300 mm wide, assumed model), possibly running Linux.

Emulation wants Hall/TMR sticks, analog triggers, back buttons for mapping. No clamp controller fits the Z13 (Kishi V3 Pro XL max 282 mm), so Z13 use is kickstand + wireless or cable.

## Options summary

| | G8+ Bluetooth | Kishi V3 | Backbone Pro | 8BitDo Ultimate Mobile |
|---|---|---|---|---|
| Price (Amazon) | $71.99 | $59.99 | $119.99 | $49.99 |
| Sticks / triggers | Hall / Hall | TMR / Hall | ALPS / Hall | Hall / Hall |
| Back buttons | 2 (+gyro, rumble) | 2 microswitch | 2 | 2 |
| Phone link | Bluetooth | Wired + passthrough | Wired + passthrough | Bluetooth |
| Z13 link | BT (DS4) or USB-C; dongle $24.99 | USB-C cable | BLE or USB-C | unconfirmed |
| Linux evidence | Shows as DS4 on PC (TechRadar); DS4 native in Linux | Razer vendor match in xpad; untested | Marketing claim (Steam Deck) only | none |

## Recommendation

**Buy:** GameSir G8+ Bluetooth, $63.99 at Best Buy (black; Amazon Fortnite Edition $71.99).
**Runner-up:** Razer Kishi V3, $59.99.
**Why:** G8+ is the only option with wireless Z13 support that a reviewer confirmed shows up as a standard PS4 pad on PC, which Linux and Steam handle natively. It has Hall sticks/triggers, back buttons and gyro. Kishi V3 wins on phone feel (TMR, wired, passthrough charging) but needs a cable on the Z13.

## Evidence

- TechRadar G8+ Bluetooth review: PC via USB-C or BT recognized as PS4 controller, fully mapped; "GameSir G8" mode needed Steam config, DS4 mode fixed it. 314 g, heaviest of G8 family; small stick movements sometimes felt lost (iOS context). https://www.techradar.com/gaming/gamesir-g8-plus-bluetooth-review
- GameSir FAQ: BT XInput restricted on PC, DS4 mode recommended; fits 120-215 mm. https://gamesir.com/pages/faq-questions-about-g8-plus
- GyroscopeGaming lists G8+ as supported on Linux/Steam Deck (no gyro); spec-derived, no latency tests. https://gyroscopegaming.com/controllers/gamesir-g8-plus.html
- Backbone FAQ: ALPS joysticks, Hall triggers, 1-yr warranty covers drift; BLE to PCs. https://backbone.com/pages/pro
- PCGH test (Nov 2026): Kishi V3 Pro best hardware; G8 Plus MFi ergonomics tiring; 8BitDo Ultimate Mobile great budget pick. https://www.pcgameshardware.de/Android-Smartphones-Hardware-274904/Specials/Mobile-Controller-Vergleich-Handy-Mobile-Gaming-Gamenative-Gamehub-1547214/2/
- Linux kernel xpad.c: no specific entries for these models; matches Razer, GameSir, 8BitDo by vendor (XInput class). https://github.com/torvalds/linux/blob/master/drivers/input/joystick/xpad.c
- Amazon owner reviews (Kishi V3): fits S22/S23 Ultra with case; slow passthrough; one bridge break.
- Slickdeals: no codes; Kishi V3 low $53 (Prime, Oct 2026).
- Not checked: Reddit (blocked). Ask Josh to paste threads.

## Notes

- Amazon Cyber Monday deals end Mon Nov 30, 11:59 PM PT (12:59 AM Tue Dec 1 Denver).
- Card: Amazon Prime Visa 5%.
- Amazon returns through Jan 31, 2027: test Linux on Z13 after travel.
- GameSir lineup is confusing: G8 Galileo and G8+ MFi are wired mobile-only; G8+ Bluetooth is the multi-platform one.
