# Inkplate 5 Gen 2 Waveform Studio

An independent research and development toolkit for the ED052TC4 e-paper
panel on Inkplate 5 Gen 2. The production board support package remains
[inkplate5v2-rs](https://github.com/marre/inkplate5v2-rs).

**Status:** host-only research prototype. No device firmware, Web Serial
connection or powered experiments are implemented or authorized yet.
Simulation is not electrical or optical safety qualification.

## Components

| Component | Purpose | Status |
| --- | --- | --- |
| [analyzer/](analyzer/README.md) | DC exposure, transition graph analysis, row-resolved hold times | Initial implementation |
| [references/](references/README.md) | Pinned BSP data and source provenance | Initial implementation |
| firmware/ | Dedicated experimental ESP32 endpoint using a pinned BSP dependency | Planned |
| web/ | Static browser waveform editor, Web Serial client | Planned |
| protocol/ | Versioned serial messages and candidate format | Planned |
| calibration/ | Optical test chart and repeatable camera/scanner analysis | Planned |
| optimizer/ | Candidate search subject to explicit constraints | Planned |
| experiments/ | Reproducible records, source hashes and environmental metadata | Planned |

## Run the analyzer

Python 3, standard library only. From the repository root:

```sh
python3 -m unittest discover -s analyzer -p 'test_*.py'
python3 analyzer/analyzer.py
python3 analyzer/analyzer.py --bsp-hold
```

See [analyzer documentation](analyzer/README.md) for units, assumptions,
model limitations, source references and example scenarios.

## Project boundary

Studio owns the experimental application, research data, UI and protocol.
The BSP owns the hardware, power/fault supervision, scan transport and
qualified production profiles. The future firmware must use an explicitly
opt-in, bounded BSP interface; no bypass of power checks, timing guards,
recovery, or exclusive peripheral ownership. Do not copy the BSP driver.
See [architecture](docs/architecture.md).

## History and licensing

Migrated from BSP [issue #96](https://github.com/marre/inkplate5v2-rs/issues/96)
and [PR #97](https://github.com/marre/inkplate5v2-rs/pull/97), source head
[`6305fea734951694288b5a6229330c97717c5ecf`](https://github.com/marre/inkplate5v2-rs/commit/6305fea734951694288b5a6229330c97717c5ecf).
Original Studio code is Apache-2.0; imported data retains compatible
licenses and notices (see LICENSES and references).
