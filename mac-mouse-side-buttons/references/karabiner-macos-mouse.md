# Karabiner macOS Mouse Side-Button Reference

## Command Checklist

Verify Karabiner:

```bash
which karabiner_cli
karabiner_cli --version
karabiner_cli --list-connected-devices
```

Find HID devices:

```bash
hidutil list
system_profiler SPUSBDataType
ioreg -r -c IOHIDDevice -l | rg -i -C 4 'mouse|receiver|2.4|2.4g|wireless|dongle|a7|mchose'
```

Check processes:

```bash
ps aux | rg -i 'karabiner|pqrs'
find '/Library/Application Support/org.pqrs/tmp' -maxdepth 4 -type s -print
```

Inspect logs when needed:

```bash
/usr/bin/log show --last 10m --predicate 'process CONTAINS[c] "Karabiner"' --style compact
```

## Permission and Service Repair

If `karabiner_cli --list-connected-devices` reports `core_service_client connect_failed`, first open:

```bash
open -a Karabiner-Elements
```

Ask the user to approve macOS prompts for:

- Input Monitoring
- Accessibility
- Login/background items
- System extension or DriverKit VirtualHID device

If the app opens but the core service still does not respond, open the helper apps:

```bash
open '/Library/Application Support/org.pqrs/Karabiner-Elements/Karabiner-Elements Non-Privileged Agents v2.app'
open '/Library/Application Support/org.pqrs/Karabiner-Elements/Karabiner-Elements Privileged Daemons v2.app'
open '/Library/Application Support/org.pqrs/Karabiner-DriverKit-VirtualHIDDevice/Applications/Karabiner-VirtualHIDDevice-Daemon.app'
```

Then check:

```bash
ps aux | rg -i 'karabiner|pqrs'
karabiner_cli --list-connected-devices
```

Expected useful processes include:

- `Karabiner-Core-Service`
- `karabiner_console_user_server`
- `karabiner_session_monitor`
- `Karabiner-VirtualHIDDevice-Daemon`
- `org.pqrs.Karabiner-DriverKit-VirtualHIDDevice`

## Device ID Conversion

Karabiner device identifiers use decimal integers. Convert hex from `hidutil list`:

- `0x3837` -> `14391`
- `0x100a` -> `4106`

For a new mouse, convert with shell arithmetic:

```bash
printf '%d\n' 0x3837
printf '%d\n' 0x100a
```

## EventViewer Interpretation

Open:

```bash
open -a Karabiner-EventViewer
```

Ask the user to press each side button.

Common cases:

- `pointing_button: button4` and `button5`: use pointing-button remap.
- `key_code: ...`: use a keyboard `from` event instead of `pointing_button`.
- `consumer_key_code: ...`: use a consumer key `from` event.
- Nothing appears: Karabiner is not receiving events, the device is not enabled for modification, or macOS permissions are incomplete.

## App-Specific Notes

`command+[` and `command+]` are good general-purpose Back/Forward shortcuts for browser-like apps.

Finder may not behave like a browser. If the user's desired Finder behavior is "go to parent folder", map Finder-only Back to `command+up`. If the desired behavior is Finder history navigation, verify Finder's menu shortcut first because behavior can vary by view and macOS version.

Use Karabiner `conditions` with `frontmost_application_if` for Finder-only rules when needed.
