# Open work

Known gaps, in rough priority order. None of them blocks using the packages.

## Emitter (EscPosKit)

- Enable nullable reference types (`<Nullable>enable</Nullable>` in `Directory.Build.props`). Mostly affects the printers package; the emitter is close to clean.
- Add `StandardMode()` to `ICommandEmitter`; it is only on `BaseCommandEmitter`.
- Resolve the TODO comments inherited from the original project: `SetImageDensity` density bytes (`0x32`/`0x33`, verified on TM-T88 and TM-m30 but not against the specification), input sanitizing in `PrintCommands`, tab handling in `Whitespace`, QR Code and PDF417 data validation in `DataValidator`.

## Transports (EscPosKit.Printers)

- Verify `SerialPrinter` and `FilePrinter` on hardware. `ImmediateNetworkPrinter`, `NetworkPrinter` and `SambaPrinter` are verified on Epson TM-T88 and TM-m30.
- `VirtualPrinter` is an empty stub: implement it or remove it.
- `BasePrinter` TODOs: status monitoring does not apply to `FilePrinter`, and only one status handler is updated.
- `FilePrinter` and `MemoryPrinter` settings: give the properties defaults in the constructor.

## Repository

- Branch protection on `main` (require the `build` check, no force pushes).
