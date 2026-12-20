# Architecture and validation boundaries

## Dependency direction

The host editor, analyzer, experiment store and optical calibration run
independently of the BSP. The device application depends on a pinned BSP
revision through Cargo, never the reverse. The BSP must not depend on Studio,
Python, Web Serial, a network connection or arbitrary waveform files.

```mermaid
flowchart TD
    UI[Static web editor] --> Model[Host analysis and candidate validation]
    UI --> Serial[Versioned Web Serial protocol]
    Serial --> Firmware[Dedicated experimental firmware]
    Firmware --> BSP[Pinned Rust BSP, experimental feature]
    BSP --> Panel[ED052TC4]
    Camera[Camera or scanner] --> Calibration[Optical calibration]
    Calibration --> Model
```

## Initial milestones

1. Preserve and test the existing host-only analyzer (including per-row
   revisit time) and pinned references. No firmware changes.
2. Define a versioned candidate format, timing metadata and a bounded
   protocol with deterministic validation, checksums and test vectors.
3. Prototype a static editor with offline analysis, import/export and
   no hardware control initially. Keep one authoritative model and verify
   parity before introducing a second runtime (e.g. WASM).
4. Design and review the minimal BSP experimental API separately. Keep it
   absent by default; do not make raw rail, DMA or GPIO control available.
   Implement a dedicated firmware application only after that contract.
5. Add optical measurement and constrained optimization. Maintain reference
   baselines, uncertainty bounds and traceable experiments.

## Safety and evidence

- Host calculations and logical checks are not proof of actual pixel
  voltage, timing, lifetime, or optical quality.
- The device must boot idle; accept candidate staging into RAM without
  activating bias. No automatic refresh, no persistent arbitrary waveform
  writes, and no VCOM EEPROM writes.
- Separate staged validation from explicit operator authorization. Bind any
  authorization to the exact candidate and timing configuration; invalidate
  on change or reset. No repeated or autonomous powered experiments.
- All hardware controls remain inside the BSP; enforce bounds independently
  of the browser and fail closed on malformed input, faults or uncertain
  shutdown. Disconnect must not trigger refresh or unsafe recovery.
- Do not weaken existing BSP safety gates. See [BSP testing](https://github.com/marre/inkplate5v2-rs/blob/e6f958651aafd618b0cdadfaadbce3f4f41cba1f/docs/testing.md)
  and [BSP architecture](https://github.com/marre/inkplate5v2-rs/blob/e6f958651aafd618b0cdadfaadbce3f4f41cba1f/docs/architecture.md).
- Record source revision, panel identity, actual timing evidence, temperature,
  waveform and prior state in experiments. Label estimates versus measurements.
- No new experimental profiles in production until separate qualification.
