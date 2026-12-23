# PharmaVax

A personal C# / .NET 8 exercise modelling pharmaceutical process-automation
components in code: sensors, actuators, I/O modules, process equipment, and
DCS-style control blocks for a viral-vector / mRNA manufacturing line.

## Status — read this first

This is a **spec-driven simulation prototype, not a working plant simulator
and not validated against any real process**. Honest state of the code:

- `Program.cs` is still the default console stub (`Hello, World!`). The
  components below exist as classes; they are **not yet wired into a runnable
  end-to-end simulation**.
- No real plant data, no hardware I/O, no regulatory compliance. Earlier
  versions of this README described intended scope (batch records, 21 CFR
  Part 11 style audit trails, thousands of I/O points) in future tense; those
  are design notes in the docs, not implemented, tested features.
- Last substantive work: January 2026. Kept public as a controls-modelling
  exercise and reference for component structure.

## What is in the code

- `HardwareComponents/Sensors/` — transmitter/analyzer models (temperature,
  pressure, pH, dissolved oxygen, conductivity, flow, turbidity, vision).
- `HardwareComponents/Actuators/` — pump/valve/motor/VFD controllers,
  robotic arm, anomaly detection and remaining-useful-life sketches.
- `HardwareComponents/IO/` — analog/digital input/output module models,
  RTD module, safety module.
- `HardwareComponents/ProcessEquipment/` — bioreactor, CIP system,
  chromatography skid, tangential flow filter, centrifuge, filling machine,
  sterilizing tunnel.
- `HardwareComponents/Controllers/` — PID, PLC and batch controller models,
  user access and audit-trail sketches.
- `DCS/` — distributed-control-system style blocks: PID loops, alarm manager,
  batch/recipe managers, data historian, process units.
- Design notes: `ControlSystemArchitecture.md`, `HardwareComponents.md`,
  `ProcessFlowDiagrams.md`, `PartsListBeckhoff.md`.

## Build

Requires the .NET 8 SDK:

```bash
dotnet build PharmaVax.csproj
dotnet run --project PharmaVax.csproj   # currently prints the stub greeting
```

## Licence

MIT — see [LICENSE](LICENSE).
