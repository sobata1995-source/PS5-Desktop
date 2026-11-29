# PS5 Desktop 0.4.2 for Windows

## Buy direct from the official store

For the package supplied by me and direct purchase support, buy from [my official Payhip store](https://payhip.com/b/vzlrX) — **€24.99, one-time purchase**.

Avoid unverified sellers and download links. I cannot verify third-party copies, guarantee their contents, or refund payments made to other sellers. If you are scammed by a third party, I cannot recover that payment; contact the seller or your payment provider.

Buying through the official store gives you the package I supply, a purchase receipt and a direct support contact: **sobata1995@gmail.com**. I respond **within 8 hours**. If you are unsure whether an offer is mine, email me before paying.

This recommendation does not restrict any rights granted by the software's open-source licenses.

## Buy the ready-to-run Windows ZIP — €24.99

**[BUY PS5 DESKTOP — €24.99, ONE-TIME PURCHASE](https://payhip.com/b/vzlrX)**

The complete portable Windows package is delivered through Payhip after purchase. Extract the entire ZIP and launch `PS5-Desktop.exe` from its folder. Keep the included DLLs and subfolders alongside it; the EXE cannot run by itself.

**The ready-to-run application is supplied through Payhip after purchase.** The attachments below are the three free demo videos. GitHub automatically adds “Source code (zip/tar.gz)” links, but those contain this documentation repository only: no application EXE, DLL runtime or application source archive. Matching application source is delivered to buyers with the paid package under AGPL-3.0.

## Watch the two original recordings

The original videos are attached below, unchanged. You can also watch them online:

- [Watch Demo 1 — PS5 home and game launch](https://youtu.be/ZTVmwuBg1pI)
- [Watch Demo 2 — PC controls and FC 26 menus](https://youtu.be/q_g6f8tSky4)

1. **IMG_7643.mp4** — approximately 75 seconds showing the PS5 home screen, the PC setup and a game launch.
2. **IMG_7644.mp4** — approximately 74 seconds showing desktop mouse/keyboard use, game selection and EA Sports FC 26 startup/menus.

These recordings show the user's setup. They are not GTA VI gameplay, a universal compatibility test or a measured latency comparison.

## What the application does

PS5 Desktop streams your own PS5 to your Windows PC on the same home network. It adds an English pairing flow, preset mouse/keyboard controls, an on-screen button reference and direct clicks on recognized tiles in the standard PS5 home row.

- Saved pairing: choose Play on subsequent sessions.
- F10 Menu mode: visible pointer and home-row tile selection.
- F8 Game mode: mouse aiming and keyboard movement, with pointer and guide hidden.
- F1: show help when needed.
- F6/F7: lower/higher mouse sensitivity, saved automatically.
- Esc or Alt+Tab: release input capture.

## Shooters, GTA VI and responsiveness

Preset movement, camera/aim and trigger controls provide a mouse-and-keyboard layout for controller-based games, including shooters. Mouse input emulates a controller stick; it is not native PC mouse input and each game's aiming behaviour still applies.

Designed for responsive play on your home network. Use Ethernet for the lowest latency your setup can achieve. Delay depends on the network, PC, video settings and game. No zero-delay or fixed-millisecond claim is made.

**GTA VI compatibility is not yet tested or confirmed.** This release does not include a GTA VI-specific profile or promise support for that title.

## What you need

Your own PS5, games and PlayStation account; a Windows x64 PC; mouse and keyboard; and a shared home network. Turn on the PS5 during initial setup. Ethernet is recommended. This is not an emulator or cloud gaming service, and no console or games are included.

## First-time setup — step by step

1. Purchase and download **PS5-Desktop-0.4.2-Windows.zip** from [Payhip](https://payhip.com/b/vzlrX).
2. In Windows File Explorer, right-click the ZIP and choose **Extract All**. Open the extracted folder and run **PS5-Desktop.exe**. Do not move only the EXE or run it from inside the ZIP.
3. On PS5, open **Settings → System → Remote Play → Enable Remote Play**.
4. In the application, choose **Connect PS5** beside the detected console, then **Sign in to PlayStation**.
5. Sign in in the browser with the same account used on the PS5. Copy the complete redirect address into the app and choose **Confirm account**. Keep that address private.
6. On PS5, open **Settings → System → Remote Play → Link Device**. Enter the current 8-digit code in the app and select **Save my PS5**.
7. Choose **Go to my PS5**, then **Play** beside the saved console. Wait for the PS5 picture to appear.
8. Press **F10** for Menu mode. On the standard home row, point at a visible game tile and click once. Allow a moment for the app to move and verify the selection. Use arrows and Enter in other menus.
9. Press **F8** for Game mode. The cursor and guide disappear. Use WASD and mouse controls; F1 shows help and F6/F7 change sensitivity.
10. Press **Esc** to release the mouse, **F9** for the PS button, **F11** for full screen or **F10** to return to Menu mode.
11. Next time, open the app and choose **Play**. Pairing remains saved for the same Windows user.

## Main controls

| Control | Menu mode (F10) | Game mode (F8) |
| --- | --- | --- |
| Mouse | Visible pointer | Right stick / camera |
| Left mouse | Select recognized home tile | R2 |
| Right mouse | Circle / back | L2 |
| WASD | Navigate | Left stick / movement |
| Enter | Cross / confirm | Options |
| Space | Cross / confirm | Cross |
| Tab | Options | Touchpad click |
| Arrows | D-pad | D-pad |
| F1 | Expand/collapse help | Show/hide help |

Game mode also maps C = Circle, R = Square, E = Triangle, Q/F = L1/R1, Shift = L3 and V/middle mouse = R3. The game determines the action assigned to each controller button. See [CONTROLS.txt](https://github.com/sobata1995-source/PS5-Desktop/blob/main/CONTROLS.txt) and [START-HERE.txt](https://github.com/sobata1995-source/PS5-Desktop/blob/main/START-HERE.txt).

## Limits and troubleshooting

- This is an early release; a live home-row selection was verified on one PS5.
- Direct clicks support recognized tiles on the standard home row in Fit or Stretch mode. Other menus and the library grid use keyboard/wheel navigation. Zoom is unsupported for tile clicks.
- Menu/Game switching is manual; arbitrary in-game menus are not automatically detected.
- A missing `libwinpthread-1.dll` message means the full runtime is not available beside the EXE. Extract the complete Windows ZIP and keep its files together.
- No console found: check power, the shared home network, Remote Play and private-network firewall access.
- Pairing failed: use the same PlayStation account and a fresh Link Device code.
- Mouse not responding: focus the streaming window and press F8 or F10.
- This release guide covers same-home-network use; universal game, layout and console compatibility is not guaranteed.

## Support

Email **sobata1995@gmail.com**. **Response within 8 hours.** Include your app version, Windows version, exact error and the step where it happened. Never send passwords, sign-in redirect addresses or pairing codes.

## Source and licenses

Unofficial software based on [chiaki-ng](https://github.com/chiaki-ng/chiaki-ng), upstream commit `43728af2e639fecb8a7af1cd68c29820a40de973`. Not affiliated with or endorsed by Sony or Rockstar Games.

The application is distributed under AGPL-3.0; dependencies retain their respective licenses. Matching application source, submodule sources and build instructions are supplied to buyers in **PS5-Desktop-0.4.2-source.zip** through Payhip. Buying the prepared Windows package does not remove the rights granted by its open-source licenses.


### Demo 3 — Cyberpunk 2077 on the PC screen

[Watch Demo 3 on YouTube](https://youtu.be/K8OpQrj5crk) · [Download the original IMG_7647.mp4](https://github.com/sobata1995-source/PS5-Desktop/releases/download/v0.4.2/IMG_7647.mp4)

An original, unedited 33-second recording of the desk setup with Cyberpunk 2077 visible on the PC screen. This filmed demonstration is not a measured latency benchmark.
