# Charlie's sunset dimmer: CYD touchscreen design

Design notes as of 2026-12-16. No code yet.

## Goal

A standalone touchscreen that gives Charlie, a B&G macaw, a gradual sunset at bedtime and a gradual sunrise in the morning, with no hub, Alexa or Home Assistant involved.

- A CYD (ESP32 touchscreen board) controls an Avatto Wi-Fi dimmer directly over the home network.
- Every fade starts when the owner taps a button. There are no schedules and no clock, because bedtime and wake-up move with the owner's day.
- Longer term, other parrot owners may want one, so the design avoids anything that needs a Tuya developer account.

## Hardware and connection

The CYD talks to the dimmer over the local network using Tuya's local protocol, so day-to-day control needs no internet and no cloud.

| Item | Detail |
| --- | --- |
| Controller | CYD board, 320 x 240 landscape touchscreen |
| Dimmer (prototype) | Avatto Wi-Fi dimmer, already paired to the Tuya app and Alexa |
| Control path | Local LAN, using the dimmer's device ID, local key, IP address and protocol version |
| Discovery | The CYD listens for the dimmer's network broadcast, so the IP and protocol version are found automatically |
| One-off step | The local key exists only in Tuya's cloud. The CYD fetches it once during setup, saves it and forgets the Tuya details |
| Re-pairing | If the dimmer is re-paired in the Tuya app its key changes, and setup must be run again |

For a version other owners can use, the dimmer should not depend on Tuya at all. Options are a dimmer pre-flashed with open firmware (ESPHome or Tasmota) sold as a bundle, or an off-the-shelf dimmer with a plain local interface and no account, such as a Shelly. The firmware is built so the dimmer type can be swapped. Selling mains-voltage modules would need electrical safety approval (RCM in Australia).

## Screens

The interface has three main pages, a fade-progress screen and a first-time setup flow. The bottom bar is Home, Manual and Setup.

| Screen | What it does |
| --- | --- |
| Home | Four large buttons: On (max), Off (min), Fade in and Fade out. Each shows its current setting underneath. A tap runs it. Holding a button for about half a second opens that button's own settings. |
| Button settings (hold) | On: level. Off: switch the light fully off, or drop to a minimum level. Fade in and Fade out: From, To and Over (minutes). From can be "Now" or a fixed level. To can be any level, and 0% means off. From and To are not forced into order. |
| Manual | A large percentage readout, a wide slider and -5, -1, +1, +5 buttons for fine adjustment. |
| Fade progress | Replaces the page while a fade runs. Shows the current level, the start and end of the fade, minutes left and a progress bar, with Pause or Resume and Stop. Pause holds the light where it is. Stop cancels the fade and leaves the light at its current level. |
| Setup | Screen dimming (on or off, dim level defaulting to 20%, delay before dimming), colour theme, and the dimmer's device and Wi-Fi details. |
| Colour theme | Six palettes: Amber, Ocean, Forest, Rose, Night red and Light. The choice is remembered. |

### First-time setup

All typing happens on the owner's phone, so the touchscreen keyboard is never used.

1. The CYD shows a "Dimmer-Setup" Wi-Fi network. The owner joins it on a phone and picks the home Wi-Fi.
2. The CYD joins the home network and scans for the dimmer.
3. The owner confirms the dimmer found (ID ending, IP and protocol version).
4. The owner opens a page on the CYD from the phone and enters the Tuya details once. The CYD fetches and saves the local key, then forgets the Tuya details.
5. A "Blink light" test confirms control, then Finish.

The screen stays at normal brightness during a fade and only dims after the fade has finished.

## Fade behaviour

Every fade looks like it changes at a steady rate. The light follows an even-looking (gamma-corrected, 2.2) path rather than a straight line in percent, because a straight line seems to drift while bright and then race at the dim end.

- From and To are ordinary brightness percentages. Only the path between them is curved, and there is no option to turn the curve off.
- Updates are small and frequent over the local connection, so a long fade stays smooth.
- The dimmer cannot hold less than about 1%, so the fade spends its time on levels the dimmer can actually show. A fade that ends at 0% reaches the minimum and then switches the light off.
- If the light's reported level differs from what the CYD last set, for example a change made elsewhere, the fade stops.
- The same fade started from the touchscreen or from Alexa should look identical.

## Decisions made and what is left out

| Decision | Choice |
| --- | --- |
| Control | Tap-to-start only: no schedules, no set times, no "start in" timers |
| Clock | None needed, so no time zone setting and no time sync |
| Connection | Local network, no hub, Alexa or Home Assistant |
| Presets | Four: On (max), Off (min), Fade in, Fade out, each with its own hold settings |
| Manual control | Its own page, separate from the presets |
| Fade curve | Always the even-looking curve, with no linear option |
| Fade range | From and To are flexible, with no forced order |
| Screen dimming | On by default, dimming to 20%, with the on/off, level and delay set in Setup |
| Colours | Six selectable palettes in Setup |
| Shareable version | Must not require a Tuya developer account, so it uses a different dimmer |

## Open questions and next steps

- [ ] Should Off default to switching the light fully off, or to the minimum level?
- [ ] Should tapping any button during a fade cancel it, or should it ask first?
- [ ] Check the dimmer's protocol version (3.3, 3.4 or 3.5), since 3.4 and 3.5 need more work in the firmware.
- [ ] Get the device ID and local key from the existing Tuya developer project, using the Query Device Details page or the TinyTuya wizard.
- [ ] Test the bulb at its lowest levels for flicker before relying on a slow fade out.
- [ ] Decide what happens after a power cut: stay off, or return to the last level.
- [ ] For a shareable version, choose a dimmer that needs no Tuya account (pre-flashed bundle or a Shelly-type dimmer) and check the electrical approval rules.
- [ ] Optionally add custom colour palettes beyond the first six.
