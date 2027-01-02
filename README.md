# OCEAN Touch

Use an Android phone or tablet as a **Bluetooth mouse, trackpad and keyboard**. Touch sends standard Bluetooth HID input directly to a paired computer. No companion server, account, Wi-Fi or USB connection is needed.

[Download OCEAN Touch for Android](https://github.com/RRSlider/OCEAN-Touch/releases/latest/download/OCEAN-Touch.apk) · [Releases](https://github.com/RRSlider/OCEAN-Touch/releases)

## Set up

1. Use Android 12 or later with Bluetooth HID Device support. The computer must support classic Bluetooth input devices. Some Android builds omit the HID Device profile.
2. Install the signed APK, turn on Bluetooth and open Touch. Allow Nearby devices. Notifications show the connection state and provide a Stop action.
3. Choose **Devices → Pair a new computer → Make visible**. Select the phone in the computer’s Bluetooth settings. Verify the pairing numbers on both devices before confirming.
4. If already paired, choose the computer under **Devices**. Accept any Bluetooth input prompt on the computer. The status line shows the connected computer.
5. Try the pointer and keyboard in an empty text editor. On shared computers, disconnect when finished.

## Trackpad

| Gesture | Action |
|---|---|
| Slide one finger | Move the pointer |
| Tap or double-tap | Click or double-click |
| Hold, then move | Drag until you lift |
| Two-finger tap | Right click |
| Slide two fingers up or down | Scroll |
| Slide two fingers sideways | Horizontal scroll using Shift and the wheel |
| Pinch or spread two fingers | Zoom using Ctrl and the wheel |
| Three-finger tap | Middle click |
| Three-finger swipe left or right | Back or forward using Alt and an arrow key |

Choose **Gestures** to disable individual shortcuts, reverse scrolling or adjust pointer speed. Applications interpret modifier shortcuts differently. For example, horizontal scrolling may behave like vertical scrolling in some programs.

## Keyboard

Tap **Both** to keep a trackpad beside or above the keys. Tap a modifier such as Ctrl or Shift and then a key. Tap modifiers for a single keystroke or hold them for chords. **Fn** opens F1–F12 and navigation keys. Key labels assume a US keyboard layout. The host's layout controls the characters you actually type.

## Reconnecting

Touch remembers the last successfully connected host. With automatic reconnection enabled it retries on startup and after a dropped link, with increasing delays and a seven-attempt limit. Use **Devices** to retry manually or switch off automatic reconnection. Disconnect from the phone to pause retries. **Disconnect** closes Touch and ends the service. Reopening Touch starts it again.

On Linux, a paired but untrusted phone may need approval for each incoming connection. Only mark your own phone trusted if you are comfortable allowing other Bluetooth services as well. If the computer does not accept incoming connections, connect to the phone from the computer's Bluetooth settings while Touch is open.

## Privacy and distribution

Touch uses Android’s Bluetooth and foreground-service APIs. Starting with 1.3.0, Touch requests Internet permission for optional GitHub release checks. Automatic checks are off by default. Checks send no typed text, clipboard contents or device names. GitHub receives ordinary HTTPS connection information. The last host address and preferences stay on the phone. Input goes to the connected device. Check its name before typing. Pairing records are managed by Android and the computer.

This repository distributes APKs and documentation. It does not contain application source or signing keys.

## 0.3.0 · Trackpad tuning

Open Gestures → Tuning for separate horizontal, vertical, wheel and momentum adjustments. Pointer motion accounts for display density. Acceleration, edge filtering, momentum, double-tap dragging and drag lock are opt-in. Hold Left until it says Unlock, then lift and move across multiple strokes. Tap Unlock or tap the pad to release. Touch the pad to stop a moving scroll.

The Android 15 phone and Linux PC test exercises Bluetooth events with simulated touches. Tune feel and edge rejection on your own display.

## 0.4.0 · Keyboard and tablet layouts

Tap **Layout** for automatic, stacked, left or right keyboard and keyboard-only modes. The automatic split begins at 840 dp. Manual splits need 720 dp. Choose the keyboard share and save layout separately by orientation. Larger windows add function, number and editing rows.

Hold keys for host-controlled repeat. Combine up to six regular keys plus modifiers, or tap modifiers for sticky operation. Edit offers common shortcuts. Select a computer profile for modifier labels and shortcut conventions. Profiles share the US character layout. Lock indicators require host LED feedback.

Layout checks use simulated dimensions on Android. See 0.7.0 for physical tablet tests.

## 0.5.0 · Media, number pad and desk use

Open **Shortcuts** for the number pad and media presets. Power controls are in **Settings**. The numeric pad sends number-row digits so it works regardless of Num Lock. Media shortcuts target the focused player. Choose a matching preset before use. Player shortcuts are the default. Optional system volume and transport require a host that recognizes Bluetooth consumer controls. Hosts that cached an older Bluetooth descriptor may need to pair again. The test PC retained the previous descriptor, so global media keys are experimental.

Devices offers saved names, favorites and a switch to another paired computer. Profiles and pointer speed follow the connected computer. Stay awake is optional. Idle dimming resets on touch and leaving Touch restores normal brightness.

## 0.6.0 · Custom panels and Bluetooth handoff

Open Shortcuts → Custom panels. Switch between three pages for editing, desktop and media. Tap Edit, then tap a tile to customize its label, symbol, color, width and shortcut. Long-press in Edit and drop onto another tile to swap positions. Leave Edit to send keys. Use the confirmation option for shortcuts that change or close documents.

Export and import use Android’s document picker. A panel file contains button definitions only. Import replaces your panels after confirmation. Check shortcuts before using an imported layout. Files cannot run code or send input on load.

Touch now separates the Bluetooth connection lifecycle from its keyboard and mouse reports. A signature-protected release request lets a future companion relinquish Touch’s Bluetooth session. The test uses a separately installed signed test helper. No gamepad app is included.

Tested on one Android 15 phone with a Linux host. See 0.7.0 for tablet testing. Other operating systems and switching between physical computers still need testing.

## 0.7.0 · Desktop QWERTY and PC-98 controls

- Tap **Layout → Keyboard style** to choose Automatic, Compact, Desktop QWERTY or PC-98 (removed in 0.7.1). Automatic uses a seven-row desktop keyboard with direct punctuation, function keys, navigation and modifiers when space permits. Narrow views fall back to smaller layouts. Key heights adjust for the system bars and available window.
- **PC-98** dedicates the screen to an eight-way numeric keypad, 0 and 5, Num Lock, Z/X/C, momentary Shift and Ctrl, Space, Enter, Tab, Escape and F1–F10. Tap QWERTY to return to Automatic. The keys send standard Bluetooth keyboard usages. Check Num Lock and mappings in the target emulator.
- Use the Gamepad button to hand the Bluetooth connection to OCEAN Gamepad when installed. Both apps remain separate. The shared Bluetooth descriptor may require re-pairing a previously cached Touch-only connection.

Tested with a Samsung SM-X810 on Android 17 and a Linux PC. Checks covered the split keyboard, mouse movement, clicks, scrolling, text, keypad and simultaneous key releases. No PC-98 games or emulator are bundled. In-game compatibility is unverified.

## 0.7.1 · General-purpose tablet keyboard

Touch now focuses on typing and trackpad controls. The desktop keyboard's Layout button opens the layout menu. The available keyboard styles are Automatic, Compact and Desktop QWERTY. Existing PC-98 selections return to Automatic on upgrade. Emulator keypad controls remain available in OCEAN Gamepad.

Verified on an Android 17 Samsung tablet paired to a Linux PC, including compact and desktop sizing, text entry, pointer movement, clicking and scrolling.

## 0.8.0 · Choose your workspace

- **Mouse only**, **Both** and **Keyboard only** switch the visible controls. Touch remembers your choice. The Bluetooth device continues to offer both mouse and keyboard.
- **Layout** changes keyboard style, placement and width. On tablets, use Both to work side by side.
- **Shortcuts** opens media, number pad and custom panels. **Settings** includes the illustrated gesture guide, pointer tuning, power options and separate resets for pointer, keyboard and display/media preferences.
- **Devices** manages connections. **Disconnect** closes Touch and ends its Bluetooth service. **Fullscreen** hides Android system bars while keeping the exit control available.
- A skippable setup guide appears once with this update. Reopen it in Settings.

Tested on a Samsung SM-X810 with a Linux PC over Bluetooth. Verified mode selection, fullscreen, the gesture guide, split sizing, compact and desktop keyboards, pointer movement, clicking, scrolling and typing.

## 1.0.0 · A workspace for mouse and keyboard

- Choose **Mouse only**, **Both** or **Keyboard only** in the bottom selector. The selected mode is remembered. On a wide tablet in Both, drag the dotted divider to resize the keyboard from 35% to 75%. Tap it to open Layout. Automatic split starts at 840 dp. Manual side-by-side layouts require 720 dp.
- **Hide bars** frees up space. Tap **Show controls** or use Android Back to restore them.
- **Layout → Keyboard sizing and previews** adjusts spacing and row height. Rows fit the available window. Key previews are off by default. Leave them off when typing sensitive text.
- **Gestures → Gesture guide** demonstrates tapping, dragging, scrolling, zooming and navigation. Optional touch markers are under Settings.
- **Settings** groups workspace, power, media, help and reset controls. Choose Dark, AMOLED or Light and Compact, Default or Large sizing. Changing appearance reopens the workspace.
- Android 12 or newer with Bluetooth HID Device support. The APK is signed for in-place updates. No desktop receiver or account required.

Verified on a Samsung SM-X810 paired with Linux over Bluetooth. Checked mode controls, divider resizing in both directions, the gesture guide, theme switching, desktop and compact key sizing, typing, mouse clicks, pointer movement and scrolling.

## 1.0.1 · Menus and editors

- Bluetooth, saved device names, pointer tuning, shortcuts, media controls and keyboard pickers now use Touch's theme and text size.
- A checkmark identifies the current choice. Scroll through longer lists without losing the close button. Back and × dismiss a prompt.
- The custom panel editor uses themed pickers for actions, keys, colors, symbols and widths. Save commits the edit. Cancel leaves the button unchanged.
- Android still handles Bluetooth permissions, pairing confirmation and file selection.

Tested on a Samsung SM-X810 over Bluetooth with a Linux PC. Passed 29 dialog checks including custom tile cancellation, plus typing, scrolling, clicking and pointer movement.

## 1.1.0 · Text and shortcuts

- Under Layout, match the computer's keyboard to US or UK English, German QWERTZ or French AZERTY. These mappings cover the main typing keys. The host determines the actual characters.
- Shortcuts → Send clipboard text reads plain text only when tapped. Review the destination and preview before sending. Touch types into the focused window via Bluetooth, one character at a time. Tap the workspace to stop. Clipboard text is never saved by Touch.
- Supports one line of up to 2,000 mapped characters. Unsupported text, dead keys and line breaks are rejected before sending. Check Caps Lock and keyboard language first.
- Shortcuts → Shortcut sequences offers six editable slots with up to 24 comma-separated physical key combinations each. Use Preview to confirm before running. Saved sequences remain on this device.

Tested on a Samsung SM-X810 and Linux over Bluetooth. The PC received sample text and a two-step sequence. Mapping checks used sample characters, not a real multilingual desktop or private clipboard.

## 1.2.0 · Air mouse, presentations and pen input

- Shortcuts → Presentation and air mouse adds a hold-to-point gyroscope, adjustable pointer speed and left/right clicks. Release to stop. Requires a gyroscope.
- Slide controls send Page Up, Page Down, F5, Esc, B and Shift+F5. Focus your presentation first. Application shortcuts vary.
- Enable stylus mode in Settings to move on hover, drag on contact and right-click with a supported barrel button. Write to computer uses the Android keyboard’s handwriting input when available. Review the recognized text before sending.
- Samsung SM-X810 and Linux Bluetooth checks covered live gyro samples, simulated pointer and pen events, and Page Down received by the PC. Physical pen and handwriting accuracy were not tested.

## 1.3.0 · Backups, update checks and battery saver

- **Settings → Backup and restore** saves portable preferences, appearance, custom panels and shortcut sequences to a plain JSON document. Store it privately. Bluetooth pairings, host-specific aliases and settings, clipboard contents and update preferences stay out of the backup. Review a trusted backup before replacing your current controls.
- **Settings → Updates** checks the latest stable GitHub release. Optional launch checks are off by default. After a successful check, automatic checks wait a day. Review release notes and download from GitHub. Touch never installs packages.
- **Battery saver** requests 60 Hz and reduces idle status polling. The display may select a different rate. Choose an idle dim delay under Display and media. Actual battery savings depend on device and workload.
- **Guided tour** includes shortcuts to pairing, workspaces and presentation controls. Session changes cancel queued text. Bluetooth host switching filters stale connection callbacks.
- Verified on a Galaxy Tab S9+ with a Linux PC over Bluetooth. Typing, slide navigation, pointer, scrolling, backup round trips and update checks passed.
