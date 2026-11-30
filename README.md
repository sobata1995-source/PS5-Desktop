# PS5 Desktop

Stream your own PS5 to your Windows PC on the same home network, with preset mouse and keyboard controls.

## Launch promotion — first 100 purchases per store

| Official store | Launch price | How to get it | Separate limit |
| --- | --- | --- | --- |
| [Payhip](https://payhip.com/b/vzlrX?utm_source=github&utm_medium=readme&utm_campaign=first100) | **€4.99 total, including applicable sales tax/VAT** | Enter **FIRST100** at checkout and click **Apply** | First 100 paid purchases using the code |
| [Gumroad](https://sobata.gumroad.com/l/ps5-desktop) | **€4.99 before applicable sales tax/VAT** | **FIRST100** applies automatically while available | First 100 paid purchases using the code |

**100 on Payhip + 100 on Gumroad = up to 200 promotional purchases in total.** Each store has its own counter; each code stops after 100 uses. Gumroad adds local tax at checkout, so its final total varies by location and currency.

After the promotion, regular pricing applies: **Payhip €24.99 total including applicable tax**; **Gumroad €20.83 before applicable tax**. One-time purchase. No app subscription.

PS5 Desktop is an unofficial Windows client based on [chiaki-ng](https://github.com/chiaki-ng/chiaki-ng). Version 0.4.2 is an early release.

## Buy direct from the official stores

For the package supplied by me and direct purchase support, use [Payhip](https://payhip.com/b/vzlrX?utm_source=github&utm_medium=readme&utm_campaign=first100) or [Gumroad](https://sobata.gumroad.com/l/ps5-desktop). The prices, tax treatment and separate promotion limits are shown above.

Avoid unverified sellers and download links. I cannot verify third-party copies, guarantee their contents, or refund payments made to other sellers. If you are scammed by a third party, I cannot recover that payment; contact the seller or your payment provider.

Buying through either official store gives you the package I supply, a purchase receipt and a direct support contact: **sobata1995@gmail.com**. I respond **within 8 hours**. If you are unsure whether an offer is mine, email me before paying.

This recommendation does not restrict any rights granted by the software's open-source licenses.

## Features

- English console discovery and pairing flow, with saved pairing.
- Preset mouse and keyboard mappings; no manual button mapping required.
- Visible pointer and clicks on recognized game tiles in the standard PS5 home row.
- Game mode with the cursor and control guide hidden; press F1 for help.
- Adjustable mouse sensitivity with F6/F7.
- Portable Windows x64 package with startup instructions and a full control reference.

**This GitHub repository contains documentation and demo links. The application ZIP is delivered through your chosen official store after purchase. GitHub’s automatic source downloads contain these documentation files only.**

## Watch the original demo videos

The original recordings are attached to [Release v0.4.2](https://github.com/sobata1995-source/PS5-Desktop/releases/tag/v0.4.2):

- [Demo 1 — PS5 home navigation and game launch (IMG_7643.mp4)](https://github.com/sobata1995-source/PS5-Desktop/releases/download/v0.4.2/IMG_7643.mp4)
- [Demo 2 — PC desk controls and EA Sports FC 26 menus (IMG_7644.mp4)](https://github.com/sobata1995-source/PS5-Desktop/releases/download/v0.4.2/IMG_7644.mp4)

[Watch Demo 1 on YouTube](https://youtu.be/ZTVmwuBg1pI) · [Watch Demo 2 on YouTube](https://youtu.be/q_g6f8tSky4)

These are the original, unedited recordings. They demonstrate the recorded setup; they are not GTA VI footage or a measured latency benchmark.

## Shooters, GTA VI and latency

Preset movement, camera/aim and trigger mappings offer a familiar mouse-and-keyboard layout for controller-based games, including shooters. Mouse movement emulates the right controller stick, so acceleration, dead zones and aim feel depend on the game.

Designed for responsive play on your home network. Use Ethernet for the lowest latency your setup can achieve. Actual delay also depends on the PC, network, video settings and game; no zero-latency or fixed-millisecond promise is made.

**GTA VI compatibility has not been tested or confirmed.** No GTA VI-specific profile or compatibility guarantee is included. Check the demonstrated controls and supported setup before purchasing for a particular game.

## Requirements

Your own PS5, games, PlayStation account, Windows x64 PC, mouse and keyboard. The PC and PS5 must share a home network. Turn on the console for initial setup. Ethernet is recommended.

This is not a PS5 emulator or a cloud gaming subscription. No console or games are included.

## First launch

1. Download `PS5-Desktop-0.4.2-Windows.zip` from your purchase page.
2. Right-click the ZIP in File Explorer and choose **Extract All**. Open the extracted folder and run `PS5-Desktop.exe`.
3. **Keep every included DLL and folder beside the EXE. The EXE cannot run alone.** A missing `libwinpthread-1.dll` message means the full runtime is not available beside the executable; extract the complete Windows ZIP again.
4. On your PS5, open **Settings → System → Remote Play → Enable Remote Play**.
5. In the app, choose **Connect PS5**, then **Sign in to PlayStation**. Use the same account as on the console.
6. Copy the full browser redirect address into the app and choose **Confirm account**. Keep the redirect address private.
7. On PS5, open **Settings → System → Remote Play → Link Device**. Enter the current 8-digit code in the app and choose **Save my PS5**.
8. Choose **Go to my PS5**, then **Play** beside the saved console.
9. Press **F10** for Menu mode or **F8** for Game mode. Pairing is saved for the same Windows user; next time, just choose **Play**.

The separate source ZIP is for developers and is not required to run the ready-to-use package. See `START-HERE.txt` for the detailed guide and troubleshooting.

## Controls

| Key | Action |
| --- | --- |
| F10 | Menu mode, with visible pointer |
| F8 | Game mode, with pointer and guide hidden |
| F1 | Game: show/hide guide; Menu: expand/collapse guide |
| Esc | Release input capture |
| F6 / F7 | Decrease / increase mouse sensitivity |
| F9 | PS button |
| F11 | Full screen |
| Ctrl+O | Application menu |

In Menu mode, click once in the centre of a recognized home-row game tile and allow a moment for navigation and artwork verification. Wheel up/down moves left/right; Shift + wheel moves up/down. Arrows or WASD navigate, Enter/Space confirms, and right-click/Backspace/C goes back. Tab sends Options.

In Game mode, WASD sends the left stick and the mouse sends the right stick. Left/right mouse sends R2/L2. Space = Cross, C = Circle, R = Square, E = Triangle, Q/F = L1/R1, Shift = L3, V/middle mouse = R3, Enter = Options, and Tab = touchpad click. Arrow keys send the D-pad.

## Scope

Modes are switched manually with F8/F10. Direct clicks work only for recognized tiles in the standard PS5 home row, using Fit or Stretch video mode. Use arrows and Enter in other menus, including in-game menus and the library grid. Mouse aiming emulates controller stick input and its feel depends on the game.

A home-row click was verified on one PS5. Compatibility across all games, consoles and layouts is not guaranteed. This release guide covers use on the same home network.

## Support

Email **sobata1995@gmail.com**. Response time: **within 8 hours**.

Include the app version, Windows version, exact error and the step where it happened. Never send passwords, sign-in redirect addresses or pairing codes.

## Source and license

Based on chiaki-ng, upstream commit `43728af2e639fecb8a7af1cd68c29820a40de973`. Distributed under AGPL-3.0; dependencies retain their respective licenses. Matching application source is included as `PS5-Desktop-0.4.2-source.zip` with the paid package, alongside license notices. See its `PS5-DESKTOP-BUILD.txt` for build instructions.

The price covers the prepared downloadable package. Purchasing it does not remove the rights granted by its open-source licenses.

Unofficial software. Not affiliated with or endorsed by Sony.


### Demo 3 — Cyberpunk 2077 on the PC screen

[Watch Demo 3 on YouTube](https://youtu.be/K8OpQrj5crk) · [Download the original IMG_7647.mp4](https://github.com/sobata1995-source/PS5-Desktop/releases/download/v0.4.2/IMG_7647.mp4)

An original, unedited 33-second recording of the desk setup with Cyberpunk 2077 visible on the PC screen. This filmed demonstration is not a measured latency benchmark.
