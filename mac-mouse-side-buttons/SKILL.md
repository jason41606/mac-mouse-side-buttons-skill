---
name: mac-mouse-side-buttons
description: Diagnose and fix macOS mouse side buttons that only work in Chrome or fail outside browser apps by using Karabiner-Elements, HID device discovery, complex modifications, and EventViewer validation. Use when a user has a third-party mouse whose back/forward buttons do not work globally on macOS, when a vendor web driver cannot record Command+[ or Command+], or when Karabiner rules need to be installed, repaired, scoped to a device, or debugged.
---

# Mac Mouse Side Buttons

## Overview

Help users make third-party mouse side buttons work across macOS by remapping pointing buttons or vendor-specific HID events into macOS shortcuts. Prefer Karabiner-Elements first because it can intercept HID events and emit keyboard shortcuts globally.

## Workflow

1. Confirm the symptom.
   - If side buttons work in Chrome but not other apps, assume the mouse is sending a browser-friendly event that macOS is not translating globally.
   - If the vendor web driver cannot record `command+[`, `command+]`, or `command+up`, bypass the vendor driver and use macOS-side remapping.

2. Install or verify Karabiner-Elements.
   - Check `which karabiner_cli` and `karabiner_cli --version`.
   - If missing and Homebrew exists, use `brew install --cask karabiner-elements`.
   - Tell the user macOS may require their password and manual approval for Input Monitoring, Accessibility, background items, and the VirtualHID system extension.

3. Confirm Karabiner services are active.
   - Run `karabiner_cli --list-connected-devices`.
   - If it fails with `core_service_client connect_failed`, open Karabiner-Elements and complete macOS permission prompts.
   - If still failing, open the helper apps listed in [Karabiner repair reference](references/karabiner-macos-mouse.md).

4. Identify the mouse.
   - Prefer `hidutil list` for a concise device table.
   - Use `system_profiler SPUSBDataType` or `ioreg -r -c IOHIDDevice -l` when `hidutil` is insufficient.
   - Record Product, VendorID, ProductID, UsagePage, and Usage. Convert hex IDs to decimal for `karabiner.json`.

5. Add a complex modification.
   - Default mapping:
     - `button4` -> `command+[`
     - `button5` -> `command+]`
   - These shortcuts handle browser-style Back/Forward in many macOS apps.
   - Use `open_bracket` and `close_bracket` key codes in Karabiner JSON.

6. Scope the rule to the device when necessary.
   - If the rule exists but does not fire, add the mouse under the profile `devices` list with `vendor_id`, `product_id`, and `is_pointing_device: true`.
   - Some mice expose both keyboard and pointing interfaces; include both only when testing shows the side button arrives through the keyboard interface.

7. Validate with Karabiner-EventViewer.
   - Open `Karabiner-EventViewer`.
   - Ask the user to press both side buttons.
   - If EventViewer shows `pointing_button: button4/button5`, the default rule is correct.
   - If it shows `key_code` or `consumer_key_code`, rewrite the `from` side of the rule to match the actual event.

8. Handle app-specific behavior.
   - Finder is not a perfect browser-history target. `command+[` and `command+]` may not match the user's expected Finder behavior.
   - If the user wants Finder-specific navigation, add an application-scoped Karabiner rule for Finder, often mapping Back to `command+up` for parent folder navigation or to Finder's observed shortcut from EventViewer/menu testing.

## Known Good A7 V2 Pro Example

For MCHOSE/A7 V2 Pro devices observed on macOS:

- Product: `MCHOSE A7 V2 Pro`
- VendorID: `0x3837` / decimal `14391`
- ProductID: `0x100a` / decimal `4106`
- HID interfaces may include UsagePage `1`, Usage `2` for pointing device and Usage `1`, Usage `6` for keyboard.

Use this only as a shortcut for the same device. Always verify with `hidutil list` because vendor firmware and receiver modes can vary.

## JSON Pattern

Use this basic rule in `~/.config/karabiner/karabiner.json` or as a complex modification asset:

```json
{
  "description": "Mouse side buttons: Back / Forward",
  "manipulators": [
    {
      "type": "basic",
      "from": {
        "pointing_button": "button4",
        "modifiers": { "optional": ["any"] }
      },
      "to": [
        {
          "key_code": "open_bracket",
          "modifiers": ["left_command"]
        }
      ]
    },
    {
      "type": "basic",
      "from": {
        "pointing_button": "button5",
        "modifiers": { "optional": ["any"] }
      },
      "to": [
        {
          "key_code": "close_bracket",
          "modifiers": ["left_command"]
        }
      ]
    }
  ]
}
```

Add device scoping when needed:

```json
{
  "identifiers": {
    "is_keyboard": false,
    "is_pointing_device": true,
    "product_id": 4106,
    "vendor_id": 14391
  },
  "ignore": false,
  "manipulate_caps_lock_led": false,
  "simple_modifications": []
}
```

## Reference

Read [Karabiner repair reference](references/karabiner-macos-mouse.md) when Karabiner is installed but the rule does not work, the core service is unreachable, or the mouse button event is unknown.
