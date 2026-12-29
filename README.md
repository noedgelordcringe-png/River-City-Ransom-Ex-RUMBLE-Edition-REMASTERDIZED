# 🥊 River City Ransom EX — REMASTERDIZED

### Rumble.1 | Windows x64

Experience River City Ransom EX with custom controller vibration designed to bring the game's combat, weapons and special techniques to life.

REMASTERDIZED enhances the original gameplay with responsive, event-driven rumble while preserving the classic GBA experience.

## 🎮 Rumble Features

- 👊 **Punches & Kicks** — Responsive combat vibration.
- 💥 **Player Damage** — Feel incoming attacks.
- 🏏 **Weapon Combat** — Vibration for weapon strikes.
- 🧱 **Projectile Impacts** — Feedback for thrown weapons and objects.
- 🔄 **Ricochet Impacts** — Additional feedback during projectile combat.
- 🔥 **Special Techniques** — Vibration for powerful combat moves.
- 🎯 **Event-Driven Rumble** — Feedback tied to gameplay events rather than button presses.

## ⚙️ Technical Features

- Native Windows x64 application.
- DirectX 11 rendering.
- Interpreter-based GBA execution.
- SDL controller vibration support.
- Integrated ROM and BIOS selection launcher.
- No original ROM, BIOS or recompiled guest functions distributed.
- Tested with a DualShock 3 controller operating in XInput mode.

## 📦 Installation

1. Download the Windows-x64 ZIP from Releases.
2. Extract the archive.
3. Run `Play-River-City-Ransom-EX.bat`.
4. Select your own supported USA ROM and GBA BIOS.
5. Connect a vibration-compatible controller and enjoy!

## 🛠️ Building from Source

Download and extract the Source-Patch ZIP.

Requirements:

- MSYS2 UCRT64
- GCC / G++
- SDL2 compatibility development libraries
- Git
- Python
- CMake
- Ninja

Run the following commands from the extracted source patch directory:

```bash
bash prepare.sh ../RCR-Build
bash build.sh ../RCR-Build
```

ROM and BIOS files are not required during compilation.

## 📋 Release Information

| Feature | Status |
|---|---|
| Combat rumble | ✅ Implemented |
| Damage rumble | ✅ Implemented |
| Weapon rumble | ✅ Implemented |
| Projectile rumble | ✅ Implemented |
| Special technique rumble | ✅ Implemented |
| Windows x64 build | ✅ Tested |
| Public executable audit | ✅ Passed |
| Source patch | ✅ Included |
| Third-party license notices | ✅ Included |

Controller compatibility may vary. Loading save states may occasionally trigger unintended vibration.

## 🙏 Credits

- [gbarecomp — RetroPortingToolKit](https://github.com/RetroPortingToolKit/gbarecomp)
- [recomp-ui — Matthew Stanley](https://github.com/mstan/recomp-ui)
- The original River City Ransom EX developers.
- All contributors to the underlying libraries and tools.

## 📜 License

This project retains the original engine's **PolyForm Noncommercial License 1.0.0**.

The launcher and third-party components retain their respective licenses. See the included license files and notices for details.

This is an unofficial, noncommercial fan enhancement. No original game ROM or BIOS is distributed.

---

**Classic combat. Modern feedback. REMASTERDIZED.**
