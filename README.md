# Mac Mouse Side Buttons Skill

A Codex skill for diagnosing and fixing third-party mouse side buttons on macOS when Back/Forward works in Chrome but fails in other apps.

The skill teaches Codex to use Karabiner-Elements, HID device discovery, Karabiner complex modifications, and EventViewer validation to turn mouse side buttons into macOS shortcuts such as `Command + [` and `Command + ]`.

## What It Covers

- Installing or verifying Karabiner-Elements
- Repairing Karabiner service/permission issues
- Identifying the mouse with `hidutil list`
- Mapping `button4` and `button5` to macOS Back/Forward shortcuts
- Scoping Karabiner rules to a specific VendorID/ProductID
- Debugging unknown side-button events with Karabiner-EventViewer
- Handling app-specific quirks such as Finder

## Install

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R mac-mouse-side-buttons ~/.codex/skills/
```

Then invoke it in Codex:

```text
Use $mac-mouse-side-buttons to make my mouse side buttons work across macOS apps.
```

## Example Device

This repo includes the successful workflow used for an MCHOSE A7 V2 Pro:

- Product: `MCHOSE A7 V2 Pro`
- VendorID: `0x3837` / decimal `14391`
- ProductID: `0x100a` / decimal `4106`

Always verify IDs on the target Mac because firmware, receivers, and connection modes can differ.

## Repository Layout

```text
mac-mouse-side-buttons/
  SKILL.md
  agents/openai.yaml
  references/karabiner-macos-mouse.md
```

## Notes

Karabiner-Elements may require manual macOS approval for Input Monitoring, Accessibility, background items, and the VirtualHID system extension. Codex can prepare and write settings, but the user must approve macOS security prompts.
